# Evaluation & Benchmarks: full entry descriptions

The [Evaluation & Benchmarks](../README.md#evaluation--benchmarks) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## SciΠvot: Benchmarking Principal-Investigator Judgment at Pivotal Moments of Scientific AutoResearch Agents

[SciΠvot: Benchmarking Principal-Investigator Judgment at Pivotal Moments of Scientific AutoResearch Agents](https://arxiv.org/abs/2610.21082) · Sun, Ren, Yi, Zhang et al. (18 authors) · Oct 2026

📄 248 research decisions that senior researchers corrected while LLM agents ran 26 projects for six months. The agent picks between its original plan and the corrected plan, with or without the **project record** it had built up. At medium reasoning effort, every model scores **lower with the record than without it**. Best model 63.5%, fresh researchers 73.4%. [Code](https://github.com/AutoResearch-Factory/SciPIvot)

## DolphinBench: Mapping the Pareto Frontier of Agent Memory

[DolphinBench: Mapping the Pareto Frontier of Agent Memory](https://arxiv.org/abs/2609.24971) · Rathi, Yadav, Singh (Mem0) · Sep 2026

Evaluates memory through **task completion, not Q&A** — in Q&A the question itself signals what to retrieve. Three knowledge-work personas with ~500k tokens of user history each; every one of the 200 tasks per persona is verified to **succeed with the relevant history and fail without it**; and submissions must report **total cost and latency** alongside accuracy. ⚠️ From a memory vendor's team — read leaderboard results with that in mind. [Code](https://github.com/mem0ai/dolphinbench)

## MemCalib: Benchmarking and Optimizing Memory Use in LLM Agents

[MemCalib: Benchmarking and Optimizing Memory Use in LLM Agents](https://arxiv.org/abs/2609.24259) · Cao, Zhao, Yao, Dong et al. (9 authors) · Sep 2026

Measures the step after retrieval: does the model give each in-context memory the **right degree of influence**? Frontier open and closed models systematically **over-use or under-use** memory. GRPO and on-policy self-distillation fix one direction while worsening the other; MemCalib-RL separates over- and under-use signals with bidirectional counterfactual credit localized by exact atom ablation, and generalizes to external benchmarks.

## VibeMemBench: Evaluating Memory Systems for Coding Agents on Real Repository Coding Tasks

[VibeMemBench: Evaluating Memory Systems for Coding Agents on Real Repository Coding Tasks](https://arxiv.org/abs/2609.23570) · Fan, Shi, Li, Sun et al. — incl. Jieping Ye (10 authors) · Sep 2026

111 coding targets from 90 SWE-rebench V2 repos + 3,634 history trajectories; each target is kept only if **injected history demonstrably improves its executable outcome**. Direct injection of that verified experience lifts resolution on 4 of 5 held-out solvers (+1.1 to +4.5 pts) and cuts steps on all five — yet when four existing memory systems must build and retrieve experience themselves, **11 of 12 solver-system pairings fail to beat memory-off**. The useful experience is in the history; current systems do not deliver it.

## Harness the Memory: A Holistic Evaluation of Memory Substrates in Memory Agents

[Harness the Memory: A Holistic Evaluation of Memory Substrates in Memory Agents](https://arxiv.org/abs/2608.15008) · Huang, Zhang, Wu, Chen, Jiang, Yang et al. — incl. Ying Nian Wu, Kai-Wei Chang, Philip S. Yu, Aylin Caliskan (15 authors) · Aug 2026

**NeurIPS 2026** ✅ — Controlled harness comparing memory **substrates** — the underlying medium memory is represented in: dense and sparse indices, text records, structural stores, hierarchical stores, refinement-based memories, parametric updates, and activation-compatible context mechanisms — across **3 backbones × 4 benchmark suites** under **26 performance and efficiency metrics**. Headline: **no single substrate consistently dominates.** Broad retrieval benefits long-context factual QA, while *excessive retrieval can harm sequential decision-making* by shifting attention away from action-critical context; substrates that do well at moderate history lengths become costly or brittle at longer horizons. Motivates **substrate routing** as a necessary component of adaptive agent memory. ⚠️ Code on acceptance.

## Keep It InMind: Benchmarking the Implicit-Association Blind Spot in Agent Memory

[Keep It InMind: Benchmarking the Implicit-Association Blind Spot in Agent Memory](https://arxiv.org/abs/2607.24368) · Li, Du, Xu, Mao · Jul 2026

Names an assumption so natural it is rarely stated: **a memory that is needed will resemble the query that needs it.** World knowledge breaks it — a tree-nut allergy should change the answer to a macaron request through almond flour, yet the two texts share no cue a retriever can see. **InMind** is a 125-task, expert-verified benchmark across ten life domains (113 tasks grounded in citable public sources) whose paired controls separate three explanations existing evaluations conflate: never stored, no bridging knowledge, or stored-but-never-surfaced. The verdict is clean: with the decisive memory **placed in context** the backbone answers **84.0%** of indirect queries; when the same memory must be **retrieved**, six vector, graph, and agentic systems reach **at most 14.4%** — even though they recall those same facts on demand at up to 100%. An embedding with **8× the dimensionality does not close the gap.** Locates the failure in the **query-conditioned interface itself**, naming *routing* — deciding which facts stay visible — as the open problem.

## MemDelta: Controlled Baselines and Hidden Confounds in Agent Memory Evaluation

[MemDelta: Controlled Baselines and Hidden Confounds in Agent Memory Evaluation](https://arxiv.org/abs/2606.29914) · Wang · Jun 2026

Controlled one-variable-at-a-time protocol on LongMemEval-S across 3 model families, exposing confounds that inflate architecture claims: verbatim RAG ≈ full-context GPT-4o-mini (47.2% vs 49.8%, p=0.34) but the ranking **reverses** by model (Gemini +14pp from full context; Sonnet +31pp from RAG, partly by refusing 63% of full-context queries); swapping only the embedding model shifts accuracy **+6.2pp** and flips which system wins; agent self-memory (42%) underperforms basic retrieval (47%); Mem0 matches cloud RAG on only 2/6 question types at 50x the cost. Recommends fixing embedding models across comparisons and reporting write-path cost before attributing gains to architecture — directly relevant to how Infini Memory/MAB-style comparisons should be read 📄.

## From Recall to Forgetting: Benchmarking Long-Term Memory for Personalized Agents (Memora + FAMA)

[From Recall to Forgetting: Benchmarking Long-Term Memory for Personalized Agents (Memora + FAMA)](https://arxiv.org/abs/2604.20006) · Uddin, Shubham, Blanco, Baral, Wang (ASU) · Apr 2026

**ACL 2026 Findings** ✅ — Introduces **Memora**, a weeks-to-months benchmark over three tasks: remembering, reasoning, recommending. Introduces **FAMA (Forgetting-Aware Memory Accuracy)** — a metric that *penalizes* reliance on obsolete or invalidated memory rather than just rewarding recall. Evaluation of 4 LLMs and 6 memory agents finds frequent reuse of invalid memories and failures to reconcile evolving knowledge. ⚠️ Not to be confused with Microsoft's *Memora: Harmonic Memory Representation* (2602.03315).

## STALE: Can LLM Agents Know When Their Memories Are No Longer Valid?

[STALE: Can LLM Agents Know When Their Memories Are No Longer Valid?](https://arxiv.org/abs/2605.06527) · Chao, Bai, Sheng, Li, Sun · May 2026

Benchmark for **Implicit Conflict** — a later observation invalidates an earlier memory *without explicit negation*, requiring inference + commonsense to detect. 400 expert-validated scenarios, 1,200 queries, contexts up to 150K tokens. Three-dimensional probing: **State Resolution**, **Premise Resistance**, **Implicit Policy Adaptation**. Best frontier LLM only 55.2% overall. Companion prototype **CUPMem** uses structured state consolidation + propagation-aware search. Complements FAMA.

## MEMPROBE: Probing Long-Term Agent Memory via Hidden User-State Recovery

[MEMPROBE: Probing Long-Term Agent Memory via Hidden User-State Recovery](https://arxiv.org/abs/2606.24595) · Ma, Zhou, Huang, Yang, Ma, Wang, Li, Miao, Yu, Wang · Jun 2026

Argues memory should be evaluated as an **auditable post-interaction artifact**, not just through downstream task success. Simulates 50 users each carrying a hidden, taxonomy-anchored 31-dimension state bank across leak-controlled tasks, then reconstructs that state from the agent's resulting memory (full-store and top-k access) and scores it against ground truth. Key finding: **task completion nearly saturates even for a memoryless baseline**, while category-balanced state recovery stays moderate (~0.6) and drops further under top-k — successful assistance and recoverable memory are distinct capabilities. First benchmark to score memory recovery directly.

## Are We Ready For An Agent-Native Memory System?

[Are We Ready For An Agent-Native Memory System?](https://arxiv.org/abs/2606.24775) · Zhou, Zhou, Han, Xu, Li, Li, Xiong, Wu · Jun 2026

Systematic **data-management-perspective** evaluation decomposing agent memory into four modules — representation/storage, extraction, retrieval/routing, maintenance — and benchmarking **12 representative memory systems** across 5 workloads / 11 datasets. Key finding: **no single architecture dominates**; effectiveness depends on whether the memory structure matches the workload bottleneck. Fine-grained ablations quantify effects on representation fidelity, retrieval precision, update correctness, long-horizon stability; localized maintenance beats global reorganization on cost. Code and paper-list released.
