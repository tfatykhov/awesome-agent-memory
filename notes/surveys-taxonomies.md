# Surveys & Taxonomies: full entry descriptions

The [Surveys & Taxonomies](../README.md#surveys--taxonomies) tables in the README show shortened descriptions. This file keeps the full text of every entry that was shortened, as it stood before shortening. Verification symbols: ✅ venue confirmed, 📄 self-reported, ⚠️ unverified, 🔬 editor's synthesis (see the [legend](../README.md#verification-legend)).

## Towards a Formal Definition of Agent Memory: Basis, Span, Optimality, and the Sequential Memory Problem

[Towards a Formal Definition of Agent Memory: Basis, Span, Optimality, and the Sequential Memory Problem](https://arxiv.org/abs/2608.11654) · Tang · Aug 2026

The first serious attempt to say what a memory *is*, formally: memory is a **basis**, knowledge is its **span**, and answerability is a **coverage** problem — a query is answerable exactly when some single item in the span covers it. Optimal memory becomes the capacity-constrained maximizer of expected coverage, tracing a **utility–capacity frontier** that serves as a common yardstick for comparing memory systems. Also treats noise (coverage vs precision when the store holds false claims) and formalizes **continual memory as a sequential MDP** — memory is the state, writing is the action, query-time utility is the delayed reward. Instantiated concretely on Homer's *Odyssey*. ⚠️ Preprint; solo-author.

## Is Agent Memory a Database? Rethinking Data Foundations for Long-Term AI Agent Memory

[Is Agent Memory a Database? Rethinking Data Foundations for Long-Term AI Agent Memory](https://arxiv.org/abs/2605.26252) · Orogat, Mansour · May 2026

Argues record-level correctness (rows, embeddings, edges) cannot satisfy long-term memory's needs, causing four recurring failure modes: unregulated growth, missing semantic revision, capacity-driven forgetting, read-only retrieval. Formalizes **Governed Evolving Memory (GEM)** — state-level operators (ingestion, revision, forgetting, retrieval) with six correctness conditions on the *trajectory*, not individual records. Prototype **MemState** on a property-graph backend. Proves no record-level system can satisfy the conditions regardless of storage model. ⚠️ Preprint.
