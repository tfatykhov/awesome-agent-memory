# Skill & Procedural Memory: full entry descriptions

The [Skill & Procedural Memory](../README.md#skill--procedural-memory) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## Self-Improvement Memory Enables Continual Recursive Self-Improvement (SIM)

[Self-Improvement Memory Enables Continual Recursive Self-Improvement (SIM)](https://arxiv.org/abs/2611.18856) · Xin Yu, Fei Xia, Pan, Tang, Liu et al. (Google Cloud AI, Google DeepMind, Penn State; 10 authors) · Nov 2026

Memory for the **optimizer, not the policy**. When a self-improving harness moves to a new benchmark or model, the evolved code carries over but the *reasons* behind it are lost. SIM keeps a JSON record grouped by **root-cause hypothesis**. Each attempt stores the edit and its rationale, the tasks it was **predicted to fix (logged before evaluation)**, what it actually fixed or missed, and its provenance (domain, benchmark, policy, round). Failed and later-replaced edits are kept. Full SIM beats harness-only and root-cause-only continuation in all 10 settings (6 cross-dataset, 4 Opus→Gemini). In a 10-pair coding study (Terminal-Bench 2.1→4) it adds **+2.36 points, winning 9 of 10 pairs, p=0.003** 📄. Root causes alone help inconsistently (−1.82 to +2.40), so the value lies in the **evidence trail, not the diagnosis label**. Without the record, the optimizer misattributed an inherited completion gate to its own first round. Caveats: the non-coding domains are single runs, the whole record goes into the prompt with no retrieval, and the paper links no code. Companion to Recuris. ⚠️ Preprint.

## Recursive Experiential-Working Memory Evolution for Long-Horizon Agent Harnesses (Recuris)

[Recursive Experiential-Working Memory Evolution for Long-Horizon Agent Harnesses (Recuris)](https://arxiv.org/abs/2608.24876) · Yu, Wu, Yin, Chen, Zhao · Aug 2026

Couples **Working Memory** (task progress) with **Experiential Memory** (skills) so skill selection is grounded in current needs rather than full history. Execution becomes structured evidence that **localizes failures to specific memory components**, which a fixed Meta-Agent turns into targeted edits — recursive self-improvement scoped to the part that broke. 📄 [Code](https://github.com/Gen-Verse/Recuris)

## When Not to Imitate: Boundary-Aware Skill Memory for Reliable Tool-Use LLM Agents (BASM)

[When Not to Imitate: Boundary-Aware Skill Memory for Reliable Tool-Use LLM Agents (BASM)](https://arxiv.org/abs/2608.22339) · Lin, Chen, Wei, Wang et al. — incl. Ran He (9 authors) · Aug 2026

**EMNLP 2026 Findings** ✅ (per arXiv comment). Names the **Skill Imitation Trap**: skills distilled only from successes make agents *more* confident in wrong tool calls on look-alike tasks — procedure skills raise the wrong-tool margin by **47%** over no memory. BASM adds explicit boundary fields to every skill — applicability conditions, risk cues, avoidance rules, recovery notes — turning templates into state-conditioned guidance. Up to +23.8% success on AppWorld, +5.0% on BFCL, −4.6% attack success on AgentDojo.

## Demystifying Agent Skills: Why They Work—Until They Don't

[Demystifying Agent Skills: Why They Work—Until They Don't](https://arxiv.org/abs/2608.14036) · Jiang, Huang, Xing, Wu, Gao et al. · Aug 2026

Moves skill evaluation past aggregate success rates by isolating representation, outcome annotation, retrieval difficulty, and cross-framework robustness. Normalizes **8,135 trial records** into a taxonomy of three categories and **twelve skill-use modes**. Core mechanism finding: skills work because noisy trajectories become **procedural anchors that stabilize execution — 65.7% of cases, versus 4.5% for explicit knowledge injection** (+6.06 points over Workflow Memory in matched comparisons); skills stabilize *action*, they do not inject missing facts. The scaling warning is the more useful half: **retrieval is a separate bottleneck — as pools grow from 5 to 100, actual-use precision falls 29.6% → 3.3%**. Exact ground-truth invocation is found to be *neither sufficient nor necessary*. Directly relevant to anyone scaling a skill/procedure catalog 📄. ⚠️ Preprint.

## Muscle Memory for Agents: Compile not Merely Retrieve

[Muscle Memory for Agents: Compile not Merely Retrieve](https://arxiv.org/abs/2608.08995) · Omran, Lanka, Zhang, Dixit · Aug 2026

Position paper against the field's default pattern (store experience → retrieve at inference → let a general-purpose orchestrator interpret it), arguing it is the **wrong default for personalization**. Proposes **compiling recurring user intent into purpose-built specialist agents** as a memory paradigm distinct from retrieval, targeting the *multi-turn tax* where users repeatedly correct format, depth, and scope. Reference implementation is a four-phase pipeline (**Harvest → Analyze → Augment → Evaluate**) that mines conversational history, separates behavioral from task patterns, and emits quality-gated executable specialists with two-stage trigger matching. On 90 held-out scenarios across five personas it wins **32 of 36 cases where a specialist fires (88.9%)**, at **+2.05 personalization gain and a −0.28 accuracy cost** on a 1–4 scale — note the win rate is conditional on a specialist firing 📄. ⚠️ Preprint.

## DeltaMem: Incremental Experience Memory for LLM Agents via Residual Trees

[DeltaMem: Incremental Experience Memory for LLM Agents via Residual Trees](https://arxiv.org/abs/2606.03083) · Tan, Zhang, Cao, Li, Chen (RUC) · Jun 2026

Stores experience as **residual deltas** across two trees — goal-conditioned task skills and scene-level environment knowledge — so related episodes share a common root instead of duplicating content. Retrieval: failure-penalized similarity scan + root-to-match chain reconstruction; autonomous consolidation distills high-frequency paths into new roots. Cuts redundancy and retrieval conflicts; beats baselines across interactive environments 📄. Code released.
