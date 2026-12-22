# RL-Based Memory Policy: full entry descriptions

The [RL-Based Memory Policy](../README.md#rl-based-memory-policy) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## Hindsight Memory-PRM: Supervising Memory Management with Auditable Hindsight Credit

[Hindsight Memory-PRM: Supervising Memory Management with Auditable Hindsight Credit](https://arxiv.org/abs/2608.29605) · Jia, Liu, Yang, Chen et al. — incl. Philip S. Yu (17 authors) · Aug 2026

A memory operation's value is unobservable when taken — but memory ops leave **machine-readable evidence** (retrieval hits, answer-time citations). Uses that audit trail offline to train an operation-conditioned utility critic and online, with **one controlled deletion-and-reanswer per probe**, to settle intervention-calibrated credit propagated along version chains as a process reward — no per-op human labels, no Monte-Carlo rollouts. A local 8B policy reaches **77.5% on held-out LoCoMo**, beating its API teacher (65.1%) at one-eighth of Mem0's context; 79.0% on LongMemEval. 📄

## Memory-R2: Fair Credit Assignment for Long-Horizon Memory-Augmented LLM Agents

[Memory-R2: Fair Credit Assignment for Long-Horizon Memory-Augmented LLM Agents](https://arxiv.org/abs/2605.21768) · Yan, Bahloul, Nie, Schwarzmann, Trivisonno, Tresp, Ma · May 2026

**NeurIPS 2026** ✅ — Identifies a fundamental flaw in GRPO for memory-RL: once rollouts write different memories, they no longer share the same effective environment, so trajectory-level group comparisons are *unfair*. Introduces **LoGo-GRPO** (Local + Global) — global keeps end-to-end long-horizon reward; local re-rollouts compare memory-op outcomes from the same intermediate state. Shared-parameter co-learning for fact extractor + memory manager. Progressive curriculum 8→16→32 sessions.

## What Training Data Teaches RL Memory Agents: Curriculum Effects in Memory-Augmented QA

[What Training Data Teaches RL Memory Agents: Curriculum Effects in Memory-Augmented QA](https://arxiv.org/abs/2605.23067) · He, Lin, Liu, Wu, Xie, Zhou, Xiao · May 2026

Controlled study holding architecture/RL/hyperparams fixed and varying *only* curriculum across in-domain (LoCoMo), mixed (LoCoMo+LongMemEval), and OOD (LongMemEval). **Key findings:** curriculum is a fine-grained lever on *specialization*, not a uniform scaling factor; per-type differences dwarf aggregate differences (single-number benchmark comparisons systematically underreport); binary EM reward produces no signal at G=4 group size — continuous rewards needed for single-GPU regime. Practical RL-memory training playbook. [Code](https://github.com/EvaxHe/rl-memory-curriculum)

## SaliMory: Orchestrating Cognitive Memory for Conversational Agents

[SaliMory: Orchestrating Cognitive Memory for Conversational Agents](https://arxiv.org/abs/2606.04120) · Zhang, Zhang, Jiang, …, X. L. Dong (Meta) · Jun 2026

Trains a **single** LM to manage a cognitively-structured memory (user facts, preferences, working memory). Introduces a **hierarchical stage-wise process reward** + **reward-decomposed contrastive (GRPO-style) refinement**, giving isolated supervision to distinct ops (selective filtering, consolidation, cue-driven recall) end-to-end — sidestepping the credit-assignment bottleneck of standard RL over multi-stage pipelines. Cuts memory-attributed failures by **~⅓**, **+10%** end-to-end accuracy, more than doubles the Good-Personalization rate 📄. ⚠️ Preprint.

## JAMEL: Joint Agent Memory & Exploration Learning via Novelty Signals

[JAMEL: Joint Agent Memory & Exploration Learning via Novelty Signals](https://arxiv.org/abs/2606.01528) · Tian, Weng, Kong, …, Y. Li (Tsinghua / AIR) · Jun 2026

Co-trains the **memory module and exploration policy** in a mutually-dependent loop: exploration needs memory to tell exhausted from unseen behaviors, while novelty-seeking interaction supplies annotation-free supervision (e.g., code coverage) for the latent memory. Generalizes to unseen environments; rivals a closed-source model while reducing tokens 📄. Code/model open-sourced. ⚠️ Preprint.

## Memento: Fine-tuning LLM Agents without Fine-tuning LLMs

[Memento: Fine-tuning LLM Agents without Fine-tuning LLMs](https://arxiv.org/abs/2508.16153) · Zhou, Chen, Guo, Yan, Lee, Wang, Lee, Zhang, Shao, Yang, Wang (UCL / Huawei Noah's Ark) · Aug 2025

Continual adaptation with **no LLM weight updates**: formalised as a **Memory-augmented MDP** in which past trajectories are written to a case bank with a reward, and a **case-selection policy** (non-parametric similarity, or a small learned Q-function over (query, case) pairs) improves through memory rewriting and reading. Positive cases go into the planner prompt as exemplars, negative ones as patterns to avoid. Top-1 on GAIA validation (87.88% Pass@3), 79.40% on test; case memory adds 4.7–9.6 points on out-of-distribution tasks 📄. 🔬 The transferable idea is the **outcome → retrieval feedback loop**; per-task binary labels assign full credit to every retrieved case, a credit-assignment gap later RL-memory work (Memory-R2, Hindsight Memory-PRM) targets directly.
