# Memory Architectures: full entry descriptions

The [Memory Architectures](../README.md#memory-architectures) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## Memory as Middleware for Self-Improving AI Agents (ALTK-Evolve)

[Memory as Middleware for Self-Improving AI Agents (ALTK-Evolve)](https://arxiv.org/abs/2609.32091) · Jayaram, Isahagian, Muthusamy, Thomas, Oum, Fang, Aravindan (IBM Research) · Sep 2026

Conditionally accepted to Middleware 2026 per the authors' arXiv comment. Argues that bespoke, agent-welded memory is a *middleware* problem — memory should be a pluggable layer the way data access and messaging became. Names six systems challenges: two-sided pluggability, host-native interposition, multi-tenant isolation, **write-path consistency**, federated sharing *with provenance*, and lifecycle governance. ALTK-Evolve is the reference implementation. A vision paper — no headline benchmark — but the clearest systems-community framing of agent memory to date.

## Metis: Memory Foundation Model

[Metis: Memory Foundation Model](https://arxiv.org/abs/2607.26760) · Zhang, Guo, Sun, Zhang, Hao, Lin et al. (17 authors) · Jul 2026

Challenges this list's prevailing external-module framing. Argues agent memory should be **native to the backbone**, and formalizes native memory as (a) a persistent, dynamically evolving **memory state inside the model** and (b) native memory procedures that store and use information through model computation. **Metis** equips a foundation model with a native memory state accessed via **memory attention**, acquired through mid-training on large-scale memory-specific data. Online memory maintenance is **gradient-free** — a memory update requires only a **forward pass**, and all learned weights remain **frozen** at inference. Project and **model checkpoints released**. ⚠️ Preprint.

## Filesystem-Based Memory for LLM Agents: Organization, Evolution, and Sustainability

[Filesystem-Based Memory for LLM Agents: Organization, Evolution, and Sustainability](https://arxiv.org/abs/2607.26637) · Zhou, Yu, Wei, Wu, Ouyang, Jiao et al. (11 authors) · Jul 2026

The first systematic study of the memory design that is actually **deployed by default** — a directory tree of markdown files the agent itself reads, writes, and reorganizes with generic file tools — which prior research largely passed over. Formalizes it as three roles around one memory filesystem (management, search, execution agents), **unifying declarative memory and skills in a single store**. The default's two working assumptions do not hold up: what organization reliably buys is **search economy** (organized stores roughly *halve* retrieval cost where material is large), **not better answers** — no agent measured converts organization into accuracy, and organization **erodes as the store grows** for all but the strongest management agent. Changing the tool set alone reshapes the store as strongly as swapping the model 📄. ⚠️ Preprint.

## MAGE: Memory as Agent-Guided Exploration

[MAGE: Memory as Agent-Guided Exploration](https://arxiv.org/abs/2606.06090) · Chen, Lai, Feng, Han, Zhang, Lu, Li et al. · Jun 2026

**EMNLP 2026 Main** ✅ — Argues semantic-similarity organization **mismatches execution-state dependencies** on long-horizon tasks — it fragments decision trajectories and mixes valid/erroneous traces. Stores interactions in a hierarchical **state tree**; agent state derives from the active root-to-current path (subgoal summaries + recent traces + branch hints). Four coupled ops: Grow, Compress, Maintain, Revise. **+7.8–20.4pp** task success on MemoryArena, **-55.1%** tokens 📄.

## Mechanistic Attention Guidance for Agent Memory Refinement (AGMR)

[Mechanistic Attention Guidance for Agent Memory Refinement (AGMR)](https://arxiv.org/abs/2607.17621) · Hong, Qiu, Wang, Yao · Jul 2026

Existing self-evolving memory only inspects **textual** outputs (trajectories, reflections), risking unreliable error attribution and hallucinated edits. Uses **retrieval-head attention** as a mechanistic signal — aggregates attention over memory segments × decision steps into a context-utilization matrix that reveals actual memory-use patterns. AGMR corrects/enhances memory on failure, simplifies it on success, and re-executes to verify each update. Beats text-only refinement baselines on interactive decision-making benchmarks. Code released. ⚠️ Preprint.

## Supra Cognitive Modes (SCM): A Routed Architecture for Agent Memory

[Supra Cognitive Modes (SCM): A Routed Architecture for Agent Memory](https://arxiv.org/abs/2607.19096) · Tobkin, Yang · Jul 2026

Routes each query — factual lookup, relation-chain/current-state reasoning, or broad long-history synthesis — to a matched retrieval+synthesis payload over one shared ingest substrate (multi-granularity embeddings, extracted triples, fact-version metadata). A frozen semantic classifier + runtime gates dispatch among fused lexical/dense lookup, graph/multi-hop, and stratified long-form synthesis. Reports 84.87% LoCoMo factoid / 68.61% adversarial abstention, 61.49% MAB, 86.00% LongMemEval — but the authors themselves flag causal routing effects and efficiency gains as **outside the available evidence** 📄 (unusually candid self-limitation disclosure). ⚠️ Preprint.

## PlugMem: A Task-Agnostic Plugin Memory Module

[PlugMem: A Task-Agnostic Plugin Memory Module](https://arxiv.org/abs/2603.03296) · Yang, Galley, Wang, Gao, Han, Zhai (Microsoft Research, UIUC) · Mar 2026

**ICML 2026** ✅ — Converts raw interactions into **propositional** (facts) + **prescriptive** (skills) knowledge, organized in a knowledge-centric memory graph. Knowledge — not entities or chunks — is the unit of memory access. Single plug-and-play module outperforms task-specific designs across 3 diverse benchmarks. Highest **information density**: more useful info per context token consumed 📄.

## HeLa-Mem: Hebbian Learning and Associative Memory for LLM Agents

[HeLa-Mem: Hebbian Learning and Associative Memory for LLM Agents](https://arxiv.org/abs/2604.16839) · Zhu, Li, Zhang, Liu, Yang · Apr 2026

**ACL 2026** ✅ — Bio-inspired dual-graph: (1) episodic graph evolves via Hebbian co-activation; (2) semantic store populated via **Hebbian Distillation** — a Reflective Agent identifies densely-connected hubs and distills them into reusable semantic knowledge. Beats prior SOTA on LoCoMo across 4 categories with fewer context tokens 📄. [Code](https://github.com/ReinerBRO/HeLa-Mem)

## Human-Inspired Memory Architecture for LLM Agents

[Human-Inspired Memory Architecture for LLM Agents](https://arxiv.org/abs/2605.08538) · Kerestecioglu, Robsky, Vasters, Sharma, Kesselman (Microsoft) · May 2026

Biologically-grounded architecture with **six cognitive mechanisms**: sleep-phase consolidation, interference-based forgetting, **engram maturation**, **reconsolidation on retrieval**, entity knowledge graphs, hybrid multi-cue retrieval. Introduces a synthetic calibration methodology that derives all thresholds *without* benchmark exposure — eliminates a common eval-leakage source. First streaming M-tier LongMemEval eval (475 sessions). Dedup-based consolidation: 97.2% retention precision, 58% store reduction (+21.8 pp) on a 13K-issue VSCode dataset 📄.

## MRAgent: Memory is Reconstructed, Not Retrieved — Graph Memory for LLM Agents

[MRAgent: Memory is Reconstructed, Not Retrieved — Graph Memory for LLM Agents](https://arxiv.org/abs/2606.06036) · Ji, Li, Hooi (NUS) · Jun 2026

**ICML 2026** ✅ — Represents memory as a **Cue-Tag-Content graph** where associative tags bridge fine-grained cues to contents. An **active reconstruction** mechanism folds LLM reasoning *into* memory access — iteratively exploring and pruning retrieval paths on accumulated evidence, adapting retrieval to the reasoning context while avoiding combinatorial blowup. Up to **23%** over strong baselines on LoCoMo + LongMemEval with substantially lower token/runtime cost 📄. The cleanest articulation of the **"reconstruction ≠ retrieval"** paradigm.

## MemPro: Agentic Memory Systems as Evolvable Programs

[MemPro: Agentic Memory Systems as Evolvable Programs](https://arxiv.org/abs/2606.00619) · Liu, Wang, Wu, Huang, Tao, Song, Zhou, He (ECNU) · May 2026

**EMNLP 2026 Main** ✅ — Treats the **entire** memory construction-retrieval (MCR) pipeline as an **evolvable program**, not just the memory bank. Maintains a version tree of runnable memory-system implementations; an Evolving Agent selects promising versions, diagnoses recurring failures, and synthesizes improved children via failure-mode-guided edit-debug refinement. Beats static and prompt-level evolving baselines on LongMemEval / LoCoMo / HotpotQA / NarrativeQA within a few iterations, with favorable performance-cost trade-off 📄. Code available.

## H-Mem (Yu & Fang): Evolving & Retrieving Agent Memory via a Hybrid Structure

[H-Mem (Yu & Fang): Evolving & Retrieving Agent Memory via a Hybrid Structure](https://arxiv.org/abs/2605.15701) · Yu, Fang, Liu, Ma (CUHK-Shenzhen / Huawei) · May 2026

**Distinct from the EACL H-Mem (Rutgers) and the Sun et al. H-MEM listed above** — a *third* system sharing the name. Hybrid **tree + graph**: a temporal-semantic tree lets short-term memory evolve into a summarizing long-term store, while a parallel knowledge graph captures entity relationships; retrieval exploits both. SOTA on QA across three agent-memory benchmarks 📄. ⚠️ Preprint; venue unconfirmed.

## MemGUI-Agent: An End-to-End Long-Horizon Mobile GUI Agent with Proactive Context Management

[MemGUI-Agent: An End-to-End Long-Horizon Mobile GUI Agent with Proactive Context Management](https://arxiv.org/abs/2606.19926) · Liu, Wu, Liu, Zhao, Liu, Li, Zhang, Wang, Guo, Liu · Jun 2026

Extends agent memory to **long-horizon mobile GUI agents**. Introduces **Context-as-Action (ConAct)**: context management becomes a first-class action emitted by the same policy that selects UI actions, maintaining three structured fields (folded action history, folded UI state, recent step record) instead of passively appending ReAct-style transcripts. 8B model trained on the 2,956-trajectory **MemGUI-3K** dataset achieves best open-data 8B performance on MemGUI-Bench and generalizes OOD to MobileWorld. Code/data to be released. ⚠️ Preprint.

## Multi-Head Recurrent Memory Agents

[Multi-Head Recurrent Memory Agents](https://arxiv.org/abs/2607.01523) · Li, Yeh, Li · Jul 2026

**NeurIPS 2026** ✅ — Diagnoses why recurrent memory agents degrade at long context: decomposing performance into **capture** vs **retention** shows retention collapse is the dominant bottleneck, caused by treating memory as one monolithic text block that every update risks overwriting. **Multi-Head Recurrent Memory (MHM)** partitions memory into independent heads with a stage-wise select-then-update strategy — only one head updates per step, the rest are structurally shielded. The **MHM-LRU** instantiation is training-free and lifts RULER-HQA retention at 896K tokens from <30% to **73.96%**. Architecture, not model behavior, is the lever. 📄

## Panini: Continual Learning in Token Space via Structured Memory

[Panini: Continual Learning in Token Space via Structured Memory](https://arxiv.org/abs/2602.15156) · Rajesh, Holur, Turali, Duan, Roychowdhury (UCLA) · Feb 2026

**ICML 2026** ✅. Non-parametric continual learning: the base model stays frozen and each new document is written into a GSW, a network of entity- and event-aware QA pairs. Queries traverse this memory for inference chains instead of retrieving chunks, moving work from read time to write time. Highest average across six QA benchmarks (5–7% over baselines) with 2–30x fewer answer-context tokens, and fewer unsupported answers on unanswerable queries 📄 (self-reported).
