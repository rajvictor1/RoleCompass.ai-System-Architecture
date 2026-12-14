# System Architecture

## Architecture status
The source dashboard defines the content operation, five agents, six stages, four pillars and editorial controls. It does not prove production integrations or mandate a technology stack. The stack below is a proposal.

## Logical flow
```mermaid
flowchart TB
 E[Editors] --> W[Web workspace]
 W --> API[Application API]
 API --> DB[(PostgreSQL)]
 API --> O[Workflow orchestrator]
 O --> A1[1 Signal Collector]
 A1 --> A2[2 KB Gap Selector]
 A2 --> Q[Topic queue / Stage 3]
 Q --> A3[3 Structured Researcher]
 A3 --> R[Research sources]
 A3 --> A4[4 KB Writer]
 A4 --> H[Human editorial QA]
 H -->|Approved| A5[5 CMS Publisher]
 H -->|Revise| A4
 A5 --> CMS[CMS draft staging]
 O --> AUD[Audit events]
```

## Recommended stack
| Layer | Proposal | Responsibility |
|---|---|---|
| Web | Next.js + TypeScript | Backlog, pipeline, review UI |
| API | Next.js route handlers initially | Authenticated commands/queries |
| Database | PostgreSQL | Topics, signals, runs, research, drafts, reviews |
| Auth | Supabase Auth or equivalent | Editor identity and roles |
| Orchestration | Durable workflow/job runner | Retries, timeouts, stage hand-offs |
| Model gateway | Provider adapter | Model selection and structured output |
| Research | Search/research adapter | Evidence retrieval and provenance |
| CMS | CMS adapter | Draft staging |
| Hosting | Vercel | Web/API deployment |
| Tests | Vitest + Playwright | Unit, contract and browser tests |

## Service boundaries
1. Backlog and topic lifecycle.
2. Signal ingestion, normalization and deduplication.
3. KB coverage index and gap decisions.
4. Research, source capture and claim mapping.
5. Draft generation and versioning.
6. Editorial review and approval.
7. CMS draft staging.
8. Audit, metrics and operational visibility.

## Lifecycle
The source dashboard names: Backlog; 1. Initial Signals; 2. KB Gap Filter; 3. Pick Next; 4. Research JSON; 5. Draft & QA; 6. CMS Staged. Keep content lifecycle separate from job execution state (queued/running/succeeded/failed).

## Engineering requirements
- Validate all agent outputs against versioned JSON Schemas.
- Preserve prompt/schema versions and provider/model metadata.
- Capture source URL, publisher, publication/retrieval dates and claim mapping.
- Make stages idempotent; use bounded retries and manual recovery.
- Treat retrieved content as untrusted input.
- Require human approval before staging; separate authorization for public publishing.
- Keep secrets outside source control.

## Open decisions
Model/research vendor, queue/workflow engine, CMS, authentication, retention/licensing policy, editor roles, and whether 400+ roles is a future ambition or launch scope.
