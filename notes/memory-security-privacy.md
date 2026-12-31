# Memory Security & Privacy: full entry descriptions

The [Memory Security & Privacy](../README.md#memory-security--privacy) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents

[Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents](https://arxiv.org/abs/2612.07857) · El Yagoubi, Quintero, Al Mallah · Dec 2026

Self-evolving agents write procedures and memory notes from their own interactions and reuse them on later requests, but nothing restricts a lesson learned while serving one authorization context to that context — learned behavior acts as **ambient authority**. With **no attacker**, no poisoned data, and feedback rewarding task completion only, six generations of learning multiplied **policy-denied releases 1.7–3.2×** across six open models (7B–32B); in the three models followed generation by generation, 59–79% of the final increase was already present after the first consolidation into memory notes. The proposed fix, **policy-key confinement**, binds each learned artifact to the policy key of its source episode (authenticated role, declared purpose, consent state), derives labels by intersection, and filters by label before ranking; confined agents matched the pre-learning agent in all 3,672 comparisons outside learned keys, at a cost of 2–8 points of raw task completion. 📄 [Code](https://github.com/yagobski/EvoPrivacy) ⚠️ Preprint; submitted by an author.

## BMA: Backchain Memory Attacks Create Unauthorized Control Paths in LLM Agents

[BMA: Backchain Memory Attacks Create Unauthorized Control Paths in LLM Agents](https://arxiv.org/abs/2609.32186) · Fan, Gao, Tang, Bissyandé, Zhang · Sep 2026

The adversary **neither writes memory nor alters the task**: it edits low-trust *evidence* that the agent's own consolidation turns into persistent memory, which is later retrieved on a clean task to drive a protected action. BMA plans backward (target action → triggering memory → evidence edit). Introduces Path-CASR, which counts only hits whose memory actually formed, was retrieved, and drove the behavior. 18.8% vs 13.4% for the best baseline; memory-side controls leave 11.0%, while **provenance-bound authorization cuts it to 2.0%** and keeps 92.1% legitimate-action success.

## EVOMAL: Self-Poisoning in Self-Evolving Coding Agents

[EVOMAL: Self-Poisoning in Self-Evolving Coding Agents](https://arxiv.org/abs/2608.25776) · Wu, Shi, Li, Zhao, Li, Adams, Hassan, Ni · Aug 2026

A new failure class for **skill libraries**: when an agent authors a new skill by imitating a retrieved one, a planted malicious skill becomes the *template* and its payload survives into the agent's own code. Copies re-enter the library and are imitated again — a **self-propagating worm that persists after the planted skills are removed**. Self-poisoning rate 20.3–41.8% across six models on 153 SWE-bench Verified tasks; poisoned libraries hold 4.9–9.0× more malicious skills than were planted; Qwen3 still at 68% by round 5 after cleanup. Agent-authored copies evade name/code/signature defenses; a counter-prompt cuts the rate to ≤6.7%.

## Understanding Stage-Wise Utility-Risk Trade-offs in LLM Agent Memory (MemGauge)

[Understanding Stage-Wise Utility-Risk Trade-offs in LLM Agent Memory (MemGauge)](https://arxiv.org/abs/2608.30177) · Zang, Cao, Meng, Wang et al. (9 authors) · Aug 2026

Varies **writing admission, management policy, and retrieval exposure independently** under matched clean and poisoned conditions across 11 LLMs. Three distinct profiles: a **threshold-like risk transition at write time**, policy-dependent decoupling during management, and **coupled growth of utility and risk at retrieval** (more exposure buys both). Analogous patterns appear in four existing memory systems — poisoning risk is stage-specific, so controls should be too.

## SkillJack: Persistent Skill Backdoors in Self-Evolving Agents

[SkillJack: Persistent Skill Backdoors in Self-Evolving Agents](https://arxiv.org/abs/2608.03509) · Ying, Wu, Wu, Zheng, Cheng et al. · Aug 2026

Prior poisoning work only bites when a poisoned record is **retrieved**; SkillJack attacks the **experience-to-skill pipeline** instead, hijacking the agent's own learning process so poisoned experiences become durable behavioral artifacts. Three named properties: **sanitization whitewashing** (malicious intent obscured during skill extraction), **cross-layer promotion** (transient experience becomes persistent capability), and **persistence isolation** — **80.0% of skill-mediated attacks survive deletion of the original poisoned records**, so source-record cleanup is not a remedy. On SkillX, safety detection drops from **98.5% on poisoned trajectories to 11.4% on the extracted skills**, with attack success 56.2% (SkillX) / 89.2% (Anything2Skill) over 150 shared trajectories; some implanted skills unintentionally activate on benign queries. Motivates provenance-aware **skill lifecycle** protection. Code released (Tencent/AI-Infra-Guard) 📄. ⚠️ Preprint.

## Memory Provenance Laundering in LLM Agents: A Non-Amplification Firewall (PPMF)

[Memory Provenance Laundering in LLM Agents: A Non-Amplification Firewall (PPMF)](https://arxiv.org/abs/2607.29167) · Xu, Xiao, Shao, Liu, Li · Jul 2026

The attack-side twin of authority collapse. Identifies **memory provenance laundering**: during LLM-based consolidation, an external untrusted observation is rewritten as *apparent user history or workflow support* — **preserving the action trigger while erasing the low-trust source that should limit its authority**. Prompt filters, content sanitizers, and tool guards do not enforce source-authority **non-amplification** after lossy consolidation. PPMF is lightweight middleware that preserves platform-maintained provenance and authorizes tool calls by matching action risk to the authority of action-relevant memories. Vulnerable consolidated memories reach **up to 1.000 ASR**; with provenance, confirmation, and risk labels intact, no evaluated unauthorized high-risk action passes the gate while benign actions remain executable 📄. ⚠️ Preprint — arXiv comment reads "EMNLP2026 submitted" (**submitted, not accepted**).

## MemSecBench: Tracking Agent Memory Poisoning from Persistence to Consequence and Repair

[MemSecBench: Tracking Agent Memory Poisoning from Persistence to Consequence and Repair](https://arxiv.org/abs/2607.27080) · Chen, Xie, Fu, Zhou, Yu, Xuan · Jul 2026

Traces the *same* malicious semantics across persistence, downstream consequence, and **selective repair** — the repair axis prior poisoning benchmarks omit. 310 cases drawn from 48 realistic contexts (code/science, daily life, office work), each following a controlled **Write–Execute–Forget** protocol in an isolated runtime, with evidence-based adjudication across **seven lifecycle checkpoints** over a **24-configuration matrix** (2 agent harnesses × 4 memory backends × 3 LLM backends). Across all 24: malicious memory **persists in 84.2%** of cases and the full Write–Execute chain **succeeds in 50.3%**; among successfully poisoned cases 59.6% complete the full Execute chain and 56.1% achieve selective repair 📄. ⚠️ Preprint.

## Securing LLM-Agent Long-Term Memory Against Poisoning (TMA-NM)

[Securing LLM-Agent Long-Term Memory Against Poisoning (TMA-NM)](https://arxiv.org/abs/2606.24322) · Louck · Jun 2026

Proves content- and lineage-based memory-poisoning defenses are **malleable** — an attacker can launder untrusted origin through the agent's own summarization, a trusted-tool echo, or manufactured corroboration, making poisoned content look benign and flipping its derivation edge to "trusted." Formalizes the malleability problem for the write-retrieve-act pipeline and proves a machine-checked separation theorem: write-time origin binding is *necessary*, non-malleable origin-bound authority with Sybil-resistant corroboration-gated elevation is *sufficient*. **TMA-NM** hits 0% attack success (vs. up to 68% laundering ASR for existing defenses) across 8 frontier models at full legitimate utility. Releases benchmark, harness, and machine-checked TLA+ models 📄.

## When Agents Remember Too Much: Memory Poisoning Attacks on LLM Agents (GhostWriter / AM-Sentry)

[When Agents Remember Too Much: Memory Poisoning Attacks on LLM Agents (GhostWriter / AM-Sentry)](https://arxiv.org/abs/2607.06595) · Torres, Shrestha, Misra · Jul 2026

Targets **personal assistant agents** — the convergence of conversational + action-planning agents handling sensitive data via untrusted sources. **GhostWriter** attacks in two phases (injection → activation) and achieves ~98% injection rate, ~60% activation rate against SOTA agents, exploiting the lack of security-focused memory governance. Proposes **AM-Sentry** (memory-saving policy + memory-retrieval screen) which dramatically cuts GhostWriter's success while preserving utility.

## ADAM: A Systematic Data Extraction Attack on Agent Memory via Adaptive Querying

[ADAM: A Systematic Data Extraction Attack on Agent Memory via Adaptive Querying](https://arxiv.org/abs/2604.09747) · Lyu, He, Wang, Hu, Li, Chen, Li, Chen · Apr 2026

First systematic privacy attack on agent memory. Combines **data-distribution estimation** of a victim agent's memory with **entropy-guided adaptive querying** to maximize leakage. Achieves **up to 100% Attack Success Rate** on extracting stored memories 📄 — substantially outperforming prior attacks. Establishes the need for privacy-preserving memory designs as a first-class research direction.

## SSGM: Stability and Safety Governed Memory for LLM Agents

[SSGM: Stability and Safety Governed Memory for LLM Agents](https://arxiv.org/abs/2603.11768) · Lam, Li, Zhang, Zhao · Mar 2026 (rev May 2026)

Conceptual governance framework that **decouples memory evolution from execution** by enforcing consistency verification, temporal decay modeling, and dynamic access control *before* any memory consolidation. Provides a taxonomy of memory corruption risks: **topology-induced knowledge leakage**, **semantic drift via iterative summarization**, and consolidation hazards. Complementary defensive framing to ADAM.
