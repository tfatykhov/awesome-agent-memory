# Multi-Agent Memory: full entry descriptions

The [Multi-Agent Memory](../README.md#multi-agent-memory) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## Fresh Memory, Stale Plans: Derivation Currency for Distributed LLM-Agent Memory (Planfence)

[Fresh Memory, Stale Plans: Derivation Currency for Distributed LLM-Agent Memory (Planfence)](https://arxiv.org/abs/2609.03340) · Chen, Wang, Brinton (Purdue, IBM) · Sep 2026

An agent can hold the **latest requirement yet act on a plan derived from an older one**. Freshness checks miss it because they test *observation currency* (is my copy current?) rather than **derivation currency** (are the inputs this plan was built from still current?). Planfence stores exact input links with each plan and, before a protected action, walks the dependency frontier, refreshes changed inputs, and allows one replan before blocking. In 30 live five-agent workflows a freshness-only executor acts on the stale plan **every time**; Planfence completes all 30, with 143–237 ms stall per action and no shared memory service required.

## MAPLE-Guard: Memory-Aware Link Enforcement Against Memory-Link Poisoning in Multi-Agent Systems

[MAPLE-Guard: Memory-Aware Link Enforcement Against Memory-Link Poisoning in Multi-Agent Systems](https://arxiv.org/abs/2608.00426) · Xiong, Zhou, Wang, Gu, Tang, Li et al. (9 authors) · Aug 2026

Targets a path defenses structurally miss: a poisoned memory is **written once, retrieved repeatedly, promoted into shared memory, and reused by other agents** — so a single write steers many later decisions and contaminates agents that never saw the original attack, **while no malicious message ever crosses a visible communication edge at the moment of harm**. Because existing safeguards inspect prompts, actions, or communication edges, they miss content that looks benign at write time but becomes harmful after retrieval. MAPLE-Guard monitors the memory lifecycle and places gates at **write, retrieval, promotion, and cross-agent reuse**, quarantining risky memories and blocking poisoned private memories before they enter shared memory. ASR **38.2% → 0.9%** (LongMemEval) and **34.7% → 0.2%** (AppWorld); multi-agent defense success rate 54.0%→74.3% and 42.5%→99.8% 📄. [Code](https://github.com/xiong-wenjun/MAPLE-Guard) ⚠️ No license file — all rights reserved by default. ⚠️ Preprint.

## Governed Shared Memory for Multi-Agent LLM Systems (MemClaw / ArgusFleet)

[Governed Shared Memory for Multi-Agent LLM Systems (MemClaw / ArgusFleet)](https://arxiv.org/abs/2606.24535) · Margalit, Cohen-Inger, Avram, Taig, Margalit · Jun 2026

Formalizes the **fleet-memory problem**: unauthorized leakage, stale propagation, contradiction persistence, provenance collapse. Defines systems-level primitives — scoped retrieval, temporal supersession, provenance tracking, policy-governed propagation — implemented in **MemClaw**, a production multi-tenant memory service, evaluated live via **ArgusFleet** rather than a baseline comparison. Results: 100% correct depth-4 provenance reconstruction at sub-second/hop; zero cross-fleet leakage. Also reports real production bugs found via live eval: sub-tenant scope bypass on direct GET-by-id (disclosed/remediated) and a pipeline-ordering conflict where a synchronous near-duplicate gate can reject contradictory writes before the async contradiction detector runs. Conclusion: long-context retrieval alone is insufficient for production multi-agent memory 📄.
