# Contributing

This list grows as the field grows. To contribute:

1. Open an issue or PR with the paper title, arXiv/DOI link, authors, date, and a 1-2 sentence summary of the key contribution
2. Suggest which section it belongs in (or propose a new one)
3. Bonus: note how it relates to or challenges existing papers in the list

Papers should be peer-reviewed, at reputable workshops (e.g., ICLR MemAgents), or highly cited preprints. We prioritize papers with **novel architectural ideas** over incremental benchmark improvements.

**For repositories** (the [Implementations](README.md#-implementations--reference-code) section), the bar is different: a repo must implement a memory **mechanism** beyond vector-store RAG — admission, consolidation, forgetting/decay, typed multi-store, temporal versioning, or governance — and either back a paper in this list, show real adoption, or fill a niche nothing else covers. Star counts are context, not a criterion. Self-reported benchmark rankings are not evidence; a reproducible harness is. **Active maintenance and an OSI-approved license are required only in the two reusable-implementation subsections** (*Memory Layers & Frameworks*, *Local-First & Coding-Agent Memory*), where the code is meant to be vendored. Author code for papers and benchmark/dataset repos is judged on reproduction value instead: a license must still be **disclosed**, and where it is absent or non-OSI (e.g. NC-ND, or no LICENSE file at all) — or where the repo has been quiet for more than six months — the row is flagged ⚠️ rather than dropped. A frozen benchmark that everyone cites still earns its place; it just gets its last-push date stated.
