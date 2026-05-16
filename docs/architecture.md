# Architecture

## Storage layout

```mermaid
flowchart TB
    subgraph Ingestion
        DOC[Document] --> EXT[Extractor]
        EXT --> CHK[Chunker]
        CHK --> EMB[Embedder]
        EMB --> IDX[Index writer]
    end
    subgraph Stores
        QD[(Qdrant<br/>vector + payload)]
        PG[(Postgres<br/>source registry,<br/>curated, failure)]
        RD[(Redis<br/>query cache)]
    end
    subgraph Retrieval
        Q[Query] --> H[Hybrid retriever]
        H --> BM[BM25]
        H --> VS[Vector search]
        BM --> MF[Metadata filter]
        VS --> MF
        MF --> RR[Reranker]
        RR --> RES[Ranked results]
    end

    IDX --> QD
    IDX --> PG
    QD --> VS
    PG --> BM
    PG --> MF
    H -.-> RD
```

## Per-layer schema sketch

**Project context** — small (tens of items), high-trust, user-confirmed. Schema: `{topic, statement, confirmed_by, confirmed_at}`. Always loaded into agent context — not retrieved per query.

**Source registry** — every ingested document. Schema: `{source_id, uri, ingested_at, trust_score, freshness_window, deprecated_at}`. Used to filter retrieval candidates before reranking.

**Curated memory** — agent insights that survived reviewer approval. Schema: `{insight_id, statement, supporting_sources, approved_by_review_run, decay_after}`. Boosted in reranking.

**Failure memory** — what didn't work. Schema: `{attempt_id, task_summary, what_was_tried, why_it_failed, generalizable_lesson}`. Retrieved by semantic similarity to current task, prepended to context when relevant.

## Why hybrid retrieval

BM25 is unfairly maligned. For technical content with proper-noun-heavy queries (filenames, function names, error codes), it beats dense retrieval. For natural-language paraphrase queries, dense retrieval wins. Running both and unioning is cheaper than picking a side wrong.

## Reranker placement

Reranker runs after metadata filtering, not before. Order matters: rerank-then-filter wastes reranker compute on items that will be dropped. Filter-then-rerank concentrates the expensive step on candidates that could actually make it through.

## Cache strategy

Redis caches the full retrieval result (post-rerank) keyed on a hash of `(query, filter spec, index version)`. TTL is short — minutes — because the index can change. The cache is opportunistic, not load-bearing.
