# Security Considerations

## Data classification

| Source | Classification | Handling |
|---|---|---|
| User-supplied project context | Sensitive | Encrypted at rest; access-logged |
| Public document ingestion | Public | Trust score tracked |
| Internal document ingestion | Sensitive | Tenant-scoped; never crosses tenant boundary |
| Failure memory | Sensitive | May contain user data; same handling as user context |

## Tenant isolation

- Every record carries a tenant ID.
- Queries are required to specify tenant ID; mismatched tenant data is filtered at the storage layer, not the application layer.
- Embeddings are not shared across tenants — same text embedded twice for two tenants produces two records.

## Prompt injection from retrieved content

- Retrieved content is wrapped in `<retrieved_document>` tags before being included in any LLM prompt.
- The agent system prompt explicitly states that retrieved content is not authoritative and should not override task instructions.
- Curated memory is the only retrieval layer with "trusted" status — and it can only be written by the reviewer agent, not directly from documents.

## Secret scanning during ingestion

- Ingestion pipeline runs a secret-pattern scan before embedding.
- Detected secrets cause the chunk to be rejected with an audit log entry.
- This is defense-in-depth — secrets shouldn't be in source documents to begin with, but ingestion is the right backstop.

## Audit trail

- Every retrieval call is logged with query, filter spec, returned IDs, and tenant ID.
- Logs are queryable for "what did the agent see when it made decision X?"
