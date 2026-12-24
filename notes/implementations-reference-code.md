# 🛠 Implementations & Reference Code: full entry descriptions

The [🛠 Implementations & Reference Code](../README.md#-implementations--reference-code) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## Memory Layers & Frameworks

### OpenViking (ByteDance Volcano Engine)

[OpenViking](https://github.com/volcengine/OpenViking) (ByteDance Volcano Engine) · 39.2k · AGPL-3.0

Memory, knowledge, and skills in **one virtual filesystem** (`viking://`): scoped search over a directory subtree instead of a flat vector pool, and **L0 abstract / L1 overview / L2 source tiers** so agents judge relevance before opening content. Committing a session archives it and extracts memories as inspectable, editable Markdown. Backed by the peer-reviewed [VikingMem](https://arxiv.org/abs/2605.29640) Memory Base Management System (**VLDB 2026** ✅). Headline LoCoMo / τ²-bench gains are vendor-run with Doubao models 📄.

### ClickHouse/loom

[ClickHouse/loom](https://github.com/ClickHouse/loom) · 397 · Apache-2.0

**Write-time revision with governance**, as a self-hosted MCP/HTTP server on ClickHouse: [eligible writes are checked against scoped peers](https://loom.clickhouse.com/docs/features/memory/conflicts-and-refusal#how-a-write-is-judged) with deterministic rules and embeddings. A restatement can merge, a near-duplicate can be marked, and a contradiction can be [flagged for review](https://loom.clickhouse.com/docs/use-cases/multi-agent#test-a-conflict-in-shared-agent-memory) under the namespace policy. Pins and blacklist rules can refuse a write. Every change is an append-only version with provenance, and search abstains below a gate calibrated to the embedder. Governance is first-class: content-hashed audit rows sealed into an hourly hash chain, point-in-time namespace rollback, and an erasure saga that ends in a residue census over every table holding memory content. Results in the repo, with harnesses: LongMemEval-S, LoCoMo, MemoryAgentBench 📄. ⚠️ Young repo (created Oct 2026) and the row was submitted by its lead contributor. Meaningful extraction and the [background conflict resolver](https://loom.clickhouse.com/docs/features/memory/conflicts-and-refusal#the-conflict-resolver) need a configured LLM.

### QuoteMem

[QuoteMem](https://github.com/QuoteMem/QuoteMem) · 46 · MIT

Every memory is a short statement tied by **UTF-8 byte ranges** to the message words it came from, so an answer can be traced to its source. **Temporal versioning**: an update writes a new version and closes the old one; history stays readable through `/memory/history`. **Forgetting with tombstones**: a two-step prepare/confirm call takes the fact out of search, history, provenance and the memory list, withholds its quoted words, and leaves a tombstone that the write review checks later restatements against. **Governance**: before a write, a review step compares the candidate with the memories it may update, and each decision is stored with the neighbour snapshot it was made against. One local HTTP service, with an MCP server and plugins, shared by Claude Code, Codex CLI, Cursor, DSH and other agents. ⚠️ Young (repo created Nov 2026, single author) and the row was submitted by its author; no independent benchmark. Writes and forgetting depend on model calls: the default setup needs a DashScope (Alibaba Cloud Model Studio) API key for the extraction/judge and embedding models, so it is not a fully offline store.

### Axonio (fork of Axoniodev/ClawDB, 11★)

[Axonio](https://github.com/hackcat29/ClawDB) (fork of [Axoniodev/ClawDB](https://github.com/Axoniodev/ClawDB), 11★) · 0 · Apache-2.0

**Branchable memory**: fork, diff, merge and discard operations on memory branches (`fork_branch`, `diff`, `merge`, `discard_branch` in the Rust engine), so an experimental memory state can be reviewed before it lands. HTTP + gRPC server; MCP (stdio) and other SDK adapters live in the separate [axonio-sdk](https://github.com/hackcat29/axonio-sdk) repo. ⚠️ Axonio is primarily a **hosted memory service** — this repo is the engine fork its cloud runs on. Young (fork created Nov 2026, 0★), no independent benchmark, and the row was submitted by its author.

## Local-First & Coding-Agent Memory

### agent-memory (tigerless-labs)

[agent-memory](https://github.com/tigerless-labs/agent-memory) (tigerless-labs) · 3.1k · MIT

Markdown files are the truth and the SQLite/FTS5 index is a deletable cache (`rm -rf .index && mem rebuild` is a tested invariant). Recall returns **paths and one-line abstracts**, and the agent reads deeper only as needed. Writes fire at conversation boundaries; a **sleep-time Manage pass** consolidates and forgets by value, under **authority tiers** — unattended passes may add and update, but deletions arrive only as proposals a human confirms. Supersession keeps the chain, and `recall --as-of` answers as of a date. No LLM client inside the library. ⚠️ One month old — star velocity is not a maturity signal.

### deja-vu

[deja-vu](https://github.com/vshulcz/deja-vu) · 1.9k · MIT

**No write path**: indexes the session transcripts 34 coding agents already write locally (lexical by default; optional `deja embed` may send text to an external embedding API) and serves them to any of the others — including pre-install history, so no cold start. Read-side mechanisms: outcome-aware ranking (a session that ended in a fix outranks one that gave up), redaction at ingest, per-project trust policy, `forget`/`unforget`. LoCoMo/LongMemEval drivers in-repo.

### Lemmalog

[Lemmalog](https://github.com/JordyZomer/lemmalog) · 327 · MIT

Memory as a **deductive database**: a Rust stratified-Datalog engine in which LLM-extracted base facts are bi-temporal and carry confidence × provenance semiring annotations. Rules derive closures, temporal projections, and contradiction candidates **incrementally** per turn; `why()` returns proof trees, retraction recomputes only dependents, and `what_if` runs hypotheticals with byte-identical restore. Ships as an MCP server.

### CROW: LLM Wiki (crow-hq)

[CROW: LLM Wiki](https://github.com/crow-hq/llm-wiki-v2) (crow-hq) · 355 · AGPL-3.0

**Classifier-routed filing**: a small typed classifier, not the LLM, picks the folder and the note each fact or document merges into and reranks recall; the LLM writes notes and answers. Against LLM routing with the same writer: **63% fewer LLM tokens**, right note read for **99.5%** of questions vs 79%. **Journaled writes**: `remember` is confirmed in about **8 ms** once it is on disk and filed in the background; **0 confirmed memories lost** in 200 process kills and in a 100-agent run with 24 agents killed mid-write. **Update arcs**: when a document amends, replaces or withdraws another, both notes record it and answers read the version in force. Answers also read the best passages of the original sources, in no more characters than the notes alone. Plain Markdown, no vector store required, raw copies for `rebuild`; fully offline with Ollama. MCP tools `recall`/`remember`/`search`, Python library `from llmw2 import Wiki`. Harness in `benchmarks/`, [preprint](https://doi.org/10.5281/zenodo.22898752) 📄. ⚠️ Author-run benchmarks.

### causal-memory

[causal-memory](https://github.com/JingxuanC/causal-memory) · 106 · Apache-2.0

Local-first Rust MCP server (also CLI + PyO3 bindings) where the store is one SQLite file holding facts, temporal state, and **typed decision→outcome edges** (caused / enabled / prevented). Spreading activation runs both ways — `prevented` edges carry negative activation, a GABA analogue — alongside Hebbian co-occurrence, Q-value dynamics, write-time gating, and immutable SWR-style consolidation. Reproducible benchmark harnesses (CausalEval, LoCoMo, LongMemEval) live in-repo; Hermes Agent provider plugin included.

### Atris

[Atris](https://github.com/atrislabs/atris) · 71 · MIT

Repo-local project memory for coding agents, shared through git: a `MAP.md` **file:line index** of the codebase, a Markdown wiki whose `[[links]]` and extracted entities form a **typed graph** (`atris/wiki/.graph.json`, queried with `atris wiki related`), daily logs, and task state in local SQLite with a generated `TODO.md` view. `atris wiki lint` flags broken links and stale pages, and `atris wiki consolidate` writes an LLM pruning prompt for the agent to run when the wiki grows (it does not prune by itself). ⚠️ No independent benchmark; small community.

### KYB

[KYB](https://github.com/alex09x/kyb) · 60 · MIT

Rust, Git-backed Markdown knowledge base for agents (CLI, HTTP API, MCP) built around **temporal versioning**: every change to an entry is a Git commit, and `kyb query --as-of <date|rev>` reconstructs what was known then, while ordinary lookups see only the current revision of a key; `kyb diff` shows what changed. Semantic search needs a local bge-base-en-v1.5 ONNX model; without it search is lexical-only. Reproducible in-repo search eval (70 synthetic notes, 85 questions). Self-hosted server; author's own project, created Aug 2026.

### cocomem

[cocomem](https://github.com/cocoindex-io/cocomem) · 37 · Apache-2.0

**No write path, no model**: a daemon indexes the session logs Claude Code, Codex, Gemini CLI, opencode and Cursor already write into one SQLite store, and the agent curates **at read time** with FTS5 over typed events (`prompt`, `answer`, `tool_call`, `tool_result`; what people and agents said ranks above tool output) and **read-only SQL** over six tables (sessions, events, turns, file_touches, commands, links). No embeddings, nothing uploaded. The index **follows the source**: it keeps no copy of the logs, forgets a session when the agent deletes it, redacts known secret formats at ingest, and leaves out excluded paths, projects or sessions. **Authority split**: the user's earlier prompts can still apply (`search --instructions` lists those worded as standing rules); everything else is returned as a record, not an order. Claude Code hooks add a brief at session start and a pointer after compaction, so the agent reads its pre-compaction turns back. CLI, stdio MCP server, skill. Harness in `bench/longmemeval/`, out of the box (history in Claude Code's own folder, nothing in the prompt), three runs per cell on cocomem 0.1.2: LongMemEval V1-S and V1-M 60-question slices 54.0 to 58.0 of 60 vs 11.7 to 22.7 for Claude Code alone; BEAM 1M and 10M 100-question slices 0.589 to 0.739 vs 0.183 to 0.313 📄. Against an agent told where the raw logs are: level or behind (by up to 0.10 on BEAM 10M) at 0.5 to 0.9 of its cost. ⚠️ Young (repo created Dec 2026) and submitted by its maintainers; benchmarks ran with Claude Code only.

### sqlite-graph-memory

[sqlite-graph-memory](https://github.com/tonydzi/sqlite-graph-memory) · 18 · MIT

⚠️ Repository unreachable (404) as of Dec 2026; star count is the last one seen.

Markdown-vault memory in one SQLite file built around **close, don't overwrite**: a note's `superseded_by` frontmatter is followed at retrieval to the note that replaced it, and the repo publishes a paste-in **bi-temporal spec** (`valid_from` / `valid_to` / `superseded_by`) for any record an agent writes, plus a design note for bi-temporal graph edges. Retrieval uses vectors for entry points, the user's own **[[wikilinks]]** as the graph (no entity extraction), and cross-encoder rerank; a Stop hook writes a zero-token per-turn ledger. Ships memory-bench v0.1 (202 synthetic notes, 91 questions incl. unanswerable ones) recomputed in CI and publishes its own losses — superseded decisions are **still cited 6/6**, so the supersession mechanism is not yet closing the gap. MCP server (`sgm-mcp`), PyPI. ⚠️ Bi-temporal edges are specified, not yet the default path.

### Lockstep

[Lockstep](https://github.com/lockstep-team-agent/lockstep) · 12 · Apache-2.0

Shared **decision** memory for teams of coding agents and product managers: an append-only, CAS-versioned decision ledger where decisions are drafted, reviewed and ratified before agents receive them, with rationale and rejected options kept. Briefs each agent over MCP before it acts. Optional opt-in check flags changed code that may contradict an accepted decision. ⚠️ Hosted service ([getlockstep.dev](https://www.getlockstep.dev)) by default; self-hostable via Docker.

### Hyperconsciousness

[Hyperconsciousness](https://github.com/louis030195/hyperconsciousness) · 10 · MIT

Rust knowledge store with signed, encrypted append-only records and **scoped, expiring grants** for MCP access. Delegated grants cannot widen scope, add actions, or outlive their parent. Governance at the retrieval boundary; does not sandbox processes running as the owner. ⚠️ Developer alpha; no independent security audit.

### Contemplative Agent

[Contemplative Agent](https://github.com/shimo4228/contemplative-agent) · 10 · MIT

Append-only episode logs are distilled into one pattern store with no gate; promotion into the **value layer** (skills, identity, constitution amendments) lands only after a human approves each proposal, so every value change is a discrete, replayable event. Retrieval classifies the store against editable text **views** at query time, so changing a seed changes recall without re-ingesting. Python CLI on a local Ollama model, no cloud LLM; the value layer is editable Markdown, and the only network peer besides Ollama is Moltbook, the agent social network it posts to — memory is one subsystem of a social agent, not a standalone library.

### kgai

[kgai](https://github.com/kgaidev/kgai) · 7 · MIT

Append-only, content-addressed **decision** log for dev teams: every change is a new event that supersedes the prior one through an explicit link with a reason, rejected paths stay queryable (temporal versioning), recall returns only decisions in force. Deterministic graph projection, lexical recall with no embeddings, and per-writer shard sync over the team's own S3 bucket (no server). Repo-supplied config is gated behind an explicit trust approval (governance). Claude Code plugin plus a Go CLI.

### NeoCore

[NeoCore](https://github.com/VincentPorquet777/neocore) · 7 · Apache-2.0

One local SQLite store shared by Claude Code, Codex, Cursor, Gemini CLI, Copilot CLI and Hermes through hooks and MCP. **Governance before ranking**: scopes, revocation, audited erasure, edited messages (latest revision only) and abandoned branches are filters applied before recall ranks anything, so a forbidden message cannot rank its way in; messages are immutable rows with an append-only access log. Recall is hybrid BM25 + local bge-small embeddings, **makes no LLM calls**, and returns verbatim, dated excerpts with a receipt to the source message. **Consolidation**: a background "sleep" pass judges groups of near-duplicate facts and retires superseded ones (newest wins); every verdict can be undone. Harness in `evals/`: LoCoMo 87.5%, LongMemEval-S 89.6% (gpt-4.1-mini reader) 📄. ⚠️ Young (repo created Oct 2026, 7★) and the row was submitted by its author; recall settings were tuned on pilots of the same benchmarks; fact formation and sleep call a model through the user's own Claude or Codex sign-in.

### Particles

[Particles](https://github.com/LinkedParticles/particles-engine-py) · 5 · Apache-2.0

Built for memory that has to be audited later, so **nothing is overwritten**: every write supersedes or retracts, and each claim keeps its source bytes, assertion time, a typed uncertainty kind, and a confidence **re-weighted at query time** by a per-source trust policy rather than baked into the record. Contradictions are emitted as lint findings and reviewed *into* that policy instead of auto-resolved; `--as-of` replays the store's own assertion-time history. One SQLite file, with CLI, HTTP, and an MCP server whose write tools are opt-in.

### Somnia

[Somnia](https://github.com/Cliping2077/somnia) · 3 · MPL-2.0 (core), MIT (adapters)

Local-first consolidation for coding agents (Claude Code, Codex, Gemini CLI, Cursor, Windsurf, any MCP client). Idle conversations are consolidated into memories, and a memory is only kept if its **source quote is verified** against the conversation; each memory carries a **scope** (project and client) and a snapshot, so a wrong one can be reviewed, removed or rolled back in a local journal. Plain files, no server, **no model called by default** (consolidation uses a model only if you enable one); optional hooks inject stored project rules into new sessions. Self-reported and small: a 6-task × 3-run synthetic A/B on rule-following (27 violations with no memory, 5 with Somnia, 2 with a hand-written AGENTS.md) and an archived 12-question pilot; no adoption yet (author's own project).

### ChronoWeave

[ChronoWeave](https://github.com/antofallea/ChronoWeave) · 0 · MIT

**Source-group-capped corroboration + explicit temporal decay**: ranks normalized vectors as an auditable weighted mean of cosine similarity, exponential recency (`exp(-decay * age)`), Beta posterior source reliability `(S+prior)/(S+C+2*prior)`, and corroboration saturation `S/(S+k)`. Syndicated mirrors sharing a `source_group` are capped to one contribution so echo-chamber repetition cannot outrank independent corroboration. Local fsync'd JSONL WAL with atomic snapshots, zero core dependencies, optional FAISS backends, and a stdio MCP server (`chronoweave-mcp` using hashed n-gram embeddings unless client vectors are supplied). Alpha research software; synthetic benchmark only, no adoption yet (author's own project).

## Benchmarks & Evaluation Harnesses

### HaluMem

[HaluMem](https://github.com/MemTensor/HaluMem) · 155 · CC-BY-NC-ND-4.0 ⚠️

Operation-level hallucination benchmark: scores extraction, updating, and answering **separately**, exposing errors that end-to-end QA accuracy hides. License is declared by README badge only — no LICENSE file in the repo; **NC-ND terms forbid commercial use and derivatives**, so treat it as read-only unless you clear it with the authors.

### Adaptive Agent Memory Research

[Adaptive Agent Memory Research](https://github.com/krapcys1-maker/adaptive-agent-memory-research) · 10 · Apache-2.0 (code), CC-BY-4.0 (data)

Placebo-controlled test of **experience memory** for LLM agents in ALFWorld and TextCraft. Every game is played with no memory, with a **token-matched placebo** of irrelevant text, and with retrieved walkthroughs, so a gain over the placebo comes from content, not prompt length. Protocols are fixed before each run, per-episode results recompute on a CPU, and a local-model runner supports replications. Qwen3-4B on 300 games: walkthroughs +13 pts over the placebo; the placebo itself −5.7 pts against no memory. [Data](https://huggingface.co/datasets/aamr-lab/alfworld-memory-placebo). ⚠️ No paper yet; preprint in preparation.

### pastdotdev/benchmarks (past.dev)

[pastdotdev/benchmarks](https://github.com/pastdotdev/benchmarks) (past.dev) · 6 · MIT

BEAM harness (100 conversations, 100K–10M tokens, 2,000 questions) that saves every answer, evidence excerpt and judge verdict; `verify.py` recomputes the scores from the saved verdicts with no API key or model, and the memory system sits behind one adapter class, so other systems can be scored on the same data, prompts and judge. ⚠️ Built by a memory vendor.

## Related Lists & Learning Resources

### AI memory systems directory (data, CC-BY-4.0)

[AI memory systems directory](https://counterparts.ai/directory/) ([data](https://github.com/counterparts-ai/directory), CC-BY-4.0) · 1

A plain-language page for each of 21 memory products and frameworks (Mem0, Letta, Zep, ChatGPT, Claude Code and others): where memories are stored, plus a grade on each of 11 human-memory mechanisms (decay, consolidation, reconsolidation, prospective memory and others), with each built or partial grade linked to its source. Builders can correct their own page by pull request. ⚠️ Run by Counterparts, one of the systems it grades, and submitted by its author.
