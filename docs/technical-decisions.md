# Technical Decisions

## TD-001: Separate memory layers with different write policies

**Context.** Treating everything as "documents in a vector store" loses the distinction between user-confirmed facts, agent guesses, and unvetted source material.

**Decision.** Four explicit layers (project context, source registry, curated memory, failure memory) with distinct schemas and write rules.

**Consequences.** More moving parts. In exchange, retrieval ranking can use the layer as a signal, and the agent can ask "what do I know vs. what have I been shown" — which is the question that actually matters for long-running work.

## TD-002: Hybrid BM25 + vector, not vector-only

**Context.** Pure dense retrieval underperforms on technical content with exact-term queries. Pure BM25 misses paraphrases.

**Decision.** Run both, union candidates, then rerank.

**Consequences.** Roughly doubles first-stage cost. Negligible against reranker cost. Recall improves meaningfully on the technical content this system was built for.

## TD-003: Failure memory as a first-class layer

**Context.** Agents that don't remember their failures keep trying the same broken approaches.

**Decision.** Every agent failure produces a failure-memory entry with `what_was_tried` and `why_it_failed`. These are retrieved semantically when a similar task starts.

**Consequences.** Materially reduces retry loops on repeated tasks. Failure memory grows unbounded — mitigated by periodic LLM-driven summarization of related failures into "lessons".

## TD-004: Metadata filter before rerank, not after

**Context.** Rerank is the expensive step. Filtering after wastes compute on items that get dropped anyway.

**Decision.** Apply trust / freshness / deprecation filters between first-stage retrieval and rerank.

**Consequences.** Slight risk of over-filtering and starving the reranker. Mitigated by per-query candidate-count floors.

## TD-005: Embedding model is pinned per index version

**Context.** Swapping the embedding model invalidates the entire vector index. Mixing versions silently destroys retrieval quality.

**Decision.** Each index records its embedding model + version. Queries must use the same model. Model upgrades require a full re-index.

**Consequences.** Re-index is a real operation, not a config flip. Worth it — silent mixing is the worse failure mode.
