# Cognitive & Neuroscience-Inspired: full entry descriptions

The [Cognitive & Neuroscience-Inspired](../README.md#cognitive--neuroscience-inspired) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## Caching for the Future: Scrub Jay Episodic Memory Principles for Agent Memory Systems

[Caching for the Future: Scrub Jay Episodic Memory Principles for Agent Memory Systems](https://arxiv.org/abs/2608.04746) · Bhandari, Wadhwani, Kumar, Narang · Aug 2026

Takes one specific mechanism from **western scrub jay** episodic memory — **per-memory, type-conditioned temporal decay** — and operationalizes it as an auto-classified perishability coefficient in an external store, against the default that all memories are equally persistent. Each memory is a jointly-bound **What–Where–When** tuple carrying estimated perishability and a utility horizon, retrieved by query-adaptive scoring and revised retroactively at **O(1) LLM calls per update**. Introduces the **Temporal Generalization Test** (held-out retention intervals) and a **Generalization Gap** metric, on which ScrubJay-MEM is the only retrieval-based system with substantially positive GenGap (**+0.108**); on MemoryAgentBench EventQA-64k it improves F1 by +2.66 over Mem0 and +3.09 over Qwen3-Embedding-4B, and a decay ablation collapses GenGap by 5.7×. Unusually candid scoping: **gains narrow under stronger backbones and reverse on fact-consolidation tasks** 📄. ⚠️ Preprint.

## Beyond Fact Retrieval: Episodic Memory for RAG with Generative Semantic Workspaces (GSW)

[Beyond Fact Retrieval: Episodic Memory for RAG with Generative Semantic Workspaces (GSW)](https://arxiv.org/abs/2511.07587) · Rajesh, Holur, Duan, Chong, Roychowdhury (UCLA) · Nov 2025

**AAAI 2026** ✅ (Oral per the authors' arXiv comment). Neuro-inspired structured episodic memory: an *Operator* maps incoming text to semantic structures (actors, roles, states, space-time anchors) and a *Reconciler* merges them into a persistent workspace that enforces temporal, spatial and logical coherence. Up to 20% over RAG baselines on EpBench (100k–1M tokens) with 51% fewer query-time context tokens 📄 (self-reported).
