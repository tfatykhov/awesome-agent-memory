# Memory Admission & Gating: full entry descriptions

The [Memory Admission & Gating](../README.md#memory-admission--gating) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## Grounding Agent Memory: Environment-Probing Curation for Enterprise Agents

[Grounding Agent Memory: Environment-Probing Curation for Enterprise Agents](https://arxiv.org/abs/2609.11060) · Suresh, Mak, Bhatnagar, Methani, Gutierrez Munoz · Sep 2026

A post-task curator that only sees finished trajectories preserves errors, overgeneralizes, and keeps stale knowledge. The fix: give the **asynchronous curator least-privilege, read-only world tools** to check, scope, and refresh candidate memories *before* they are written — task agent, retriever, and write authority unchanged. In a production-like **GitHub Copilot SDK** harness: CLBench pass rate **39% → 73%**, queries per question 8.8 → 4.7, task-agent cost $3.38 → $1.68; all 18 memory-vs-baseline comparisons on adapted APEX consulting tasks positive. 📄

## A Benchmark and Diagnostic Study of Epistemic Admission in Shared Agent Memory (CPB)

[A Benchmark and Diagnostic Study of Epistemic Admission in Shared Agent Memory (CPB)](https://arxiv.org/abs/2609.30813) · Li, Wang, Zhu, Xu, Yang, Sun, Song, Duan, Cai · Sep 2026

Benchmarks the problem GovMem (above) named: in shared memory, **a copied or paraphrased claim looks like independent evidence**. CPB-Static (frozen gold actions) + CPB-Live (multi-agent teams over a shared store with tracked source lineage), eight admission policies × four agent families. Source-deduplication rejects true claims along with false; coverage-preserving policies admit almost as many false claims as no gate at all. Gating on *declared source type* cuts false adoption to 0.06–0.09 (vs 0.22–0.47). Once an uncontested false belief is admitted, the consumer asserts it in **0.97–0.99** of probes. No non-oracle policy survives verbatim copies, paraphrases, *and* paraphrases declared authoritative — admission without lineage is not solvable.

## MemGuard: Persisting Verifier Signals for LLM-Agent Memory Governance

[MemGuard: Persisting Verifier Signals for LLM-Agent Memory Governance](https://arxiv.org/abs/2608.21867) · Wang, Dong, Liang, Zhang, Luo, Liu, Xue, Tang · Aug 2026

**EMNLP 2026 Main** ✅ — Treats verifier output **not as a one-shot admission filter but as persistent lifecycle metadata**: reward, confidence, label, and uncertainty descriptors attach to every candidate memory and are reused at retrieval, conflict resolution, summarization, and archival. Targets the two failure modes of experience memory — unreliable admission (accidental successes, misleading observations) and drift (duplicates, stale and conflicting records). Best success and fewest steps in all 16 backbone × benchmark settings (Terminal-Bench 2.0, SWE-Bench Verified, WebArena, Mind2Web), +7.9 pts over ReasoningBank on WebArena. 📄 [Code](https://github.com/whyyyyy123/MemGuard)

## Remember, Verify, or Ask? Cross-Family Evaluation of Memory Commitment in LLM Agents (MCB)

[Remember, Verify, or Ask? Cross-Family Evaluation of Memory Commitment in LLM Agents (MCB)](https://arxiv.org/abs/2608.19564) · Li, Yao, Zheng · Aug 2026

Defines the **memory-clarification boundary**: should interaction-derived information be persisted, used only in-context, re-verified, or clarified with the user? 140 scenarios + 70-item contrast set, independently labeled by non-authors (κ = 0.962). Models **verify changing facts far more readily than they ask** — bare Qwen asks on 0/12 clarification items while verifying 12/18 freshness items; even with few-shot prompting clarification recall stays at 0.333. A policy prompt cuts erroneous persistence 0.243 → 0.100. Stated decisions and actual tool calls disagree often (57% agreement for Claude, 23% for Qwen) — so evaluate the tool call, not the label.

## When Not to Write Memory: Governing False Promotion from Correlated Agent Traces (GovMem)

[When Not to Write Memory: Governing False Promotion from Correlated Agent Traces (GovMem)](https://arxiv.org/abs/2607.02579) · Qi, Xu, Li · Jun 2026

Reframes admission as a **write-path governance** problem: repeated observations aren't independent evidence if copied from a shared source, induced by a shared prompt, or valid only in a narrower scope. GovMem estimates dependency-aware support, retrieves counterevidence, assigns scope, and outputs promote / reject / needs-review. Cuts false promotion 0.597→0.040 (synthetic) at 0.960 recall; on a human-labeled real-trace subset, false promotion falls to 0.032 but held-out false promotion stays 0.111 at 0.692 review burden. On 133 high-impact external coding-agent candidates, **none** were judged safe for automatic promotion. Positioned as a diagnostic governance design point, not a validated auto-writer — a sobering result for anyone auto-promoting agent traces into memory 📄. Accepted at MLISE 2026 ✅.

## Personalize-then-Store: Benchmarking & Learning Personalized Memory for Long-horizon Agents

[Personalize-then-Store: Benchmarking & Learning Personalized Memory for Long-horizon Agents](https://arxiv.org/abs/2605.25535) · In, Kim, Park, Yoon, Park (KAIST) · May 2026

**NeurIPS 2026** ✅ — Argues universal **static** storage policies waste budget on transient sessions while dropping critical long-horizon context. Introduces **PerMemBench** (first benchmark for *personalized* memory policies, with multi-year multi-domain personas) and **session-level storage gating** — a lightweight per-user admission filter that bypasses memory ops for transient sessions. Personalization yields large retention gains under perfect gating; accurate gating remains the open challenge 📄.
