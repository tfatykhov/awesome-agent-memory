# Memory Transactions, Versioning & Recovery: full entry descriptions

The [Memory Transactions, Versioning & Recovery](../README.md#memory-transactions-versioning--recovery) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## Serving a Revisable World: Versioned Execution for Interruptible Agents (retire)

[Serving a Revisable World: Versioned Execution for Interruptible Agents (retire)](https://arxiv.org/abs/2610.01160) · Zhang, Sharma, Vegesna, Fu, Liu, Krishnamurthy · Oct 2026

Brings versioning down to the **serving layer**: when a user revises a running task, abort-and-resubmit can leave obsolete output publishable and throws away valid KV state. Requests own resources; **execution versions own authority** — the permission to publish output or install state. retire revokes obsolete work, bounds what remains, and certifies the completed prefix a successor may inherit. Implemented in vLLM; a replay of real coding-agent interruptions emits **no obsolete output**, and revision-to-successor TTFT drops a median 17.1%.

## MemTX: Transactional Belief Commit for Stateful Agent Memory

[MemTX: Transactional Belief Commit for Stateful Agent Memory](https://arxiv.org/abs/2607.23929) · Li, Wang, Lu, Chen, Li, Song, Zheng, Cai · Jul 2026

The cluster's strongest entry and the source of its thesis. In shared-memory multi-agent settings **one agent's write becomes another's premise, and eventually a tool call with real side effects** — yet current systems treat every accepted write as immediately actionable truth, so a polluted tool result or a teammate's half-finished note can silently drive an irreversible action. Each record carries **evidence, permissions, provenance, and validity**; writes are staged inside **snapshot-isolated transactions** admitted by a validate-and-commit pipeline; **irreversible tool calls are gated on in-flight belief state**; and retracting a belief triggers **typed cascading repair of its derived records _and tool side effects_**. Two invariants — action-safety gating and cascade-repair completeness — are machine-checked via property-based testing and bounded exhaustive enumeration of **5.5M protocol states, with zero violations**. Across five backbones from three model families it leads all eight baselines with paired-**McNemar** significance on four and ties the strongest fifth, and is the only method with zero downstream harm on every backbone 📄. *"Backbone capability does not substitute for commit discipline."* ⚠️ Preprint.

## MemTxn: A Transaction Boundary for Source-Supported Updates and Complete-State Recovery

[MemTxn: A Transaction Boundary for Source-Supported Updates and Complete-State Recovery](https://arxiv.org/abs/2607.27834) · Cui, Tang, Yao, Meng, Ma, Jia · Jul 2026

A governance layer **outside the answer model**, supplying the transaction boundary existing systems lack: **Ordered PatchTest** verifies whether an update is actually supported by its source, a **Temporal Resolver** selects the visible version when facts conflict, and a **durable snapshot journal** restores application-visible state after a fault. On an item-disjoint audit it accepts **all 60 supported originals and rejects all 179 hard negatives**; under persistent multi-key faults on LongMemEval-S and LoCoMo states it restores the complete declared active map **without knowing the actual physical write set**. Highest average F1 across all twelve answer-model configurations on MemoryAgentBench FactConsolidation, beating Dense by 17.06–24.07 points in five representative settings 📄. ⚠️ Preprint.

## ChronoMem: Version Control and Semantic Rollback for LLM Agent Memory

[ChronoMem: Version Control and Semantic Rollback for LLM Agent Memory](https://arxiv.org/abs/2607.27773) · Su, Xu, Zuo, Bertino · Jul 2026

Attacks **forward-only evolution**: memory systems continuously accumulate, consolidate, and overwrite with no principled mechanism to inspect, version, or revert — leaving agents brittle under corrections, concept drift, and corruption, *particularly after they have already been exposed to subsequent information*. ChronoMem commits **whole-memory snapshots at every write**, maintains structured version histories, and maps natural-language **undo intents** to concrete historical versions through hybrid lexical + semantic retrieval, rank fusion, and reranking. Introduces a **post-exposure counterfactual protocol**: can the agent answer queries and summarize history *as if future updates had never occurred*? Integrated into **Google's production-ready, open-source Agent Development Kit**; claims the first open-source system and benchmark for systematic semantic global memory rollback. ⚠️ Preprint.

## TARL: Transaction-Aware Reliable Ledgers for Executable Memory Management

[TARL: Transaction-Aware Reliable Ledgers for Executable Memory Management](https://arxiv.org/abs/2608.03699) · Xiao, Xu, Zhang, Chen, Shi · Aug 2026

Retires the binary **Write/Hold** decision, which cannot distinguish whether new information should be **added, ignored, used to revise an outdated belief, rejected as unreliable, or deferred for verification** — choices that may share a label while producing fundamentally different memory states. TARL maps each statement to one of **five executable actions**, identifying the affected memory, resolving its temporal scope, comparing source reliability, and updating **accepted, pending, and rejected ledgers**. Trained by comparing the memory states produced by alternative update operations. Ships **TARL-Mem**, a benchmark with fine-grained action labels and next-state targets; improves action prediction and state recovery, reduces memory pollution, **preserves conflicting evidence**, and limits cumulative corruption 📄. ⚠️ Preprint.
