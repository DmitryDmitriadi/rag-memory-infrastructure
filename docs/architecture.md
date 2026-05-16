# Architecture

## Storage layout

```mermaid
flowchart TB
    subgraph Ingestion
        DOC[KB document] --> EXT[Extractor]
        EXT --> CHK[Locale-aware chunker]
        CHK --> EMB[Embedder]
        EMB --> IDX[Index writer]
        EXT --> META[Metadata builder<br/>source_id + display + locale + freshness]
    end
    subgraph Stores
        QD[(Vector index<br/>per-locale)]
        PG[(Postgres<br/>KB metadata,<br/>session memory,<br/>objection memory,<br/>visitor memory)]
        RD[(Redis<br/>retrieval cache,<br/>hot persona baseline)]
    end
    subgraph PerTurnRetrieval
        Q[Per-turn query] --> H[Hybrid retriever]
        H --> BM[BM25]
        H --> VS[Vector search]
        BM --> MF[Metadata filter]
        VS --> MF
        MF --> RR[Lightweight reranker]
        RR --> CA[Context assembly<br/>+ source IDs]
    end

    IDX --> QD
    META --> PG
    QD --> VS
    PG --> BM
    PG --> MF
    PG --> RR
    H -.-> RD
    CA -.-> RD
```

## Per-layer schema sketch

**Persona baseline** — small (tens of items), high-trust, authoring-time only. Schema: `{topic, statement, scope (always|stage-X), locale}`. Always prepended to LLM context. Pre-loaded into hot cache.

**Product KB** — every KB item with full metadata. Schema: `{source_id, display_name, body, locale, freshness_window, active, deprecated_at, last_verified_at, surface_in_speech, embedding_model_version}`. Retrieved per turn through hybrid retriever.

**Session memory** — per active conversation, mutates each turn. Schema: `{session_id, turn_index, stated_pains: [], confirmed_facts: [], stage_history: [], retrieved_history: []}`. Direct ID lookup. Ephemeral — pruned after session close + retention window.

**Objection memory** — cross-session learnings. Schema: `{objection_type, response_strategy, knowledge_items_cited, outcome_distribution: {advanced, stuck, converted, lost}, confidence, locale, last_aggregated_at}`. Read at objection-classified turns; written by reconciliation job.

**Visitor memory** — for returning visitors. Schema: `{visitor_id, prior_sessions_count, last_seen_at, stated_preferences: [], known_pain_points: [], outcome_history: []}`. Direct ID lookup; empty when visitor ID absent.

## Per-turn latency budget

The whole per-turn pipeline (orchestrator decisions + retrieval + LLM call + reviewer + avatar pickup) targets sub-second. Retrieval's share of that:

| Step | Target p95 |
|---|---|
| Session-memory direct read | < 10 ms |
| Visitor-memory direct read | < 10 ms |
| Hybrid first stage (BM25 + vector parallel) | < 30 ms |
| Metadata filter (in-process, no DB roundtrip) | < 5 ms |
| Lightweight reranker on top-N | < 50 ms |
| Context assembly + cache write | < 10 ms |
| **Total retrieval p95** | **< 100 ms** |

Hitting these requires:
- Per-locale sharded vector index (no global filter on locale)
- BM25 + vector dispatched in parallel goroutines / threads, joined on result
- Reranker runs on a candidate set capped after metadata filtering
- Reranker model is small (cross-encoder distilled, not a full LLM-as-reranker)

## Why hybrid retrieval

BM25 is unfairly maligned. For a product KB with proper-noun-heavy queries — exact tier names, exact feature names, exact case-study names the visitor heard about — it beats dense retrieval. For natural-language paraphrase queries it loses to dense. Running both and unioning is cheaper than picking a side wrong.

In practice, for the consultant use case, ~30% of queries are dominated by BM25 hits (visitor names a thing), ~50% by dense hits (visitor describes a need), ~20% benefit from both. Skipping either side gives up coverage on the corresponding query class.

## Reranker placement

Reranker runs **after** metadata filtering, not before. Order matters:

- Rerank-then-filter wastes reranker compute on items that will be dropped (deprecated, wrong locale, inactive).
- Filter-then-rerank concentrates the expensive step on candidates that could actually make it through.

The reranker is also where the objection-memory boost is applied. When the objection agent has classified the current turn, the response-strategy entries from objection memory get a fixed score boost. This is intentionally a coarse mechanism — finer-grained personalisation would require a per-visitor reranker, which is out of latency budget at this stage.

## Source attribution surface

A retrieval result is not just a snippet — it's a citable artefact:

```
{
  source_id: "pricing-tier-pro",
  display_name: "our Pro tier",
  body: "<snippet>",
  surface_in_speech: true,
  score: 0.84,
  layer: "product_kb"
}
```

The context-assembly stage wraps the body in `<cite source="pricing-tier-pro" display="our Pro tier">` markers. The LLM prompt explicitly instructs: "when a claim is supported by a cited source, weave the display name into natural speech naturally — do not list sources at the end".

This is how the avatar sounds like a consultant who has internalised the material, not a chatbot reading from a manual.

## Objection-memory reconciliation

A background job runs daily (or per-session at low scale):

1. **Read** new session analytics events since last run (objection classifications, knowledge citations, conversion outcomes).
2. **Aggregate** per `(objection_type, response_strategy, locale)`: outcome distribution across the new sessions, joined with prior aggregated distribution.
3. **Compute** confidence-weighted "advance + convert" rate per strategy.
4. **Write back** the top-K strategies per objection type to objection memory with current aggregates + confidence + `last_aggregated_at`.
5. **Surface** drift in the dashboard if a previously-winning strategy's rate drops materially — content team's signal to refresh content.

The job is idempotent (reads cursor-based, writes upsert). Re-running it is a no-op except for shifting `last_aggregated_at`.

## Cache strategy

Two cache tiers:

- **Hot persona baseline** in Redis, refreshed on persona change. Read once at session open, attached to session state.
- **Per-turn retrieval cache** in Redis, keyed on hash of `(query, locale, filter spec, index version)`. TTL short (minutes) because the index can change. Opportunistic, not load-bearing.

The cache is a latency win on warm conversations where the visitor repeats themselves; cold queries always do the full pipeline.
