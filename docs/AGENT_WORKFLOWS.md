# Five-Agent / Six-Stage Workflow

## Stages
1. Initial Signals.
2. KB Gap Filter.
3. Pick Next.
4. Research JSON.
5. Draft & QA.
6. CMS Staged.

## Agent 1 — Signal Collector
Ingest role signals, search queries, job-posting observations, role taxonomy changes and industry shifts. Normalize to a role or KB pillar. Preserve original source metadata; do not turn one anecdote into a market-wide conclusion.

## Agent 2 — KB Gap Selector
Compare signals against published KB slugs and aliases. Reject duplicates, prioritize gaps, select one next topic and explain why. Do not claim a gap when the supplied KB index is incomplete.

## Stage 3 — Pick Next
Queue the selected topic with priority, owner and rationale. Human overrides must record actor and reason.

## Agent 3 — Structured Researcher
Research task-level change. Required output: role scope; task shift summary; what AI handles; what stays human-owned; high-blast-radius sign-off examples; One Monday (before AI / with AI / 12 weeks later); 12-week milestones; source list and claim-to-source mapping. Mark uncertainty and conflicting evidence. Never invent citations, statistics or quotations.

## Agent 4 — KB Writer
Write from validated research. Include direct answer summary, “What AI Now Handles vs. What Stays Yours” table, One Monday comparison, 12-week plan (weeks 1–4, 5–8, 9–12), FAQs and canonical RoleCompass URL. Avoid generic AI hype and unsupported claims.

## Human editorial gate
Review source quality, claim support, role specificity, balanced task analysis, accountability boundaries, required sections, slug and FAQs. Request changes with a recorded edit delta.

## Agent 5 — KB CMS Publisher
Package only an approved draft with frontmatter, canonical URL and FAQPage JSON-LD. Check slug collisions and stage as draft. Never publish publicly.

## Failure handling
Invalid JSON: one constrained repair then fail. Provider outage: bounded retry. Duplicate: reject/merge with rationale. QA rejection: return to writer. CMS error: preserve approved draft and retry idempotently. Record all manual overrides.
