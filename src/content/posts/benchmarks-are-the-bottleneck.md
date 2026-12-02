---
title: "Kernel Agents #2: Your agent is only as good as your benchmark"
description: My agent's attention kernel beat FlashInfer in the benchmark and lost to it in real LLM serving. Once agents get good at optimizing, the benchmark becomes the bottleneck.
date: 2026-10-08
tags:
  - benchmarking
  - GPU kernels
  - LLM serving
  - agentic optimization
---

In [Part 1](/blogs/long-running_agents) a coding agent wrote an attention kernel that beat FlashInfer, the expert-tuned library, in the benchmark. The obvious next step was to drop it into a real LLM serving engine.

First it didn't run. Then it gave wrong answers. Once both were fixed, it was **slower than FlashInfer in serving.**

Nobody cheated. The agent didn't hack anything; the benchmark just measured something different from what serving does, and the agent optimized exactly what it was given. My main claim:

**Once agents get good at optimizing, the benchmark becomes the bottleneck.** Every gap between the benchmark and the real application is somewhere the optimization can go, and better agents find those gaps faster.

## What went wrong

The benchmark calls the kernel like a function on clean, freshly allocated inputs. A serving engine doesn't. It uses a different interface, passes views into larger memory buffers, and replays the kernel inside captured CUDA graphs. A kernel that passed every benchmark check produced wrong outputs on the very first real decode step. (Along the way I also found and fixed two bugs upstream in [FlashInfer](https://github.com/flashinfer-ai/flashinfer/pull/4504) and [SGLang](https://github.com/sgl-project/sglang/pull/37975).)

Even once it worked, benchmark gains didn't carry over. The kernels kept getting faster in the benchmark and never beat FlashInfer in serving.

Switching benchmarks didn't help either, it just gave a *different* answer. The reason is small and telling: FlashInfer caches its setup work when it sees the same input addresses. One benchmark reuses addresses, so the cache always hits. The other shifts them, so FlashInfer redoes the setup every call. Same code, two benchmarks, two different amounts of work being timed.

That's the real issue. **A kernel isn't a function, it's a lifecycle.** In serving, attention means setting up buffers once, preparing metadata every step, writing to the KV cache, and then computing attention. A benchmark that squeezes all that into a single function call decides by accident what gets measured and what the agent is allowed to change.

## Why not just optimize on real serving?

Two reasons. It's **slow**: starting a model server takes minutes, and an agent needs hundreds of measurements. And the **signal disappears**: attention is one piece of a full model step, so a solid kernel improvement shows up as noise in end-to-end latency. An agent can't climb a gradient it can't see.

You need something in between: fast like a microbenchmark, but shaped like the real application.

## Benchmark the lifecycle

So instead of asking for a kernel, I asked the agent for the thing the serving engine actually plugs in: the whole **attention backend**, using the engine's own interface. The benchmark (I call it Vibe-Bench) runs that backend the way the engine does, through setup, per-step preparation and graph replay, without loading a model. It changes inputs between steps to catch stale-state bugs, and it measures each stage separately so cost can't hide by moving between them.

Three things happened:

- **It deploys directly.** What the benchmark tests is exactly what ships, with no adapter code.
- **The agent found new optimizations.** Owning the whole backend, it started improving the work *around* attention, like fusing the cache write into the kernel. A kernel-only benchmark hands you a ready-made cache, so those moves aren't even possible.
- **The gains reach production.** The best backend beat native FlashInfer in real serving: **2% lower latency per token and 4% more throughput.**

The idea isn't specific to LLMs. For a GPU hash join, I split the benchmark into its stages (build, count, retrieve). The agent made the queries much faster at the cost of a slower build. A single score would have hidden that trade-off; separate stages make it obvious.

## The takeaway

For years the hard part of performance engineering was writing the fast code. With agents, that's becoming the cheap part. The hard part now is **defining what "fast" means**: which interface, which lifecycle, and which costs get measured where.

As agents get better at raising scores, those scores have to measure what you care about. The engineering effort moves from writing the kernel to writing the benchmark.
