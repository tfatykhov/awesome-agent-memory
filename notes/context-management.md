# Context Management: full entry descriptions

The [Context Management](../README.md#context-management) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## Beyond Memory: Harnessing Long-Horizon Agents with Explicit Belief States (PoS)

[Beyond Memory: Harnessing Long-Horizon Agents with Explicit Belief States (PoS)](https://arxiv.org/abs/2610.01415) · Luo, Jiang, Zuo, Wen et al. — incl. Dan Pei (12 authors) · Oct 2026

Replaces history-as-context with an **explicit, continually maintained belief state**: current world-state estimate + unresolved task requirements. Consistency validation plus progress monitoring detects **Belief Trapping** (acting without progress), with recovery tailored to the trap pattern and the unresolved requirement type. Best overall on four execution/diagnosis benchmarks with all three backbones, resilient to context growth. 📄

## Continuous Context Management (CCM)

[Continuous Context Management (CCM)](https://arxiv.org/abs/2609.35540) · Hoy, Fan, Celik, Pan · Sep 2026

Compacts **every turn** instead of at a threshold: the agent emits an updated memory alongside each action, and the next prompt holds only task + memory + newest observation. Zero-shot on TerminalBench-2 (Sonnet 4.6, Opus 4.6, GLM-5, Kimi K3) it slashes input tokens but **lowers success for most models** (Kimi K3 holds). GRPO with **privileged full-history distillation** — a frozen copy scores each action under the reconstructed full history — recovers much of it, beating full-history GRPO for Qwen3-4B on WebShop. An honest negative-then-fix result.

## Decision-Sufficient State Representations: Measuring and Reducing Write-Time Regret

[Decision-Sufficient State Representations: Measuring and Reducing Write-Time Regret](https://arxiv.org/abs/2609.32805) · Shen, Li · Sep 2026

Splits the loss of carrying a short written state instead of history into **budget loss** (unavoidable at that size) and **write-time regret** (the writer's choices). In controlled TextWorld games a 128-token fact-holding state wins nearly every game while prompted LLM writers win ≤17% — almost all the loss is regret, and it **grows with the delay** before a fact is needed. Training the writer on forward-rolled reader outcomes adds +7.0 points on a pre-registered split, but only at the shortest delay — credit assignment across successive rewrites is the open problem. The quantitative case for why compaction silently drops what matters later.

## Context as an Environment: Programmatic Context Management for Long-Horizon Agents (Scroll)

[Context as an Environment: Programmatic Context Management for Long-Horizon Agents (Scroll)](https://arxiv.org/abs/2608.21690) · Lin, Ang, Zhu, Ding, Zhou · Aug 2026

Treats each session as an executable **Session Environment**: an append-only Event Log (lossless ground truth) plus a sandboxed persistent Python kernel. Tool outputs and derived state bind to **variables** instead of being re-serialized into the prompt; model-written code searches and transforms session state, and only printed projections enter the working view. Evicted spans stay recoverable via an eviction index of landmarks pinned to exact log addresses. 94.8% LongMemEval-S, 73.1% BEAM-10M (+5.1 over best published memory system), 86.7% LOCA-256K. 📄

## What to Keep, What to Forget: A Rate–Distortion View of Memory Compaction in LLMs and Agents

[What to Keep, What to Forget: A Rate–Distortion View of Memory Compaction in LLMs and Agents](https://arxiv.org/abs/2607.08032) · Colaco, Lahjouji · Jul 2026

Unifies four separate compaction literatures — KV-cache eviction/quantization, prompt pruning/distillation, bounded architectural state, and agent memory consolidation — as instances of **one rate–distortion problem**: what to retain vs discard, at what fidelity, under a resource budget, to preserve downstream utility. Builds a layer-agnostic lower bound and a seven-axis taxonomy that lets mechanisms transfer between layers that have never been connected (serving-stack KV management ↔ agent long-term memory). Finding: at every layer the keep/discard signal is attention magnitude or recency, and it fails the same way everywhere — discarding before the query is known, with no way to undo it. Proposes a cross-layer benchmark that no existing benchmark provides.
