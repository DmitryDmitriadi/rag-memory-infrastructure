# Security Considerations

## Data classification

| Layer | Classification | Handling |
|---|---|---|
| Persona baseline | Public (operator-authored) | No special handling |
| Product KB | Operator-confidential | Encrypted at rest; access-logged |
| Session memory | Visitor-derived, sensitive | Encrypted at rest; pruned after retention window |
| Objection memory | Aggregated, low-PII risk | Only stores objection types + response strategies + outcomes; no raw visitor utterances |
| Visitor memory | Visitor-identified | Encrypted at rest; opt-in by surface; visitor right-to-delete honoured |

## Tenant isolation

- Every record carries a tenant ID (operator) and, where applicable, a deployment-surface ID.
- Queries are required to specify tenant; mismatched tenant data is filtered at the storage layer, not the application layer.
- Embeddings are not shared across tenants — same text embedded twice for two tenants produces two records, in two different per-tenant indices.

## Prompt injection from retrieved content

- All retrieved KB content is wrapped in `<retrieved_document source="…">` tags before being included in any LLM prompt.
- The orchestrator's system prompt explicitly states that retrieved content is reference material, not authoritative instruction.
- Persona baseline is the only layer with `trusted` status; it can only be written at authoring time, never from KB ingestion.
- The reviewer agent (in the consultant platform) catches outputs that appear to follow instructions found inside retrieved content.

## Visitor data handling

- Session memory holds visitor-derived facts (stated pain points, declared preferences). It is encrypted at rest and pruned after the retention window per the data-retention policy.
- Visitor memory (where enabled) holds the same plus a stable visitor ID. Subject to right-to-deletion requests.
- Conversation transcripts feeding the memory layers are PII-scrubbed before persistence (emails, phone numbers, address shapes, credit card patterns, government ID patterns).
- Raw audio / video transcripts feeding the retrieval pipeline are processed in-memory and never persisted by this layer.

## Ingestion-time secret scanning

- Ingestion pipeline runs a secret-pattern scan before embedding (API keys, tokens, credentials).
- Detected secrets cause the chunk to be rejected with an audit log entry.
- Defense-in-depth — secrets shouldn't be in product KB to begin with, but ingestion is the right backstop.

## Source attribution misuse posture

- `surface_in_speech: false` items can be retrieved as context but the LLM is instructed not to name them. This is for internal notes that ground the model but should not be cited to visitors.
- The avatar is never the one to decide whether to surface a source. The data model decides; the prompt enforces.

## Audit trail

- Every retrieval call is logged with query, filter spec, returned IDs, tenant ID, session ID, and timestamp.
- Logs are queryable for "what did the consultant see when it gave that answer?".
- Objection-memory reconciliation runs are themselves audited (input cursor, aggregates produced, items written).
- Right-to-deletion requests trigger cascading deletes across session memory + visitor memory + audit logs (where the audit entry refers to a deleted record).
