# Forgetting & Consolidation: full entry descriptions

The [Forgetting & Consolidation](../README.md#forgetting--consolidation) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## Remember Before You're Asked: MemDream for Self-Probing Memory Evolution

[Remember Before You're Asked: MemDream for Self-Probing Memory Evolution](https://arxiv.org/abs/2609.34545) · Lu, Wu, Jia, Luo, Zhang · Sep 2026

Memory systems only repair themselves *after* a real query fails — so every fix has already cost a user interaction. MemDream runs **offline dream cycles** in which Dreamer, Analyst, and Consolidator agents probe, diagnose, and repair the memory graph *before* failures occur; a GRPO-trained policy learns which repairs produce durable retrieval gains, and a **soft, reversible decay** uses the same anticipatory signal. +4.5 F1 on LoCoMo, +9.1 overall on MemoryAgentBench vs the strongest reactive-evolution baselines. 📄 Proactive successor to MemMA's probe-verify-repair.

## The Epistemics of Agent Memory: Measuring, and Governing, the Consolidation Decision in Long-Horizon LLM Agents

[The Epistemics of Agent Memory: Measuring, and Governing, the Consolidation Decision in Long-Horizon LLM Agents](https://arxiv.org/abs/2609.33013) · Annapureddy, Thamatani · Sep 2026

A four-phase program that shifts the question from *how much* an agent remembers to **whether its consolidation decisions are good — and trustworthy**. Learned promotion-to-abstraction-level gives +22.7% task success at 7× compression but exposes a degenerate-forgetting failure; **ConsolidationBench** scores decisions against a known optimum (production retrieval systems retain information yet score **zero on cross-level transfer**); "governed consolidation" adds poison-resistance, reversibility, and auditability, shown to be statistically distinct from quality. Unusually candid: reports its own quality score **does not** predict real transfer (ρ = −0.24, CI spans zero). ⚠️ Two authors; some mechanism internals withheld.

## Forgetting Without Restarting: Execution-State Unlearning for Stateful LLM Agents

[Forgetting Without Restarting: Execution-State Unlearning for Stateful LLM Agents](https://arxiv.org/abs/2609.04875) · Yao, Wei, Huang, Qian, Chen, Lu, Wu, He · Sep 2026

Today's "forget" deletes the plaintext record and stops — leaving every **derived artifact** (summaries, pending plans, KV cache) tainted. Formalizes **execution-state unlearning** (behave as if the target was never observed), proves exact unlearning needs at least T−τ+1 recomputed transitions, and meets the bound with **Provenance-Guided Selective Replay** across prompt, compressed memory, and cache. Memory deletion leaves leakage unchanged; instruction-based forgetting collapses under elicitation (Leak@probes = 1.00); source redaction still acts on a revoked preference in **80%** of episodes. Selective replay matches a full reset with up to 9× fewer recomputed tokens.

## What Should an Agent Forget? Separating What Is Stored from What Is Used (RD-Forget)

[What Should an Agent Forget? Separating What Is Stored from What Is Used (RD-Forget)](https://arxiv.org/abs/2609.10263) · Li, Li · Sep 2026

Training-free split between a **retained source archive** (nothing is destroyed) and a **query-conditioned memory view** that controls influence on the current answer. Same-slot replacement links suppress superseded values for current-state questions, while intent-aware retrieval makes them eligible again for historical ones; a rate–distortion objective builds the answer-time view under a budget. Ablations: removing forgetting or query-conditioning causes the largest drops. Forgetting as *use control*, not deletion.

## TEPA: Revoking Stale Memories for Conflict-Robust Language Agents

[TEPA: Revoking Stale Memories for Conflict-Robust Language Agents](https://arxiv.org/abs/2608.07429) · Zhou, Ouyang, Zheng, Xiang · Aug 2026

Makes **validity an explicit state of memory**. Observations are stored as *keyed precedents*; an active precedent is **revoked** when fresh evidence contradicts it under the same key, so retrieval draws only from current evidence while revoked history is **preserved for audit** rather than deleted. The headline result is a failure mode for the naive strategies: under full reversal, append-only and last-write-wins both score **0.210 — below the 0.309 of having no memory at all** — while TEPA reaches 0.950 (50 seeds; reproduced under real file-backed execution at 0.203 / 0.298 / 0.950). Honest scoping: on clean MemoryAgentBench SH-6k, TEPA only *matches* a strong last-write-wins cache, confirming current-key replacement as the decisive op for single-hop facts; multi-hop and very-long-context settings expose retrieval-chain bottlenecks beyond fact-level validity tracking 📄. ⚠️ Preprint.

## Retain or Consolidate? Budget-Dependent Operator Selection for Language Agent Memory

[Retain or Consolidate? Budget-Dependent Operator Selection for Language Agent Memory](https://arxiv.org/abs/2607.17545) · Kang, Liu, Kai, Liang, Tang et al. · Jul 2026

Reframes retention-vs-consolidation as a **budget-dependent operator choice**, not an architectural commitment. Decomposes each operator's utility (**Merge / Abstract / Rewrite**) into a *coverage effect* on evidence that retention omits plus a **signed replacement effect** on raw evidence that already fits — their balance explains why the preferred action changes with relative budget pressure. Implemented as Offline Abstraction-Safety (OAS), a lightweight learner estimating action utility from pre-generation features with held-out harm calibration. On LongMemEval, consolidation improves absolute accuracy by **up to 48% under tight budgets** while retention is preferable under loose ones; LoCoMo replicates the crossover at a smaller budget, consistent with its shorter evidence. Cross-note abstraction and merging generally outperform local rewriting 📄. ⚠️ Preprint.

## Control-Plane Placement Shapes Forgetting

[Control-Plane Placement Shapes Forgetting](https://arxiv.org/abs/2606.15903) · Yang · Jun 2026

13-configuration architectural study of **where** an LLM should sit in the memory pipeline — recall plane (extensively benchmarked) vs. control plane that mutates via supersede/release/purge (largely untested). Finding: deterministic primitives handle lexical/temporal forgetting but fail canonicalization (5% identifier-obfuscation, 0% cross-lingual); inscribe-time LLM fixes canonicalization (100%) but can't do intent-aware deletion (0%); a **mutation-time hook** recovers intent-aware deletion (78–85%) and lifts nearly every category simultaneously (91.7–93.2% overall) at $0.17/385-case run. Releases **ForgetEval** (1000-case + 385-case adversarial suite, 10-annotator Fleiss' κ=0.958) plus a 6-method Adapter Protocol. Core claim: **production failures are predominantly forgetting failures, not recall failures — yet benchmarks measure only recall**. Code/benchmark released (MIT) 📄.

## SleepGate: Sleep-Inspired Forgetting for LLMs

[SleepGate: Sleep-Inspired Forgetting for LLMs](https://arxiv.org/abs/2603.14517) · Xie (Kennesaw State) · Mar 2026

Learned sleep cycle over KV cache addressing **proactive interference**. Conflict-aware temporal tagger + forgetting gate + consolidation module. Reduces interference horizon from O(n) to O(log n). 99.5% retrieval accuracy at PI depth 5 vs 23% baseline 📄 (self-reported; extraordinary gap warrants independent replication). Supersession detection via binary σ flag.

## Learning What Not to Forget: Long-Horizon Agent Memory from a Few Kilobytes of Learning (LRE)

[Learning What Not to Forget: Long-Horizon Agent Memory from a Few Kilobytes of Learning (LRE)](https://arxiv.org/abs/2606.20954) · Lia, Mazumder · Jun 2026

**EMNLP 2026 Industry Track** ✅ — Reframes eviction as a **fidelity problem**, not a compression problem: dropping one load-bearing detail (an access token, a required path) fails the task outright. **Learned Relevance Eviction (LRE)** is a few-kilobyte, CPU-only, LLM-free scorer that learns which history units are load-bearing and keeps them verbatim. Matches full-history-retention accuracy while cutting peak context up to 52%; on LoCoMo gives the best budgeted answer quality reading **68% fewer tokens**; annotation-free training on the system's own behavior recovers 95% of supervised effectiveness. Evidence that cheap learned relevance can replace LLM-mediated summarization for eviction 📄.
