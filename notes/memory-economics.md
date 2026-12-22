# Memory Economics: full entry descriptions

The [Memory Economics](../README.md#memory-economics) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## Total Recall at What Cost? Benchmarking the Serving Cost of Agentic Memory Systems

[Total Recall at What Cost? Benchmarking the Serving Cost of Agentic Memory Systems](https://arxiv.org/abs/2608.11879) · Pollertlam, Kornsuwannawit · Aug 2026

The cost-side counterpart to accuracy benchmarking: **Mem0, Hindsight, and Mastra Observational Memory** against two reference strategies (fixed-size rolling window, full-transcript resubmission), two backbones, conversations up to 400 turns, every cost measurement paired with accuracy on **665 LoCoMo questions**. Three findings, all awkward for the field: (1) serving cost **cannot be predicted from conversation length and message size alone** — a regression that tracks the reference strategies closely **misses the memory systems by 18–69%**, cost being driven by internal memory behavior; (2) break-even against full transcript is highly sensitive to system and backbone, ranging from the first tens of turns for the cheapest to **never within 400 turns** for the most expensive; (3) **no system wins on both axes** — accuracy spans **21–54%**, and backbone choice drives cost as much as the memory system does 📄. ⚠️ Preprint.

## Oracle Agent Memory as an Enterprise Memory Substrate for Long-Horizon AI Agents

[Oracle Agent Memory as an Enterprise Memory Substrate for Long-Horizon AI Agents](https://arxiv.org/abs/2607.13157) · Alake, Bernardis, Cayet, Engel, Hilloulin, Hong, Hosler, Kavantzas, Kossyk, Le, Patra, Talamadupula, Venzin (Oracle) · Jul 2026

Database-native memory substrate built on Oracle Database, framed as a full **lifecycle**: ingestion → extraction → consolidation → retrieval → summarization → revision/removal, with a layered active-core / passive-store split and explicit scope control across users, agents, threads. Reports **93.8% LongMemEval accuracy** using **~10.7x fewer tokens** than flat-history baselines. Notable as a large enterprise-vendor entry (13 authors, Oracle) validating the memory-as-lifecycle framing that most of this list converges on independently 📄.

## Agent Memory: Characterization and System Implications of Stateful Long-Horizon Workloads

[Agent Memory: Characterization and System Implications of Stateful Long-Horizon Workloads](https://arxiv.org/abs/2606.06448) · Omri, Gan, Broveak, Geens, He, Pentland, Verhelst, Weissman, Tambe (Stanford / MIT / KU Leuven) · Jun 2026

The **first systems-level characterization** of agent memory: (1) a system-oriented taxonomy along **four axes**; (2) a **phase-aware profiling harness** attributing cost to construction, retrieval, and generation; (3) characterizes 10 representative systems across two benchmark suites, showing how design choices shift cost across write vs read paths; (4) derives **10 system recommendations** (construction scheduling, capability floors, amortization via query volume, freshness-latency tradeoffs, fleet-scale management). The production "memory economics" lens. 📄 ⚠️ Preprint.
