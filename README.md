# RoleCompass.ai — System Architecture

RoleCompass.ai is a career-intelligence knowledge-base operation that explains how AI changes work at the task level. It distinguishes tasks AI may assist with from responsibilities that remain human-owned, including judgment, exception handling, stakeholder alignment, compliance and accountability.

> **Status:** This repository contains the planning foundation and original interactive HTML prototype. The HTML uses client-side in-memory state. It is not a production agent platform, connected database, authentication system or CMS integration.

## Scope from the source dashboard

| Pillar | Planned topics |
|---|---:|
| A. Role Impact Guides | 28 |
| B. 12-Week Action Playbooks | 12 |
| C. Career & Role Comparisons | 10 |
| D. Platform & Methodology | 6 |
| **Total** | **56** |

The dashboard also describes a five-agent / six-stage workflow, team SOP, editorial QA and JSON contracts.

## Five agents
1. **Signal Collector:** normalize role signals, search queries and job-task observations.
2. **KB Gap Selector:** compare signals with existing KB coverage, reject duplicates and prioritize gaps.
3. **Structured Researcher:** research task shifts, human-owned responsibilities, evidence and milestones.
4. **KB Writer:** create structured articles, comparisons, playbooks and FAQs.
5. **KB CMS Publisher:** package approved content with metadata, canonical URL and FAQ JSON-LD; stage as draft.

Human editorial approval is mandatory before CMS staging. Public publishing must remain a separate human-authorized action.

## Repository structure
- `reference/rolecompass_original.html`: original supplied HTML, preserved.
- `docs/`: product, architecture, workflows, editorial SOP, data model, governance and roadmap.
- `schemas/`: agent hand-off JSON Schemas.
- `prompts/`: starting system prompts for the five agents.
- `.env.example`: configuration placeholders only.

## Proposed implementation stack
Next.js + TypeScript, PostgreSQL, optional Supabase Auth/managed database, provider adapters for models/research/CMS, Vercel hosting, and Vitest/Playwright testing. These are recommendations, not existing integrations.

## Live demo
**[Open the RoleCompass.ai prototype](https://rolecompass-ai.vercel.app/)** — hosted on Vercel.

The prototype uses client-side in-memory state; its data is not persisted. The original source is preserved at `reference/rolecompass_original.html`, and `index.html` serves the same prototype from the site root.

## First implementation milestone
Build one complete vertical slice: create topic → collect signal → gap decision → structured research → draft → human QA → CMS draft staging. Validate every hand-off against versioned schemas and preserve source provenance.

See [Architecture](docs/SYSTEM_ARCHITECTURE.md), [Workflow](docs/AGENT_WORKFLOWS.md), [Editorial SOP](docs/EDITORIAL_SOP.md), and [Roadmap](docs/ROADMAP.md).
