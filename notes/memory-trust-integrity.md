# Memory Trust & Integrity: full entry descriptions

The [Memory Trust & Integrity](../README.md#memory-trust--integrity) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## Revoked but Still Authoritative: An Empirical Study of Revocation Enforcement in Agent-Memory Systems

[Revoked but Still Authoritative: An Empirical Study of Revocation Enforcement in Agent-Memory Systems](https://arxiv.org/abs/2609.08258) · Shen, Toyoda, Leung · Sep 2026

Many memory systems do **soft revocation** — mark a contradicted fact invalid but keep it. Is the mark enforced at retrieval? Across **five systems, nine policy scenarios, nine models, six defense conditions: no system enforces revocation by default.** The revoked fact is returned whenever the label is visible to the retrieval layer, **outranks its replacement**, and leads the agent to the unsafe action. Ships a backend-agnostic guard that withholds revoked or conflicting records. Accepted to the NeurIPS 2026 PALM Workshop per the authors' arXiv comment. [Code](https://github.com/VulcanLab/Memory-Rebirth-Attack)

## Agent Memory Is a Surface for Endogenous Authorization Laundering (EAL-Bench)

[Agent Memory Is a Surface for Endogenous Authorization Laundering (EAL-Bench)](https://arxiv.org/abs/2609.01836) · Cerruti, Okamoto, Erol · Sep 2026

No attacker required: when memory misrepresents evolving **permissions, restrictions, and revocations**, the agent's own records grant authority the history never did. Across procurement, cybersecurity, and finance, incremental memory writers create **false authority for up to 50.2%** of unauthorized requests, and executors then **act on it in 98.6%** of trials. Requiring stored permissions to be backed by valid source events, or tracking them by bounded event sourcing, sharply reduces laundering — at the cost of rejecting more legitimate actions. Memory is part of the agent's effective authorization policy. Accepted to the NeurIPS 2026 PALM Workshop per the authors' arXiv comment.

## Proof-of-Execution Memory: Defending LLM Agents Against Forged-Reasoning Attacks (PoEM)

[Proof-of-Execution Memory: Defending LLM Agents Against Forged-Reasoning Attacks (PoEM)](https://arxiv.org/abs/2608.16032) · Rahman, Kim · Aug 2026

Forged-reasoning attacks write "the safety step is already done" into memory so the agent skips it. A wording-blocklist defense (SENTINEL) falls to a one-shot LLM rewording, and the attack works **better on stronger models** (98–100% on GPT-4o vs 44% on Llama-3.1-8B). PoEM **never inspects memory**: a separate, HMAC-chained ledger writable only by the trusted action layer records which steps *actually ran*, and a skip is allowed only if the ledger confirms it. Attack success → 0%, false positives ~0, microsecond overhead. Gate decisions on what happened, not on what memory says happened. [Code](https://github.com/bithabib/ai_security)

## When Memory Becomes Authority: Benchmarking Authority Collapse at the Consolidation Boundary (AuthMem-Bench)

[When Memory Becomes Authority: Benchmarking Authority Collapse at the Consolidation Boundary (AuthMem-Bench)](https://arxiv.org/abs/2608.01679) · Zhan, Zhang, Guo, Zhao, Liu · Aug 2026

Consolidation imposes an implicit **authorization boundary** — it decides whether stored information may later be consumed as a user fact, an attested observation, or a standing instruction. Names **authority collapse**: consolidation **preserves the claim while erasing the source constraints governing its authorized use**, so the memory implies greater authority than its source permits. AuthMem-Bench is a controlled paired benchmark holding the focal claim and downstream task fixed while varying *only* source authority. Across **7 consolidators × 7 backbones, collapse appears in 48 of 49 configurations**. In a controlled action-grounded evaluation, collapsed memories without authority metadata yield a mean **unauthorized-action rate of 50.3%**; end-to-end, automatically predicted and persisted authority labels cut the observed rate from **16.9% to 0.0%** with benign task success essentially unchanged 📄. Memory must preserve not only *what* was learned but *the authority under which it may be reused*. ⚠️ Accepted to AAAI 2027 (Main Technical Track) per the authors' arXiv comment; not yet confirmed in proceedings.

## Beyond Similarity: Trustworthy Memory Search for Personal AI Agents (MemGate)

[Beyond Similarity: Trustworthy Memory Search for Personal AI Agents (MemGate)](https://arxiv.org/abs/2606.06054) · Zhang, Chen, Ma, Hu, He, Zhang, Liu, Yang, Zhang, Jia · Jun 2026

Names memory search itself as a **trust boundary**: a semantically-similar memory can still be contextually inappropriate, causing cross-domain leakage, sycophancy, tool-call drift, or **memory-induced jailbreaks**. Evaluates A-Mem, Mem0, MemOS, and OpenClaw (real-world persistent-state agent) and finds long-term memory behaves as a durable **control channel**, not just a utility layer. Proposes **MemGate** — a 9M-parameter, 35.1MB plug-in inserted between the vector store and backbone LLM that applies a query-conditioned neural gate, turning raw similarity search into task-conditioned memory admission, with no LLM modification or inference-time judge required. Reduces memory-induced threats across frameworks/backbones while preserving utility 📄.

## TRUSTMEM: Learning Trustworthy Memory Consolidation for LLM Agents with Long-Term Memory

[TRUSTMEM: Learning Trustworthy Memory Consolidation for LLM Agents with Long-Term Memory](https://arxiv.org/abs/2606.25161) · Yang, Paul, Srinivasan, Kulkarni, Chappidi · Jun 2026

**EMNLP 2026 Findings** ✅ — Targets errors introduced *by the write/revise/delete pipeline itself* — omission, corruption, hallucinated content — which become persistent system-state failures once stored. A **Memory Transition Verifier** scores update transitions on coverage, preservation, faithfulness; preference pairs among candidate updates drive preference-guided RL to directly optimize consolidation behavior. SOTA on MemoryAgentBench, HaluMem, Mem-alpha; **+12.14 F1** on HaluMem extraction; cuts omission/corruption/hallucination by **40.1% / 79.1% / 50.0%** vs the strongest baseline per error type.

## MemSyco-Bench: Benchmarking Sycophancy in Agent Memory

[MemSyco-Bench: Benchmarking Sycophancy in Agent Memory](https://arxiv.org/abs/2607.01071) · Xiang, Chen, Tang, Wei, Ning, Lin, Zhang, Su · Jul 2026

Identifies **memory-induced sycophancy**: agents over-align with a user's stored prior views at the cost of factual accuracy or objective reasoning. Existing memory benchmarks check whether memories are stored/retrieved/updated correctly but not how they *bias downstream reasoning*. Five tasks probe whether an agent can reject memory as evidence, respect its applicable scope, resolve memory-vs-objective-evidence conflicts, track updates, and still personalize appropriately. First benchmark to treat memory reliance itself as a failure mode.

## A-TMA: Decoupling State-Aware Memory Failures in Long-Term Agent Memory

[A-TMA: Decoupling State-Aware Memory Failures in Long-Term Agent Memory](https://arxiv.org/abs/2607.01935) · Shi, Tang, Tung · Jul 2026

Names **ghost memory**: old, current, and transition facts coexist unmarked in the memory bank and get mixed during retrieval, misleading the answer model about what's true *now*. Argues memory should be evaluated at three decoupled levels — bank maintenance, retrieval, answer-time resolution — since final QA accuracy hides where the failure actually occurs. ATMA is a state-aware overlay that keeps superseded/transition records, builds evidence packets for the query's requested state view, and exposes current/historical/transition labels to QA. On **LTP** (new LoCoMo Temporal Plus benchmark), Graphiti+ATMA improves conflict accuracy **+0.240 absolute**; on LoCoMo, raises temporal F1 from 0.0295 to 0.1705.
