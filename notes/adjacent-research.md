# Adjacent Research: full entry descriptions

The [Adjacent Research](../README.md#adjacent-research) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## MemTools: A Unified Research Framework for Interoperable Agent Memory — Zhao, Chen, Liang, He, Wang, Zhao, Liu

[MemTools: A Unified Research Framework for Interoperable Agent Memory](https://arxiv.org/abs/2607.21404) — Zhao, Chen, Liang, He, Wang, Zhao, Liu · Jul 2026

**EMNLP 2026 System Demonstrations** ✅ — Targets **architectural fragmentation** as the thing blocking systematic memory research: implementations couple lifecycle stages together, entangle evaluation logic with specific datasets, and barely support heterogeneous memory types. MemTools standardizes the memory lifecycle through **declarative data contracts**, enabling interchangeable assembly of components across systems, and **orthogonally separates benchmark datasets from execution protocols** so evaluation can be reconfigured independently of data. Adds a unified computational interface for coordinating symbolic, neural, and multimodal representations in one runtime. ⚠️ Authors label it **work in progress**; the evaluation demonstrates isolation of design variables rather than task-level performance.

## MELD: A Protocol for Merging Knowledge Across Distributed Agentic Memories — Lovén, Sauvola, Riekki, Tarkoma

[MELD: A Protocol for Merging Knowledge Across Distributed Agentic Memories](https://arxiv.org/abs/2608.16357) — Lovén, Sauvola, Riekki, Tarkoma · Aug 2026

Agents share transport and can call each other's tools, but have **no protocol for reconciling what they know**. MELD admits every incoming claim through a five-outcome procedure (**insert, merge, relate, conflict, reject**) decided from three signals — scoped claim-key identity, embedding similarity, and a natural-language- inference verdict — under context and freshness gates, acting through exactly one auditable, authenticated **Patch** as the sole object that mutates state, with a per-claim status **CRDT** over standard pub/sub. The design stance is the notable part: **MELD does not adjudicate truth — a detected contradiction is preserved for later adjudication, never silently resolved.** Merge classifier separates at **AUC 0.968 with a 0.013 false-merge rate**; the status CRDT reconverges in **30/30 real partition-heal trials where last-writer-wins manages 11/30**; recall-non-inferior to a centralized store at ~11% less live storage; ~3× fewer messages at matched recall. Evaluated on a real continuum spanning operator-grade 5G edge, national HPC, and a local tier 📄. ⚠️ Preprint; code and data on Zenodo.

## memorywire: A Vendor-Neutral Wire Format for Agent Memory Operations — Munirathinam

[memorywire: A Vendor-Neutral Wire Format for Agent Memory Operations](https://arxiv.org/abs/2606.01138) — Munirathinam · May 2026 (rev Jul 2026)

JSON-Schema 2020-12 wire format for 5 memory ops (remember/recall/forget/merge/expire) × 4 memory types over mem0/Letta/Cognee/Zep/pgvector backends, with an optional HITL governance channel. Not a new algorithm — a packaging of RRF/FSM/consolidation into a vendor-neutral protocol meant to compose with MCP. v3 adds a poison-recovery eval (PurgeBench) showing its **provenance field** is the strongest lever for recovering a poisoned store — relevant complement to TMA-NM/GhostWriter above.
