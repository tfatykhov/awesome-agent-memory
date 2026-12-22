# Retrieval & Recall: full entry descriptions

The [Retrieval & Recall](../README.md#retrieval--recall) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## Mem++: Non-Destructive Memory for Long-Term Organizational LLM Agents

[Mem++: Non-Destructive Memory for Long-Term Organizational LLM Agents](https://arxiv.org/abs/2610.02002) · Yehia, Abdelkareem, Ahmed, Omran, Alashmouny, Claudel, Mohamed · Oct 2026

Organizational memory where many authors record **decisions across documents over months** — a revised decision arrives as a new document, not an edit. Mem++ calls **no generative model at write time**: it stores each document whole with date and author, then at read time retrieves only documents dated up to the question's as-of time and fuses lexical + semantic rankings, leaving version choice to the answering model. +8.0 to +13.1 over the strongest memory baseline on OrgMemBench; best LLM-judge average on LoCoMo. 📄 [Code](https://github.com/AIDAChip-Inc/mem-plus-plus)

## MemAgent: Learning to Manage Heterogeneous Memory Providers for LLM Agents

[MemAgent: Learning to Manage Heterogeneous Memory Providers for LLM Agents](https://arxiv.org/abs/2609.32521) · Wei, Zhao, Cheng, Chen, Yuan, Wang, Yan, Li · Sep 2026

Evaluates **13 memory methods** (trajectories, reflections, skills, structured knowledge) and finds none generalizes across benchmarks — so memory becomes a **routing problem**: a memory agent decides which provider to retrieve from, whether to inject short-term memory, and which providers should store the resulting experience. +10.0% average accuracy across GAIA, WebWalkerQA, and xBench-DS, beating every single provider, at <0.3% routing overhead and 12% fewer steps. Empirical companion to Harness the Memory's "no substrate dominates." 📄 *Not the 2025 RL long-context "MemAgent" — name collision.*

## When Does Selection Replace Extraction? A Pre-Registered Test of Agent Memory with a Typed Decision Model

[When Does Selection Replace Extraction? A Pre-Registered Test of Agent Memory with a Typed Decision Model](https://arxiv.org/abs/2609.34227) · Sharma, Lall · Sep 2026

**Pre-registered** (plans on Zenodo) test of the extraction-vs-raw-turns dispute. At a tight budget on held-out LoCoMo, raw turns picked by one call to a small typed decision model are **non-inferior to LLM-extraction memory** (95% bound −3.0 vs a −5 margin, confirmed by blind human grading) at **3,061× lower write cost**. Explains why published results disagree: reranking adds +17.4 (LoCoMo) / +9.1 (LongMemEval) when 3 of 30 candidates are kept, but only ~+1 at generous budgets, where extraction systems win. Reranking also lowers correct abstention. [Code + graded answers](https://github.com/ris3abh/Engram)

## Just-in-Time Memory: Learning to Curate Task-Adaptive Memory for LLM Agents (JitMem)

[Just-in-Time Memory: Learning to Curate Task-Adaptive Memory for LLM Agents (JitMem)](https://arxiv.org/abs/2609.27334) · Zhou, Li, Liu, Yavuz, Joty · Sep 2026

Inverts the default: keep **raw trajectories** and defer curation to **read time**, when the task is known. A curator synthesizes a compact task-adaptive payload from retrieved traces + the new task, and because the payload is consumed immediately it can be **trained on immediate task success** — sidestepping the long-horizon credit-assignment problem that makes write-time curators hard to learn. +16.2 / +16.3 / +3.9 success-rate points over the strongest baseline on ALFWorld, WebShop, τ²-bench; even an *untrained* curator is competitive. 📄

## When Your Agent Opens the Chat App: Agent-Controlled Search over Raw Chat Logs Rivals Structured Memory (ReFind)

[When Your Agent Opens the Chat App: Agent-Controlled Search over Raw Chat Logs Rivals Structured Memory (ReFind)](https://arxiv.org/abs/2608.12888) · Li, Zhang, Xu, Du, Fu, Chen · Aug 2026

Asks how much of structured memory's benefit comes from the **structure** versus from **competent retrieval over the raw history** — and answers uncomfortably. **ReFind builds no semantic structure at all**: it leaves the conversation archive unmodified, indexes it lexically at turn granularity, and combines a generic iterative keyword-search loop with four chat-native controls (session-aware rank fusion, local context expansion, temporal narrowing, skipping already-inspected sessions). Across ~2,800 questions under MemoryAgentBench's incremental multi-turn setting it attains the **highest mean accuracy (58.2)** of any system compared — above the strongest graph- and tree-based systems (**HippoRAG 2, 53.2**) — all under a **GPT-4o-mini backbone matched to every reused baseline**. Reaches 93.2±3.3 / 89.3±6.0 on LongMemEval-S/M with GPT-5-mini, **with no LLM-based index construction at all** 📄. ⚠️ Preprint.

## RaMem: Contextual Reinstatement for Long-term Agentic Memory

[RaMem: Contextual Reinstatement for Long-term Agentic Memory](https://arxiv.org/abs/2606.22844) · Yang, Kan, Li, Li, Qin, Li, Bogdan, Thomason · Jun 2026

Names and addresses **context collapse**: retrieved memory fragments that share entities or user states can look equally relevant even when their surrounding episodic conditions (time, session, participants) differ, so similarity-based retrieval returns *content-relevant but context-invalid* evidence. RaMem runs four coordinated stages — evidence anchoring, recall-condition induction, validity-aware retrieval, context-preserved synthesis — to prioritize context-compatible memories over merely similar ones. **+10% average F1** over strong baselines across several backbones on long-term memory benchmarks 📄. ⚠️ Preprint.
