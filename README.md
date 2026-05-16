# RAG Memory Infrastructure

An AI engineering case study on a memory and retrieval system for long-running AI agents: persistent project context, source registry, curated memory, failure memory, hybrid retrieval (BM25 + vector), and metadata-based ranking.

## Overview

The retrieval and memory layer that sits underneath an agent system. Designed for agents that operate over weeks or months on the same project and need to remember not just facts, but also their own past failures, the user's preferences, and the provenance of every retrieved item.

## Problem

A standard RAG setup answers "what does the documentation say about X?" well enough. It does not answer:

- "What did this agent learn the last time it tried X and failed?"
- "Which sources are trustworthy vs. provisional?"
- "What's the user's stated preference on Y, independent of any document?"
- "Which retrieval hits are noise from a long-irrelevant context?"

This case study covers a memory architecture that addresses those gaps.

## Architecture

```mermaid
flowchart LR
    Q[Agent query] --> R[Hybrid retriever]
    R --> BM[BM25 lexical]
    R --> VEC[Vector search<br/>Qdrant]
    BM --> MF[Metadata filter<br/>source, freshness, trust]
    VEC --> MF
    MF --> RR[Reranker]
    RR --> CA[Context assembly]
    CA --> A[Agent prompt]

    subgraph MemoryLayers[Memory layers]
        PC[(Project context)]
        SR[(Source registry)]
        CM[(Curated memory)]
        FM[(Failure memory)]
    end

    PC --> CA
    SR --> MF
    CM --> RR
    FM --> CA
```

## Memory Layers

| Layer | Contents | Updated by |
|---|---|---|
| Project context | Persistent facts about the project (goals, constraints, glossary) | User + agent on confirmation |
| Source registry | Every ingested document with provenance, trust level, freshness | Ingestion pipeline |
| Curated memory | Agent-validated insights that survived review | Reviewer agent |
| Failure memory | Things the agent tried that didn't work, with the rationale | Agent on failed attempts |

The split matters because each layer has a different write policy and a different role in retrieval ranking. Mixing them — for instance, treating a failure note as a regular document — produces garbage retrieval.

## Retrieval Strategy

1. **Hybrid first stage** — BM25 and dense vector run in parallel. BM25 catches exact-term matches the embedding misses; vector catches paraphrases BM25 misses. Cheap and well-studied.
2. **Metadata filter** — drop hits below freshness threshold, below trust threshold, or from a deprecated source.
3. **Rerank** — a small cross-encoder or LLM-as-reranker scores the surviving candidates against the query intent. Curated memory items get a fixed boost.
4. **Context assembly** — project context and relevant failure-memory entries are prepended unconditionally; reranked retrieval fills the remaining budget.

## Tech Stack

Python, Qdrant, BM25, RAG, PostgreSQL, Redis, LangChain/LangGraph-style workflows, metadata filtering, structured memory.

## My Role

End-to-end design and implementation: memory layer schemas, ingestion pipeline with provenance tracking, hybrid retriever, reranker integration, metadata filtering rules, and the API surface consumed by the agent system documented in [multi-agent-workflow-platform](https://github.com/DmitryDmitriadi/multi-agent-workflow-platform).

## Evaluation Approach

- **Retrieval quality** — per-query relevance judgments on a held-out evaluation set; track precision@k, recall@k, and MRR.
- **Memory layer effectiveness** — ablation studies disabling each layer to measure contribution to downstream task success.
- **Failure-memory utility** — track agent retry success rate with vs. without failure-memory injection.
- **Source trust drift** — periodic audit of source-registry trust scores against actual document accuracy.

## Limitations

- Reranker latency dominates request time for large candidate sets. Mitigated by aggressive metadata filtering upstream, but a real bottleneck.
- Failure memory grows unbounded; periodic summarization is required to keep prompt-context cost manageable.
- Cross-document contradictions are detected but not resolved automatically — surfaced to the user.
- Embedding model upgrades require full re-index; no online migration path.

## Further Reading

- [docs/architecture.md](docs/architecture.md) — storage layout and retrieval pipeline detail
- [docs/technical-decisions.md](docs/technical-decisions.md) — ADRs for the non-obvious choices
- [docs/security.md](docs/security.md) — data classification and tenant isolation

## Source Code Notice

Source code is private due to security and confidentiality reasons. This repository contains a technical case study, architecture overview, and selected implementation notes.
