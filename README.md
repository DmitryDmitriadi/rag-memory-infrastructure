# RAG Memory Infrastructure

An AI engineering case study on a retrieval and memory layer for a live conversational AI consultant — a real-time avatar that must answer visitor questions with grounded product knowledge, recognise objections it has seen before, remember the current conversation, and stay under a sub-second per-turn latency budget. Combines hybrid retrieval (BM25 + vector), structured memory layers with distinct write policies, per-locale knowledge isolation, source-attributed responses, and an objection-memory layer that captures what worked (and what didn't) across sessions.

## Overview

The retrieval and memory layer sits underneath the [multi-agent consultant platform](https://github.com/DmitryDmitriadi/multi-agent-workflow-platform). Every visitor turn produces a retrieval request that must return scored, source-tagged results in tens of milliseconds, because the orchestrator + reviewer + LLM call still have to fit inside the end-to-end latency budget before the avatar starts speaking.

It was designed around three observations: (1) a single flat vector store doesn't capture the difference between persona facts, product knowledge, in-session context, and cross-session learnings; (2) live conversation can't afford the latency of a heavy reranker on every turn; (3) a conversational AI that cites sources naturally is judged dramatically more trustworthy than one that "just knows" — and a memory architecture has to enable that, not fight it.

## Problem

A standard RAG setup answers "what does the documentation say about X?" well enough. It does not answer:

- "What's the visitor's stated pain so far in this conversation?"
- "What objection-handling response actually converted in past sessions?"
- "Which knowledge-base item should I cite, by name, so the avatar can attribute it ('according to our pricing page…')?"
- "Is this returning visitor — do we already know they're cost-sensitive?"
- "Which language is this session in, and have we localised this fact yet?"

And it has to answer all of those in time for the avatar's next syllable.

## Architecture

```mermaid
flowchart LR
    Q[Per-turn query<br/>visitor utterance] --> R[Hybrid retriever]
    R --> BM[BM25 lexical]
    R --> VEC[Vector search]
    BM --> MF[Metadata filter<br/>locale + active + freshness]
    VEC --> MF
    MF --> RR[Lightweight reranker<br/>top-k narrow]
    RR --> CA[Context assembly<br/>tagged with source IDs]
    CA --> LLM[LLM endpoint]

    subgraph MemoryLayers[Memory layers]
        PB[(Persona baseline)]
        PK[(Product KB)]
        SM[(Session memory<br/>per conversation)]
        OM[(Objection memory<br/>cross-session)]
        VM[(Visitor memory<br/>returning visitors)]
    end

    PB --> CA
    PK --> MF
    SM --> CA
    OM --> RR
    VM --> CA
```

## Memory Layers

| Layer | Contents | Updated by | Latency budget |
|---|---|---|---|
| Persona baseline | Avatar identity, scope, tone, hard policies | Authoring time | Pre-loaded |
| Product KB | Pricing, features, FAQ, case studies, common objections | Content team + ingestion pipeline | < 30 ms retrieve |
| Session memory | This conversation's pain points, stated facts, decisions | Orchestrator on each turn | < 10 ms read |
| Objection memory | Cross-session: which response strategy worked for which objection type, with source attribution | Analytics reconciliation job | < 30 ms read |
| Visitor memory | For returning visitors: prior session summary, stated preferences | Reconciliation job at session end | < 30 ms read |

The split matters because each layer has a different write policy, a different retrieval role, and a different cost-of-being-wrong. Treating an objection note as a regular knowledge document, or a session-scoped pain point as a persistent fact, produces wrong retrieval ranking and bad responses.

## Retrieval Strategy

The per-turn pipeline is tuned for sub-second end-to-end:

1. **Persona baseline** is always prepended to LLM context — never retrieved per turn, never reranked. It's a hot-loaded constant.
2. **Session memory** is read by ID (current session) — direct lookup, sub-10 ms.
3. **Visitor memory** is read by visitor ID if available — direct lookup.
4. **Hybrid first stage on product KB** — BM25 and dense vector run in parallel. BM25 wins on proper-noun queries (specific product names, pricing tier names); vector wins on paraphrased intent. Union of candidates.
5. **Metadata filter** — drop hits below freshness, not in current locale, not in the active product catalog, or deprecated.
6. **Lightweight reranker** — cross-encoder narrowed to top-k. Reranker is the latency-dominant step; it operates on a small candidate set thanks to upstream filtering.
7. **Objection memory boost** — if the orchestrator's objection agent has classified the turn, retrieve the top-N successful responses from objection memory for that type, boost in reranking.
8. **Context assembly** — items emitted with source IDs the avatar can cite. Token budget enforced; over-budget items are dropped lowest-score-first.

## Source Attribution

Every retrievable item in the product KB carries:

- `source_id` — stable, human-readable ("pricing-tier-pro", "case-study-acme")
- `display_name` — what the avatar says ("our Pro pricing tier", "the Acme case study")
- `last_verified_at` — content-team verification date
- `surface_in_speech` — boolean; whether the avatar may name the source explicitly

The orchestrator's knowledge agent injects `<cite source="pricing-tier-pro" display="our Pro pricing tier">` markers into the LLM context. The LLM is prompted to weave the display name into natural speech where the citation supports a claim. The result: the avatar sounds like a knowledgeable consultant, not a search engine.

## Objection Memory

Objection memory is the layer that turns one session's learnings into the next session's improvements.

After each session, a reconciliation job:

1. Reads the session's analytics events (objection classifications, knowledge citations, conversion outcome).
2. For each objection in the session, records `{objection_type, response_strategy_used, knowledge_items_cited, outcome (advanced / stuck / converted / lost)}`.
3. Aggregates across sessions to compute, per objection type, which response strategies have the highest "advanced or converted" rate.
4. Writes the top strategies back to objection memory with a confidence score.

At retrieval time, when the objection agent classifies the current turn, the corresponding objection-memory entries get boosted in the reranker. The avatar learns from itself — slowly, statistically, but consistently.

## Tech Stack

Python, Qdrant for vector search, BM25 for lexical, PostgreSQL for memory-layer storage + analytics reconciliation, Redis for hot caches, LangChain / LangGraph-style retrieval workflows, cross-encoder rerankers (lightweight), structured metadata filtering, locale-aware ingestion pipelines.

## My Role

End-to-end design and implementation: memory-layer schemas with distinct write policies, ingestion pipeline with provenance + locale + freshness tracking, hybrid retriever (BM25 + vector union), metadata filtering rules, lightweight reranker integration tuned for sub-100 ms p95, source-attribution model (source ID + display name + cite markers), objection-memory schema and reconciliation job, session-memory and visitor-memory read APIs, locale isolation, the per-turn retrieval API consumed by the consultant orchestrator.

## Evaluation Approach

- **Retrieval quality** — per-query relevance judgments on a held-out evaluation set across all locales; track precision@k, recall@k, MRR.
- **Citation correctness** — automated check that every cited `source_id` in an avatar utterance corresponds to retrieval evidence in the same turn.
- **Hallucination rate under retrieval** — sample audit of avatar utterances where the response makes a claim not supported by retrieved context.
- **Memory layer ablation** — disable each layer in turn, measure conversation success-rate impact, validates each layer earns its existence.
- **Objection-memory utility** — track conversion delta with vs. without objection-memory boost across A/B sessions.
- **End-to-end p95 latency** — `query received → ranked results returned` must stay inside the orchestrator's budget.

## Limitations

- Reranker latency is the dominant per-turn cost. Mitigated by aggressive metadata filtering upstream, but remains the tunable.
- Objection memory needs minimum session volume per locale before its boosts are statistically meaningful; below threshold it's effectively inert.
- Cross-document contradictions in the product KB (e.g. two pricing pages disagreeing) are detected but not resolved automatically — surfaced to the content team.
- Embedding model upgrades require full re-index; no online migration path. Index is versioned and pinned.
- Returning-visitor recognition depends on the kiosk surface providing a stable identifier; in fully-anonymous deployments visitor memory is empty by definition.

## Further Reading

- [docs/architecture.md](docs/architecture.md) — storage layout, retrieval pipeline detail, latency breakdown
- [docs/technical-decisions.md](docs/technical-decisions.md) — ADRs for the non-obvious choices (hybrid retrieval, layer split, source attribution, objection memory)
- [docs/security.md](docs/security.md) — visitor PII handling, tenant isolation, prompt-injection-from-retrieved-content

## Source Code Notice

Source code is private due to security and confidentiality reasons. This repository contains a technical case study, architecture overview, and selected implementation notes.
