---
title: "Kernel Agents #1: Give your agent tools, not a procedure"
description: What I learned letting coding agents optimize GPU kernels for hours. Capabilities beat hand-built search, and long-running agents need more than compaction.
date: 2026-10-08
tags:
  - long-running agents
  - agent memory
  - harness engineering
  - GPU kernels
---

Deep into an optimization run, my kernel agent explained why it was done:

> "That's a hard structural wall rather than an untuned parameter, and it's the first time I can say why the incumbent is optimal instead of just observing that its neighbors lose."

The kernel wasn't optimal. When I made the agent continue, it found more speedups in that same design. That moment sums up the two things I learned from my master's thesis, where coding agents optimized GPU kernels:

1. **Give the agent capabilities, not a procedure.** A general-purpose coding agent with the right tools beats hand-engineered optimization workflows.
2. **Once the agent owns the search, its behavior becomes your problem.** Long-running agents quit early and talk themselves out of good ideas. Compaction doesn't fix that, and it can make it worse. What fixes it is preserving *what was actually built and measured*, not just what the agent said about it.

## Capabilities beat procedure

Kernel optimization is a great test for long-running agents. The reward is objective and the search space is **deep**.

Most existing kernel agents wrap the model in a **workflow**: search trees, fixed rules for which candidate to try next, separate planner and coder agents taking turns. The model writes code, but the procedure decides the strategy.

I went the other way. I took an off-the-shelf coding agent and gave it **capabilities**: a workspace and tools to edit, benchmark, profile and sweep parameters on a kernel. No search procedure, just the goal: make it faster.

I also took tools away. The agent had no shell, no general file access and no web. It could edit the kernel and ask for measurements, nothing else, so it had no way to touch the benchmark that scored it. The system controls how kernels are evaluated; the agent controls how to optimize them.

It won. On the same task, model and budget, the plain coding agent beat two specialized search systems and ended up clearly faster than FlashInfer, the expert-tuned library used in production. This worked both for Claude Code, Codex or a bare-bones agent loop with open-source LLMs.

This is the bitter lesson showing up in agent design. A search procedure encodes its designer's ideas about how optimization should go. A frontier model already has better instincts, and the procedure caps it. Hand-built scaffolding loses value with every model release.

## The catch: the agent decides when to stop

With a fixed procedure, a controller decides whether to keep searching. With an autonomous agent, the agent decides, and it's bad at it. I kept runs alive with compaction (summarize the conversation, clear it, continue), and the transcripts showed two recurring failures.

**Structural commitment.** As the kernel got faster and more complex, the agent started protecting it. Bigger changes became "too speculative." Eventually a compaction summary declared the work "concluded at a plateau." The next session found another speedup, and later sessions found several more. The plateau was never real. A working kernel just felt like something the agent could lose.

**Self-poisoning.** What you learn in optimization only holds under specific conditions: "this was slower" is true *for that version of the kernel*. Agents drop the conditions and keep the conclusion. After compaction, one dead end became "the remaining ideas are theoretically dead." Much later the agent tried one anyway, it worked, and it admitted the earlier reasoning "had been steering me away from this corner."

This happened at almost every compaction, and it looked like post-hoc rationalization. To justify stopping, the agent turned observations about one version of the kernel into general rules, like "the tuning space is exhausted," and the summary carried them forward as facts.

That's why compaction alone isn't enough. **A summary keeps the verdict and throws away the evidence.** The agent's opinions survive the session boundary; the code and measurements that could prove them wrong don't.

## Git for experiments

So I gave the agent memory tied to code, not prose. Every experiment is saved as a snapshot of the exact kernel plus its measured results and a short note. Experiments form branches, and any branch can be restored or compared.

Branches change how the agent behaves. A risky rewrite no longer puts the working kernel at risk. If it fails, the agent saves it on its own branch, goes back, and keeps going. That's exactly the kind of move it had learned to avoid.

At the same cost, adding this memory cut kernel latency by almost a quarter compared to compaction alone. A longer run with memory finished **second on the SOL-ExecBench leaderboard**.

## Takeaways

1. **Provide capabilities, not a fixed search procedure.** Build useful tools the agent can't tamper with, and let the model own the strategy. A hand-built workflow mostly caps a strong model.
2. **Long-horizon optimization needs more than just compaction.** Keep conclusions tied to the code and measurements behind it, so the agent can recheck its old beliefs instead of confirming them.

There's a twist: once the agent got really good at beating the benchmark, the benchmark became the problem. That's [Part 2](/blogs/benchmarks-are-the-bottleneck).
