# Technical Decisions

## TD-001: Separate memory layers with different write policies

**Context.** Treating everything as "documents in a vector store" loses the distinction between persona facts (authored, high-trust), product knowledge (content-team-owned, locale-specific), in-session context (ephemeral, per conversation), and cross-session learnings (statistical, drift-prone).

**Decision.** Five explicit layers (persona baseline, product KB, session memory, objection memory, visitor memory), each with its own schema, write rule, and retrieval role.

**Consequences.** More moving parts. In exchange, retrieval ranking can use the layer as a signal, the orchestrator can ask "what's session-specific vs. enduring", and the content team owns product KB without touching session or objection layers.

## TD-002: Hybrid BM25 + vector, not vector-only

**Context.** Pure dense retrieval underperforms on proper-noun-heavy queries that are common in consultative conversation — visitors ask for things by their actual names ("the Pro tier", "the Acme study", "the September pricing change"). Pure BM25 misses paraphrases.

**Decision.** Run BM25 and dense vector in parallel, union candidates, then metadata-filter + rerank.

**Consequences.** Roughly doubles first-stage cost (still ~30 ms p95). Recall on the consultant's actual query mix improves meaningfully. The architectural symmetry also makes it easy to add a third retrieval channel later (e.g. structured-fact lookup) without disturbing the rest.

## TD-003: Source attribution as a first-class data model

**Context.** A retrieval snippet by itself doesn't enable natural source citation. The LLM either invents source names ("according to our documentation…") or omits attribution entirely.

**Decision.** Every KB item carries `source_id` + `display_name` + `surface_in_speech`. Retrieval results are wrapped with `<cite>` markers and the LLM prompt instructs natural attribution.

**Consequences.** The avatar can say "our Pro tier supports that" instead of "the system supports that" or "documentation says so". Trust effect is significant. Cost: content team has to author display names alongside content (~30 s per KB item).

## TD-004: Objection memory as a learned response layer

**Context.** A consultant that doesn't learn from past sessions makes the same mediocre objection-handling moves forever. Re-deriving "what works for price objections in this locale" from a generic LLM each turn is wasteful and produces drifting answers.

**Decision.** A typed objection-memory layer with `{objection_type, response_strategy, outcome_distribution, confidence}`. Daily reconciliation job aggregates across sessions. At retrieval time, classified objections boost the corresponding strategies.

**Consequences.** Slow-burn improvement: response quality on common objections improves over weeks as data accumulates. New objection types start cold and improve as they get classified. Trade-off: the boost is coarse (no per-visitor personalisation) — a deliberate choice for latency.

## TD-005: Metadata filter before rerank

**Context.** Reranker is the expensive step. Filtering after wastes compute on items that get dropped (deprecated, wrong locale, inactive).

**Decision.** Apply locale / freshness / active / deprecation filters between first-stage retrieval and rerank.

**Consequences.** Slight risk of over-filtering and starving the reranker. Mitigated by per-query candidate-count floors and conservative filter thresholds.

## TD-006: Lightweight reranker, not LLM-as-reranker

**Context.** LLM-as-reranker is high quality but high latency. In a live conversational use case, p95 reranker latency above ~50 ms eats into the budget the LLM call needs.

**Decision.** Distilled cross-encoder reranker. Quality is below an LLM-as-reranker on the long tail but within the budget at p95.

**Consequences.** Some retrieval quality is left on the table for borderline cases. Acceptable for the live use case; a slower offline reranker is used during evaluation runs to bound the gap.

## TD-007: Per-locale sharded vector index

**Context.** Global vector index with a locale filter is the obvious shape but makes locale a runtime predicate — filtering after retrieval costs more than separating up front.

**Decision.** One vector index per locale. Retrieval is locale-routed; no cross-locale results.

**Consequences.** Adding a locale is a deployment step (new index, new ingestion run). Existing-locale changes deploy independently. The architecture also makes it trivial to retire a locale cleanly.

## TD-008: Embedding model pinned per index version

**Context.** Swapping the embedding model invalidates the entire vector index. Mixing versions silently destroys retrieval quality.

**Decision.** Each index records its embedding model + version. Queries must use the same model. Model upgrades require a full re-index per locale.

**Consequences.** Re-index is a real operation, not a config flip. Worth it — silent mixing is the worse failure mode. Re-index is also a natural moment to refresh deprecated content.

## TD-009: Session memory ephemeral, objection memory persistent

**Context.** Persistent per-session state piles up; ephemeral cross-session state loses learnings.

**Decision.** Session memory has a retention window and is pruned after that; objection memory is persistent and append-aggregated by the reconciliation job. Each layer's lifetime matches its purpose.

**Consequences.** Storage stays bounded. Visitor-side privacy improves (session-specific facts don't persist indefinitely). Cross-session learnings survive.

## TD-010: Visitor memory opt-in by surface, not by user action

**Context.** Visitor memory requires a stable identifier. Some deployment surfaces (kiosk, public web) have natural visitor IDs (RFID badge, persistent cookie); others (fully anonymous) don't.

**Decision.** Visitor memory is enabled per deployment surface, not per visitor. Where the surface doesn't provide an ID, visitor memory is permanently empty — no inference, no fingerprinting, no synthetic IDs.

**Consequences.** Anonymous surfaces are anonymous, end of story. Identified surfaces get the visitor-memory benefit. Operator clarity on what data exists where.
