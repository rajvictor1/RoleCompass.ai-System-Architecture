# Suggested Data Model

The source dashboard defines workflow concepts, not a production database schema. The following is a relational starting point.

| Table | Important fields |
|---|---|
| kb_topics | id, title, slug, pillar, priority, owner, lifecycle_status |
| signals | id, topic_id, source_type, observed_change, source_url, captured_at |
| gap_decisions | id, topic_id, decision, gap_reason, decided_by, decided_at |
| agent_runs | id, topic_id, agent_key, stage, status, prompt_version, schema_version, provider, model |
| research_documents | id, topic_id, version, structured_payload, created_by_run_id |
| evidence_sources | id, research_document_id, url, publisher, published_at, retrieved_at, claim_reference |
| content_drafts | id, topic_id, version, title, markdown_body, status, editor_id |
| editorial_reviews | id, draft_id, reviewer_id, decision, notes, reviewed_at |
| cms_records | id, draft_id, provider, external_id, canonical_url, status |
| audit_events | id, actor_type, actor_id, action, entity_type, entity_id, metadata, created_at |

## Relationships and constraints
- Topic has many signals, runs, research versions and drafts.
- Research document has many evidence sources.
- Draft has many editorial reviews.
- Use UUID primary keys, foreign keys, indexes and unique slug constraints.
- Keep lifecycle status separate from execution status.
- Use JSONB for validated structured payloads while retaining relational audit fields.
- Version drafts and prompts; retain source provenance.
- Define retention and deletion policy before production.
