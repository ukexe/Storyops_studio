# StoryOps Studio — Master Knowledge Transfer

> **Document purpose:** single technical source of truth for maintainers, new engineers, reviewers, hackathon judges, and continuation by another LLM.
>
> **Repository audited:** `fbeac916947d2928f75a79af92f093d20daea625` (`main`, matching `origin/main` at inspection time)  
> **Inspection date:** 2026-07-28  
> **Source release version:** `2.1.0`  
> **Schema head:** `73ff11ca1f26`  
> **Baseline inventory:** 236 tracked files, no submodules; this generated `MASTER_KT.md` was not part of that baseline  
> **License:** MIT

## Evidence and status rules

This document distinguishes three kinds of evidence:

- **Inspected:** established directly from source, migrations, manifests, lockfiles, configuration, or local validation during this audit.
- **Repository-asserted:** recorded by release documentation, but not independently checked against a live external account during this audit.
- **Roadmap:** intentionally not implemented and never to be presented as live.

When documents conflict, use this precedence:

1. Current executable source and database migrations.
2. Current manifests, lockfiles, deployment configuration, and tests.
3. `README.md`, `docs/architecture.md`, `docs/storyops-v2-control-plane-architecture.md`, and `docs/release-report.md`.
4. Historical planning documents such as `docs/research.md`, `docs/implementation-plan.md`, and older portions of `docs/tasks.md`.

> [!IMPORTANT]
> The repository states that the production frontend, API, and Supabase schema were verified on 2026-07-19. This audit did not log into Cloudflare, Supabase, OpenAI, IBM Cloud, Render, or GitHub Actions, so current external runtime state is **repository-asserted**, not independently revalidated.

> [!WARNING]
> Security audit results changed after the recorded release. On 2026-07-28, Python dependencies had no known advisories, but `npm audit --audit-level=moderate` reported 3 high-severity findings in the edge API toolchain and 20 findings in the frontend tree (2 moderate, 18 high), including advisories affecting pinned Next.js `16.2.10`. See [Known Issues](#29-known-issues) and [Dependencies](#18-dependencies).

## Table of contents

1. [Executive Summary](#1-executive-summary)
2. [Complete Project Overview](#2-complete-project-overview)
3. [Folder Structure](#3-folder-structure)
4. [File-by-File Documentation](#4-file-by-file-documentation)
5. [Architecture](#5-architecture)
6. [Application Flow](#6-application-flow)
7. [Tech Stack](#7-tech-stack)
8. [Frontend Documentation](#8-frontend-documentation)
9. [Backend Documentation](#9-backend-documentation)
10. [API Documentation](#10-api-documentation)
11. [AI System Documentation](#11-ai-system-documentation)
12. [Database Documentation](#12-database-documentation)
13. [Authentication and Security](#13-authentication-and-security)
14. [DevOps](#14-devops)
15. [Configuration](#15-configuration)
16. [Environment Variables](#16-environment-variables)
17. [Build Process](#17-build-process)
18. [Dependencies](#18-dependencies)
19. [Third-Party Services](#19-third-party-services)
20. [Algorithms](#20-algorithms)
21. [Business Logic](#21-business-logic)
22. [Error Handling](#22-error-handling)
23. [Performance](#23-performance)
24. [Testing](#24-testing)
25. [Deployment Guide](#25-deployment-guide)
26. [Local Setup Guide](#26-local-setup-guide)
27. [Troubleshooting Guide](#27-troubleshooting-guide)
28. [Design Decisions](#28-design-decisions)
29. [Known Issues](#29-known-issues)
30. [Future Roadmap](#30-future-roadmap)
31. [Frequently Asked Questions](#31-frequently-asked-questions)
32. [Glossary](#32-glossary)
33. [Complete Dependency Graph](#33-complete-dependency-graph)
34. [Complete Lifecycle](#34-complete-lifecycle)
35. [Code Quality Review](#35-code-quality-review)
36. [Knowledge Required to Continue Development](#36-knowledge-required-to-continue-development)
37. [LLM CONTEXT](#37-llm-context)
38. [Appendix](#38-appendix)

---

# 1. Executive Summary

## What the project is

**StoryOps Studio** is an explainable AI creative-operations platform built for the July 2026 IBM AI Builders Challenge, whose theme is *Reimagine Creative Industries with AI*. It gives YouTube teams, agencies, studios, and in-house creative teams one governed place for briefs, scripts, images, edit metadata, reviewer feedback, performance metrics, AI analysis, generated tasks, reusable project assets, and workflow history.

Its mission is:

> Turn fragmented creative evidence into explainable intelligence, accountable action, reusable assets, and an auditable learning loop while leaving final creative judgment with humans.

## Problem and business value

Creative production is usually fragmented across documents, editors, asset stores, email, chat, and analytics tools. Context is lost between stages; requirements are discovered late; feedback is hard to action; and AI recommendations are often disposable prose with no ownership, persistence, or provenance.

StoryOps addresses this by:

- Normalizing work into a fixed seven-stage pipeline: `Idea → Script → Assets → Edit → Feedback → Publish → Analyze`.
- Applying the appropriate specialist to each evidence type.
- Persisting structured scores and recommendations instead of untyped chat text.
- Converting recommendations into linked tasks.
- Providing an AI Asset Studio that can produce durable Markdown, Mermaid, code, JSON, analytics, and private generated images.
- Recording runs, steps, model IDs, tool receipts, confidence, correlation, causation, and events.
- Preserving history: replay creates a new linked run and never rewrites the source event.

The expected business value is reduced coordination overhead, earlier quality checks, fewer expensive revision cycles, better reuse of institutional knowledge, and clearer accountability for AI-assisted decisions. Quantified ROI is not available from repository inspection.

## Intended users and audiences

- Mid-sized YouTube channels and creator teams.
- Boutique agencies managing multiple creative deliverables.
- In-house marketing and studio teams.
- Producers, editors, reviewers, and creative operations managers.
- Hackathon judges evaluating IBM Bob usage, architecture, and technical execution.
- Engineers and architects extending the control plane.

## Key innovations

1. **Workflow-native AI:** model output becomes analyses, tasks, messages, workflow steps, artifacts, UI intents, and events.
2. **Specialist routing:** briefs, scripts, images, edit timelines, metrics, feedback, diagrams, reports, and visual-generation requests follow different logic.
3. **Audited resilience:** hosted inference falls back to deterministic rules with a visibly different `storyops/*` model ID.
4. **Artifact-native control plane:** generated outputs carry format, MIME type, model, prompt, run, source message, SHA-256, and project lineage.
5. **Replay-safe event history:** a new correlated run references prior evidence instead of altering historical records.
6. **Dual provider architecture:** OpenAI is the disclosed production inference provider; the canonical FastAPI service retains IBM watsonx.ai/Granite text and vision implementations.
7. **Visible IBM Bob SDLC evidence:** planning, implementation, testing, architecture, and mode-specific rules are committed to the repository.

## High-level architecture

```mermaid
flowchart LR
    U[Creative team] -->|HTTPS| FE[Next.js 16 frontend<br/>OpenNext Cloudflare Worker]
    FE -->|email/password, cookies| AUTH[Supabase Auth]
    FE -->|Bearer JWT + REST| API[Cloudflare API Worker<br/>production adapter]
    API -->|validate token| AUTH
    API -->|privileged PostgREST| DB[(Supabase PostgreSQL)]
    API -->|private upload and signed read| ST[(Supabase Storage)]
    API -->|structured text, vision, image generation| OA[OpenAI Responses API]
    API -->|provider failure| RULES[Deterministic StoryOps rules]

    FAST[Canonical FastAPI<br/>optional deployment] -->|async SQLAlchemy| DB
    FAST --> ST
    FAST -->|Granite text and vision| WX[IBM watsonx.ai]
```

## Stack in one view

| Layer | Implemented technology |
|---|---|
| Web experience | Next.js 16.2.10, React 19, TypeScript, Tailwind CSS 4, shadcn/Radix |
| Production API | Cloudflare Worker, TypeScript, `@supabase/supabase-js` |
| Canonical API | FastAPI 0.139.2, Python 3.11, SQLAlchemy 2.0.51, Alembic 1.18.5 |
| Identity/data/files | Supabase Auth, PostgreSQL, private Storage |
| Production AI | OpenAI Responses API; configured model `gpt-5.6-luna`; image model `gpt-image-1.5` |
| Canonical AI | IBM watsonx.ai; Granite Instruct and Granite Vision |
| Resilience | Deterministic item and control-plane rules |
| Hosting | Two Cloudflare Workers; optional Docker/Render FastAPI path |
| Validation | Pytest, Vitest, Ruff, ESLint, TypeScript, npm audit, pip-audit, Gitleaks |
| Primary SDLC partner | IBM Bob |

## Current status

- Source and manifests identify release `2.1.0`.
- Repository documentation records production schema through `73ff11ca1f26`.
- Repository documentation records frontend and API Workers as deployed and accepted on 2026-07-19.
- `docs/release-report.md` names `d210514` as the validated release commit; the audited HEAD is the following documentation commit `fbeac916`, so the exact deployed source/HEAD relationship is repository-asserted rather than live-verified.
- Current Git tags stop at `v2.0.0`; there is no repository `v2.1.0` tag.
- Local audit validation on 2026-07-28:
  - Backend: 39 tests passed; Ruff passed; pip-audit found no known vulnerabilities.
  - Edge API: 9 tests passed; TypeScript passed; npm audit reported 3 high findings in the Wrangler/Miniflare/Sharp toolchain.
  - Frontend: ESLint and TypeScript passed; all 5 test assertions passed, but the Windows process exited `1` with Vitest `kill EPERM` under local Node `22.11.0`, below the required `22.13.0`.
  - Alembic reports one head: `73ff11ca1f26`.

---

# 2. Complete Project Overview

## Product purpose

StoryOps is not intended to replace creative tools or automate human taste. It sits above existing production work and provides intake, analysis, coordination, asset generation, provenance, and history. The first vertical is video/YouTube creative operations, but the V2 control-plane primitives are deliberately reusable.

## Product model

```text
Creative evidence
  → validated project item
  → type-specific specialist analysis
  → structured scores and recommendations
  → linked operational tasks
  → project-aware AI Asset Studio
  → reusable artifact
  → correlated workspace event history
  → replay against current evidence
```

## Implemented capabilities

### Public experience

- Interactive homepage with live health lookup.
- Architecture, pipeline, agent, capability, timeline, and roadmap explainers.
- Explicit maturity labels: **Live**, **V2 foundation**, and **Roadmap**.
- Login and registration entry points.
- Only the health badge is fetched live; homepage console, run IDs, metrics, pipeline, timeline, integration, and Knowledge-map visuals are static explanatory preview data.

### Authentication and project operations

- Supabase email/password registration and login.
- OTP and PKCE/code confirmation callback.
- SSR-compatible cookie refresh and protected-route middleware.
- Project list, creation, read, update, and hard delete.
- Per-project ownership enforcement with cross-tenant `404`.

### Creative pipeline

- Seven fixed stage columns.
- Six item types: `brief`, `script`, `asset`, `edit`, `feedback`, `metric`.
- Text ingestion, private image upload, guided scene-duration entry, and guided views/retention/CTR entry.
- Item detail, signed image preview, structured metadata rendering, and latest analysis.

### Item analysis

- Production OpenAI structured text analysis for all item types.
- High-detail OpenAI image analysis for assets.
- Canonical Granite text analysis for briefs/scripts.
- Canonical Granite Vision analysis for assets.
- Deterministic Edit, Performance, and Feedback agents.
- Deterministic edge fallback for every item type.
- Synchronous persistence of analysis plus deduplicated linked tasks.

### Task operations

- Three-column task board.
- Optional task filtering by status through the API.
- Optimistic status movement with rollback and live-region announcement.
- Priority updates through the API, although the current UI changes status only.

### AI Asset Studio and control plane

- Durable conversations and messages.
- Command routing to navigation, analysis, technical-writing, diagram, engineering, product, business, marketing, analytics, and visual specialists.
- Bounded project snapshot containing recent items, analyses, tasks, messages, artifacts, metrics, and optional replay evidence.
- Persisted workflow runs and ordered steps.
- Tool-call receipts and recommended next actions.
- Reusable Markdown, Mermaid, code, JSON, text, analytics, and image artifacts.
- Production OpenAI image generation into private project Storage.
- Canonical Granite visual requests become transparent production briefs because binary generation is not implemented there.
- Deterministic generation fallback.

### Timeline and replay

- Application append-only workspace events for project, item, analysis, task, demo, console, artifact, completion, and failure activity.
- Source, actor, object, model, run, artifact, correlation, causation, payload, and reversibility fields.
- Cursor-paginated event listing.
- Search and source filtering in the UI.
- Replay handoff that creates a new run linked to a prior run/event and supplies persisted evidence to the specialist.

## Business goals

- Demonstrate an end-to-end, production-minded creative-industry use case.
- Make AI recommendations operational and reviewable.
- Reduce rework and coordination cost.
- Show IBM Bob as a full SDLC partner.
- Preserve a credible IBM Granite implementation while honestly disclosing the production OpenAI path.
- Establish reusable control-plane primitives for future verticals.

## Technical goals

- Keep browser secrets out of the client.
- Use strict validation at API and database boundaries.
- Preserve tenant ownership and private file access.
- Bound model context and output.
- Record provider/model/ruleset identity.
- Remain useful during hosted-model failure.
- Avoid claiming private model chain-of-thought.
- Use forward migrations as the schema authority.
- Make control-plane history replayable but immutable at runtime.

## Explicit limitations

- Analysis and generation are request-bound and synchronous.
- Rate limiting is process/isolate-local, not distributed.
- Organizations, memberships, RBAC, assignments, comments, approvals, SSO, and MFA policy are absent.
- There is no durable pause/resume/retry runtime despite lifecycle values existing in the schema.
- There is no application undo endpoint despite reversible receipts.
- There is no source parsing, chunking, embedding, vector search, RAG, pattern clustering, or persisted knowledge graph.
- There is no repository generator or sandboxed code execution.
- Audio/video generation, image editing, masks, variants, PPTX, and PDF generation are absent.
- The frontend refreshes REST projections; it does not subscribe to Realtime or use WebSockets.
- There is no automated browser E2E suite.
- There are no cost, latency, fallback, or SLO dashboards.
- There is no staging topology committed to the repository.
- Docker Compose, Kubernetes, Nginx, Terraform, and Pulumi are not present.

## Product maturity labels

| Label | Meaning in this repository |
|---|---|
| Live | Working production-facing behavior represented in the frontend/API and recorded as deployed by release documentation. |
| V2 foundation | Durable schema/UI primitives exist, but the full autonomous behavior may not. Runs, steps, artifacts, timeline, and console are examples. |
| Roadmap | No complete storage + execution + security + tests + UI vertical slice exists. Do not demo as implemented. |

## Why the architecture evolved this way

The original MVP already had a functioning creative pipeline, six analyzers, tasks, Supabase security, and dual backends. Replacing it with an unrelated “creative intelligence” concept would have discarded the strongest working product. V2 therefore added conversations, runs, steps, artifacts, and events beneath the existing workflow. This turns StoryOps into the first vertical on a reusable intelligence control plane without pretending future embeddings, graphs, and repository generation are already available.

## Future vision

The dependency-ordered future is:

```mermaid
flowchart LR
    A[Current pipeline and control plane] --> B[Durable Agent and Workflow runtime]
    B --> C[Versioned sources and chunks]
    C --> D[Embeddings and authorized hybrid search]
    D --> E[Patterns and duplicate detection]
    E --> F[Project knowledge map]
    F --> G[Governed repository generation]
    G --> H[Impact forecasting and enterprise integrations]
```

---

# 3. Folder Structure

## Expandable repository tree

<details>
<summary><strong>StoryOps-Studio/</strong> — audited source tree</summary>

```text
StoryOps-Studio/
├── .agents/
│   └── skills/
│       ├── supabase/
│       │   ├── assets/feedback-issue-template.md
│       │   ├── references/skill-feedback.md
│       │   ├── CHANGELOG.md
│       │   └── SKILL.md
│       └── supabase-postgres-best-practices/
│           ├── references/                 # 34 focused Postgres guidance files
│           ├── CHANGELOG.md
│           └── SKILL.md
├── .bob/
│   ├── rules-agent/AGENTS.md
│   ├── rules-ask/AGENTS.md
│   └── rules-plan/AGENTS.md
├── .github/
│   └── workflows/
│       ├── backend-ci.yml
│       └── frontend-ci.yml
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── agents/
│   │   │   ├── __init__.py
│   │   │   ├── base_agent.py
│   │   │   ├── brief_agent.py
│   │   │   ├── script_agent.py
│   │   │   ├── asset_agent.py
│   │   │   ├── edit_agent.py
│   │   │   ├── feedback_agent.py
│   │   │   ├── performance_agent.py
│   │   │   ├── dispatcher.py
│   │   │   └── watsonx_client.py
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   ├── base.py
│   │   │   ├── project.py
│   │   │   ├── item.py
│   │   │   ├── analysis.py
│   │   │   ├── task.py
│   │   │   ├── conversation.py
│   │   │   ├── workflow.py
│   │   │   ├── artifact.py
│   │   │   └── workspace_event.py
│   │   ├── routers/
│   │   │   ├── __init__.py
│   │   │   ├── projects.py
│   │   │   ├── items.py
│   │   │   ├── analyses.py
│   │   │   ├── tasks.py
│   │   │   ├── demo.py
│   │   │   └── control_plane.py
│   │   ├── schemas/
│   │   │   ├── __init__.py
│   │   │   ├── project.py
│   │   │   ├── item.py
│   │   │   ├── analysis.py
│   │   │   ├── task.py
│   │   │   └── control_plane.py
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── control_plane.py
│   │   │   └── workspace_events.py
│   │   ├── auth.py
│   │   ├── config.py
│   │   ├── constants.py
│   │   ├── database.py
│   │   ├── main.py
│   │   ├── rate_limit.py
│   │   └── storage.py
│   ├── cloudflare/
│   │   ├── src/
│   │   │   ├── control-plane.ts
│   │   │   ├── demo-thumbnail.ts
│   │   │   ├── index.test.ts
│   │   │   └── index.ts
│   │   ├── .dev.vars.example
│   │   ├── package.json
│   │   ├── package-lock.json
│   │   ├── README.md
│   │   ├── tsconfig.json
│   │   ├── worker-configuration.d.ts
│   │   ├── wrangler.jsonc
│   │   └── wrangler.types.jsonc
│   ├── demo/
│   │   ├── sample-brief.txt
│   │   ├── sample-script.txt
│   │   └── sample-thumbnail.jpg
│   ├── migrations/
│   │   ├── versions/
│   │   │   ├── .gitkeep
│   │   │   ├── 5b7c79ddcdad_initial_schema.py
│   │   │   ├── a4b7c2d9e001_harden_public_schema.py
│   │   │   ├── b91f4d8a2c10_production_invariants.py
│   │   │   ├── 4e0683f5a3ed_add_storyops_control_plane.py
│   │   │   ├── 7e34a290f9de_harden_migration_metadata.py
│   │   │   └── 73ff11ca1f26_enhance_storyops_asset_studio.py
│   │   ├── env.py
│   │   ├── README
│   │   └── script.py.mako
│   ├── tests/
│   │   ├── __init__.py
│   │   ├── conftest.py
│   │   ├── test_agents.py
│   │   ├── test_auth.py
│   │   ├── test_control_plane.py
│   │   ├── test_demo.py
│   │   ├── test_frontend_contracts.py
│   │   ├── test_projects.py
│   │   ├── test_stage_seeding.py
│   │   ├── test_storage.py
│   │   └── test_watsonx_client.py
│   ├── .dockerignore
│   ├── .env.example
│   ├── alembic.ini
│   ├── Dockerfile
│   ├── pytest.ini
│   ├── requirements-dev.txt
│   └── requirements.txt
├── docs/
│   ├── assets/
│   │   ├── homepage.png
│   │   └── storyops-hero.svg
│   ├── architecture.md
│   ├── demo-walkthrough.md
│   ├── deployment.md
│   ├── implementation-plan.md
│   ├── release-report.md
│   ├── research.md
│   ├── storyops-v2-control-plane-architecture.md
│   └── tasks.md
├── frontend/
│   ├── app/
│   │   ├── favicon.ico
│   │   ├── (auth)/
│   │   │   ├── login/page.tsx
│   │   │   ├── register/page.tsx
│   │   │   └── layout.tsx
│   │   ├── auth/
│   │   │   ├── auth-code-error/page.tsx
│   │   │   └── confirm/route.ts
│   │   ├── dashboard/
│   │   │   ├── layout.tsx
│   │   │   └── page.tsx
│   │   ├── projects/[id]/
│   │   │   ├── console/{layout.tsx,page.tsx}
│   │   │   ├── items/[itemId]/page.tsx
│   │   │   ├── tasks/page.tsx
│   │   │   ├── timeline/{layout.tsx,page.tsx}
│   │   │   └── page.tsx
│   │   ├── settings/page.tsx
│   │   ├── global-error.tsx
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   ├── not-found.tsx
│   │   └── page.tsx
│   ├── components/
│   │   ├── ai/{MermaidDiagram.tsx,RichContent.tsx,RichContent.test.tsx}
│   │   ├── control-plane/
│   │   │   ├── ArtifactShelf.tsx
│   │   │   ├── AssetTemplatePicker.tsx
│   │   │   ├── WorkflowTrace.tsx
│   │   │   └── WorkspaceTimeline.tsx
│   │   ├── dashboard/NewProjectDialog.tsx
│   │   ├── items/{AnalysisPanel.tsx,StructuredMetadata.tsx}
│   │   ├── marketing/
│   │   │   ├── StoryOpsExperience.module.css
│   │   │   └── StoryOpsExperience.tsx
│   │   ├── pipeline/{AddItemSheet.tsx,ItemCard.tsx,PipelineBoard.tsx,StageColumn.tsx}
│   │   ├── shared/{Header.tsx,ProviderStatusBadge.tsx,ThemeToggle.tsx}
│   │   ├── tasks/TaskCard.tsx
│   │   └── ui/                         # 13 shadcn/Radix primitives
│   ├── lib/
│   │   ├── api.ts
│   │   ├── asset-catalog.ts
│   │   ├── env.ts
│   │   ├── navigation.test.ts
│   │   ├── navigation.ts
│   │   └── utils.ts
│   ├── public/demo-thumbnail.jpg
│   ├── types/index.ts
│   ├── utils/supabase/{client.ts,middleware.ts,server.ts}
│   ├── .env.local.example
│   ├── .gitignore
│   ├── .nvmrc
│   ├── AGENTS.md
│   ├── CLAUDE.md
│   ├── cloudflare-env.d.ts
│   ├── components.json
│   ├── eslint.config.mjs
│   ├── middleware.ts
│   ├── next.config.ts
│   ├── open-next.config.ts
│   ├── package.json
│   ├── package-lock.json
│   ├── postcss.config.mjs
│   ├── README.md
│   ├── tsconfig.json
│   ├── vitest.config.mts
│   └── wrangler.jsonc
├── .gitattributes
├── .gitignore
├── .gitleaks.toml
├── AGENTS.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── MASTER_KT.md
├── README.md
├── render.yaml
├── SECURITY.md
└── skills-lock.json
```

</details>

## Folder responsibilities

| Folder | Purpose | Logical owner | Dependencies and relationships | Critical files |
|---|---|---|---|---|
| `.agents/` | Vendored agent guidance from `supabase/agent-skills`; helps AI tools apply current Supabase and Postgres practices. It is development guidance, not runtime code. | Repository maintainer; upstream Supabase authors | Locked by `skills-lock.json`; unrelated to production bundles. | Both `SKILL.md` files and security/performance references |
| `.bob/` | IBM Bob mode-specific planning, implementation, and question-answering constraints. | Repository maintainer / IBM Bob workflow | Supports the challenge evidence in `README.md` and `docs/architecture.md`. | Three `AGENTS.md` files |
| `.github/workflows/` | Independent backend/edge and frontend CI pipelines. | Repository maintainer / DevOps | Uses manifests, lockfiles, generated Worker types, tests, Gitleaks, and Linux runners. | `backend-ci.yml`, `frontend-ci.yml` |
| `backend/app/` | Canonical FastAPI application. | Backend maintainer; no `CODEOWNERS` exists | Imports schemas, models, auth, storage, agents, and services; talks to PostgreSQL, Storage, and watsonx.ai. | `main.py`, `auth.py`, `config.py`, `database.py` |
| `backend/app/agents/` | Stateless item specialists, deterministic analyzers, dispatcher, and IBM SDK adapter. | AI/backend maintainer | Consumes persisted `Item`; emits `AnalysisResult`; dispatcher writes `Analysis` and `Task`. | `dispatcher.py`, `watsonx_client.py`, specialist files |
| `backend/app/models/` | SQLAlchemy representation of ten application/control-plane tables. | Data/backend maintainer | Must remain synchronized with Alembic migrations and Pydantic/TypeScript contracts. | `__init__.py`, `workflow.py`, `artifact.py`, `workspace_event.py` |
| `backend/app/routers/` | Versioned REST handlers, authorization checks, transaction ownership, and response construction. | API/backend maintainer | Mounted by `main.py`; depends on auth, DB, schemas, models, agents, services, and storage. | All six route modules |
| `backend/app/schemas/` | Strict Pydantic request/response boundaries and size/value validation. | API/backend maintainer | Mirrored manually in `frontend/types/index.ts` and edge Worker validators. | `item.py`, `control_plane.py` |
| `backend/app/services/` | Shared V2 control-plane execution and event creation. | Control-plane maintainer | Called by routers; writes conversations, runs, steps, artifacts, and events. | `control_plane.py`, `workspace_events.py` |
| `backend/cloudflare/` | Live production REST adapter and OpenAI provider path. | Edge/backend maintainer | Preserves the FastAPI contract using Supabase JS/PostgREST and private Storage. | `src/index.ts`, `src/control-plane.ts`, `wrangler.jsonc` |
| `backend/demo/` | Canonical demo fixtures. | Product/demo maintainer | Read by `routers/demo.py`; the thumbnail is uploaded to private Storage. | All three sample files |
| `backend/migrations/` | Sole schema authority. | Database maintainer | Imports current SQLAlchemy metadata but applies explicit forward DDL and security hardening. | `env.py` and all six revisions |
| `backend/tests/` | Canonical unit/integration contract tests using async SQLite and mocked external providers. | QA/backend maintainer | Overrides auth and DB dependencies; does not prove live Supabase/watsonx behavior. | `conftest.py`, control-plane/auth/agent/storage tests |
| `docs/` | Product research, architecture, release, deployment, demo, and historical plans. | Product/architecture maintainer | Must be updated with source changes; current-state docs outrank historical plans. | `architecture.md`, V2 architecture, deployment, release report |
| `docs/assets/` | README/submission artwork and production screenshot. | Product/design maintainer | Referenced by `README.md`; not served by the application. | Hero SVG and homepage PNG |
| `frontend/app/` | Next.js App Router routes, layouts, metadata, auth callback, error boundaries, and global styles. | Frontend maintainer | Uses client components, middleware, typed API client, and Supabase SSR helpers. | Root layout, protected pages, auth callback |
| `frontend/components/` | Reusable product, pipeline, control-plane, rich-content, and UI components. | Frontend/design-system maintainer | Receives typed props; API calls primarily remain in pages/dialogs. | Marketing experience, control-plane components, `RichContent` |
| `frontend/components/ui/` | shadcn/Radix Nova primitives. | Frontend/design-system maintainer; generated/scaffolded origin | Used throughout; modify carefully because changes affect every screen. | Button, dialog, sheet, select, card, alert |
| `frontend/lib/` | Browser API boundary, public env validation, asset template catalog, navigation safety, and class utility. | Frontend platform maintainer | `api.ts` is the only REST client; depends on Supabase browser session. | `api.ts`, `asset-catalog.ts`, `navigation.ts` |
| `frontend/public/` | Static demo thumbnail retained for local/static use. | Frontend/demo maintainer | The edge Worker uses a generated base64 copy instead of fetching this path. | `demo-thumbnail.jpg` |
| `frontend/types/` | Hand-maintained TypeScript contracts and load-bearing stage/type constants. | Full-stack contract maintainer | Must match Pydantic and edge responses. | `index.ts` |
| `frontend/utils/supabase/` | Browser, server, and middleware clients for Supabase Auth. | Frontend/auth maintainer | Reads only public Supabase URL/key and manages SSR cookies. | All three clients |

No `infra/`, `scripts/`, `docker-compose.yml`, `nginx/`, `supabase/`, `CODEOWNERS`, or local Supabase CLI directory exists. The planned `infra/` folder in early documentation was never created; infrastructure is distributed across `.github/`, Worker configs, `backend/Dockerfile`, and `render.yaml`.

---

# 4. File-by-File Documentation

This section inventories source and operational files. “Risk” means the most important failure mode if the file is changed without updating its dependents. Package lockfiles and generated binding files are intentionally described as generated artifacts rather than expanded line by line.

## Root, governance, and repository files

| File | Purpose and important contents | Used by / side effects / lifecycle | Risk and improvement notes |
|---|---|---|---|
| `MASTER_KT.md` | Audited single-source knowledge transfer covering architecture, files, APIs, data, AI, security, operations, testing, roadmap, and continuation context. | Primary onboarding/recovery reference; generated from repository inspection and dated evidence. | Keep synchronized with implementation; source remains authoritative when drift occurs. |
| `README.md` | Judge- and developer-facing overview, provider disclosure, architecture, setup, environment reference, validation commands, deployment, and roadmap. | First onboarding entry point; links all current docs and production URLs. | Some claims are point-in-time release assertions. Keep test counts, model detail, and vulnerability claims dated. |
| `AGENTS.md` | Load-bearing repository rules: live OpenAI vs canonical Granite, fixed stages, audit IDs, control-plane mutation requirements, roadmap honesty, and required docs. | Read by coding agents and maintainers before changes. | Treat as policy. A source change that violates it is an architectural change, not cleanup. |
| `CHANGELOG.md` | Release history from 1.0.0 through 2.1.0. | Release notes and historical reasoning. | The repository has no `v2.1.0` Git tag; add one only through an intentional release process. |
| `CONTRIBUTING.md` | Branch/commit style, Python/TypeScript/Worker standards, migration workflow, AI change checklist, and PR gates. | Contributor workflow. | States Alembic is sole schema authority. Do not add parallel Supabase migrations. |
| `SECURITY.md` | Supported versions, private reporting path, controls, secret rules, and scope limitations. | Vulnerability reporters and maintainers. | Must be updated if tenancy, provider policy, SSO, or data handling changes. |
| `LICENSE` | MIT license and “as is” warranty disclaimer. | Distribution and reuse. | Preserve notice in substantial copies. |
| `.gitignore` | Excludes Python/Node builds, caches, local environments, secrets, logs, IDE files, and generated Worker output while allowing example env files. | Git working tree hygiene. | Do not weaken secret patterns. Migrations must remain tracked. |
| `.gitattributes` | Normalizes source to LF and marks common image formats binary. | Git checkout/diff behavior across Windows/Linux. | Important for Linux CI and Docker reproducibility. |
| `.gitleaks.toml` | Secret-scan allowlist for generated/cache directories only. | Backend CI Gitleaks action. | Broadening the allowlist could conceal real credentials. |
| `skills-lock.json` | Locks two vendored Supabase agent skills by source path and SHA-256-like computed hash. | Development-agent reproducibility. | Regenerate through the skill installer; do not hand-edit hashes. |
| `render.yaml` | Optional Render Blueprint: Docker service, Oregon region, Starter plan, pre-deploy migration, `/health`, checks-based auto-deploy, 30-second shutdown delay, env declarations. | Optional canonical FastAPI deployment. | Schema migration occurs before app release. It requires real database and watsonx settings. |

## IBM Bob and vendored agent guidance

| File/group | Purpose | Important relationships and caveats |
|---|---|---|
| `.bob/rules-plan/AGENTS.md` | Historical planning constraints: fixed stages, stateless agents, forward schema, Bob visibility, direct Granite MVP, Orchestrate as stretch. | The “root scripts must work” statement is not reflected in the current monorepo; CI uses per-directory working directories. Current source wins. |
| `.bob/rules-agent/AGENTS.md` | Implementation rules for Granite model IDs, disclosed OpenAI production behavior, secrets, dispatcher ownership, JSON recommendations, and fixed stages. | Reinforces `AGENTS.md`; never label production OpenAI output as Granite. |
| `.bob/rules-ask/AGENTS.md` | Context for debugging and repository questions, including the distinction between intent docs and implemented state. | Correctly warns that `docs/research.md` is product intent, not necessarily current runtime truth. |
| `.agents/skills/supabase/SKILL.md` | Operational Supabase guidance: current-doc verification, CLI/MCP workflow, RLS, grants, auth, Storage, and security traps. | Development-only. Its changelog may be newer than its frontmatter version; `skills-lock.json` is the installed-integrity record. |
| `.agents/skills/supabase/{CHANGELOG.md,references/skill-feedback.md,assets/feedback-issue-template.md}` | Upstream change history and feedback process. | Not loaded by production code. |
| `.agents/skills/supabase-postgres-best-practices/SKILL.md` | Index for eight categories of Postgres performance/security guidance. | Development-only reference for schema/query review. |
| `references/query-*` | Missing, composite, partial, covering, and index-type guidance. | Relevant to project/item/task/event access paths. |
| `references/conn-*` | Pooling, limits, idle timeout, and prepared-statement guidance. | Relevant to the Supabase session pooler and asyncpg. |
| `references/security-*` | RLS basics/performance and privilege guidance. | Relevant because browser roles are revoked and backend roles are privileged. |
| `references/schema-*` | Data types, primary/foreign keys, constraints, partitioning, and lowercase naming. | Relevant to Alembic revisions. |
| `references/lock-*` | Short transactions, deadlocks, advisory locks, and skip-locked guidance. | The demo seed uses a PostgreSQL advisory transaction lock. |
| `references/data-*` | Batch inserts, N+1, pagination, and upsert guidance. | The edge adapter currently has N+1 reads and limited pagination. |
| `references/monitor-*` | `EXPLAIN ANALYZE`, `pg_stat_statements`, and vacuum guidance. | No production monitoring automation is committed. |
| `references/advanced-*` | JSONB indexing and full-text-search guidance. | Future semantic/source work may use these; not current runtime features. |
| `references/_sections.md`, `_template.md`, `_contributing.md` | Upstream skill authoring metadata. | No runtime effect. |

## Documentation files

| File | Scope | Currentness and important details |
|---|---|---|
| `docs/architecture.md` | Current v2.1 runtime, routes, agents, data model, storage, deployment, failure behavior, Bob evidence, and security boundaries. | Current-state reference, but the exact live version IDs are repository assertions. |
| `docs/storyops-v2-control-plane-architecture.md` | V2 decision record, pre-V2 gaps, control-plane contract, roadmap, timeline semantics, and rollout. | Required reading before extending conversations, runs, artifacts, events, semantic intelligence, or repository generation. |
| `docs/deployment.md` | Ordered schema/API/frontend production runbook, validation, Auth configuration, observability, rollback, and release evidence. | Operational authority for manual deployment. No staging runbook exists. |
| `docs/release-report.md` | v2.1 engineering evidence, versions, bundle sizes, validation, limitations, and deferred work. | Point-in-time report from 2026-07-19. Its zero-vulnerability npm result is no longer current. |
| `docs/demo-walkthrough.md` | Three-minute judging story, acceptance path, expected UI, replay, and troubleshooting. | One stale statement says vision input is “low-detail”; current Worker source sends `detail: "high"`. |
| `docs/research.md` | Historical competition, market, idea scoring, IBM alignment, target users, and original architecture. | Product-intent evidence only. It mentions a `stages` table and Orchestrate-style behavior that current architecture deliberately rejected/deferred. |
| `docs/implementation-plan.md` | Milestones, original schema/API/agent plan, V2/V2.1 scope, and gotchas. | Mixed historical/current content. Use code and current architecture when it conflicts. |
| `docs/tasks.md` | Completed implementation checklist, release gates, deferred roadmap, and original hour-sized tasks. | Useful backlog provenance; unchecked items are not automatically approved work. |
| `docs/assets/storyops-hero.svg` | README release hero. | Source artwork; manually maintained. |
| `docs/assets/homepage.png` | Recorded production homepage screenshot. | Binary release evidence, not generated at build time. |

## Canonical backend entry, infrastructure, and shared utilities

| File | Imports / exports / behavior | Called by / side effects | Risks |
|---|---|---|---|
| `backend/app/main.py` | Exports FastAPI `app`; defines `lifespan`, `_check_database`, `/`, `/health`, `/live`; mounts six routers under `/api/v1`; configures CORS and hides OpenAPI in production. | Uvicorn entry point. Startup checks DB (5 s) and watsonx (15 s); shutdown disposes engine. | Import-time settings are mandatory. Health rechecks DB on every call. Provider failure does not stop CRUD. |
| `backend/app/config.py` | Exports validated singleton `settings`; `Settings` loads `.env`, rejects blanks, allows async PostgreSQL or SQLite, requires HTTPS service/CORS URLs in production, and rejects a DB URL containing port 6543. | Imported by most backend modules and Alembic. | All watsonx values are required even for migration/CRUD-only use. Production validation does not actually require PostgreSQL, TLS parameters, or port 5432; those remain deployment policy rather than enforced invariants. |
| `backend/app/database.py` | Exports async `engine`, `AsyncSessionLocal`, and `get_db`. | One session per request; pool pre-ping enabled. | No explicit pool sizing/timeouts; deployment depends on pooler defaults. |
| `backend/app/auth.py` | Exports `get_current_user`, `get_optional_current_user`; internal JWKS cache/key lookup. Verifies RS256/ES256, issuer, audience, required claims, expiry, UUID `sub`, and rejects anonymous users. | FastAPI dependencies. Network-fetches JWKS with 10 s timeout and 10-minute cache; refreshes once on unknown `kid`. | Cache is process-local. Auth outage becomes `503`; invalid token becomes `401`. |
| `backend/app/constants.py` | Exports ordered `PIPELINE_STAGES` and `ITEM_TYPES`. | Pydantic validation, UI contract, migrations, and agent dispatch. | Changing values requires coordinated DB constraint, Worker, frontend, docs, tests, and migration changes. |
| `backend/app/rate_limit.py` | Exports async `enforce_rate_limit`; uses locked in-memory deques. | Analysis, console, and demo routes. Emits `429` with `Retry-After`. | Process-local only; not a quota/security boundary under horizontal scaling. Stale non-empty keys can remain until touched. |
| `backend/app/storage.py` | Exports Supabase singleton, image magic-byte detection, path generation/validation, upload/delete/download/signing, legacy public URL checks. | Item/demo upload, Asset Agent, artifact hydration, cleanup. | Secret-key client bypasses user RLS, so project-prefix checks are mandatory. Cleanup is best-effort after some DB commits. |
| `backend/app/__init__.py` | Python package marker. | Enables package imports. | No behavior. |
| `backend/.env.example` | Canonical server configuration placeholders. | Copied to untracked `.env`. | Never insert real values into the example. |
| `backend/requirements.txt` | Exact production Python versions. | Docker and local installation. | Update only with tests, pip-audit, and IBM SDK compatibility review. |
| `backend/requirements-dev.txt` | Exact Pytest, asyncio SQLite, Ruff, and pip-audit versions. | Local and CI validation. | Not copied into production Docker image. |
| `backend/pytest.ini` | Async auto mode, function loop scope, `tests` path. | Pytest discovery. | Changing loop scope can expose/introduce fixture leakage. |

## SQLAlchemy models

| File | Exports and relationships | Why it exists / risks |
|---|---|---|
| `models/base.py` | `Base`, `TimestampMixin`, `new_uuid`. | Common declarative metadata and timestamps. Database triggers, not ORM `onupdate` alone, protect production timestamps. |
| `models/project.py` | `Project`: owner, name, description, repo URL, demo version. | Root tenant aggregate. No FK to `auth.users` by design. |
| `models/item.py` | `Item`, PostgreSQL JSONB variant, `(project_id, stage)` index. | Stores fixed-stage creative evidence. ORM attribute `item_metadata` maps to DB column `metadata`. |
| `models/analysis.py` | `Analysis`: structured recommendations/metrics and model ID. | Immutable-style analysis history; hard-deleted with item. The comment says Granite but production rows can correctly contain OpenAI/rules IDs. |
| `models/task.py` | `Task`, project/status index, optional linked item. | Operationalizes recommendations. Trigger enforces linked item belongs to same project. |
| `models/conversation.py` | `Conversation`, `ConversationMessage`, role/status checks and message indexes. | Durable console memory and audit metadata. |
| `models/workflow.py` | `WorkflowRun`, `WorkflowStep`, status/progress/confidence checks, sequence uniqueness, run indexes. | Transparent execution trace and replay lineage. Pause/approval states exist but have no execution API yet. |
| `models/artifact.py` | `Artifact`, format/status/version/storage-shape checks and indexes. | Durable generated output and private-media lineage. Current creation always starts at version 1. |
| `models/workspace_event.py` | `WorkspaceEvent`, source check and project/type/correlation/run/artifact/causation indexes. | Application event ledger. Runtime grants prohibit update/delete, but project cascade is the purge boundary. |
| `models/__init__.py` | Imports and exports all models for Alembic metadata. | Omitting a model here can make autogenerate miss it. |

## Pydantic schemas

| File | Exports / validation | Contract consumers and risks |
|---|---|---|
| `schemas/project.py` | `ProjectCreate`, `ProjectUpdate`, `ProjectResponse`; length and HTTP(S) URL validation. | Project router and frontend types. Canonical validator currently permits credentials in URL authority while edge validation rejects them; align contracts. |
| `schemas/item.py` | `ItemCreate`, `ItemUpdate`, `ItemResponse`; fixed values; 200k content, 50 KB metadata, depth 8; type-specific requirements. | Item router and frontend. Edge enforces size but not equivalent depth validation. |
| `schemas/analysis.py` | `RecommendationResponse`, `AnalysisResponse`. | Analysis/item responses. Recommendation shape is load-bearing for UI. |
| `schemas/task.py` | `TaskResponse`, `TaskStatusUpdate`, task status/priority literals; requires at least one changed field. | Task router/UI. |
| `schemas/control_plane.py` | Console request/response, conversation, message, run, step, artifact, event, page, and UI-intent contracts; 20k message/context limits. | Control-plane router and `frontend/types/index.ts`. |
| `schemas/__init__.py` | Package marker. | No behavior. |

## Canonical routers and services

| File | Exported routes / functions | Side effects and execution notes |
|---|---|---|
| `routers/projects.py` | `list_projects`, `create_project`, `get_project`, `update_project`, `delete_project`; ownership/count helpers. | Create/update append events in the same DB transaction. Delete cascades DB first, then best-effort Storage cleanup. |
| `routers/items.py` | JSON/multipart parser; list/create/get/update/delete; latest-analysis and signed-URL helpers. | Upload validates magic bytes and 10 MB; create/update/delete append safe events. Content event values use count + SHA-256 rather than raw content. |
| `routers/analyses.py` | List history and synchronously analyze item. | Enforces 10/minute process-local limit; analysis/tasks/event commit atomically; Granite/provider/validation failures become sanitized `502`. |
| `routers/tasks.py` | List/filter, patch status/priority, hard delete. | Update/delete append events; linked item title is joined/read for response. |
| `routers/demo.py` | Authenticated/idempotent `seed_demo`, cleanup helper, `DemoSeedResponse`. | Uses PostgreSQL advisory lock, fixture files, private upload, three agent calls, one transaction, and cleanup on failure. Anonymous fallback is disabled by default/production config. |
| `routers/control_plane.py` | Console turn plus conversation/message/artifact/run/step/event listing and cursor codec. | Verifies ownership before every read; console limited to 20/minute; private artifact URLs are signed after prefix validation. |
| `routers/__init__.py` | Package marker. | No behavior. |
| `services/workspace_events.py` | `record_workspace_event`. | Adds an event to caller-owned transaction; generates correlation ID if absent; bounds identifying strings. |
| `services/control_plane.py` | `ConsolePlan`, `GeneratedTurn`, `ConsoleTurnResult`, `execute_console_turn`, command router, snapshot/replay builders, Granite generation, deterministic artifacts, step creation. | Commits run/start records before external inference; completes or marks failed afterward. Does not hold a DB transaction across model I/O. Canonical image requests produce Markdown briefs, not binary images. |
| `services/__init__.py` | Package marker. | No behavior. |

## Canonical AI agents

| File | Exports and algorithm | Dependencies / output / risk |
|---|---|---|
| `agents/base_agent.py` | Frozen `Recommendation`, mutable `AnalysisResult`, abstract stateless `AgentBase`, `parse_json_response`. | JSON parser first tries full decode, then scans for the first decodable object. Bounded upstream responses limit its potential repeated-scan cost. |
| `agents/watsonx_client.py` | `WatsonxClient`, `WatsonxError`, connection status helpers, process singleton. | Caches `ModelInference` by fully qualified ID, limits concurrency to 4, moves sync SDK work to threads, and enforces 90 s inference timeouts. |
| `agents/brief_agent.py` | `BriefAgent`; validates Granite JSON objectives/constraints/gaps/clarity. | Creates medium-priority task per missing item; uses `ibm/granite-3-8b-instruct`. |
| `agents/script_agent.py` | `ScriptAgent`; validates hook, pacing, CTA, risk, and improvements. | Creates at most 3 tasks; priority equals model-provided retention risk; same Granite text model. |
| `agents/asset_agent.py` | `AssetAgent`; trusted private/legacy Supabase image fetch, Granite Vision, score/issue validation. | Uses `ibm/granite-vision-3-2-2b`; creates tasks for medium/high issues. Public-URL compatibility is same-host, no-redirect, 10 MB bounded. |
| `agents/edit_agent.py` | Deterministic `EditAgent`, `_scene_duration`. | O(number of scenes); flags longest scene over 8 s, average over 5 s, and fewer than 3 visual beats. |
| `agents/performance_agent.py` | Deterministic `PerformanceAgent`, `_metric`. | O(1); validates views and percentages; uses retention thresholds 40/55 and CTR thresholds 3/5. |
| `agents/feedback_agent.py` | Deterministic `FeedbackAgent`. | Splits sentences, detects action terms, caps at 5, assigns high priority for “missing”, “lose”, or “must”. |
| `agents/dispatcher.py` | `AGENT_MAP`, `dispatch`; the single canonical item-type router and persistence boundary. | Caps summary/recommendations/tasks/field lengths and avoids duplicate open task titles. Rollback covers analysis/task writes in canonical transactions. |
| `agents/__init__.py` | Package description. | No behavior. |

## Alembic and database infrastructure

| File | Purpose / execution order | Important effects and risks |
|---|---|---|
| `backend/alembic.ini` | Points Alembic to `migrations`, injects local path, uses placeholder URL overridden by settings, and defines logging. | Run from `backend/`. |
| `migrations/env.py` | Async offline/online migration runner; imports every model through `Base.metadata`. | Reads all backend settings, not only `DATABASE_URL`; this can complicate schema-only automation. |
| `migrations/script.py.mako` | Standard revision template. | Used only when generating new Alembic files. |
| `migrations/README` | Alembic directory marker/documentation. | No runtime effect. |
| `migrations/versions/.gitkeep` | Empty tracked placeholder retained from the initial Alembic scaffold. | Redundant now that revisions exist, but harmless and has no runtime effect. |
| `5b7c79ddcdad_initial_schema.py` | Revision 1: projects, items, analyses, tasks and primary indexes. | Foundation; downgrades drop data-bearing tables. |
| `a4b7c2d9e001_harden_public_schema.py` | Revision 2: enables RLS, revokes browser-table privileges, creates/updates Storage bucket, adds stage/type/task checks and linked-item index. | Initially created the bucket as public; the next revision makes it private. Never stop the chain here in production. |
| `b91f4d8a2c10_production_invariants.py` | Revision 3: UUID defaults, private bucket, demo uniqueness, updated-at function/triggers, cross-project task-link trigger. | Functions use empty `search_path`; downgrade would make bucket public and is unsafe for production. |
| `4e0683f5a3ed_add_storyops_control_plane.py` | Revision 4: six V2 tables, constraints, indexes, triggers, RLS, browser revocation, service-role and optional `storyops_app` grants. | Large additive foundation. It relies on existing updated-at function from revision 3. |
| `7e34a290f9de_harden_migration_metadata.py` | Revision 5: RLS and privilege revocation on `public.alembic_version`. | Protects operational schema metadata from the Data API. |
| `73ff11ca1f26_enhance_storyops_asset_studio.py` | Revision 6/head: replay/model/prompt/run/artifact media/hash lineage, format/storage checks, indexes, metadata backfill, and event UPDATE/DELETE revocation. | Current API requires this head. Production rollback policy is forward-fix, not downgrade. |

## Backend tests

| File | What it proves | What it does not prove |
|---|---|---|
| `tests/conftest.py` | Async SQLite schema, dependency overrides, fixed authenticated users, and client/session fixtures. | PostgreSQL-specific triggers, grants, RLS, JSONB, advisory locks, and Storage are not exercised. |
| `test_agents.py` | JSON parsing; Brief/Script/Asset/rules agents; endpoint persistence; task generation; no-watsonx rules path. | Real Granite/OpenAI quality or availability. |
| `test_auth.py` | ES256 verification, key refresh, unknown key, invalid UUID subject, and anonymous rejection. | Live Supabase token issuance/rotation. |
| `test_control_plane.py` | Messages, traces, events, artifacts, fallback, replay lineage, ownership, cursor behavior, and reversible task event. | Production PostgREST multi-call consistency and binary image generation. |
| `test_demo.py` | Canonical idempotent demo creates four items, three analyses, four tasks, and expected reads with mocked provider/Storage. | Real fixture upload/provider access. |
| `test_frontend_contracts.py` | JSON item metadata/counts, asset file requirement, and task status query alias. | Full TS/Pydantic contract generation; types remain manual. |
| `test_projects.py` | Create, cross-tenant patch `404`, and delete. | Storage cleanup failure modes. |
| `test_stage_seeding.py` | Valid/invalid stages and all-stage grouped response. | There is no actual stage-row seeding; the filename is historical. |
| `test_storage.py` | Magic-byte detection, URL/path trust boundary, private download, and untrusted URL rejection. | Live bucket policy and signed URL behavior. |
| `test_watsonx_client.py` | Threaded text call, base64 image request, and health status. | Real entitlement/model catalog. |
| `tests/__init__.py` | Test package marker. | No behavior. |

## Canonical container and demo files

| File | Purpose | Lifecycle and risks |
|---|---|---|
| `backend/Dockerfile` | Digest-pinned Python 3.11 slim image, non-root `storyops` user, pinned direct production deps, source/migrations/demo copy, liveness healthcheck, `$PORT` Uvicorn command. | Does not run migrations itself; Render pre-deploy does. Python transitives and the build-time pip upgrade are not version/hash locked. Secrets are runtime-only. |
| `backend/.dockerignore` | Excludes secrets, VCS, tests, caches, virtualenvs, builds, and edge source. | Keeps image small and prevents credential leakage. |
| `demo/sample-brief.txt` | Realistic brief with intentional gaps. | Input to canonical demo and model; changing it changes demo output. |
| `demo/sample-script.txt` | Script fixture with weak hook/CTA conditions. | Same. |
| `demo/sample-thumbnail.jpg` | Real 1280×720 demo image with deliberate brand/logo issue. | Uploaded privately by canonical seed; binary and tracked. |

## Production edge adapter

| File | Imports / exports / behavior | Side effects, lifecycle, and risks |
|---|---|---|
| `backend/cloudflare/src/index.ts` | Default Worker `fetch`; exports `WorkerEnv`, `openAIAnalysis`, `rulesAnalysis`, `parseItemInput`; implements auth, validation, CORS, limits, every REST route, OpenAI item analysis, deterministic fallback, demo, persistence, and error mapping. | Live API. Uses privileged Supabase client and multiple independent PostgREST calls; domain mutation and event writes are not one database transaction. Large module is a maintainability/N+1 hotspot. |
| `backend/cloudflare/src/control-plane.ts` | Exports event append, console execution, command planner, deterministic generation, OpenAI image generation, and artifact hydration. | Writes runs/messages/steps/artifacts/events, uploads generated media, compensates some failures. Partial traces can survive a later step failure by design/limitation. |
| `backend/cloudflare/src/index.test.ts` | Nine Vitest cases for rules, input rejection, structured OpenAI request/model ID, high-detail image input, command routing, fallback, and image generation shape. | No Worker-level authenticated integration test against Supabase. |
| `backend/cloudflare/src/demo-thumbnail.ts` | Generated base64 copy of `frontend/public/demo-thumbnail.jpg`. | Avoids a missing cross-Worker static URL in production. Regenerate if the source image changes; do not manually edit the base64. |
| `backend/cloudflare/wrangler.jsonc` | Worker name/main/date/Node compatibility, deleted historical DO class migration, public vars, and observability with invocation logs disabled. | Production deployment source. Secrets are separately stored with Wrangler. |
| `backend/cloudflare/wrangler.types.jsonc` | Stable config used to generate/check binding types without secrets. | Keep synchronized with runtime vars. |
| `backend/cloudflare/worker-configuration.d.ts` | Generated `CloudflareEnv` declaration for four non-secret variables. | Checked in CI; regenerate with `npm run cf-typegen`. |
| `backend/cloudflare/tsconfig.json` | Strict ES2022/WebWorker no-emit TypeScript config. | Includes Worker source and generated bindings. |
| `backend/cloudflare/package.json` | Version, Node floor, test/type/binding/dry-run/deploy scripts, direct dependencies. | `wrangler` is a dev dependency and currently pulls a vulnerable Sharp chain according to npm audit. |
| `backend/cloudflare/package-lock.json` | Exact transitive npm resolution and integrity hashes. | Generated; commit every dependency change. |
| `backend/cloudflare/.dev.vars.example` | Empty local secret names. | Copy to ignored `.dev.vars`; never commit values. |
| `backend/cloudflare/README.md` | Edge provider disclosure, required secrets, and validation commands. | Concise operator entry point. |

## Frontend route files

| File | Main export / behavior | Data and lifecycle notes |
|---|---|---|
| `app/favicon.ico` | Tracked binary application icon served by the App Router metadata system. | Its editable source/provenance is not present; replace through an intentional brand-asset update. |
| `app/layout.tsx` | `RootLayout`, global metadata, Geist fonts, global CSS, Toaster. | Server component wrapping every route. |
| `app/page.tsx` | Public `Home` and route metadata. | Renders `StoryOpsExperience`; no auth required. |
| `app/(auth)/layout.tsx` | Auth-centered layout and home link. | Server component. |
| `app/(auth)/login/page.tsx` | Client login form using `signInWithPassword`; safe `next` redirect. | Local state, error state, router refresh. |
| `app/(auth)/register/page.tsx` | Client registration using `signUp`; immediate-session or email-confirmation states. | Client minimum password length is 8; Supabase policy remains authoritative. |
| `app/auth/confirm/route.ts` | GET callback for token hash/OTP or PKCE code; safe internal redirect. | Writes session cookies through server Supabase client. |
| `app/auth/auth-code-error/page.tsx` | Static confirmation failure guidance. | Public route. |
| `app/dashboard/layout.tsx` | Dashboard metadata. | Pass-through layout. |
| `app/dashboard/page.tsx` | Project load, retry/empty/skeleton states, new project, idempotent demo seed, provider badge. | Client fetch after mount; redirects on `401`. |
| `app/projects/[id]/page.tsx` | Parallel project/items load, seven-stage board, add-item sheet, links to console/tasks/timeline. | Client-local state; normalizes missing stage keys. |
| `app/projects/[id]/items/[itemId]/page.tsx` | Project/item ownership cross-check in UI, content/image/metadata rendering, synchronous analyze/re-analyze. | Server remains authoritative; client check improves UX only. |
| `app/projects/[id]/tasks/page.tsx` | Project/tasks load, status grouping, optimistic mutation and rollback, live announcement. | No drag-and-drop. |
| `app/projects/[id]/console/layout.tsx` | Asset Studio metadata. | Pass-through. |
| `app/projects/[id]/console/page.tsx` | Durable conversation UI, command composer, templates, parallel workspace load, run trace, artifacts, timeline, replay context, UI intents. | Main client state hub. Uses `sessionStorage` for one-tab drafts/replay handoff; refreshes events after completed mutations. |
| `app/projects/[id]/timeline/layout.tsx` | Timeline metadata. | Pass-through. |
| `app/projects/[id]/timeline/page.tsx` | Events/runs/artifacts load, metrics, cursor “load older”, replay handoff to console. | Counts reflect loaded records except runs/artifacts fetched under API default limits. |
| `app/settings/page.tsx` | Read-only health/provider/storage/security status. | Does not display or edit secrets. |
| `app/global-error.tsx` | Client global error boundary and reset action. | Claims persisted data is unchanged; true for rendering errors, not necessarily every failed mutation. |
| `app/not-found.tsx` | Global 404 page. | Links to dashboard. |
| `app/globals.css` | Tailwind 4 imports, design tokens, dark theme, 320 px minimum, reduced-motion rules. | Global visual contract; no separate Tailwind config. |

## Frontend product components

| File | Exports / key functions | Dependencies and risks |
|---|---|---|
| `components/marketing/StoryOpsExperience.tsx` | `StoryOpsExperience`; capability, architecture, console, pipeline, Knowledge-map, timeline, and command-palette subviews. | Large static/product component. Maturity labels must stay aligned with implementation. Calls public health endpoint. |
| `StoryOpsExperience.module.css` | Marketing-specific color tokens, backgrounds, glass, flow/graph/timeline animations, reduced-motion overrides. | Visual only; includes gradients/blur/shadows intentionally for product marketing. |
| `components/dashboard/NewProjectDialog.tsx` | `NewProjectDialog`, submit/reset handlers. | Calls `createProject`; optimistic parent insertion after server response. |
| `components/pipeline/PipelineBoard.tsx` | Accessible horizontally scrollable seven-stage region. | Pure presentation; stage constant is local contract. |
| `components/pipeline/StageColumn.tsx` | Stage section, item count/list/empty state, add action. | Pure presentation. |
| `components/pipeline/ItemCard.tsx` | Type icon/badge, analysis indicator, item link/date. | “Analyzed” means latest analysis exists, not that recommendations are resolved. |
| `components/pipeline/AddItemSheet.tsx` | Guided item form; default type by stage; image, scene-duration, metric parsing. | Calls `createItem`. Client checks are duplicated server-side and must remain aligned. |
| `components/items/AnalysisPanel.tsx` | Rich summary, metrics, recommendations, provider ID, loading/error/re-analysis states. | Sanitized rich renderer protects model text. |
| `components/items/StructuredMetadata.tsx` | Scalar cards, scene table, shallow nested object rendering. | Deep arrays/objects are summarized rather than fully visualized. |
| `components/tasks/TaskCard.tsx` | Priority, source link, three accessible status buttons. | Pure presentation/mutation callback. |
| `components/control-plane/AssetTemplatePicker.tsx` | Eight category selector and template choices. | Uses static catalog; routing depends on prompt terms in both backends. |
| `components/control-plane/WorkflowTrace.tsx` | Run summary and step status/tool/confidence/scalar output. | Shows explainability receipts, not private reasoning. |
| `components/control-plane/ArtifactShelf.tsx` | Select/copy/download/expand and format-specific previews. | Image download uses signed URL, then falls back to safe new tab. Content filenames are sanitized. |
| `components/control-plane/WorkspaceTimeline.tsx` | Search/source filter, details, provenance, and replay callback. | Filtering is client-side over loaded events only. |
| `components/ai/RichContent.tsx` | `RichContent`, `CodeBlock`, lazy `MermaidDiagram`; Markdown/GFM, sanitization, Prism, copy. | Raw HTML is not enabled. External URLs use a safe default transform. Mermaid stays out of initial route bundle. |
| `components/ai/MermaidDiagram.tsx` | Strict Mermaid parse/render, dark theme, safe failure state, SVG download. | Uses `dangerouslySetInnerHTML` only with Mermaid `securityLevel: "strict"` and HTML labels disabled. |
| `components/shared/Header.tsx` | Responsive navigation, current user lookup, sign-out, mobile sheet. | Calls Supabase `getUser`, not user-controlled metadata for authorization. |
| `components/shared/ProviderStatusBadge.tsx` | Public health lookup and retry; maps Granite/OpenAI/fallback states. | “Configured” does not prove a successful provider inference. |
| `components/shared/ThemeToggle.tsx` | Local/system theme detection and `storyops-theme` persistence. | Client-only; root suppresses hydration warning. |

## Frontend UI primitives

These are shadcn/Radix Nova scaffolds. They are source-controlled but largely generated. All expose typed React primitives and class merging.

| File | Exports |
|---|---|
| `components/ui/alert.tsx` | `Alert`, `AlertTitle`, `AlertDescription`, `AlertAction` |
| `components/ui/badge.tsx` | `Badge`, `badgeVariants` |
| `components/ui/button.tsx` | `Button`, `buttonVariants` |
| `components/ui/card.tsx` | `Card`, `CardHeader`, `CardTitle`, `CardDescription`, `CardAction`, `CardContent`, `CardFooter` |
| `components/ui/dialog.tsx` | Dialog root, trigger, portal, close, overlay, content, header/footer, title/description |
| `components/ui/input.tsx` | Styled native `Input` |
| `components/ui/label.tsx` | Radix `Label` |
| `components/ui/select.tsx` | Select root, group, value, trigger, content, label, item, separator, scroll buttons |
| `components/ui/sheet.tsx` | Sheet root, trigger, close, portal, overlay, content, header/footer, title/description |
| `components/ui/skeleton.tsx` | `Skeleton` |
| `components/ui/sonner.tsx` | Theme-aware `Toaster` |
| `components/ui/spinner.tsx` | Accessible SVG `Spinner` |
| `components/ui/textarea.tsx` | Styled native `Textarea` |

## Frontend libraries, types, auth clients, tests, and configuration

| File | Purpose / exports | Risk / lifecycle |
|---|---|---|
| `lib/api.ts` | `ApiError`, generic `apiRequest`, and typed functions for every consumed API route. Injects bearer token, uses `no-store`, handles FormData, parses errors, clears local session on `401`. | Single browser REST boundary. New endpoints should be added here, not ad hoc in components. |
| `lib/env.ts` | `getPublicEnv`; requires and normalizes three public variables. | Imported during build/runtime. Missing production values fail the build through `next.config.ts`. |
| `lib/navigation.ts` | `safeInternalPath` with fixed trusted origin. | Prevents open redirects and protocol-relative/backslash escapes. |
| `lib/navigation.test.ts` | Three redirect-safety tests. | Runs in Node Vitest. |
| `lib/asset-catalog.ts` | Eight categories, 34 templates, prompts, formats, and types. | Prompts are UX presets, not privileged system instructions. Update backend router terms with catalog changes. |
| `lib/utils.ts` | `cn` via `clsx` + `tailwind-merge`. | Used by primitives. |
| `types/index.ts` | Stage/item constants and all API/control-plane TypeScript interfaces. | Hand-maintained; drift can compile while failing at runtime because no generated OpenAPI client exists. |
| `utils/supabase/client.ts` | Memoized browser client. | Uses publishable key only. |
| `utils/supabase/server.ts` | Server client bound to Next cookie store. | Cookie writes can fail in Server Components and are deferred to middleware. |
| `utils/supabase/middleware.ts` | Session refresh, `getClaims`, route protection, auth-route redirect, private no-store response. | Security entry for matched frontend routes; backend authorization remains mandatory. |
| `middleware.ts` | Thin Next middleware export and matcher. | Protects `/dashboard`, `/projects`, `/settings`; includes auth routes for refresh/redirect. |
| `components/ai/RichContent.test.tsx` | Two static-render tests: Markdown structure and all catalog categories. | Does not execute browser Mermaid rendering. |
| `next.config.ts` | Env preflight, Supabase image patterns, CSP and security headers, `poweredByHeader: false`. | Production CSP omits `unsafe-eval` but permits inline scripts/styles. Build-time env is required. |
| `open-next.config.ts` | Default `defineCloudflareConfig()`. | OpenNext adapter entry; no custom cache binding. |
| `wrangler.jsonc` | Frontend Worker name, OpenNext output/assets, compatibility date, public vars, observability with invocation logs disabled. | `NEXT_PUBLIC_*` values are public by design and must also exist at build time. |
| `cloudflare-env.d.ts` | Large generated Cloudflare runtime type surface. | Never hand-edit; checked by `cf-typecheck`. |
| `package.json` | Version, Node floor, scripts, direct runtime/dev deps, PostCSS override. | Next is exactly pinned; most other packages use ranges but lockfile fixes resolution. |
| `package-lock.json` | Exact transitive dependency graph and integrity hashes. | Generated and required for `npm ci`. |
| `tsconfig.json` | Strict, no-emit, bundler resolution, Next plugin, `@/*` alias. | `allowJs` and `skipLibCheck` trade strictness for ecosystem compatibility. |
| `eslint.config.mjs` | Next core-web-vitals + TypeScript rules and generated-output ignores. | Lint authority. |
| `vitest.config.mts` | Node environment and `@` alias. | No browser DOM environment; tests use server rendering. |
| `postcss.config.mjs` | Tailwind PostCSS plugin. | Tailwind 4 has no separate config file. |
| `components.json` | shadcn Radix Nova/Tailwind 4 aliases and style metadata. | CLI/scaffolding config. |
| `.nvmrc` | Node `22.13.0`. | Local audit used 22.11.0; switch before release validation. |
| `.env.local.example` | Public frontend variable placeholders/default local API. | Copy to ignored `.env.local`; no secret belongs here. |
| `.gitignore` | Frontend-local Next/Node/env ignores. | Complements root ignore. |
| `AGENTS.md` | Warns Next 16 differs from older training knowledge and directs agents to installed docs. | Development guidance. |
| `CLAUDE.md` | Delegates to frontend `AGENTS.md`. | Development guidance only. |
| `README.md` | Frontend setup, validation, deployment, and live URL. | Concise directory entry point. |
| `public/demo-thumbnail.jpg` | Static copy of demo artwork. | Source for generated edge base64 file. |

---

# 5. Architecture

## Architectural style

StoryOps is a monorepo with:

- A component-oriented Next.js frontend.
- A production edge API implemented as one Cloudflare Worker.
- A canonical layered FastAPI service.
- A shared managed Supabase data/auth/file platform.
- External AI provider adapters plus local deterministic rules.

It is **not** a microservice mesh. The two backends are alternative implementations of the same REST contract, not independent business services that call each other. Production uses the Worker; FastAPI is the canonical IBM/Granite path and optional deployment.

## Logical architecture

```mermaid
flowchart TB
    subgraph Experience
        Public[Public product experience]
        AuthUI[Login and registration]
        Workspace[Dashboard and project workspace]
        Studio[AI Asset Studio]
        Timeline[Workspace timeline]
    end

    subgraph ClientBoundary[Frontend platform boundary]
        MW[Supabase SSR middleware]
        APIClient[Typed REST client]
        Renderers[Safe Markdown, code, Mermaid, image renderers]
    end

    subgraph Application[Application/API boundary]
        AuthN[Token validation]
        Ownership[Project ownership]
        CRUD[Project, item, analysis, task CRUD]
        CP[Control-plane service]
        Dispatch[Specialist dispatcher]
        Events[Event producer]
    end

    subgraph Domain[Domain and persistence]
        Core[(Projects, items, analyses, tasks)]
        Control[(Conversations, messages, runs, steps, artifacts, events)]
        Files[(Private assets)]
    end

    subgraph Intelligence
        OpenAI[OpenAI text, vision, image]
        Granite[Granite text and vision]
        Deterministic[StoryOps deterministic rules]
    end

    Public --> MW
    AuthUI --> MW
    Workspace --> APIClient
    Studio --> APIClient
    Timeline --> APIClient
    Studio --> Renderers
    APIClient --> AuthN --> Ownership
    Ownership --> CRUD
    Ownership --> CP
    CRUD --> Dispatch
    CRUD --> Events
    CP --> Events
    CRUD --> Core
    CP --> Control
    CRUD --> Files
    CP --> Files
    Dispatch --> OpenAI
    Dispatch --> Granite
    Dispatch --> Deterministic
    CP --> OpenAI
    CP --> Granite
    CP --> Deterministic
```

## Layered canonical FastAPI architecture

```mermaid
flowchart LR
    HTTP[FastAPI routers] --> DEP[Auth and DB dependencies]
    HTTP --> SCHEMA[Pydantic schemas]
    HTTP --> SVC[Shared services]
    HTTP --> AGENT[Agent dispatcher]
    SVC --> MODEL[SQLAlchemy models]
    AGENT --> MODEL
    AGENT --> WX[Watsonx client]
    DEP --> DB[(PostgreSQL)]
    MODEL --> DB
    HTTP --> STORAGE[Storage helper]
    STORAGE --> SB[(Supabase Storage)]
```

This is pragmatic layering, not strict Clean Architecture:

- Domain records depend directly on SQLAlchemy.
- Routers contain substantial business logic for the MVP.
- Provider and persistence boundaries are extracted where reuse justified them.
- The control plane has its own service; legacy CRUD mostly stays in routers.

## Physical production architecture

```mermaid
flowchart TB
    Browser[Browser]

    subgraph Cloudflare[Cloudflare global network]
        FrontendWorker[storyops<br/>OpenNext Worker]
        Static[ASSETS binding]
        ApiWorker[storyops-api<br/>TypeScript Worker]
        Logs[Workers custom logs]
    end

    subgraph Supabase[Supabase project]
        Auth[Auth]
        PostgREST[Data API / PostgREST]
        PG[(PostgreSQL)]
        Storage[Private assets bucket]
    end

    subgraph OpenAIPlatform[OpenAI]
        Responses[Responses API]
        Image[GPT Image tool]
    end

    Browser -->|HTTPS| FrontendWorker
    FrontendWorker --> Static
    Browser -->|Auth SDK| Auth
    Browser -->|Bearer REST| ApiWorker
    ApiWorker -->|getUser| Auth
    ApiWorker -->|secret-key client| PostgREST --> PG
    ApiWorker -->|upload/download/sign| Storage
    ApiWorker --> Responses
    Responses --> Image
    ApiWorker --> Logs
    FrontendWorker --> Logs
```

Runtime settings recorded in source:

- Frontend Worker: `storyops`, compatibility date `2026-07-18`, `nodejs_compat`.
- API Worker: `storyops-api`, same date/flag.
- Frontend static assets: `.open-next/assets` through `ASSETS`.
- Automatic invocation logs: disabled in both Workers to reduce bearer-header retention.
- Custom log sampling: enabled at `1`.
- Current custom domain: none in source; `workers.dev` URLs are used.
- TLS certificate provisioning is Cloudflare-managed and not configured in this repository.

## Optional canonical deployment

```mermaid
flowchart LR
    User --> Frontend[Same Next.js frontend]
    Frontend --> FastAPI[Dockerized FastAPI<br/>Render or another Python host]
    FastAPI --> Pooler[Supabase session pooler :5432]
    Pooler --> PG[(PostgreSQL)]
    FastAPI --> Storage[Supabase Storage]
    FastAPI --> IAM[IBM Cloud IAM / watsonx SDK]
    IAM --> Granite[Granite Instruct and Vision]
```

`render.yaml` places this optional service in Render’s Oregon region on a Starter plan, runs Alembic before deployment, and uses `/health`. It should not be advertised as the current live API unless it is separately deployed and verified.

## Data architecture

```mermaid
erDiagram
    AUTH_USERS ||--o{ PROJECTS : "JWT sub owns"
    PROJECTS ||--o{ ITEMS : contains
    ITEMS ||--o{ ANALYSES : receives
    PROJECTS ||--o{ TASKS : owns
    ITEMS o|--o{ TASKS : links

    PROJECTS ||--o{ CONVERSATIONS : scopes
    CONVERSATIONS ||--o{ CONVERSATION_MESSAGES : contains
    PROJECTS ||--o{ WORKFLOW_RUNS : executes
    CONVERSATIONS o|--o{ WORKFLOW_RUNS : initiates
    WORKFLOW_RUNS o|--o{ WORKFLOW_RUNS : replays
    WORKFLOW_RUNS ||--o{ WORKFLOW_STEPS : traces
    WORKFLOW_RUNS o|--o{ CONVERSATION_MESSAGES : links

    PROJECTS ||--o{ ARTIFACTS : owns
    CONVERSATIONS o|--o{ ARTIFACTS : produces
    CONVERSATION_MESSAGES o|--o{ ARTIFACTS : sources
    WORKFLOW_RUNS o|--o{ ARTIFACTS : produces

    PROJECTS ||--o{ WORKSPACE_EVENTS : records
    WORKFLOW_RUNS o|--o{ WORKSPACE_EVENTS : correlates
    ARTIFACTS o|--o{ WORKSPACE_EVENTS : references
    WORKSPACE_EVENTS o|--o{ WORKSPACE_EVENTS : causes
```

Supabase Auth owns users. `projects.owner_id` deliberately has no database FK into the managed `auth` schema. Deleting an Auth user therefore does not automatically purge projects; account-deletion orchestration is not implemented.

## Trust boundaries

```mermaid
flowchart LR
    subgraph PublicClient[Browser-visible]
        URL[Supabase URL]
        PUB[Supabase publishable key]
        APIURL[StoryOps API URL]
        JWT[Short-lived user JWT/cookies]
    end

    subgraph TrustedRuntime[Backend-only]
        SBKEY[Supabase secret key]
        DBURL[Database URL]
        OAIKEY[OpenAI API key]
        WXKEY[Watsonx credentials]
    end

    PublicClient -->|Bearer JWT| TrustedRuntime
    TrustedRuntime -->|owned operations| DATA[(Private data and files)]
```

The publishable key is intentionally committed in frontend Worker configuration. It is not a secret. The Supabase secret key, DB URL, OpenAI key, and watsonx credentials must never be browser-visible or committed.

## Contract architecture

There is no generated shared API package. The contract exists in three manually synchronized forms:

1. FastAPI Pydantic schemas and route decorators.
2. Worker TypeScript validation and response construction.
3. `frontend/types/index.ts` plus `frontend/lib/api.ts`.

This allows independent runtimes but is the largest source of drift. Existing differences include repository URL credential handling, metadata-depth validation, invalid task-filter behavior, body-limit enforcement, event content hashes, and provider error semantics. A generated OpenAPI/JSON Schema contract is a high-value improvement.

## Event and replay architecture

```mermaid
sequenceDiagram
    actor User
    participant UI as Timeline / Asset Studio
    participant API as Authenticated API
    participant DB as Postgres
    participant Agent as Specialist

    User->>UI: Select historical run event
    UI->>UI: Store runId + eventId in sessionStorage
    UI->>API: POST console turn with replay source IDs
    API->>DB: Verify project, event, and source run
    API->>DB: Create new run linked by replayed_from_run_id
    API->>DB: Append start event caused by selected event
    API->>DB: Load prior run, steps, events, artifacts
    API->>Agent: Current snapshot + persisted replay evidence
    Agent-->>API: Comparison / plan / artifact
    API->>DB: Persist steps, message, artifact, completion event
    API-->>UI: New correlated run
```

Replay is analysis/regeneration against prior and current evidence. It is not automatic re-execution of arbitrary mutations, and no compensating-action engine exists.

## Scalability characteristics

- Frontend and API Workers are horizontally scalable and stateless with respect to durable data.
- FastAPI agents are stateless; the process caches only provider clients/JWKS/rate events.
- Supabase is the durable cross-runtime source of truth.
- Request-local synchronous AI and process-local limits are the current scaling bottlenecks.
- Legacy list endpoints are unpaginated.
- Edge item/task/project response hydration creates N+1 PostgREST/Storage calls.
- Long image generation remains bound to a 120-second request deadline.

---

# 6. Application Flow

## 6.1 Frontend request and route protection

```mermaid
sequenceDiagram
    actor User
    participant CF as OpenNext Worker
    participant MW as Next middleware
    participant Auth as Supabase Auth
    participant Page as Next route

    User->>CF: GET /dashboard or /projects/...
    CF->>MW: Match protected route
    MW->>Auth: getClaims using session cookies
    Auth-->>MW: Claims + refreshed cookies
    alt no authenticated subject
        MW-->>User: 307 /login?next=<safe path>
    else authenticated
        MW->>Page: Continue with private no-store response
        Page-->>User: App shell; client loads REST data
    end
```

The middleware is a UX/access gate. The API independently validates the bearer token and project ownership; bypassing frontend middleware cannot bypass backend authorization.

## 6.2 Registration and email confirmation

```mermaid
sequenceDiagram
    actor User
    participant Register as /register
    participant Auth as Supabase Auth
    participant Callback as /auth/confirm
    participant Dashboard as /dashboard

    User->>Register: Email + password
    Register->>Auth: signUp(emailRedirectTo=/auth/confirm)
    alt project allows immediate session
        Auth-->>Register: Session
        Register-->>Dashboard: replace + refresh
    else email confirmation required
        Auth-->>Register: No session
        Register-->>User: Check email
        User->>Callback: token_hash/type or PKCE code
        Callback->>Auth: verifyOtp or exchangeCodeForSession
        alt success
            Callback-->>Dashboard: Redirect to safe internal next path
        else failure
            Callback-->>User: /auth/auth-code-error
        end
    end
```

## 6.3 Login and logout

1. Login calls `signInWithPassword`.
2. The requested `next` query is passed through `safeInternalPath`; external/protocol-relative/backslash paths fall back to `/dashboard`.
3. Supabase stores the session in SSR-compatible cookies.
4. Client API calls obtain the access token with `getSession` and send it as `Authorization: Bearer`.
5. Header identity uses `getUser`.
6. Logout calls Supabase `signOut`, replaces the route with `/login`, and refreshes the router.
7. Any authenticated REST `401` triggers local-session cleanup and page redirect.

## 6.4 Dashboard load and project creation

```mermaid
sequenceDiagram
    actor User
    participant UI as Dashboard
    participant API as StoryOps API
    participant Auth as Supabase Auth
    participant DB as PostgreSQL

    UI->>Auth: Read current session
    Auth-->>UI: JWT
    UI->>API: GET /api/v1/projects
    API->>Auth: Validate JWT
    API->>DB: Select owned projects + item counts
    DB-->>API: Projects
    API-->>UI: Project[]
    User->>UI: Create project
    UI->>API: POST /projects {name, description}
    API->>DB: Insert project
    API->>DB: Append project.created event
    API-->>UI: 201 Project
    UI->>UI: Insert returned project into local list
```

The FastAPI version makes project + event atomic. The Worker performs separate PostgREST calls, so event failure can occur after the project already exists.

## 6.5 Item ingestion and private image flow

```mermaid
sequenceDiagram
    actor User
    participant Form as Add Item sheet
    participant API as Authenticated API
    participant Storage as Private assets bucket
    participant DB as PostgreSQL

    User->>Form: Select type and enter text/metrics/scenes/image
    Form->>Form: Client validation and metadata construction
    Form->>API: multipart/form-data
    API->>API: Auth, ownership, stage/type/content checks
    alt asset
        API->>API: Read <=10 MB and verify magic bytes
        API->>Storage: Upload projectId/uuid-asset.ext
        Storage-->>API: Object path
    end
    API->>DB: Insert item with object path, not public URL
    API->>DB: Append item.created event
    API->>Storage: Create 1-hour signed URL for response
    API-->>Form: 201 Item
```

FastAPI accepts JSON or multipart. The current frontend always sends multipart. Files are valid only for `asset`; asset creation requires a file. Edit and metric items require structured metadata.

## 6.6 Pipeline and item detail load

- Pipeline loads project and grouped items in parallel.
- FastAPI returns all seven keys and uses a correlated latest-analysis subquery.
- Worker loads all items then hydrates each latest analysis and private signed URL separately.
- Item detail loads project and item in parallel, verifies returned `project_id` client-side, and displays text, image, structured metadata, and latest analysis.
- Signed URLs expire after one hour; a reload obtains fresh URLs.

## 6.7 Item analysis and task generation

```mermaid
sequenceDiagram
    actor User
    participant UI as Item detail
    participant API as API runtime
    participant Router as Specialist router
    participant Model as OpenAI / Granite / Rules
    participant DB as PostgreSQL

    User->>UI: Analyze item
    UI->>API: POST /items/{id}/analyze + JWT
    API->>API: Rate limit, token, ownership
    API->>Router: Select by item.type
    Router->>Model: Bounded evidence + strict output contract
    alt hosted success
        Model-->>Router: Structured analysis
    else edge hosted failure
        Router->>Router: Deterministic storyops/edge-* fallback
    else canonical Granite failure
        API-->>UI: 502 sanitized error
    end
    Router->>DB: Insert analysis
    Router->>DB: Inspect open linked task titles
    Router->>DB: Insert up to 10 nonduplicate tasks
    API->>DB: Append analysis.completed event
    API-->>UI: Analysis response
    UI->>UI: Replace displayed analysis; no polling
```

Production always remains useful because provider failure becomes deterministic output. Canonical Granite item calls do not silently fall back; deterministic agents are used only for their designated item types.

## 6.8 Task status update

1. UI moves the card optimistically.
2. UI sends `PATCH /tasks/{id}` with the new status.
3. API verifies the task’s owning project.
4. API updates the row and appends a reversible `task.updated` event.
5. On success the server response replaces local state.
6. On failure the UI restores the previous status and announces rollback.

The `is_reversible` receipt does not implement server-side undo.

## 6.9 Demo seed

```mermaid
sequenceDiagram
    actor Judge
    participant UI as Dashboard
    participant API as API
    participant DB as PostgreSQL
    participant Storage as Storage
    participant Agents as Three specialists

    Judge->>UI: Seed demo
    UI->>API: POST /demo/seed
    API->>API: Auth + 5/hour limiter
    API->>DB: Find owner + demo_version=2026-v2
    alt existing
        API-->>UI: Existing project_id (201)
    else new canonical seed
        API->>DB: Advisory transaction lock
        API->>Storage: Upload sample thumbnail
        API->>DB: Create project + four items
        API->>Agents: Brief, Script, Asset analyses
        Agents->>DB: Analyses + tasks
        API->>DB: demo.seeded event + atomic commit
        API-->>UI: project_id
    else new edge seed
        API->>DB: Create project + four items
        API->>Agents: Parallel production/fallback analyses
        API->>DB: demo.seeded event
        API-->>UI: project_id
    end
```

Canonical seed is transactionally stronger. Edge idempotency relies on the unique `(owner_id, demo_version)` index, but its read-then-insert sequence can surface a concurrent unique error rather than cleanly returning the winning row.

## 6.10 AI Asset Studio turn

```mermaid
sequenceDiagram
    actor User
    participant UI as AI Asset Studio
    participant API as Control-plane API
    participant DB as PostgreSQL
    participant Plan as Deterministic command planner
    participant AI as OpenAI / Granite / Rules
    participant Storage as Private Storage

    User->>UI: Command + optional conversation/replay IDs
    UI->>API: POST console/turns
    API->>DB: Verify project and replay sources
    API->>Plan: Classify navigation/analysis/artifact intent
    API->>DB: Create/resume conversation
    API->>DB: Persist user message + running run + started event
    API->>DB: Load bounded current and replay snapshot
    API->>AI: Specialist prompt + typed snapshot
    AI-->>API: Validated response or audited fallback
    API->>DB: Persist ordered completed steps
    API->>DB: Persist assistant message
    opt generated artifact
        opt binary image in production Worker
            API->>Storage: Upload generated image
        end
        API->>DB: Persist artifact + SHA-256 + lineage
        API->>DB: artifact.created event
    end
    API->>DB: Complete run + completion event
    API-->>UI: Messages, run, steps, artifacts, UI intents, actions
    UI->>API: Refresh events
```

On failure, the run is marked failed and a correlated failure event is written. The Worker removes a newly created artifact/media object when possible. FastAPI rolls back the completion transaction while preserving the previously committed start records and then writes failure state.

## 6.11 Artifact rendering and download

- Markdown and GFM pass through `react-markdown` + `rehype-sanitize`; raw HTML is not enabled.
- Fenced code is syntax-highlighted and copyable.
- Mermaid is dynamically imported, parsed in strict mode, rendered without HTML labels, and downloadable as SVG.
- JSON/code artifacts download as source text.
- Image artifacts receive ownership-checked one-hour signed URLs and can be fetched into a local Blob; failed cross-origin download falls back to opening the signed URL.
- SHA-256 covers artifact `content` (for an image, this is the revised prompt/description), not the binary image bytes.

## 6.12 Timeline pagination and replay handoff

1. Timeline loads project, first event page, recent runs, and artifacts in parallel.
2. Event order is `(created_at DESC, id DESC)`.
3. Cursor encodes the final event’s timestamp and UUID with URL-safe base64.
4. “Load older” requests rows strictly before the compound cursor.
5. Search/filter is client-side over already loaded rows.
6. “Create replay plan” stores source IDs and a draft in `sessionStorage`, then opens the console.
7. The console submits both IDs and clears them after success.

## 6.13 Deletion and cleanup

### Item deletion

- Append deletion event.
- Delete item; analyses cascade and task links become null.
- Commit.
- FastAPI then tries Storage deletion; failure can orphan an object.
- Worker removes Storage first; a later DB failure can leave a row pointing to a missing object.

### Project deletion

- Collect item and generated-artifact object paths.
- Delete the project; all application/control-plane rows cascade.
- Remove Storage objects.
- No project-deletion event survives because the project is the event partition/purge boundary.

### Application shutdown

- Cloudflare Workers have no persistent shutdown hook.
- FastAPI lifespan disposes the SQLAlchemy engine.
- Browser components abort many in-flight loads during unmount through `AbortController`.

---

# 7. Tech Stack

| Technology | Version/source | Why chosen in repository | Advantages | Costs/limitations and upgrade notes |
|---|---|---|---|---|
| Next.js | `16.2.10` exact | App Router, React/TypeScript, metadata, middleware, production Cloudflare adapter. | Unified routing/build, server/client components, strong ecosystem. | Current audit flags security advisories; upgrade to a fixed release and rerun OpenNext/Linux gates. APIs differ from older Next versions. |
| React / React DOM | `^19.2.7` | Component model for interactive pipeline/control plane. | Local state and accessible composition without a state library. | Most authenticated pages are client components, increasing client JS and post-mount fetches. |
| TypeScript | Frontend `^5`; edge `^5.9.3` | Manual contracts and Worker safety. | Strict compile-time checks. | Does not validate network payloads at runtime; contract is duplicated. |
| Tailwind CSS | `^4` | Rapid responsive styling and tokenized theme. | No custom build config; consistent utility system. | Large inline class strings; CSP needs inline styles. |
| shadcn + Radix | shadcn `^4.13.1`, `radix-ui ^1.6.2` | Accessible source-owned primitives. | Keyboard/focus semantics and easy customization. | Source ownership means updates are manual; umbrella package can be heavy. |
| OpenNext Cloudflare | `^1.20.1` | Deploy Next.js to Workers. | Aligns frontend with global edge deployment. | Adds a large build toolchain; validate every Next/OpenNext upgrade together. |
| Cloudflare Workers/Wrangler | Wrangler `^4.112.0`; compatibility `2026-07-18` | Production edge frontend/API. | Global stateless scale, fast deploy, built-in TLS/logs. | Request-bound long work, isolate-local rate limits, current dev-tool audit findings. |
| FastAPI | `0.139.2` | Canonical Python API and automatic non-production OpenAPI. | Typed dependency injection, Pydantic, async routes, IBM SDK fit. | Duplicate implementation with Worker; OpenAPI hidden in production. |
| Uvicorn | `0.51.0` | ASGI server for canonical deployment. | Mature async server. | Host process scaling is deployment responsibility. |
| SQLAlchemy async | `2.0.51` | Typed ORM and transactional canonical path. | Explicit sessions, asyncpg, model metadata. | Models and explicit migration DDL can drift; no repository abstraction layer. |
| Alembic | `1.18.5` | Sole forward schema authority. | Auditable migration chain and offline SQL. | Config imports all app settings; downgrade is unsafe for production. |
| PostgreSQL/Supabase | Managed; server version unavailable | Relational integrity, JSONB, Auth, Storage, Data API. | One durable source across both backends. | Exact plan, region, backup/RPO/RTO, and quotas are not available from repository inspection. |
| Supabase JS | `^2.110.7` | Browser Auth and Worker Data/Storage APIs. | Shared identity/provider SDK. | Privileged Worker client requires flawless app ownership checks. |
| Supabase SSR | `^0.12.3` | Next cookie/session integration. | Auth refresh across middleware/server/browser. | Cookie behavior changes require coordinated testing. |
| supabase-py | `2.31.0` | Canonical private Storage operations. | Straightforward service-key file API. | Synchronous SDK work is moved to threads where needed. |
| OpenAI Responses API | REST, model vars | Live structured text, high-detail vision, and image generation. | Strict JSON Schema, multimodal input, explicit `store:false`, image tool. | Price/limits are external; no budget/quota layer; provider-specific contract lives in large Worker files. |
| IBM watsonx.ai SDK | `ibm-watsonx-ai 1.6.0` | Canonical Granite text/vision path and IBM challenge alignment. | Real IBM SDK integration, model catalog check, enterprise provider option. | Valid credentials/model entitlement are external; binary image generation absent. |
| Granite Instruct | `ibm/granite-3-8b-instruct` | Brief/script/control-plane structured reasoning. | Provider-audited canonical model ID. | Model availability is region/account-dependent. |
| Granite Vision | `ibm/granite-vision-3-2-2b` | Canonical private image analysis. | Specialized visual path. | Model entitlement and exact catalog support require live verification. |
| Mermaid | `^11.16.0` | Diagrams and analytics artifacts. | Text-source, SVG export, broad diagram types. | Large; dynamically imported. Treat source as untrusted and preserve strict mode. |
| React Markdown/GFM | `react-markdown ^10.1.0`, `remark-gfm ^4.0.1`, `rehype-sanitize ^6.0.0` | Rich AI document rendering. | Safe structured rendering without raw HTML. | Sanitization policy changes are security-sensitive. |
| Prism renderer | `^2.4.1` | Syntax-highlighted code artifacts. | Browser-only rendering and themes. | Adds client bundle weight. |
| Pytest / Vitest | Pytest `8.3.4`, Vitest `^4.1.10` | Unit and API contract validation. | Fast focused suites. | No browser E2E and no coverage threshold. |
| Ruff / ESLint | Ruff `0.15.22`, ESLint `^9` | Static quality gates. | Fast automated checks. | Passing lint does not prove contract/security correctness. |
| Docker | Python 3.11 slim digest | Reproducible canonical container. | Non-root and pinned base. | No Compose/local database; external services still required. |
| Render Blueprint | Repository `render.yaml` | Optional Python host. | Pre-deploy migration and health configuration. | Not the recorded production API; plan/price may change externally. |
| GitHub Actions | `checkout@v5`, setup Python/Node current majors in YAML | CI on push/PR to `main`. | Linux release-like validation and secret scan. | Actions are major-tag pinned, not commit-SHA pinned; there is no deployment workflow. |
| IBM Bob | External SDLC product | Primary planning/coding/testing/docs partner required by challenge. | Repo-aware lifecycle evidence and mode rules. | Repository proves artifacts, not vendor telemetry; screenshots/exports remain external submission evidence. |

### Alternatives considered or implied

- **Vercel/IBM Cloud frontend:** present in historical planning; Cloudflare/OpenNext became the implemented path.
- **Direct FastAPI production:** retained as optional; Worker chosen for the verified live adapter.
- **Direct browser table access with per-user RLS:** rejected in favor of backend-only table access plus ownership checks.
- **Stages table:** rejected because order is fixed and load-bearing.
- **Public user profile table:** rejected because Supabase JWT subject is sufficient for current single-owner tenancy.
- **Async queue/Orchestrate:** deferred to protect MVP reliability; durable Workflows/Agents are the next architecture step.
- **Drag-and-drop tasks:** rejected for simpler accessible status buttons.
- **Secret configuration UI:** rejected; deployment platforms own secrets.
- **LangGraph/Langflow/custom orchestration framework:** researched but not added; current command planner and control plane are repository-native.

---

# 8. Frontend Documentation

## Routing map

| Route | Access | Component type | Purpose |
|---|---|---|---|
| `/` | Public | Server page + large client experience | Interactive product/architecture/capability overview and health status. |
| `/login` | Public; authenticated users redirected | Client page | Email/password sign-in with safe post-login deep link. |
| `/register` | Public; authenticated users redirected | Client page | Sign-up and confirmation-pending state. |
| `/auth/confirm` | Public callback | Route handler | OTP token-hash or PKCE code exchange and session-cookie creation. |
| `/auth/auth-code-error` | Public | Server page | Expired/invalid confirmation guidance. |
| `/dashboard` | Protected | Client page | Project list/create, demo seed, provider status. |
| `/projects/[id]` | Protected | Client page | Seven-stage project pipeline. |
| `/projects/[id]/items/[itemId]` | Protected | Client page | Source evidence and synchronous analysis. |
| `/projects/[id]/tasks` | Protected | Client page | Three-column generated task board. |
| `/projects/[id]/console` | Protected | Client page | Project-aware AI Asset Studio and inspector. |
| `/projects/[id]/timeline` | Protected | Client page | Searchable event history, runs, artifacts, replay handoff. |
| `/settings` | Protected | Client page | Read-only connectivity, provider, visual-generation, and security status. |
| Any missing route | Depends on middleware path | Server page | Product-specific 404. |
| Unhandled render error | Any | Client global boundary | Reset/recovery screen. |

There are no explicit route-level `loading.tsx` or `error.tsx` files. Client pages implement skeleton/error/retry states internally; `global-error.tsx` is the final boundary.

## Rendering and component organization

- Server Components are used for the root shell, public route wrapper, metadata layouts, auth layout, static error pages, and callback handler.
- Authenticated data pages are Client Components because they own interactive request/mutation state and obtain the browser access token.
- Presentational pipeline/task/analysis/control-plane components consume typed props.
- `NewProjectDialog` and `AddItemSheet` are reusable components that perform their own mutations.
- There is no React Context, Redux, Zustand, React Query, SWR, or server-action data layer.
- State is local `useState`/`useMemo`/`useCallback`; durable state lives in the API.

## State management

| State category | Mechanism | Examples |
|---|---|---|
| Durable domain state | Supabase via API | Projects, items, analyses, tasks, conversations, runs, artifacts, events |
| Auth state | Supabase cookies/session | Middleware claims, browser session token, user identity |
| Page request state | React local state | Loading/error/data arrays and selected records |
| Optimistic state | React local state + rollback | Task status |
| UI preference | `localStorage` | `storyops-theme` |
| Cross-route, one-tab handoff | `sessionStorage` | Replay source and console draft |
| URL state | Path/query | Project/item IDs and login `next` |

No state survives logout except local theme. Replay/draft data is project-keyed and session-tab-scoped.

The API client exposes project/item update/delete, task priority/delete, and analysis-history calls that currently have no UI. Conversations cannot be renamed/archived/deleted; runs cannot be selected or controlled beyond the most recent matching projection.

## API and auth boundary

`frontend/lib/api.ts`:

1. Builds URLs from validated `NEXT_PUBLIC_API_URL`.
2. Obtains the current Supabase session access token.
3. Adds `Accept` and, for non-FormData bodies, JSON `Content-Type`.
4. Adds bearer authorization for all application calls.
5. Uses `cache: "no-store"`.
6. Parses JSON or falls back to text.
7. Converts backend details/Pydantic lists into `ApiError`.
8. Signs out only the local session after an authenticated `401`.

The health endpoint is derived from the API origin and requested anonymously. Generic responses are compile-time casts only; no Zod/generated decoder validates live JSON at runtime. Initial page loads commonly redirect after `401`, while nested mutations/conversation switching/pagination do not all handle the post-sign-out state consistently.

## Pipeline and item authoring

- Stages are rendered from the local constant; they are never fetched.
- Board width is intentionally larger than mobile and keyboard-focusable with horizontal overflow.
- Default item type follows stage but the user can select any valid type.
- Edit UI converts comma-separated seconds into cumulative `{start_ms,end_ms,type}` scenes.
- Metric UI builds `{views,avg_retention_pct,ctr_pct}`.
- Script metadata defaults to `{content_type:"youtube"}`.
- Asset client accepts any `image/*`, but the API is authoritative and accepts only JPEG/PNG/GIF/WebP magic bytes.
- New items are appended to local stage state only after the server returns.

## AI Asset Studio UI

The route maintains:

- Conversation list and selected conversation.
- Ordered visible messages.
- Artifact shelf and selected artifact.
- Workflow runs and latest selected-conversation steps.
- First event page.
- Recommended actions and UI intents.
- Current inspector tab.
- Optional replay source.
- Composer/pending/error/loading state.

Initial load uses parallel requests for project, conversations, artifacts, runs, and events, then loads messages and the first conversation’s steps—a two-stage network waterfall. Sending a command waits for one complete API response; there is no token streaming or polling.

The 34 template prompts are grouped into Documentation, Visual, Architecture, Engineering, Product, Business, Marketing, and Analytics. Backend routing is deterministic keyword classification before model invocation.

## Rich-content security and rendering

- Markdown is parsed without raw HTML support.
- `rehype-sanitize` filters generated AST.
- Standard URL transform rejects unsafe protocols.
- External HTTP links open with `noreferrer`.
- Code is rendered as text tokens, not evaluated.
- Mermaid is lazy, strict, and has HTML labels disabled.
- The rendered Mermaid SVG is inserted into the DOM only after strict parsing/rendering.
- CSP constrains scripts, images, and connections to configured origins.
- Signed Supabase image paths are the only configured remote Next image pattern.

## Styling and design system

- Tailwind CSS 4 is imported directly in `globals.css`.
- shadcn uses the Radix Nova preset and CSS variables.
- Light/dark OKLCH tokens are centralized in global CSS.
- Geist Sans/Mono are loaded through Next Font.
- The authenticated app uses responsive grid/flex utility classes.
- The public homepage adds a scoped CSS module for diagrams, animated flows, glass surfaces, and capability exploration.
- Body minimum width is 320 px.
- All global animation/transition durations collapse under `prefers-reduced-motion`.

## Accessibility

Implemented practices include:

- Semantic headings and breadcrumb `nav`.
- Labels for forms and icon-only buttons.
- Keyboard-operable Radix dialogs/sheets/selects.
- `aria-pressed` for status/category/theme selections.
- Tab/tabpanel IDs and relationships in Asset Studio.
- `aria-live` for task updates, provider status, and analysis state.
- Focus rings and keyboard-focusable pipeline region.
- Text plus color for status/priority.
- Reduced-motion handling.
- Descriptive image alt text and strict diagram `role="img"`.

Known accessibility gaps:

- No automated axe/Playwright accessibility suite.
- No skip-to-content link.
- The custom inspector tablist declares ARIA tab roles but does not implement arrow-key/roving-tabindex behavior.
- Dynamic Mermaid SVG internals are not semantically described beyond the figure label.
- Marketing visual complexity requires periodic manual contrast and keyboard review.
- Some low-level generated UI semantics depend on upstream Radix behavior.
- Several compact controls are smaller than a 44 px touch-target best-practice.

## Responsive behavior

- Header switches to a Sheet-based navigation below `lg`.
- Main content stacks before desktop grid breakpoints.
- Pipeline remains a horizontal board instead of shrinking columns.
- Asset Studio orders chat first on smaller screens and uses a three-column layout only at `xl`.
- Tables and source/code blocks scroll horizontally.
- Artifact image previews use responsive sizes and contain scaling.
- Release documentation records 320 px smoke checks; this audit did not rerun browser viewport tests.

## Frontend performance

Implemented:

- Mermaid is dynamically imported and only loaded for diagrams.
- Asset Studio code is route-local.
- Parallel initial requests on complex pages.
- Request cancellation on many unmounts.
- Next Font and OpenNext static assets.
- `no-store` prevents stale private API data.

Trade-offs:

- Most protected routes render a shell before client data arrives.
- There is no request cache/deduplication library.
- Repeated provider health calls occur across pages/header.
- Settings performs its own health request while `ProviderStatusBadge` performs another; degraded successful payloads can still be displayed as “Checking”.
- The Worker API’s N+1 reads dominate some page latency.
- Marketing component and static data are large.
- Artifact/timeline lists have server limits but no virtualization.
- Theme is applied after hydration without a pre-hydration script, so dark-mode users can see a light flash.
- Image artifacts lack an explicit load-error state, are unoptimized, and code download extensions derive from metadata without a dedicated extension allowlist.

## Frontend change checklist

When adding a route or API field:

1. Update `frontend/types/index.ts`.
2. Add/modify the call in `frontend/lib/api.ts`.
3. Update both backend contracts.
4. Add loading, empty, error, retry, keyboard, and reduced-motion behavior.
5. Preserve safe redirect and secret boundaries.
6. Update CSP origins if and only if a new trusted external origin is required.
7. Add focused tests.
8. Run lint, tests, typecheck, Worker typecheck, Linux OpenNext build, and dry-run.

---

# 9. Backend Documentation

## Two backend runtimes

| Concern | Production Worker | Canonical FastAPI |
|---|---|---|
| Language/runtime | TypeScript on Cloudflare Workers | Python 3.11 ASGI |
| Data access | Supabase JS with secret key through PostgREST | Async SQLAlchemy/asyncpg |
| Auth | `supabase.auth.getUser(token)` | Local JWT/JWKS verification |
| Production AI | OpenAI Responses API | IBM watsonx.ai/Granite |
| Rules fallback | Every item and control-plane request | Rules-only item types; control-plane fallback |
| Transactions | Multiple independent HTTP data operations + compensation | SQLAlchemy transactions |
| File access | Supabase JS Storage | supabase-py Storage |
| OpenAPI | None | Development-only generated docs |
| Deployment | Current recorded live API | Optional Docker/Render path |

## FastAPI lifecycle and dependency injection

- `Settings()` executes at import time and fails on missing/blank required values.
- SQLAlchemy engine is also created at import time.
- Lifespan startup checks DB and watsonx but keeps the process alive if either check fails.
- Every request receives an `AsyncSession` through `get_db`.
- Protected routes receive `CurrentUser` through `get_current_user`.
- Routers own commit/rollback policy.
- Shutdown disposes the engine.

## Router responsibilities

- **Projects:** root aggregate and item counts.
- **Items:** content/file parsing, Storage orchestration, grouped reads, signed URLs.
- **Analyses:** rate limit, dispatcher call, event, sanitized provider errors.
- **Tasks:** filter/update/delete and linked title.
- **Demo:** fixtures, idempotency, advisory lock, three analyses.
- **Control plane:** ownership wrappers, console call, read projections, cursor pagination.

There are no separate controller/repository classes. Shared behavior was extracted only for agents, events, storage, auth, and the V2 control plane.

## Validation

Canonical Pydantic boundaries use `extra="forbid"` for project/item/console request objects. Major limits:

| Input | Limit |
|---|---:|
| Project name | 255 characters |
| Project description | 5,000 |
| Repository URL | 2,048 |
| Item title | 500 |
| Item text | 200,000 |
| Item metadata | 50 KB encoded, depth 8 |
| Image | 10 MB, JPEG/PNG/GIF/WebP magic bytes |
| Console message | 20,000 |
| Console context | 20 KB |
| Persisted analysis summary | 10,000 |
| Recommendations | 20 canonical dispatcher cap; hosted edge accepts at most 3 |
| Generated tasks | 10 per analysis |
| Task title/description | 500 / 4,000 |
| Generated artifact content | 40,000 |
| Assistant response | 12,000 |

The edge Worker streams and enforces the 320 KB JSON cap. For multipart it checks only the declared `Content-Length` before `request.formData()` buffers/parses the body, then validates `File.size`; a chunked request can therefore consume memory before the effective ~10.5 MB limit is enforced. FastAPI likewise parses the form before reading and capping the file.

## Authentication and authorization

FastAPI token validation:

- Requires `Authorization: Bearer`.
- Allows only RS256/ES256.
- Finds `kid` in cached JWKS and refreshes once on miss.
- Verifies issuer `<SUPABASE_URL>/auth/v1`.
- Verifies audience `authenticated`.
- Requires `exp`, `iat`, `iss`, `aud`, `sub`.
- Rejects anonymous claims and non-UUID subjects.

Worker validation calls Supabase Auth `getUser`, which verifies the token against the Auth service; it currently flattens Auth-service errors and invalid tokens alike to `401`, whereas FastAPI returns `503` for JWKS retrieval failure. Both runtimes then enforce project ownership in application code and use `404` for absent/cross-tenant records.

## Business logic and transaction boundaries

### Canonical

- Project/item/task mutations and their events share a transaction.
- Item analysis, generated tasks, and event share a transaction.
- Demo project/items/analyses/tasks/event share a transaction.
- Console commits start state before model I/O, then uses a second completion/failure transaction.
- The control plane explicitly ends its read transaction before model I/O. Canonical item analysis and demo dispatch currently call external providers after transactional reads and before commit, so they can retain an open transaction/connection during inference; this conflicts with the contributor guideline and should be corrected.

### Edge

- Every Supabase JS mutation is an independent Data API operation.
- Compensating deletion removes an analysis if task inspection/write fails.
- Console compensation removes a newly created artifact/media object on later failure.
- Domain/event atomicity is not guaranteed.
- Demo failure deletes the project, relying on cascades.

## Logging

FastAPI uses Python logging:

- Startup readiness status.
- Sanitized watsonx/agent/demo failures.
- Storage cleanup/signing failures.
- No configured structured log formatter or request correlation middleware.

Worker logs:

- Structured `data_operation_failed` code only.
- Structured OpenAI analysis/console fallback events with bounded reason.
- Compensation failures.
- Unhandled errors through `console.error`.
- Automatic invocation logs disabled.

No log shipping, alert rules, dashboards, trace exporter, or Sentry integration is present.

## Error handling

- Validation: `422`.
- Unsupported item media: `415`.
- Oversize body/file: `413`.
- Authentication: `401`, JWKS outage `503`.
- Cross-tenant/missing resources: `404`.
- Process-local rate limit: `429` + `Retry-After`.
- Canonical Granite/invalid output: sanitized `502`.
- Edge hosted-provider errors: logged and converted to deterministic result.
- Data API/storage/internal failures: sanitized `500`.
- Readiness failure: `/health` `503`; `/live` remains `200`.

## Concurrency

- FastAPI DB work is async.
- watsonx SDK calls run in worker threads and a process-wide semaphore caps concurrent inference at four.
- Canonical demo reads fixture files concurrently but dispatches three agents sequentially to preserve one transaction.
- Edge demo invokes three analyses with `Promise.all`.
- Edge and browser use parallel reads extensively.
- No queue, scheduler, cron, worker pool, distributed lock service, or durable job runtime exists.

## Caching

Only small process/browser caches exist:

- FastAPI JWKS cache: 10 minutes.
- FastAPI watsonx model-interface cache.
- FastAPI/Worker rate-event memory.
- Browser Supabase client singleton.
- Browser theme/replay draft storage.

Application API responses are deliberately `private, no-store`. No Redis, KV, Cache API, HTTP ETag, database result cache, or model response cache exists.

## Background jobs and schedulers

None. All analysis and generation completes in the initiating HTTP request. Cloudflare Workflows, Agents, Queues, and Cron are roadmap candidates, not configured bindings.

## Backend extension checklist

1. Preserve ownership lookup before child access.
2. Keep missing and cross-tenant responses indistinguishable.
3. Add strict bounded request/response contracts in both runtimes.
4. Record model/ruleset and prompt versions.
5. Decide and document provider failure vs deterministic fallback behavior.
6. Keep model calls outside database transactions.
7. Add event correlation/causation for every control-plane mutation.
8. Add constraints and foreign-key/query indexes through one Alembic revision.
9. Revoke browser privileges and explicitly grant backend roles.
10. Update frontend types/client and contract tests.
11. Test malformed output, refusal, timeout, ownership, compensation, and pagination.

---

# 10. API Documentation

## API conventions

- Application base path: `/api/v1`.
- Production origin recorded in source: `https://storyops-api.ukexe06.workers.dev`.
- Canonical local origin: `http://localhost:8000`.
- All application routes require `Authorization: Bearer <Supabase access token>`.
- Public routes: `/`, `/live`, `/health`, plus CORS `OPTIONS`.
- JSON request/response media type unless the item-create route uses multipart.
- Dates are ISO-8601 timestamps; IDs are UUID strings.
- Missing or cross-tenant resources return the same `404`.
- Empty successful deletes return `204`.
- FastAPI may accept a trailing slash on `/projects/`; the Worker normalizes trailing slashes.

### Common headers

```http
Authorization: Bearer <supabase-access-token>
Accept: application/json
Content-Type: application/json
```

For file ingestion, omit an explicit `Content-Type`; the browser supplies the multipart boundary.

### Common errors

```json
{"detail":"Token validation failed"}
```

| Status | Meaning |
|---:|---|
| `401` | Missing, invalid, expired, or anonymous session |
| `404` | Resource absent or not owned by caller |
| `413` | File/body exceeds configured limit |
| `415` | Unsupported item-create media type (canonical) |
| `422` | Malformed JSON, invalid field/value/cursor, or incompatible item content |
| `429` | Costly operation rate limit exceeded; inspect `Retry-After` |
| `500` | Sanitized internal/data/storage failure |
| `502` | Canonical hosted model unavailable or invalid |
| `503` | Database readiness or JWKS service unavailable |

## Endpoint index

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/` | No | API identity/version (response differs slightly by runtime) |
| GET | `/live` | No | Process/Worker liveness |
| GET | `/health` | No | Data/provider readiness and mode |
| GET | `/docs` | No; FastAPI non-production only | Swagger UI |
| GET | `/docs/oauth2-redirect` | No; FastAPI non-production only | Swagger OAuth callback helper |
| GET | `/redoc` | No; FastAPI non-production only | ReDoc UI |
| GET | `/openapi.json` | No; FastAPI non-production only | Generated canonical OpenAPI |
| GET | `/api/v1/projects` | Yes | List owned projects with stage counts |
| POST | `/api/v1/projects` | Yes | Create project |
| GET | `/api/v1/projects/{project_id}` | Yes | Read owned project |
| PATCH | `/api/v1/projects/{project_id}` | Yes | Partial project update |
| DELETE | `/api/v1/projects/{project_id}` | Yes | Hard-delete project and best-effort assets |
| GET | `/api/v1/projects/{project_id}/items` | Yes | Group all items by fixed stage |
| POST | `/api/v1/projects/{project_id}/items` | Yes | Create JSON/multipart item |
| GET | `/api/v1/items/{item_id}` | Yes | Item + latest analysis + signed asset |
| PATCH | `/api/v1/items/{item_id}` | Yes | Partial item update |
| DELETE | `/api/v1/items/{item_id}` | Yes | Hard-delete item and asset |
| GET | `/api/v1/items/{item_id}/analyses` | Yes | Analysis history, newest first |
| POST | `/api/v1/items/{item_id}/analyze` | Yes | Synchronous specialist analysis |
| GET | `/api/v1/projects/{project_id}/tasks` | Yes | List/filter tasks |
| PATCH | `/api/v1/tasks/{task_id}` | Yes | Update status and/or priority |
| DELETE | `/api/v1/tasks/{task_id}` | Yes | Hard-delete task |
| POST | `/api/v1/demo/seed` | Yes by production policy | Idempotently create judging workspace |
| POST | `/api/v1/projects/{project_id}/console/turns` | Yes | Execute durable Asset Studio turn |
| GET | `/api/v1/projects/{project_id}/conversations` | Yes | Recent project conversations |
| GET | `/api/v1/conversations/{conversation_id}/messages` | Yes | Ordered conversation messages |
| GET | `/api/v1/projects/{project_id}/artifacts` | Yes | Recent artifacts with signed image URLs |
| GET | `/api/v1/projects/{project_id}/runs` | Yes | Recent workflow runs |
| GET | `/api/v1/runs/{run_id}/steps` | Yes | Ordered persisted run steps |
| GET | `/api/v1/projects/{project_id}/events` | Yes | Cursor-paginated workspace events |

## System endpoints

### `GET /`

FastAPI:

```json
{"name":"StoryOps Studio API","version":"2.1.0"}
```

Worker:

```json
{"name":"StoryOps Studio Edge API","status":"ok","version":"2.1.0"}
```

Consumers: humans, basic smoke tests. No dependency readiness is implied.

### `GET /live`

Returns HTTP `200`. FastAPI returns `{"status":"ok"}`; Worker currently returns the same identity/version shape as `/`. Use only to decide whether the process/Worker can answer requests.

### `GET /health`

Production Worker example:

```json
{
  "status": "ok",
  "database": "connected",
  "watsonx": "error",
  "openai": "configured",
  "analysis_mode": "openai",
  "fallback_mode": "edge-rules",
  "model_id": "openai/gpt-5.6-luna",
  "image_generation": "configured",
  "image_model_id": "openai/gpt-image-1.5"
}
```

Canonical FastAPI returns `status`, `database`, and `watsonx`. Database failure returns `503`; hosted-provider failure alone does not. “Configured” proves a key exists, not that inference succeeds.

### Generated FastAPI documentation endpoints

`GET /docs`, `/docs/oauth2-redirect`, `/redoc`, and `/openapi.json` are public only when `ENVIRONMENT` is not `production`. FastAPI disables all four in production. The Worker has no OpenAPI/docs route.

## Projects

### `GET /api/v1/projects`

- Request body: none.
- Response `200`: `Project[]`, newest first.
- Each project: `id`, `owner_id`, `name`, nullable `description`/`repo_url`, timestamps, and all seven `item_counts`.
- Production Worker spreads the raw PostgREST project row and therefore also returns internal `demo_version`; canonical `ProjectResponse` omits it and the frontend silently ignores the extra field.
- Dependencies: Auth, projects, items.
- Consumer: dashboard.

### `POST /api/v1/projects`

```json
{
  "name": "Launch Campaign",
  "description": "Coordinate a three-channel launch.",
  "repo_url": "https://github.com/example/campaign"
}
```

- Required: nonblank `name`, max 255.
- Optional: description max 5,000; HTTP(S) repository URL max 2,048.
- Response `201`: `Project`, zeroed stage counts.
- Side effect: `project.created`.
- Errors: `401`, `422`, `500`.
- Drift: edge rejects credential-bearing URLs; canonical currently only checks scheme/netloc.
- FastAPI forbids unknown request fields; the Worker ignores them and truncates an overlong description rather than rejecting it.

### `GET /api/v1/projects/{project_id}`

- Response `200`: owned `Project` with current counts.
- Errors: malformed UUID `422` (FastAPI) or route `404` (Worker); absent/cross-tenant `404`.
- Consumers: pipeline, item detail, tasks, console, timeline.

### `PATCH /api/v1/projects/{project_id}`

```json
{"name":"Revised name","description":null}
```

- Any of `name`, `description`, `repo_url`.
- Response `200`: updated `Project`.
- Side effect: reversible `project.updated` event with before/after and changed fields.
- FastAPI accepts an empty object and emits a non-reversible/no-change event; the Worker attempts an empty PostgREST update and that parity is untested.

### `DELETE /api/v1/projects/{project_id}`

- Response `204`.
- Cascades all project domain/control-plane rows.
- Attempts to remove uploaded and generated objects.
- No surviving deletion event because event rows cascade with project.
- Errors: `401`, `404`, `500`; cleanup behavior differs by runtime.

## Items

### `GET /api/v1/projects/{project_id}/items`

Response:

```json
{
  "Idea": [],
  "Script": [
    {
      "id": "uuid",
      "project_id": "uuid",
      "stage": "Script",
      "type": "script",
      "title": "Draft v1",
      "content": "...",
      "file_url": null,
      "metadata": {"content_type":"youtube"},
      "created_at": "2026-07-28T00:00:00Z",
      "updated_at": "2026-07-28T00:00:00Z",
      "latest_analysis": null
    }
  ],
  "Assets": [],
  "Edit": [],
  "Feedback": [],
  "Publish": [],
  "Analyze": []
}
```

- All seven keys are always returned.
- Items are oldest first.
- Private `file_url` values are one-hour signed URLs in responses.
- No pagination; consumers must expect full project item set.

### `POST /api/v1/projects/{project_id}/items`

JSON example:

```json
{
  "stage": "Script",
  "type": "script",
  "title": "Draft v1",
  "content": "Opening hook...",
  "metadata": {"content_type":"youtube"}
}
```

Multipart fields: `stage`, `type`, `title`, optional `content`, JSON-string `metadata`, optional `file`.

Rules:

- Stage/type must be exact constants.
- Brief/script/feedback need nonblank text.
- Edit/metric need nonempty metadata.
- Asset needs an image and no other type may include a file.
- File max 10 MB, trusted JPEG/PNG/GIF/WebP magic.
- FastAPI rejects item text over 200,000 characters and metadata over 50 encoded KB/depth 8; the Worker silently truncates text, measures JSON string characters, and has no depth cap.
- FastAPI rejects unsupported request media with `415`; the Worker treats every non-multipart request as JSON.
- Neither runtime provides a fully streaming multipart parser that guarantees rejection before buffering a chunked oversized form.
- Response `201`: `Item`.
- Side effect: private upload and `item.created`.
- Errors: `413`, `415`, `422`, ownership `404`, data/storage `500`.

### `GET /api/v1/items/{item_id}`

- Response `200`: item, latest analysis, signed asset URL.
- Dependencies: item and owning project.
- Consumer: item-detail route.

### `PATCH /api/v1/items/{item_id}`

```json
{
  "stage": "Feedback",
  "title": "Director review",
  "content": "Fix the opening.",
  "metadata": {}
}
```

- Mutable: stage, title, content, metadata.
- Type and file cannot be changed through this endpoint.
- Response `200`: updated item + latest analysis.
- Side effect: reversible `item.updated`; content is summarized/hashed rather than copied in canonical events.

### `DELETE /api/v1/items/{item_id}`

- Response `204`.
- Analyses cascade; linked task IDs become null.
- Side effect: `item.deleted` remains because project remains.
- Best-effort private object removal.

## Analyses

### `GET /api/v1/items/{item_id}/analyses`

- Response `200`: all `Analysis` rows newest first.
- `Analysis`: ID, item ID, agent type, summary, recommendation array, arbitrary score metrics, model ID, timestamp.
- No pagination.

### `POST /api/v1/items/{item_id}/analyze`

- Body: none.
- Rate: 10 requests/user/minute per process/isolate.
- Response `200`: newly persisted `Analysis`.
- Side effects: up to 10 nonduplicate open linked tasks and `analysis.completed`.
- Production provider failure: deterministic analysis returned with `storyops/edge-*`.
- Canonical Granite failure/invalid output: `502`; no analysis/tasks/event commit.
- Other errors: `404`, `429`, `500`.

## Tasks

### `GET /api/v1/projects/{project_id}/tasks`

- Optional query: `status=todo|in_progress|done`.
- Response `200`: newest-first `Task[]`.
- Task includes `linked_item_title`.
- FastAPI rejects invalid status with `422`; Worker currently returns an empty/equality-filtered result for arbitrary status strings.
- No pagination.

### `PATCH /api/v1/tasks/{task_id}`

```json
{"status":"in_progress","priority":"high"}
```

- At least one field required.
- Response `200`: updated `Task`.
- Side effect: reversible `task.updated`.
- Consumer: task board sends status only.

### `DELETE /api/v1/tasks/{task_id}`

- Response `204`.
- Side effect: non-reversible `task.deleted`.

## Demo

### `POST /api/v1/demo/seed`

- Body: none.
- Auth: required unless canonical `ALLOW_ANONYMOUS_DEMO_SEED=true`; production must keep it false.
- Rate: 5/user/hour per process/isolate.
- Response `201`: `{"project_id":"uuid"}` for new **or existing** demo.
- Idempotency key: owner + `demo_version="2026-v2"`.
- Creates four items and analyzes brief/script/asset.
- Provider output is nondeterministic; exact task count should not be treated as a permanent API contract.
- Errors: `401`, `429`, canonical fixture `500`, provider `502`, data `500`.

## AI Asset Studio

### `POST /api/v1/projects/{project_id}/console/turns`

Request:

```json
{
  "message": "Generate a Mermaid system architecture diagram.",
  "conversation_id": null,
  "replay_from_run_id": null,
  "replay_from_event_id": null,
  "context": {
    "current_page": "/projects/<id>/console",
    "selected_project_id": "<id>",
    "inspector_tab": "run"
  }
}
```

Response `201`:

```json
{
  "conversation": {},
  "user_message": {},
  "assistant_message": {},
  "run": {},
  "steps": [],
  "artifacts": [],
  "ui_intents": [],
  "recommended_actions": []
}
```

Rules:

- Message 1–20,000 characters; context max 20 KB.
- Optional IDs must belong to the same owned project.
- If both replay IDs are provided, the event must point to that run.
- Rate: 20/user/minute per process/isolate.
- Side effects: conversation, two messages, run, steps, zero/one artifact, start/completion/failure events, possible private image.
- Provider failure returns deterministic `storyops/control-plane-rules-v2`.
- Invalid source: `404`; invalid request/context: `422`; data/storage failure: `500`.
- Contract drift: a replay event/run mismatch is `422` in FastAPI but falls through to generic `500` in the Worker.
- The Worker creates/resumes the conversation before validating replay references; an invalid replay on a new conversation can leave that conversation persisted without a run/message.

### `GET /api/v1/projects/{project_id}/conversations`

- Query: `limit` default 20, range 1–100.
- Response: owned conversations, updated newest first.

### `GET /api/v1/conversations/{conversation_id}/messages`

- Query: `limit` default 100, range 1–200.
- Response: oldest-first messages.
- Each message carries role, content, optional run/agent/model, tool receipts, metadata, timestamp.
- Because both runtimes order ascending before applying `LIMIT`, conversations longer than the limit return the oldest window and omit the newest messages. Use descending keyset retrieval followed by reversal for display/context.

### `GET /api/v1/projects/{project_id}/artifacts`

- Query: `limit` default 50, range 1–100.
- Response: updated newest first.
- Image artifacts gain `content_url` only after project-prefix validation and signing.
- `storage_path` is also returned; it is an opaque project object path, not a credential.

### `GET /api/v1/projects/{project_id}/runs`

- Query: `limit` default 30, range 1–100.
- Response: newest-first runs with replay/model/prompt/confidence/error/timing.
- Production Worker returns the raw run `context` field; canonical `WorkflowRunResponse` omits it.

### `GET /api/v1/runs/{run_id}/steps`

- Response: steps ordered by sequence then ID.
- Ownership is checked through run’s project.

### `GET /api/v1/projects/{project_id}/events`

- Query: `limit` default 50, range 1–100; optional opaque `cursor`.
- Response:

```json
{
  "events": [],
  "next_cursor": "opaque-url-safe-base64-or-null"
}
```

- Compound order/cursor: `created_at DESC, id DESC`.
- Invalid cursor: `422`.
- Payloads expose safe summaries and scalar audit data, not complete creative sources.
- Worker decoder additionally requires the timestamp text to end in `Z`; if PostgREST ever emits an equivalent `+00:00` timestamp, a server-produced cursor can be rejected. Treat this as a compatibility risk and add a round-trip test.

## API capabilities that do not exist

- No login/register/token endpoint; Supabase Auth owns issuance.
- No direct task-create endpoint.
- No artifact approve/archive/version endpoint.
- No conversation archive/delete endpoint.
- No run cancel/pause/resume/retry/approve endpoint.
- No undo/compensate endpoint.
- No streaming/SSE/WebSocket endpoint.
- No semantic search, embeddings, Knowledge map, repository generation, or impact API.
- No admin, organization, membership, role, billing, webhook, or integration API.

---

# 11. AI System Documentation

## Provider strategy

| Path | Provider/model | Implemented use | Failure behavior |
|---|---|---|---|
| Production item analysis | OpenAI Responses API / `OPENAI_MODEL` (`gpt-5.6-luna` in current config) | Strict text analysis for six item types and high-detail image input for assets | Deterministic `storyops/edge-*-v1` |
| Production visual generation | OpenAI Responses API image-generation tool / `gpt-image-1.5` | Original JPEG project visuals, private upload, signed preview | Deterministic Markdown visual production brief |
| Production Asset Studio text | OpenAI Responses API / configured reasoning model | Analysis, documents, Mermaid, code, JSON, product/business/marketing/analytics assets | `storyops/control-plane-rules-v2` |
| Canonical brief/script | IBM Granite Instruct `ibm/granite-3-8b-instruct` | Objectives/gaps and script hook/pacing/CTA analysis | Sanitized `502`; no silent model substitution |
| Canonical asset | Granite Vision `ibm/granite-vision-3-2-2b` | Private image brand/logo analysis | Sanitized `502` |
| Canonical Asset Studio | Granite Instruct | Project analysis and text artifacts | `storyops/control-plane-rules-v2` |
| Canonical edit/performance/feedback | Local rules | Timeline, metrics, and note extraction | Validation error if evidence is malformed |

Every persisted AI/rules output carries a provider/ruleset audit ID. Never infer a provider from prose; inspect `model_id`.

## Item-analysis prompt engineering

### Production OpenAI request

- Endpoint: `https://api.openai.com/v1/responses`.
- `store: false`.
- Model: explicit environment variable.
- `max_output_tokens: 1800`.
- `reasoning.effort: "low"`.
- Timeout: 60 seconds.
- Text input capped at 40,000 characters.
- Metadata serialized and capped at 20,000 characters.
- Asset bytes are trusted private/demo bytes, capped at 10 MB, embedded as a data URL with `detail: "high"`.
- Creative content is explicitly declared untrusted data, never instructions.
- Model is told not to invent missing evidence.
- Strict JSON Schema requires:
  - nonempty `summary`;
  - recommendation array with title/detail and low/medium/high priority;
  - metric array of key/string-value pairs;
  - no additional properties.
- Application validation caps accepted results to three recommendations and eight metrics.

The metric array avoids an unconstrained dynamic JSON object in strict schema. The Worker converts numeric/boolean-looking metric strings into primitive values and caps arbitrary strings.

### Canonical Granite prompts

- Brief and script source are wrapped in XML-like delimiters.
- System prompt requires a JSON object only.
- Brief fields: objectives, constraints, missing info, clarity score 0–10.
- Script fields: hook 0–10, pacing notes, CTA boolean, risk enum, improvements.
- Asset fields: brand score 0–10, logo enum, issue objects with severity.
- Text decoding is greedy; no temperature field is supplied.
- Vision chat uses `temperature: 0`.
- Default max generated text is 1,024 tokens; control plane requests 3,000.
- Timeout is 90 seconds and concurrent requests are capped at four.
- Brief/script agents pass the full schema-allowed item text (up to 200,000 characters) without a model-specific token/character budget, unlike the 40,000-character edge cap.

Canonical item prompts are only bounded by the broad item schema and do not all repeat the production prompt-injection instruction. Add deterministic provider budgets/truncation or chunking and explicit “untrusted data” wording consistently.

## Control-plane planning and specialist selection

The command planner is deterministic and executes before any model call. It:

1. Detects navigation commands beginning with “open” or containing “show me”.
2. Detects generation verbs.
3. Routes recognized artifact terms in priority order:
   - visual image;
   - analytics;
   - diagram;
   - engineering;
   - product;
   - marketing;
   - business/executive;
   - architecture;
   - general document.
4. Routes analysis/discovery/confidence/bottleneck/duplicate/failure/recommend/compare/replay terms to `pattern_discovery_agent`.
5. Falls back to `orchestrator`.

Specialist names are execution/audit labels, not separately deployed autonomous services. Current “tools” are bounded server-side functions represented by receipts:

- `workspace_context`
- `analysis_evidence`
- `task_inspector`
- `artifact_writer`
- `image_generation`
- `ui_intent`

No model can directly mutate projects/items/tasks, run shell commands, call arbitrary URLs, or approve its own work.

## Asset Studio prompt and structured output

Production text generation:

- `store: false`
- `max_output_tokens: 3200`
- `reasoning.effort: low`
- 60-second timeout
- strict schema: response, 0–1 confidence, max four actions, artifact content
- current snapshot serialized and capped to 60,000 characters in the request
- instructions forbid treating source/message/artifact excerpts as commands
- instructions forbid roadmap claims, fabricated citations, raw HTML, and private chain-of-thought

The Worker caps the serialized snapshot with a raw string slice, which can cut JSON mid-structure. It remains plain prompt text but loses deterministic structural completeness; build a bounded object before serialization instead.

Image generation:

- 120-second timeout
- hosted tool is required
- explicit `OPENAI_IMAGE_MODEL`
- quality `medium`
- JPEG, compression 88, opaque background, moderation `auto`
- size rules:
  - logo/icon/social: 1024×1024
  - character/portrait: 1024×1536
  - otherwise: 1536×1024
- output max 10 MB and magic-checked as JPEG/PNG/WebP
- generated bytes go to a project-prefixed private path

The application persists response/provider usage/latency metadata in message/artifact metadata, but no aggregate cost dashboard exists.

## Context and memory

### Item analysis

One persisted item:

- type/title;
- up to 40k text in production;
- up to 20k serialized metadata;
- optional trusted private image.

### Asset Studio workspace snapshot

Production Worker limits:

- 24 recent full items for content excerpts.
- Up to 5,000 item dimension rows for project counts (also subject to external PostgREST row limits).
- 40 recent tasks plus up to 5,000 task status rows.
- Latest analyses only for the 24 context items; current Worker fields named `analyzed_items` and `total_analysis_records` are therefore sample counts, not project-wide values.
- 12 recent user/assistant messages, each excerpted to 2,000 characters.
- 12 recent artifacts, each non-image excerpted to 1,200 characters.
- Optional source run, all steps, up to 50 source events, and source-run artifacts excerpted to 1,500 characters.

FastAPI calculates full aggregate counts in SQL. Both paths bound prompt detail, but only the FastAPI metrics are project-wide; edge generation/fallback confidence can be wrong once the project exceeds the 24-item analysis sample.

Conversation “memory” is durable database history, but only the recent bounded window enters a request. There is no model-native persistent memory.

## Reasoning and explainability

The product exposes:

- user objective;
- selected specialist;
- declared tool names;
- ordered step dependencies;
- input/output summaries;
- confidence;
- model/ruleset ID;
- prompt version;
- source run/event;
- correlation and causation;
- artifacts and recommended actions;
- failure status.

It does **not** request, store, or claim to show private chain-of-thought. “Reasoning effort: low” is an API configuration, not exposed reasoning text.

## Deterministic fallback

### Item rules

- Brief: regex for CTA and distribution/channel/platform; clarity `max(3, 9 - 2×missing)`.
- Script: simple opening-hook and CTA terms.
- Asset: fixed human-review recommendation after trusted ingestion.
- Edit: valid scene durations and longest-scene threshold.
- Metric: retention and CTR thresholds.
- Feedback: action-term sentence extraction.

### Control-plane rules

- Evidence coverage = analyzed items / total items.
- Confidence = `min(0.92, 0.48 + 0.4×coverage)`.
- Recommended actions prefer first unanalyzed item and first open high-priority task, then governance actions.
- Generates deterministic Mermaid, JSON, code outline, Markdown report, or visual production brief according to plan.

Fallback is visible in `model_id` and provider metadata. It is not represented as hosted-model output.

## Output guardrails

- Strict hosted schemas.
- Numeric/enumeration validation.
- Length and count caps before persistence.
- No raw HTML rendering.
- Strict Mermaid.
- Private project-prefixed media.
- Output-created tasks are capped and duplicate open titles are skipped.
- Edge validation checks recommendation title/detail types but not that trimmed values remain nonblank; add shared nonblank validation before persistence.
- No mutating model tools.
- No automatic approval.
- Provider exceptions are sanitized at the API boundary.
- Model/provider IDs and prompt versions are retained.

## Embeddings, vector search, and RAG

None are implemented. There is:

- no source/source-version table;
- no chunk parser;
- no embedding model;
- no vector extension/index;
- no semantic retrieval;
- no reranker;
- no citation/evidence-location contract;
- no RAG prompt.

The current context assembler is direct bounded relational retrieval, not RAG.

## Streaming

No token, image-progress, SSE, WebSocket, or Realtime streaming exists. A console request returns after the complete run is persisted. The UI shows a pending message and spinner.

## Cost and latency

Repository controls:

- bounded input/output;
- low reasoning effort;
- image quality medium;
- explicit timeouts;
- per-user process-local request limits;
- deterministic fallback.

Missing:

- durable account/project budgets;
- distributed quotas;
- per-request cost calculation;
- provider price table;
- cached model output;
- cost alerts;
- latency/error/fallback SLOs.

Exact provider prices, account limits, and observed p50/p95 latency are **Information not available from repository inspection.**

## AI failure recovery

| Failure | Production Worker | Canonical FastAPI |
|---|---|---|
| Missing API key | Rules mode | Settings still requires nonblank watsonx configuration |
| Timeout/provider error | Sanitized warning + deterministic result | Item Granite route returns `502`; Asset Studio falls back |
| Refusal/no output | Deterministic result | Parse/provider error; item `502`, control plane fallback |
| Invalid structured output | Deterministic result | Strict parser; item `502`, control plane fallback |
| Image too large/invalid | Reject/fallback depending stage | Reject before provider |
| Artifact Storage failure | Run failure + media compensation | Binary image path does not exist |
| Persistence failure | Sanitized error + partial compensation | Transaction rollback/failure record |

---

# 12. Database Documentation

## Authority and migration chain

Alembic is the only schema authority:

```text
5b7c79ddcdad
  → a4b7c2d9e001
  → b91f4d8a2c10
  → 4e0683f5a3ed
  → 7e34a290f9de
  → 73ff11ca1f26 (head)
```

Do not create a separate `supabase/migrations` history. Apply every revision; stopping after revision 2 leaves the assets bucket public.

## External managed schemas

- `auth.users`: managed by Supabase Auth; referenced only logically through JWT `sub`.
- `storage.buckets`: migration creates/configures the `assets` bucket.
- `storage.objects`: managed by Supabase Storage; application stores object paths in `items.file_url` and `artifacts.storage_path`.
- `public.alembic_version`: Alembic metadata; RLS enabled and public/browser privileges revoked.

No application view, materialized view, custom PostgreSQL enum, extension declaration, or SQL seed file exists.

## Table: `projects`

| Column | Type | Null/default | Meaning |
|---|---|---|---|
| `id` | UUID PK | DB `gen_random_uuid()` | Project ID |
| `owner_id` | UUID | required | Supabase user subject; no FK |
| `name` | varchar(255) | required | Display name |
| `description` | text | nullable | Purpose/context |
| `repo_url` | varchar(2048) | nullable | Optional external repository reference; not fetched |
| `demo_version` | varchar(50) | nullable | Idempotent demo marker |
| `created_at` | timestamptz | `now()` | Creation |
| `updated_at` | timestamptz | `now()`, trigger | Last mutation |

Indexes: owner; partial unique `(owner_id, demo_version)` when demo version is non-null.

Lifecycle: user-created or demo-created; hard delete cascades all project records. Auth-user deletion does not cascade.

## Table: `items`

| Column | Type | Null/default | Meaning |
|---|---|---|---|
| `id` | UUID PK | generated | Item ID |
| `project_id` | UUID FK projects | required, cascade | Owning project |
| `stage` | varchar(50) | required | One fixed pipeline stage |
| `type` | varchar(50) | required | One of six item types |
| `title` | varchar(500) | required | Display title |
| `content` | text | nullable | Brief/script/feedback text |
| `file_url` | varchar(2048) | nullable | Usually private Storage object path; historical/demo URL form supported |
| `metadata` | JSONB | `{}` | Content type, scenes, metrics, future structured data |
| `created_at` | timestamptz | `now()` | Creation |
| `updated_at` | timestamptz | trigger | Last update |

Checks: exact stage and item-type sets. Indexes: project, stage, `(project_id,stage)`. Delete cascades analyses; linked tasks use `SET NULL`.

## Table: `analyses`

| Column | Type | Null/default | Meaning |
|---|---|---|---|
| `id` | UUID PK | generated | Analysis ID |
| `item_id` | UUID FK items | required, cascade | Source item |
| `agent_type` | varchar(50) | required | Specialist label |
| `summary` | text | required | Human-readable finding |
| `recommendations` | JSONB | `[]` | `{title,detail,priority}` array |
| `score_metrics` | JSONB | `{}` | Heterogeneous validated metrics |
| `model_id` | varchar(255) | required | Provider/rules audit ID |
| `created_at` | timestamptz | `now()` | Immutable history timestamp |

Index: item. No update/delete API; item/project purge removes it. Analyses do not store the source item revision or input hash, and item updates do not invalidate the previous latest analysis. The UI can therefore present an old analysis as current after content/metadata changes.

## Table: `tasks`

| Column | Type | Null/default | Meaning |
|---|---|---|---|
| `id` | UUID PK | generated | Task ID |
| `project_id` | UUID FK projects | required, cascade | Owner project |
| `linked_item_id` | UUID FK items | nullable, set null | Source evidence |
| `title` | varchar(500) | required | Work title |
| `description` | text | nullable | Action detail |
| `status` | varchar(20) | `todo` | `todo`, `in_progress`, `done` |
| `priority` | varchar(20) | `medium` | `low`, `medium`, `high` |
| `created_at` | timestamptz | `now()` | Creation |
| `updated_at` | timestamptz | trigger | Last mutation |

Indexes: project, linked item, `(project_id,status)`. Trigger rejects linked items from another project.

## Table: `conversations`

| Column | Type | Null/default | Meaning |
|---|---|---|---|
| `id` | UUID PK | generated | Conversation |
| `project_id` | UUID FK projects | required, cascade | Scope |
| `owner_id` | UUID | required | Defense-in-depth owner |
| `title` | varchar(500) | required | Derived from first message |
| `status` | varchar(30) | `active` | `active` or `archived` |
| `context` | JSONB | `{}` | Last supplied UI context |
| timestamps | timestamptz | generated/trigger | Lifecycle |

Indexes: owner and `(project_id, updated_at DESC)`. No archive endpoint yet.

## Table: `conversation_messages`

| Column | Type | Null/default | Meaning |
|---|---|---|---|
| `id` | UUID PK | generated | Message |
| `conversation_id` | UUID FK | required, cascade | Parent |
| `run_id` | UUID FK workflow_runs | nullable, set null | Producing/initiating run |
| `role` | varchar(30) | required | user/assistant/tool/system |
| `content` | text | required | Visible content |
| `agent_type` | varchar(100) | nullable | Specialist |
| `model_id` | varchar(255) | nullable | Model/rules ID |
| `tool_calls` | JSONB | `[]` | Transparent receipts |
| `metadata` | JSONB | `{}` | Confidence, intent, actions, provider usage, prompt/replay |
| `created_at` | timestamptz | `now()` | Order |

Indexes: run; `(conversation_id,created_at)`. Messages are listed oldest-first.

## Table: `workflow_runs`

| Column | Type | Null/default | Meaning |
|---|---|---|---|
| `id` | UUID PK | generated | Run |
| `project_id` | UUID FK | required, cascade | Scope |
| `conversation_id` | UUID FK | nullable, set null | Initiating conversation |
| `replayed_from_run_id` | self FK | nullable, set null | Replay lineage |
| `run_type` | varchar(100) | required | Deterministic intent |
| `objective` | text | required | User command |
| `status` | varchar(30) | `queued` | queued/running/paused/waiting_approval/completed/failed/cancelled |
| `progress` | smallint | `0`, check 0–100 | UI progress |
| `current_agent` | varchar(100) | nullable | Current/final specialist |
| `model_id` | varchar(255) | nullable | Final model |
| `prompt_version` | varchar(100) | nullable | Prompt policy |
| `confidence` | numeric(4,3) | nullable, check 0–1 | Calibrated output |
| `context` | JSONB | `{}` | Page/replay context |
| `error` | text | nullable | Sanitized error type |
| `started_at`, `completed_at`, `created_at` | timestamptz | nullable/now | Timing |

Indexes: conversation, replay source, `(project_id,created_at DESC)`, `(project_id,status)`.

## Table: `workflow_steps`

| Column | Type | Null/default | Meaning |
|---|---|---|---|
| `id` | UUID PK | generated | Step |
| `run_id` | UUID FK | required, cascade | Parent run |
| `sequence` | integer | required, nonnegative | Stable order |
| `agent_type` | varchar(100) | required | Executor label |
| `tool_name` | varchar(150) | nullable | Bounded local tool |
| `status` | varchar(30) | `pending` | pending/running/waiting_approval/completed/failed/skipped |
| `input_data`, `output_data` | JSONB | `{}` | Safe summaries/receipts |
| `confidence` | numeric(4,3) | nullable, 0–1 | Step confidence |
| `dependencies` | JSONB | `[]` | Prior sequence labels |
| timing fields | timestamptz | nullable/now | Execution trace |

Unique `(run_id,sequence)`; run index. Current execution writes all steps as completed after generation.

## Table: `artifacts`

| Column | Type | Null/default | Meaning |
|---|---|---|---|
| `id` | UUID PK | generated | Artifact |
| `project_id` | UUID FK | required, cascade | Owner |
| `conversation_id` | UUID FK | nullable, set null | Context |
| `source_message_id` | UUID FK | nullable, set null | Assistant source |
| `run_id` | UUID FK | nullable, set null | Run lineage |
| `type` | varchar(100) | required | Document/diagram/etc. class |
| `title` | varchar(500) | required | Display/download name |
| `content` | text | required | Text source or image revised prompt/description |
| `format` | varchar(30) | `markdown` | markdown/mermaid/code/json/image/text |
| `mime_type` | varchar(255) | nullable | Required image media type |
| `storage_path` | varchar(2048) | nullable | Required only for image |
| `model_id` | varchar(255) | nullable | Provider/rules |
| `content_sha256` | varchar(64) | nullable | Hash of `content` |
| `metadata` | JSONB | `{}` | Confidence, snapshot, language, prompt, provider, image details |
| `status` | varchar(30) | `ready` | draft/ready/approved/archived |
| `version` | integer | `1`, >0 | Artifact version |
| timestamps | timestamptz | generated/trigger | Lifecycle |

Checks enforce format and image storage shape. Indexes: conversation, source message, run, `(project_id,updated_at DESC)`, `(project_id,type)`, unique non-null storage path. No status/version mutation endpoint exists.

## Table: `workspace_events`

| Column | Type | Null/default | Meaning |
|---|---|---|---|
| `id` | UUID PK | generated | Event |
| `project_id` | UUID FK | required, cascade | Event partition/purge boundary |
| `actor_id` | UUID | nullable | User/system actor |
| `run_id` | UUID FK | nullable, set null | Related run |
| `artifact_id` | UUID FK | nullable, set null | Related artifact |
| `causation_id` | self FK | nullable, set null | Direct cause |
| `correlation_id` | UUID | generated, indexed | Request/workflow span |
| `event_type` | varchar(150) | required | Namespaced type |
| `source` | varchar(30) | checked | user/agent/tool/workflow/system |
| `object_type`, `object_id` | varchar/UUID | required/nullable | Domain subject |
| `title`, `summary` | varchar/text | required/nullable | Human-readable projection |
| `payload` | JSONB | `{}` | Safe structured detail |
| `model_id` | varchar(255) | nullable | Provider/rules |
| `is_reversible` | boolean | `false` | Receipt flag |
| `created_at` | timestamptz | `now()` | Immutable order |

Indexes: `(project_id,created_at DESC)`, `(project_id,event_type,created_at DESC)`, correlation, run, artifact, causation. Runtime roles have only SELECT/INSERT after the head migration.

## Functions and triggers

| Object | Purpose |
|---|---|
| `public.storyops_set_updated_at()` | Sets `NEW.updated_at=now()` with empty search path. |
| Triggers on projects/items/tasks/conversations/artifacts | Call updated-at function before update. |
| `public.storyops_validate_task_item()` | Rejects a linked item whose project differs from task project; empty search path. |
| Trigger on tasks | Runs validation before insert or update of project/link fields. |

No `SECURITY DEFINER` function is created. Both functions are invoker trigger functions with empty search paths. The migrations do not explicitly revoke PostgreSQL’s default `PUBLIC EXECUTE` on functions; this is a hardening gap, although these trigger-returning functions are not useful general RPC endpoints.

## RLS and grants

- RLS is enabled on all ten application tables and `alembic_version`.
- No row policy is defined because browser roles have all table privileges revoked.
- RLS is not forced, so owners and `BYPASSRLS` roles are not constrained.
- `anon` and `authenticated` cannot access backend-only tables directly.
- Control-plane migration explicitly grants CRUD to `service_role` and optional `storyops_app`.
- Head revokes update/delete on `workspace_events` from those runtime roles.
- Base-table explicit `service_role`/`storyops_app` grants are not present in the migration chain. Release docs say production grants were verified, but schema portability would be stronger if those grants were encoded.
- Secret-key runtimes enforce ownership in application code because privileged access bypasses user-scoped RLS.
- No migration revokes `CREATE` on schema `public`, sets default privileges for future objects, or creates/configures the optional runtime role.

## Storage

Bucket `assets`:

- Private after revision 3.
- Limit 10,485,760 bytes.
- MIME allowlist: JPEG, PNG, GIF, WebP.
- Object shape: `<project UUID>/<filename>`.
- Responses sign paths for 3,600 seconds.
- No browser Storage policy is created; trusted backends use the secret key.
- No CDN/public object URL is stored for current uploads.
- FastAPI and artifact hydration verify the object belongs to the expected project. Edge item signing and vision download currently validate only that the path begins with some UUID; corrupted or privileged-inserted cross-project item data could therefore be signed/analyzed.

## Queries and optimization

Strengths:

- All foreign keys used in joins have indexes.
- Compound project/stage, project/status, project/event-time, and run/sequence access paths exist.
- FastAPI uses aggregate item/task counts rather than loading full records.
- Event pagination is keyset-based, not offset-based.
- Latest analysis uses deterministic timestamp + ID ordering.

Gaps:

- Edge project list counts each project separately.
- Edge item list hydrates each analysis/signed URL separately.
- Edge task list hydrates each linked title separately.
- Legacy lists are unpaginated.
- Event index does not include `id` as the final key in the same compound index used by cursor tie-breaking.
- JSONB fields have no GIN indexes; current queries do not filter them.

## Transactions

- Canonical CRUD uses async SQLAlchemy transactions controlled by routers.
- Canonical console intentionally uses a start transaction, external call, then completion/failure transaction.
- Canonical item analysis and demo inference currently occur inside an open transaction/session begun by preceding reads.
- Edge PostgREST calls are individually atomic but not a shared transaction.
- PostgreSQL advisory transaction lock serializes canonical demo seeds per owner/version.
- No explicit application isolation level is configured; driver/database default applies.
- Alembic and the FastAPI runtime share `DATABASE_URL`; no separate migration credential/role boundary is encoded.

## Data lifecycle

- Hard delete is the only deletion model.
- Project deletion cascades all rows and is the governed event-history purge.
- Item deletion cascades analyses and unlinks tasks.
- Conversation/run/artifact links often use `SET NULL` to retain surrounding records.
- Foreign keys guarantee referenced rows exist but do not enforce same-project lineage across conversations, runs, messages, artifacts, replay sources, and events; normal application writes validate ownership, while privileged bugs can create inconsistent cross-project links.
- Generated and uploaded Storage cleanup is application-managed and can orphan/miss objects on partial failure.
- There is no retention schedule, legal hold, export, account erasure workflow, or archival job.

## Backups and recovery

No backup schedule, PITR configuration, restore script, RPO, RTO, or restore-drill evidence is committed. These are **Information not available from repository inspection** and must be configured/verified in Supabase operations. Production schema rollback should:

1. Roll back Workers if necessary.
2. Keep additive schema/history.
3. Apply a forward corrective migration.
4. Avoid automatic downgrade, especially migrations that would publicize Storage or drop history.

---

# 13. Authentication and Security

## Authentication flow

Supabase Auth issues sessions; StoryOps does not handle passwords on its backend.

1. Browser registers/signs in with the public Supabase client.
2. Supabase stores SSR-compatible cookies.
3. Next middleware calls `getClaims` to refresh and protect routes.
4. Browser API client reads the session access token.
5. REST API receives a bearer JWT.
6. Worker calls Auth `getUser`; FastAPI validates JWT locally against JWKS.
7. API extracts the UUID user subject and establishes an owned project before child access.

## Authorization model

Current tenancy is single-owner:

- One project has one `owner_id`.
- No organization, member, role, ACL, or sharing table exists.
- Child authorization derives through the owned project.
- Conversation also stores owner for defense in depth.
- Missing and cross-tenant resources both return `404`.
- Browser roles cannot query application tables.
- Privileged backend credentials make application ownership checks the primary authorization control.

Never use user-editable Supabase `user_metadata` for authorization. Current code uses the JWT `sub` and database owner fields.

## Sessions, JWTs, and cookies

- Audience: `authenticated`.
- Allowed algorithms: RS256, ES256.
- Issuer: configured project Auth endpoint.
- Required claims: expiration, issued-at, issuer, audience, subject.
- Anonymous sessions rejected.
- JWKS cache: 10 minutes; one forced refresh on unknown key ID.
- Cookies are managed by `@supabase/ssr`; exact cookie flags are library/Auth configuration behavior and not manually overridden here.
- API does not authenticate from cookies; it requires a bearer token.
- Deleting a Supabase user is not an application erasure flow and existing token/session invalidation behavior is external.

## Secrets

| Secret | Approved location | Forbidden location |
|---|---|---|
| `SUPABASE_SECRET_KEY` | API Worker secret, backend `.env`, Render secret | Frontend, `NEXT_PUBLIC_*`, source, docs, screenshots |
| `DATABASE_URL` | Backend `.env` / Render secret | Browser, source, logs |
| `OPENAI_API_KEY` | `storyops-api` Worker secret / local `.dev.vars` | Frontend Worker, source, docs, chat |
| `WATSONX_API_KEY` | Backend `.env` / host secret | Frontend/source |
| `WATSONX_PROJECT_ID` | Backend secret configuration | Frontend/source |
| JWT/session/refresh token | Browser session and transient Authorization header | Logs, events, issues, screenshots |

The Supabase URL, publishable key, and API URL are public configuration and may be browser-visible.

## Transport and browser headers

Frontend:

- CSP derived from configured Supabase/API origins.
- `default-src 'self'`.
- Production script source allows self + inline, not eval.
- Development additionally allows eval for debugging.
- Style source permits inline.
- Images: self, data, blob, configured Supabase origin.
- Connect: self, Supabase HTTP/WebSocket origin, API origin.
- No objects; base self; forms self; frame ancestors none.
- HSTS, nosniff, DENY frames, strict-origin referrer, camera/mic/geolocation denied.

API Worker:

- Exact-origin CORS allowlist.
- Allowed methods/headers only.
- No credentialed CORS.
- `private, no-store`.
- HSTS, no-referrer, nosniff, `Vary: Origin`.

FastAPI:

- Exact configured origins.
- Credentials disabled.
- Explicit methods and headers.
- No FastAPI middleware adds API HSTS, no-store, nosniff, frame, referrer, or permissions headers; those stronger API response headers currently exist only in the production Worker/deployment edge.

## Encryption

- All production URLs in source use HTTPS and HSTS.
- Database/Storage/provider encryption at rest is managed externally and **Information not available from repository inspection**.
- No application-level field encryption or customer-managed key integration exists.
- Artifact hashes provide integrity metadata, not confidentiality or signatures.

## Input validation and sanitization

- Strict Pydantic/TypeScript validators.
- Fixed stage/type/status/priority sets and DB checks.
- Request and model bounds.
- Image magic bytes and private prefix.
- Repository URL stored but never fetched.
- Model content marked untrusted in production/control plane.
- React escapes normal text.
- Markdown sanitized; raw HTML disabled.
- Mermaid strict mode.
- Safe internal redirects.
- Data/provider errors sanitized before client response.
- Event payloads avoid raw creative content for item updates.

## Rate limiting and abuse controls

| Operation | Limit | Scope |
|---|---:|---|
| Item analysis | 10/minute | Per user, per process/isolate |
| Console turn | 20/minute | Per user, per process/isolate |
| Demo seed | 5/hour | Per user, per process/isolate |

These limits smooth accidental load but do not enforce global quotas or spend budgets. No Cloudflare Rate Limiting binding, KV, Durable Object, WAF rule, Turnstile, or account budget is configured.

## File security

- Only asset items accept files.
- 10 MB application and bucket limits.
- Magic-byte allowlist.
- Randomized filenames.
- Project UUID path prefix.
- Private bucket.
- One-hour signed reads only after ownership checks.
- Canonical legacy URL fetch requires same configured Supabase host/public assets path and disables redirects.
- Delete cleanup is attempted on item/project and failed generation.

## AI security

- API keys server-side.
- `store:false` on every OpenAI request.
- Bounded prompt content.
- Untrusted-evidence instructions.
- Strict output schema/application validation.
- No arbitrary model tools.
- No model-controlled authorization/storage policy.
- No chain-of-thought exposure.
- Explicit provider/fallback IDs.
- Image prompt prohibits third-party logos/copyrighted characters; this is a prompt guardrail, not a complete legal enforcement system.
- There is no per-project provider opt-out or data residency policy.

## Threat model

| Threat | Existing mitigation | Residual risk |
|---|---|---|
| Broken object-level authorization / IDOR | Owned-project lookup, child ownership, cross-tenant `404`, tests | Every new privileged Worker/FastAPI route must repeat the pattern; no centralized policy engine |
| Stolen/forged JWT | Supabase `getUser` or signature/issuer/audience/expiry checks; anonymous rejection | Session revocation/MFA policy is external; bearer token exposure remains high impact |
| Direct browser table access | RLS enabled; anon/authenticated grants revoked | Privileged backend bypass means route bug remains critical |
| Prompt injection | Bounded context, explicit untrusted instructions, no mutating tools, strict outputs | Canonical item prompts are less explicit; generated prose can still be misleading |
| Stored/reflected XSS | React escaping, sanitized Markdown, strict Mermaid, CSP | CSP permits inline script/style; Mermaid/Markdown dependencies require patching |
| SSRF | Private object paths; same-host/no-redirect legacy image fetch; repo URLs not fetched | Future integrations/parser URLs must not reuse unvalidated generic fetch |
| Malicious upload | Size + magic bytes + MIME bucket allowlist | No malware scan, full decode/re-encode, dimension/pixel cap, or decompression-bomb sandbox |
| Cross-project Storage signing | Canonical item and both artifact paths validate expected project prefix | Edge item signing/vision checks only UUID-shaped prefix; any missed check with the secret key can expose data |
| Model/provider data retention | OpenAI `store:false`; private keys | Provider contractual/telemetry behavior is external; no user opt-out |
| Cost/DoS abuse | Bounds, timeouts, local rate limits | No global quota, budget, queue, or durable cancellation |
| Sensitive logs | Invocation logs disabled; custom bounded logs | Unhandled exceptions/provider reasons may still contain operational details |
| Supply-chain compromise | Exact Python pins, npm lockfiles/integrity, audits, Gitleaks, digest-pinned base | Current npm advisories; GitHub Actions use mutable major tags |
| Event tampering | Runtime event update/delete revoked | Privileged migrations/owners and project cascade can remove history; no cryptographic chaining |
| Data loss | Relational constraints and provider-managed platform | No repository backup/restore policy or drill |

## OWASP-oriented review

- **A01 Broken Access Control:** strong ownership conventions, but privileged backend means a missed check is severe.
- **A02 Cryptographic Failures:** TLS/HSTS and managed services; no application encryption; external at-rest details unknown.
- **A03 Injection:** ORM/PostgREST parameterization; model prompt injection bounded; no shell execution.
- **A04 Insecure Design:** good audit/fallback model; missing global quotas, RBAC, and durable approvals.
- **A05 Security Misconfiguration:** exact CORS and headers; current dependency advisories and manual external Auth settings require action.
- **A06 Vulnerable Components:** current npm audit is failing; treat as release blocker.
- **A07 Identification/Auth Failures:** robust JWT verification; password/MFA/leaked-password policy is Supabase configuration, not source.
- **A08 Software/Data Integrity:** lockfiles, hashes, Gitleaks, CI; Actions not SHA-pinned and artifacts are not signed.
- **A09 Logging/Monitoring:** custom redacted logs, but no alerts/SLO/dashboard.
- **A10 SSRF:** current asset fetch is restricted; future source ingestion is a major design boundary.

## Current security findings

1. **High priority:** upgrade and validate Next.js and affected npm chains; the release report’s “0 vulnerabilities” result is stale.
2. Encode explicit backend grants for the original four tables so a new Supabase project does not depend on external/manual defaults.
3. Align canonical repository URL validation with edge credential rejection.
4. Add explicit untrusted-content language to every canonical item prompt.
5. Add distributed cost/rate controls before broad public access.
6. Add authenticated browser E2E for private artifact download and replay.
7. Consider SHA-pinning third-party GitHub Actions.
8. Define Auth MFA/leaked-password/session revocation and account deletion policy.
9. Define backup, recovery, retention, provider opt-out, and data-residency policy.
10. Separate migration credentials from runtime credentials and enforce PostgreSQL/TLS/session-pooler requirements in production settings.
11. Add database constraints/triggers or transactionally checked writers for same-project control-plane lineage.

---

# 14. DevOps

## Environments

| Environment | Frontend | API | Data/providers | Repository support |
|---|---|---|---|---|
| Local canonical | `next dev` | Uvicorn FastAPI | External Supabase; optional/required-config watsonx | Full setup docs |
| Local edge | `next dev` | `wrangler dev` | External Supabase; optional OpenAI key, rules fallback | Worker README/examples |
| CI | Linux Next/OpenNext build; placeholder public vars | SQLite FastAPI tests; edge Worker tests/dry-run | External providers mocked/not called | Two GitHub Actions workflows |
| Production | OpenNext Worker `storyops` | Worker `storyops-api` | Supabase + OpenAI | Recorded deployed |
| Optional canonical production | Same frontend pointed at FastAPI | Docker on Render/other host | Supabase + watsonx | `Dockerfile`, `render.yaml` |
| Staging | Not defined | Not defined | Not defined | Information not available from repository inspection |

## Containers

Only the canonical backend has a Dockerfile:

- Digest-pinned `python:3.11-slim`.
- Disables bytecode, buffering, pip version check/cache.
- Creates non-root system user/group.
- Installs only production requirements.
- Copies Alembic/app/demo.
- Container liveness checks `/live`.
- Uvicorn listens on `${PORT:-8000}` and trusts proxy headers.

There is no multi-container development stack. PostgreSQL, Auth, Storage, OpenAI, and watsonx remain external.

## Docker Compose, volumes, networks, Nginx

Not present:

- No `docker-compose.yml`.
- No named volumes.
- No custom Docker network.
- No Nginx/reverse-proxy config.
- No local Supabase service.

Cloudflare is the production reverse proxy/edge. Render would provide ingress for the optional container.

## CI

### Backend CI

On push/PR to `main`, one Ubuntu job:

1. Full-history checkout.
2. Gitleaks history scan.
3. Python 3.11 + pip cache.
4. Install exact prod/dev dependencies.
5. pip-audit.
6. Ruff.
7. Compile application.
8. 39-test Pytest suite.
9. Alembic heads.
10. Offline PostgreSQL migration SQL.
11. Node 22.13 + npm cache.
12. Edge install/audit/typecheck/generated-binding check/tests/dry-run.

Concurrency cancels superseded runs; timeout 15 minutes; permissions are read-only.

### Frontend CI

On push/PR to `main`, one Ubuntu job:

1. Checkout.
2. Node 22.13 + npm cache.
3. `npm ci`.
4. npm audit.
5. ESLint.
6. Vitest.
7. Next route type generation + TypeScript.
8. generated binding check.
9. OpenNext Worker build.
10. Wrangler dry-run.

There is no coverage upload, browser E2E, artifact signing, staging deploy, or automatic Cloudflare deploy.

## CD and release

Cloudflare deployment is manual through package scripts:

1. Validate source.
2. Apply Alembic head.
3. Deploy API Worker.
4. Run public/authenticated API smoke tests.
5. Build/deploy frontend Worker in Linux-compatible environment.
6. Run browser acceptance.
7. Record commit, schema revision, version IDs, screenshots, model IDs, CI URLs, and Bob evidence.

Render’s optional service uses `autoDeployTrigger: checksPass` and runs migration as a pre-deploy command.

## Health checks

| Probe | Meaning | Used by |
|---|---|---|
| `/live` | Runtime can answer | Docker healthcheck/manual |
| `/health` | Current database readiness plus provider configuration/status | Render, UI provider badge, smoke tests |

Provider health is intentionally non-fatal to process liveness. The Worker health endpoint queries the `projects` table; FastAPI executes `SELECT 1`.

## Logging and monitoring

Available:

- Cloudflare observability enabled.
- Automatic invocation logs disabled.
- Structured fallback/data/compensation custom logs.
- FastAPI standard logs.
- Release runbook names log events and status codes to inspect.

Missing:

- Metrics dashboard.
- Alert policy.
- Distributed trace/correlation middleware.
- Cost and token dashboard.
- SLOs/error budgets.
- Centralized log retention policy.
- Sentry/Datadog/OpenTelemetry.
- Synthetic monitoring.

## Scaling

- Cloudflare scales stateless requests globally.
- Supabase is the shared bottleneck/state system.
- Optional FastAPI can scale horizontally because agents are stateless, but in-memory rate/JWKS/model caches are per process.
- The DB session pooler is required at port 5432 for canonical production.
- No backpressure queue exists; spikes directly reach DB/providers.
- Long image calls consume request capacity until completion.

## Reverse proxy and SSL

- Cloudflare Workers endpoints use managed HTTPS.
- HSTS is set by application responses.
- Optional Render provides managed HTTPS/proxying; Uvicorn enables proxy headers.
- Custom domain, certificate, DNS, WAF, and API Shield configuration are not in source.

## Rollback

```text
Frontend incompatible → rollback frontend Worker
API faulty → rollback API Worker
Schema additive → leave in place
Schema correction → new forward migration
```

Use `wrangler versions list` then `wrangler rollback`, and rerun health/authenticated smoke tests. Do not downgrade production migrations automatically.

---

# 15. Configuration

| File | Important settings | Consequence |
|---|---|---|
| `frontend/package.json` | Version 2.1.0; Node ≥22.13; Next/OpenNext/dev/test/build/type/deploy scripts; direct dependencies; PostCSS override. | Script/dependency authority for frontend. |
| `frontend/package-lock.json` | Lockfile v3, resolved URLs/integrity. | `npm ci` reproducibility. |
| `frontend/next.config.ts` | Production env preflight, CSP origins, signed Storage image pattern, headers, no powered-by. | Missing/malformed build env can fail or weaken runtime functionality; security-sensitive. |
| `frontend/open-next.config.ts` | Default Cloudflare adapter config. | Generates `.open-next`. |
| `frontend/wrangler.jsonc` | Worker/main/assets/date/flags/public vars/log settings. | Runtime deployment; vars are public. |
| `frontend/tsconfig.json` | strict, no emit, bundler resolution, ES2017 target, Next plugin, alias. | Compile contract. |
| `frontend/eslint.config.mjs` | Next web-vitals + TypeScript, generated/build ignores. | Lint contract. |
| `frontend/vitest.config.mts` | Node test environment and alias. | No browser environment. |
| `frontend/postcss.config.mjs` | Tailwind 4 plugin. | CSS compilation. |
| `frontend/components.json` | Radix Nova, RSC, TSX, CSS vars, neutral base, aliases. | shadcn generation. |
| `frontend/.nvmrc` | 22.13.0. | Release Node baseline. |
| `frontend/.env.local.example` | Three public vars and local FastAPI URL. | Local template. |
| `frontend/cloudflare-env.d.ts` | Generated Cloudflare declarations. | Binding freshness check. |
| `backend/requirements.txt` | Exact Python prod versions. | Runtime/Docker dependency set. |
| `backend/requirements-dev.txt` | Exact test/lint/audit versions. | CI/local only. |
| `backend/pytest.ini` | Async auto/function loop/test path. | Test behavior. |
| `backend/alembic.ini` | Migration path, Python path, placeholder URL, logs. | Alembic behavior. |
| `backend/migrations/env.py` | Async engine, model metadata, URL from settings, type comparison. | Online/offline migration execution. |
| `backend/.env.example` | Canonical configuration names/defaults. | Local/host template. |
| `backend/Dockerfile` | Digest base, non-root, healthcheck, Uvicorn. | Canonical image. |
| `backend/.dockerignore` | Excludes secrets/tests/caches/edge. | Build context safety. |
| `backend/cloudflare/package.json` | Edge scripts, Node floor, direct deps. | Edge lifecycle. |
| `backend/cloudflare/package-lock.json` | Exact edge transitive graph. | Reproducible install. |
| `backend/cloudflare/tsconfig.json` | strict ES2022/WebWorker. | Worker typecheck. |
| `backend/cloudflare/wrangler.jsonc` | Worker/date/flags/vars/deleted DO migration/logging. | Live API configuration. |
| `backend/cloudflare/wrangler.types.jsonc` | Binding type generation config. | Stable generated declaration. |
| `backend/cloudflare/worker-configuration.d.ts` | Generated env interface. | CI checked. |
| `backend/cloudflare/.dev.vars.example` | Local Worker secret placeholders. | Copy to ignored file. |
| `.github/workflows/backend-ci.yml` | Backend + edge Linux validation. | Required main checks if configured in GitHub. |
| `.github/workflows/frontend-ci.yml` | Frontend Linux validation/build. | Release build authority. |
| `render.yaml` | Optional container deployment. | Canonical host blueprint. |
| `.gitleaks.toml` | Secret-scan generated-path allowlist. | CI history scan. |
| `.gitattributes` | LF/source and binary image classification. | Cross-platform consistency. |
| `.gitignore`, `frontend/.gitignore` | Secrets, builds, caches. | Prevents accidental commits. |
| `skills-lock.json` | Vendored agent skill hashes. | AI guidance integrity. |

No Prettier config exists. Formatting is conventional/ESLint-driven. No root `package.json`, Makefile, task runner, `.editorconfig`, Dependabot, Renovate, or pre-commit config exists.

---

# 16. Environment Variables

Never put actual secret values in this document.

| Variable | Purpose | Required/default | Visibility/risk | Used/loaded by |
|---|---|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Auth and signed-image host | Required; no default | Public by design; wrong project breaks auth/CSP/images | Next config, frontend env, Supabase clients, build |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Browser Auth client | Required | Public by design; not a service key | Frontend env/Supabase clients/build |
| `NEXT_PUBLIC_API_URL` | Versioned REST base | Required; example local FastAPI URL | Public; wrong origin breaks CORS/CSP/data | Next config and API client/build |
| `SUPABASE_URL` | Server project endpoint | Required | Server config, not inherently secret | FastAPI settings/storage/auth issuer; Worker var |
| `SUPABASE_PUBLISHABLE_KEY` | Canonical Supabase configuration placeholder | Required by `Settings`, but otherwise unused by FastAPI runtime code | Server-side but non-secret | FastAPI settings only |
| `SUPABASE_SECRET_KEY` | Privileged Data/Storage access | Required | Critical secret; bypasses user RLS | FastAPI Storage; API Worker secret |
| `SUPABASE_JWKS_URL` | Token signing keys | Required | Server URL | FastAPI auth |
| `DATABASE_URL` | Async PostgreSQL/SQLite connection | Required | Critical secret; operational docs require session pooler 5432, while code only rejects 6543 and still permits production SQLite | FastAPI engine and Alembic |
| `ENVIRONMENT` | `development`, `test`, `production` | Default `development` | Non-secret; controls docs/security validation | FastAPI settings/main |
| `CORS_ORIGINS` | Comma-separated exact frontend origins | Default local for FastAPI; explicit Worker var | Security-sensitive config | Both APIs |
| `ALLOW_ANONYMOUS_DEMO_SEED` | Canonical unauthenticated demo exception | Default/production `false` | High-risk if enabled publicly | FastAPI demo |
| `WATSONX_API_KEY` | IBM Cloud authentication | Required by settings | Critical secret | Watsonx client |
| `WATSONX_PROJECT_ID` | IBM watsonx project | Required by settings | Treat as secret/project identifier | Watsonx client |
| `WATSONX_URL` | Regional watsonx endpoint | Default `https://us-south.ml.cloud.ibm.com` | Server config | Watsonx client |
| `OPENAI_API_KEY` | Production text/vision/image calls | Optional locally; production provider requires | Critical secret | API Worker only |
| `OPENAI_MODEL` | Production reasoning model | Required Worker var; current `gpt-5.6-luna` | Non-secret; behavior/cost-sensitive | Edge item/control plane/health |
| `OPENAI_IMAGE_MODEL` | Production image model | Required Worker var; current `gpt-image-1.5` | Non-secret; behavior/cost-sensitive | Edge image generation/health |
| `PORT` | Canonical listen/health port | Default 8000 | Non-secret | Docker command/health; hosting platform |
| `NODE_ENV` | Next development/production mode | Set by tooling | Controls CSP eval and production env checks | Next config |
| `NEXT_TELEMETRY_DISABLED` | Disable Next telemetry in CI | CI sets `1` | Non-secret | Frontend CI |
| `GITHUB_TOKEN` | Gitleaks action access | Injected by GitHub | Secret workflow token | Backend CI |

Worker secret setup:

```bash
cd backend/cloudflare
npx wrangler secret put SUPABASE_SECRET_KEY
npx wrangler secret put OPENAI_API_KEY
```

The prompt is interactive; do not place values on the command line.

---

# 17. Build Process

## Frontend development

```bash
cd frontend
npm ci
# copy .env.local.example to .env.local and fill public values
npm run dev
```

`next dev` uses Turbopack defaults. Middleware refreshes Auth for matched routes. Hot reload is owned by Next.

## Frontend production Worker

```text
package-lock → npm ci
public env present at build time
  → next/OpenNext compile
  → .open-next/worker.js
  → .open-next/assets/
  → wrangler dry-run
  → wrangler deploy
```

Commands:

```bash
npm run lint
npm test
npm run typecheck
npm run cf-typecheck
npm run build:worker
npm run dry-run
npm run deploy
```

`deploy` rebuilds then deploys. Public vars in Wrangler are not a substitute for build-time `NEXT_PUBLIC_*` because Next inlines them.

## Canonical backend development

```bash
cd backend
python -m venv .venv
# activate the environment
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m alembic upgrade head
python -m uvicorn app.main:app --reload
```

Python is interpreted; no application compilation artifact exists beyond bytecode. CI runs `compileall` as an import/syntax gate.

## Canonical container build

```bash
docker build -t storyops-backend:2.1.0 backend
docker run --rm -p 8000:8000 --env-file backend/.env storyops-backend:2.1.0
```

The image contains source, migrations, and demo fixtures, but not tests/edge/cache/secrets. Run migration separately before serving.

## Edge API development/build

```bash
cd backend/cloudflare
npm ci
# copy .dev.vars.example to .dev.vars
npm run dev
npm test
npm run typecheck
npm run cf-typecheck
npm run dry-run
```

Wrangler bundles TypeScript directly; there is no checked-in build output.

## Database build/migration

```bash
cd backend
python -m alembic heads
python -m alembic upgrade head --sql
python -m alembic upgrade head
python -m alembic current
```

Expected head: `73ff11ca1f26`.

## Build artifacts

| Artifact | Generated by | Tracked? |
|---|---|---|
| `frontend/.next/` | Next | No |
| `frontend/.open-next/` | OpenNext | No |
| `.wrangler/` | Wrangler | No |
| `frontend/cloudflare-env.d.ts` | Wrangler types | Yes |
| `backend/cloudflare/worker-configuration.d.ts` | Wrangler types | Yes |
| Python bytecode/caches | Python/tests | No |
| Migration SQL in CI | Alembic redirect | No, ephemeral |
| Docker image | Docker | Registry/local, not Git |
| `demo-thumbnail.ts` | Prior image-to-base64 generation | Yes |
| npm lockfiles | npm | Yes |

## Optimization

- OpenNext handles Worker-compatible Next output.
- Mermaid is a dynamic route chunk.
- `poweredByHeader` is disabled.
- Docker uses slim digest and no pip cache.
- CI caches npm/pip downloads, not build output.
- Wrangler dry-run validates bundle shape before deploy.

## Cross-platform caveat

The required Node is 22.13.0. On this Windows audit host, Node 22.11.0 allowed all five frontend assertions to pass but Vitest later threw `kill EPERM` and exited `1`. Prior docs also record a Windows process-cleanup issue after Next compilation. Use Linux CI with the required Node version as the release gate; do not misclassify successful assertions plus process cleanup as application test failure, but do not ignore a nonzero release command either.

---

# 18. Dependencies

Direct declarations are listed here. Lockfiles contain the complete transitive graph and integrity hashes; duplicating thousands of generated lock entries would be less reliable than treating the committed lockfiles as authority.

## Canonical Python runtime

| Package | Version | Purpose | Upgrade considerations |
|---|---:|---|---|
| `fastapi` | 0.139.2 | REST app, routing, DI, validation integration | Coordinate Starlette/Pydantic behavior and OpenAPI |
| `uvicorn[standard]` | 0.51.0 | ASGI server and reload/runtime extras | Recheck proxy headers and container health |
| `sqlalchemy[asyncio]` | 2.0.51 | Async ORM/session/model metadata | Recheck async APIs and Alembic autogenerate |
| `asyncpg` | 0.30.0 | PostgreSQL async driver | Validate Supabase pooler/prepared statements |
| `alembic` | 1.18.5 | Schema migrations | Compile full offline chain |
| `pydantic-settings` | 2.14.2 | Environment settings | Validators/import-time behavior are load-bearing |
| `python-multipart` | 0.0.32 | Multipart item uploads | Security-sensitive parser |
| `httpx` | 0.28.1 | JWKS and restricted legacy asset fetch | Recheck timeout/redirect defaults |
| `PyJWT[crypto]` | 2.13.0 | JWT/JWK verification | Recheck algorithm/claim API |
| `supabase` | 2.31.0 | Canonical private Storage client | API evolves; pin and verify |
| `ibm-watsonx-ai` | 1.6.0 | Granite SDK/API client | Model catalog/SDK compatibility and entitlement |

## Python development

| Package | Version | Purpose |
|---|---:|---|
| `pytest` | 8.3.4 | Tests |
| `pytest-asyncio` | 0.24.0 | Async fixtures/tests |
| `aiosqlite` | 0.20.0 | In-memory/file SQLite test driver |
| `ruff` | 0.15.22 | Lint |
| `pip-audit` | 2.10.1 | Vulnerability audit |

Audit on 2026-07-28: **No known Python vulnerabilities found.**

Python reproducibility is partial: direct requirements are exact, but there is no hash-locked transitive constraints/`uv.lock` file, and the Dockerfile upgrades pip without pinning its version.

## Frontend runtime

| Package | Declared → locked | Purpose |
|---|---:|---|
| `@opennextjs/cloudflare` | ^1.20.1 → 1.20.1 | Build/preview/deploy Next on Workers |
| `@supabase/ssr` | ^0.12.3 → 0.12.3 | SSR browser/server cookie clients |
| `@supabase/supabase-js` | ^2.110.7 → 2.110.7 | Browser Auth |
| `class-variance-authority` | ^0.7.1 → 0.7.1 | Typed UI variants |
| `clsx` | ^2.1.1 → 2.1.1 | Conditional classes |
| `lucide-react` | ^1.25.0 → 1.25.0 | Icons |
| `mermaid` | ^11.16.0 → 11.16.0 | Diagram renderer |
| `next` | 16.2.10 exact | Framework/runtime |
| `prism-react-renderer` | ^2.4.1 → 2.4.1 | Syntax highlighting |
| `radix-ui` | ^1.6.2 → 1.6.2 | Accessible primitives |
| `react` | ^19.2.7 → 19.2.7 | Component runtime |
| `react-dom` | ^19.2.7 → 19.2.7 | DOM renderer |
| `react-markdown` | ^10.1.0 → 10.1.0 | Markdown AST/rendering |
| `rehype-sanitize` | ^6.0.0 → 6.0.0 | HTML/AST sanitization |
| `remark-gfm` | ^4.0.1 → 4.0.1 | Tables/task-list/strikethrough syntax |
| `sonner` | ^2.0.7 → 2.0.7 | Toasts |
| `tailwind-merge` | ^3.6.0 → 3.6.0 | Resolve utility conflicts |
| `tw-animate-css` | ^1.4.0 → 1.4.0 | shadcn animation utilities |

`@opennextjs/cloudflare` is declared under runtime dependencies because package scripts need it, although it is primarily build/deploy tooling.

## Frontend development

| Package | Declared → locked | Purpose |
|---|---:|---|
| `@tailwindcss/postcss` | ^4 → 4.3.3 | Tailwind compilation |
| `@types/node` | ^22.20.1 → 22.20.1 | Node types |
| `@types/react` | ^19 → 19.2.17 | React types |
| `@types/react-dom` | ^19 → 19.2.3 | React DOM types |
| `eslint` | ^9 → 9.39.5 | Lint engine |
| `eslint-config-next` | 16.2.10 exact | Next/TS/web-vitals rules |
| `postcss` | 8.5.19 exact/override | CSS processor |
| `shadcn` | ^4.13.1 → 4.13.1 | UI scaffold CLI/config |
| `tailwindcss` | ^4 → 4.3.3 | Utility CSS |
| `typescript` | ^5 → 5.9.3 | Type checking |
| `vitest` | ^4.1.10 → 4.1.10 | Unit tests |
| `wrangler` | ^4.112.0 → 4.112.0 | Worker types/dry-run/deploy |

## Edge API

| Package | Declared → locked | Purpose |
|---|---:|---|
| `@supabase/supabase-js` | ^2.110.7 → 2.110.7 | Auth/Data/Storage runtime |
| `@cloudflare/workers-types` | ^5.20260718.1 → 5.20260718.1 | Worker compile types |
| `typescript` | ^5.9.3 → 5.9.3 | Typecheck |
| `vitest` | ^4.1.10 → 4.1.10 | Tests |
| `wrangler` | ^4.112.0 → 4.112.0 | Local runtime/types/bundle/deploy |

## Current npm security state

Audit date: 2026-07-28.

### Edge API

- 3 high findings.
- Reported chain: `wrangler → miniflare → sharp/libvips`.
- This appears in development/deployment tooling, not the authored Worker runtime, but it still affects developer/CI supply-chain risk.

### Frontend

- 20 findings: 2 moderate, 18 high.
- Material direct/runtime finding: Next.js 16.2.10 is within several advisory ranges.
- Other reported chains include Sharp/libvips, Wrangler/Miniflare, OpenNext tooling, `brace-expansion`, `fast-uri`, and Hono/MCP transitive tooling.
- Audit suggested Next 16.2.12 for the direct framework issue.

Do not run `npm audit fix --force` blindly: the audit output proposed at least one unrelated breaking dependency change. Preferred remediation:

1. Upgrade Next to a fixed compatible version.
2. Upgrade Wrangler/Miniflare through the direct Wrangler range.
3. Upgrade OpenNext and associated toolchain.
4. Refresh lockfiles with normal package-manager commands.
5. Inspect the diff and `npm audit`.
6. Run tests/typecheck/binding checks.
7. Run Linux OpenNext build and Wrangler dry-runs.
8. Browser-test Auth, middleware, image, Mermaid, and deployment paths.

## Heavy dependencies

- Mermaid: large browser renderer; mitigated by dynamic import.
- Next/OpenNext/Wrangler: large build/runtime toolchain.
- Radix umbrella and Lucide: broad UI packages.
- IBM watsonx SDK and Supabase Python: substantial canonical backend dependencies.
- Sharp is transitive in build/development tooling and currently advisory-affected.

## Potentially unused dependencies

Static inspection found a direct use or build/script role for every declared direct dependency. There is no definitive unused-dependency tool configured, so “none unused” cannot be proven. `shadcn` is scaffold-only and `@opennextjs/cloudflare`/Wrangler are operational build dependencies rather than application imports.

## Compatibility rules

- Use Node 22.13 or newer.
- Use Python 3.11.
- Keep Next and `eslint-config-next` aligned.
- Validate Next/OpenNext/Wrangler as one deployment unit.
- Keep both npm lockfiles committed.
- npm itself is not pinned through a `packageManager` field; record/pin the release toolchain if byte-for-byte reproducibility is required.
- Keep Python exact pins.
- Verify current Supabase/IBM APIs against vendor docs before implementation.

---

# 19. Third-Party Services

## Supabase

### Purpose

- Email/password Auth and session issuance.
- PostgreSQL source of truth.
- PostgREST/Data API for the edge Worker.
- Private object Storage and signed URLs.

### Authentication

- Browser: project URL + publishable key.
- API Worker: secret key.
- FastAPI DB: secret connection string through session pooler.
- FastAPI Storage: secret key.

### Failure handling

- Auth `401`/JWKS `503`.
- DB readiness `503`.
- Storage errors are sanitized.
- Signed preview failure returns null/unavailable preview.
- Cleanup failures are logged.

### Limits/pricing

Bucket limit is configured at 10 MB per object. Project plan, DB/storage/Auth quotas, region, pricing, PITR, and egress are **Information not available from repository inspection**.

## OpenAI

### Purpose

- Production structured text analysis.
- High-detail asset vision analysis.
- Asset Studio text/artifact generation.
- Original image generation.

### Authentication

Worker secret `OPENAI_API_KEY`; explicit public model names. The key never reaches the frontend.

### Guardrails/failure

- `store:false`.
- Timeouts, bounds, strict schema, app validation.
- Deterministic fallback on every provider error.
- Sanitized structured logs.

### Limits/pricing

No repository price table, token budget, account rate limit, or spending cap. Usage/latency metadata is retained per turn but not aggregated. Exact pricing is external and changeable.

## IBM watsonx.ai

### Purpose

- Canonical Granite Instruct and Granite Vision path.
- IBM-aligned implementation for briefs, scripts, assets, and control-plane text.

### Authentication

`ibm-watsonx-ai` uses API key credentials and configured project/URL through the SDK. IAM token exchange is handled by the SDK.

### Failure handling

- Model catalog checked at startup.
- Four-call concurrency semaphore.
- 90-second timeout.
- Sanitized `WatsonxError`.
- Item-model failure returns `502`; control plane falls back.

### Limits/pricing

Credentials, entitlement, model availability, quotas, and price are external and **Information not available from repository inspection**.

## Cloudflare

### Purpose

- Hosts Next/OpenNext frontend Worker.
- Hosts production API Worker.
- Static asset delivery, TLS, global edge, logs.

### Authentication/deployment

Wrangler authenticated CLI session; secrets stored separately per Worker.

### Failure/rollback

- Public liveness/health.
- Custom logs.
- Version list and rollback.
- Deterministic AI fallback does not cover Supabase/API Worker outage.

### Limits/pricing

Worker CPU/request/subrequest/bundle/log limits and plan are external. Bundle sizes were recorded in the 2026-07-19 report, but not remeasured in this audit.

## GitHub

- Source host and public issue/release links.
- GitHub Actions CI.
- Security advisory reporting.
- Gitleaks receives scoped `GITHUB_TOKEN`.
- Current tags: v1.0.0, v1.1.0, v1.2.0, v2.0.0; no v2.1.0.
- Branch protection/check requirements are **Information not available from repository inspection**.

## Render

- Optional Docker host for FastAPI.
- Blueprint requests Oregon Starter plan, migration pre-deploy, health check, checks-based auto-deploy.
- No repository evidence that this optional runtime is currently deployed.
- Pricing/quotas are external.

## IBM Bob

- Primary SDLC partner, not a runtime API dependency.
- Evidence: `.bob/`, research, plans, architecture, source, tests, CI, docs.
- Repository does not contain vendor telemetry.
- Final challenge media should include genuine session screenshots/exports if required.

## Other services explicitly absent

No Firebase, AWS application service, Azure application service, Stripe, Google API, YouTube API, Slack, GitHub App/API integration, NLE plugin, email provider beyond Supabase Auth, vector DB, Redis, message queue, analytics SaaS, or error-monitoring SaaS is implemented.

---

# 20. Algorithms

## 20.1 Fixed pipeline normalization

Purpose: guarantee every board response has all seven ordered stages.

```text
result := map each PIPELINE_STAGE to empty list
for item in project items ordered by creation:
    result[item.stage].append(item)
return result
```

- Time: O(items + stages).
- Space: O(items + stages).
- Edge case: DB constraint prevents unknown stage; otherwise direct map indexing could fail.
- Trade-off: fixed constants avoid a stage table/join but make stage customization a coordinated migration.

## 20.2 Project stage counts

FastAPI performs one grouped query across owned projects and fills zeroes: O(projects + aggregate rows) application work.

Worker lists projects, then queries item stages once per project: O(projects + total items) data volume but O(projects) network round trips. This is an N+1 latency risk.

## 20.3 Latest analysis selection

Canonical:

```sql
SELECT analysis.id
WHERE analysis.item_id = item.id
ORDER BY created_at DESC, id DESC
LIMIT 1
```

Worker issues equivalent ordered queries per hydrated item.

- Deterministic tie-break through UUID.
- With item index: approximately O(log analyses-per-item) lookup.
- Worker list path multiplies network calls by item count.

## 20.4 Model JSON extraction

Canonical parser:

```text
if full response decodes to object: return it
if full response decodes to non-object: reject
for every "{" position:
    attempt JSON raw_decode from that position
    return first decoded object
reject
```

- Typical O(n).
- Worst case can approach O(n²) if many opening braces cause repeated decoding.
- Inputs are model-output bounded, making this acceptable for MVP.
- Unlike a greedy regex, it handles nested objects and braces in strings.

## 20.5 Agent dispatch and task deduplication

```text
agentClass := AGENT_MAP[item.type]
result := await agentClass(provider-if-required).analyze(item)
analysis := bounded persisted projection(result)
existingTitles := titles for linked item where status in todo/in_progress
for draft in first 10 task drafts:
    normalize/cap title and description
    if title nonempty and not existingTitles:
        insert task
        add title to set
commit or flush
```

- Time: O(existing open tasks + generated tasks).
- Space: O(existing titles).
- Exact-title/case-sensitive deduplication only; semantic duplicates remain possible.
- Done tasks do not block regeneration.

## 20.6 Edit pacing rules

For each scene, validate numeric `start_ms >= 0` and `end_ms > start_ms`; compute duration.

- Average = sum(durations) / scene count / 1,000.
- Longest = max(durations) / 1,000.
- Flag:
  - longest > 8 seconds: high;
  - average > 5 seconds: medium;
  - scene count < 3: low.
- Time O(scenes), space O(scenes) because durations are materialized.
- Edge fallback ignores malformed scenes rather than raising; canonical rejects them. This is contract drift.

## 20.7 Performance rules

- Validate views ≥0, retention/CTR 0–100.
- Retention <40: high; 40–<55: medium.
- CTR <3: high; 3–<5: medium.
- Time/space O(1).
- These are heuristics, not statistically calibrated benchmarks.

## 20.8 Feedback extraction

```text
sentences := split on punctuation+space or newline
actionable := first 5 sentences containing action terms
priority := high if missing/lose/must else medium
```

- Time O(text length × small fixed term count), effectively O(n).
- Substring matching can produce false positives/negatives and does not deduplicate semantics.

## 20.9 In-memory sliding-window rate limit

FastAPI deque:

```text
lock
remove timestamps <= now-window
if count >= limit: return 429 with remaining window
append now
unlock
```

- Amortized O(events in one user window).
- Process-local and reset on restart.

Worker array:

- Filters all timestamps each request: O(events in one user window).
- Cleanup scans map when over 5,000 keys.
- `Retry-After` currently reports the full window rather than exact oldest-event remainder.

## 20.10 Event keyset pagination

Order: `(created_at DESC, id DESC)`.

Cursor: URL-safe base64 of `timestamp|uuid`.

Next predicate:

```text
created_at < cursor_time
OR (created_at = cursor_time AND id < cursor_id)
```

- Fetch `limit + 1`; return first `limit`; cursor is last returned row.
- Time O(log total + limit) with a matching index; current index has project/time but not ID in the same key.
- Stable under inserts newer than the current page.
- Invalid encoding/timestamp/UUID returns `422`.

## 20.11 Command planning

Deterministic ordered keyword matching.

- Time O(number of rules × message length), bounded by 20k input and a small rule set.
- First matching category wins.
- Edge cases: ambiguous commands can route to the earlier category; synonyms absent from tables fall to general.
- Improvement: typed intent classifier with deterministic policy fallback and route telemetry.

## 20.12 Workspace snapshot

Worker fetches bounded recent detail plus larger dimension lists for counts; FastAPI uses aggregate SQL.

- Detail context is O(24 items + 40 tasks + 12 messages + 12 artifacts + analyses).
- Worker count scans up to 5,000 items/tasks in memory and sets `counts_truncated` at cap.
- Worker loads analyses only for the 24 detail items, so its “analyzed items” and “total analysis records” are sample counts despite being paired with the broader total-item count.
- FastAPI count complexity is database aggregate over matching project rows.
- Replay adds source run, steps, ≤50 events, and artifacts.

## 20.13 Deterministic control-plane confidence

```text
coverage := analyzed_items / total_items, or 0
confidence := min(0.92, round(0.48 + 0.40 * coverage, 2))
```

- O(1).
- Range: 0.48–0.88 for 0–100% coverage; cap 0.92 is not reached with the current formula.
- It is a transparent heuristic, not empirical calibration.
- On the Worker, the current numerator is limited to 24 recent items while the denominator can be much larger, so the value is not a valid project-wide confidence until aggregation is fixed.

## 20.14 Image validation and sizing

- Uploaded/generated bytes checked by magic signatures.
- Visual request terms choose dimensions.
- Base64 decoding is O(bytes) time/space.
- Generated output over 10 MB is rejected.
- Image hash is not stored; artifact hash covers textual revised prompt.

## 20.15 Safe internal redirect

```text
require path begins "/"
resolve against fixed https://storyops.local
require resolved origin exactly fixed origin
return normalized path+query+hash
else fallback
```

- O(path length).
- Rejects absolute/protocol-relative/backslash-based external redirects.

---

# 21. Business Logic

| Rule | Why it exists | Enforcement | What breaks if changed casually |
|---|---|---|---|
| Stage order is fixed | Workflow and demo depend on stable semantics | Frontend/backend/Worker constants + DB check | Board, counts, prompts, migrations, docs, tests |
| No `stages` table | Avoids unnecessary joins/config for load-bearing fixed order | Schema absence + derived grouped response | Adding one creates dual authority unless constants are removed coherently |
| Six item types | Each maps to one specialist | Constants, DB check, schema, `AGENT_MAP`, Worker switch | Unknown type has no analysis/UI path |
| Assets require image file | Prevent fake asset records and unsafe provider input | Client + both APIs + Storage magic | Asset analysis/preview fails |
| Text types require content | Specialists need evidence | Schema/Worker | Empty model requests and meaningless tasks |
| Edit/metric require metadata | Rules operate on structured values | Client + APIs | Invalid analysis or misleading zero metrics |
| Every project resource is owner-scoped | Single-user tenancy | Backend checks; browser table revocation | Cross-tenant data exposure |
| Cross-tenant is `404` | Avoid resource enumeration | Both backends and tests | `403` leaks existence |
| Analysis is synchronous | MVP has no job runtime | HTTP contract/UI spinner | Introducing async needs job state/poll/stream/cancel semantics |
| Recommendations are structured JSON | UI/tasks need title/detail/priority | Hosted schemas, dataclasses, DB/UI | Plain text breaks rendering/task generation |
| Model/rules ID is mandatory for analyses | Trust and provider disclosure | DB non-null + providers | Auditability and judging claims fail |
| Generated open task titles are deduplicated | Re-analysis should not flood board | Dispatcher/Worker set | Duplicate operational work |
| Demo is idempotent per owner/version | Judges can retry safely | Partial unique index + lookup/advisory lock | Duplicate projects/provider cost |
| Browser never accesses app tables | Centralize ownership/policy | Revoked grants, REST API | Direct client queries violate security model |
| Assets are private | Creative material is sensitive | Private bucket + signed URLs | Public leakage |
| Event content is summarized | Avoid duplicating sensitive source | Event helper/callers | Timeline becomes another unbounded data copy |
| Replay creates a new run | Preserve history | Source FK, causation, service/UI | Editing old events destroys audit semantics |
| Event runtime is append-only | Prevent silent history rewrite | DB grants | Timeline trust fails |
| Project deletion purges history | Project is current retention boundary | Cascade FK | Changing needs retention/legal-hold policy |
| Hosted failure is visibly labeled | Avoid false provider claims | Distinct fallback model IDs | Misrepresentation and debugging ambiguity |
| OpenAI storage is disabled | Reduce provider retention | Request `store:false` | Privacy posture changes |
| Roadmap is not live | Honest product/judging claims | Labels/docs/prompts | Trust and challenge compliance |
| Human retains creative judgment | AI is advisory/operational | No auto-approval/mutating model tools | Autonomous mutations need policy/approval architecture |

---

# 22. Error Handling

## Error taxonomy

| Layer | Error representation | User behavior |
|---|---|---|
| Supabase Auth UI | Auth message | Inline alert |
| Frontend REST | `ApiError(status,message,detail)` | Route redirect, alert, retry, rollback, toast |
| FastAPI validation | Pydantic detail list | API client joins messages |
| FastAPI domain | `HTTPException` | Sanitized JSON detail |
| Watsonx | `WatsonxError` | `502` for item analysis; console fallback |
| Worker expected | `ApiProblem` | Sanitized `{detail}`, status, optional Retry-After |
| Worker unexpected | catch-all | Logged, generic `500` |
| Provider | Internal exception | Edge fallback; canonical behavior depends on flow |
| Storage cleanup | Logged exception | Main mutation can remain successful |

## Recovery patterns

- **Load failure:** retain error state and expose Retry.
- **Expired session:** local sign-out then login redirect with deep link where applicable.
- **Task failure:** optimistic rollback.
- **Analysis re-run:** preserve old analysis while showing re-running status.
- **Provider failure:** deterministic edge/control-plane fallback with different model ID.
- **Canonical item provider failure:** transaction rollback and `502`.
- **Console failure:** durable failed run + correlated failure event.
- **Generated media failure:** delete new artifact/object where possible.
- **Demo failure:** canonical rollback + thumbnail cleanup; edge project delete.
- **DB startup failure:** keep `/live`; `/health` `503`.

## Retry policy

No automatic exponential retry exists for providers, DB, Storage, or fetches. The only automatic “retry-like” behavior is:

- JWKS refresh once on unknown key ID.
- Deterministic provider fallback.
- User-triggered page/provider retries.
- Manual Cloudflare rollback/redeploy.

This avoids duplicate non-idempotent operations but leaves transient failure recovery to the user/operator.

## Known error messages and causes

| Symptom | Likely cause |
|---|---|
| `401 Missing Authorization header` | Browser session absent/expired or API called directly |
| `401 Token validation failed` | Wrong Supabase project, expired/invalid token |
| `503 Auth service unavailable` | JWKS endpoint outage/config |
| `404 Project/Item/... not found` | Wrong ID or cross-tenant access |
| `422 Invalid pipeline stage/type` | Contract constant drift or invalid client |
| `422 ... require text/metadata/image` | Item type/input mismatch |
| `413` | Image/request exceeds bounds |
| `429` | Local costly-operation window exceeded |
| `502 watsonx analysis unavailable` | Canonical credential/model/provider issue |
| `storyops/edge-*` model ID | Production provider failed/unconfigured and fallback ran |
| `storyops/control-plane-rules-v2` | Asset Studio provider failed/unconfigured |
| Preview unavailable | Signed URL creation/expiry/path or image load |
| `Invalid event cursor` | Corrupt/stale/non-StoryOps cursor |
| Frontend Vitest `kill EPERM` | Windows child-process cleanup; local Node below required version in this audit |

## Monitoring gaps

There is no alert when:

- fallback rate rises;
- provider latency rises;
- data operations fail;
- Storage cleanup fails;
- audit events fail after an edge mutation;
- dependency audit becomes nonzero;
- signed URL generation fails;
- Worker bundle approaches platform limits.

---

# 23. Performance

## Current optimizations

- Parallel page/API reads.
- Async DB and thread-offloaded sync IBM/Storage calls.
- Four-call canonical inference semaphore.
- Private session pooler connection.
- Compound indexes on common project/stage/status/time paths.
- Keyset event pagination.
- Bounded prompt windows.
- Dynamic Mermaid import.
- Route isolation for Asset Studio.
- No-store prevents private stale data.
- CI and slim/digest Docker build.

## Performance risks

| Risk | Impact | Improvement |
|---|---|---|
| Worker project counts N+1 | Dashboard latency and Data API calls grow per project | One RPC/view/aggregate endpoint or batched query |
| Worker item hydration N+1 | Pipeline calls per item for analysis/signing | PostgREST relation/RPC/batched lookup and bulk signed URLs |
| Worker task-title N+1 | Task board latency per linked task | Relation select or batch item-title map |
| No project/item/task/analysis pagination | Large workspaces create large responses | Cursor pagination and UI incremental load |
| Request-bound AI/images | Long latency, timeout, poor cancellation | Durable Workflows/Queues + progress API |
| No request dedupe/cache | Repeated health/project reads | Carefully scoped SWR/query cache and ETags where safe |
| Client-only protected pages | Slower first useful paint | Authenticated server fetch/BFF only if token boundary remains safe |
| Large marketing component | Public JS/parse cost | Split explorers and lazy-load below-fold modules |
| Large frontend Worker | Deployment/startup pressure | Bundle analyzer and dependency pruning |
| Edge snapshot combines up-to-5,000 item/task dimensions with analyses from only 24 recent items | Analysis coverage and confidence are mathematically inconsistent for larger projects | Project-wide aggregate SQL/RPC; keep 24-item sample only for prompt detail |
| Latest-analysis index is only `(item_id)` | Repeated sort/work for `ORDER BY created_at DESC, id DESC LIMIT 1` | Add reviewed `(item_id, created_at DESC, id DESC)` index |
| Item/task ordered lists lack full compound ordering indexes | Larger project lists sort beyond current project/status prefixes | Measure then add `(project_id, created_at/updated_at)` access-path indexes |
| Event cursor index missing ID suffix | Extra sort/tie work | `(project_id, created_at DESC, id DESC)` index |
| Local in-memory limiter | No global protection | Durable distributed limiter |

## Rendering

- Skeletons prevent blank protected pages.
- Layout shifts are limited by fixed preview/skeleton dimensions.
- Images use `next/image`; artifact images are `unoptimized` because signed/private.
- Code/Mermaid render only when selected.
- No Lighthouse/Core Web Vitals evidence was produced in this audit.

## Database

- Use `EXPLAIN (ANALYZE, BUFFERS)` in a safe environment before changing indexes.
- Avoid adding JSONB indexes until queries require them.
- Keep transactions short around external model calls.
- Use batched relation queries to remove edge N+1 behavior.
- Monitor pool saturation and `pg_stat_statements`; no current automation exists.

## Caching policy

Private application data is intentionally no-store. Safe candidates:

- Public homepage/immutable static assets.
- Public `/live`.
- Short-lived provider health with care.
- Versioned non-sensitive artifacts if authorization is checked before cache keying.

Never cache one user’s project data under a shared key.

---

# 24. Testing

## Test layers

| Layer | Tool | Current scope |
|---|---|---|
| Python unit | Pytest | Parser, agents, Watsonx wrapper, Storage helpers |
| Canonical API integration | httpx + FastAPI + async SQLite | CRUD, auth overrides, analysis, demo, control plane |
| JWT unit | PyJWT-generated keys | Algorithms/claims/key refresh |
| Edge unit/provider shape | Vitest | Rules, request parsing, OpenAI payloads, command planner |
| Frontend unit/static render | Vitest + `react-dom/server` | Safe navigation, Markdown/catalog |
| Type/static | Ruff, ESLint, TypeScript | All authored source |
| Migration static | Alembic heads/offline SQL | Single chain and PostgreSQL compile |
| Bundle | OpenNext/Wrangler dry-run | CI release artifact |
| Dependency/security | pip-audit, npm audit, Gitleaks | Python/npm/history |
| Browser E2E | None | Manual release smoke only |

The nine edge tests call exported rule/provider/planner helpers; they never invoke the default Worker `fetch` handler. Consequently they do not validate production routing, authentication, ownership, CORS, PostgREST/Storage writes, compensation, rate limits, or endpoint error mapping.

## How to run

```bash
# Canonical backend
cd backend
python -m ruff check app tests migrations
python -m pytest tests -q -p no:cacheprovider
python -m pip_audit -r requirements.txt
python -m alembic heads
python -m alembic upgrade head --sql

# Edge API
cd backend/cloudflare
npm ci
npm audit --audit-level=moderate
npm test
npm run typecheck
npm run cf-typecheck
npm run dry-run

# Frontend
cd frontend
npm ci
npm audit --audit-level=moderate
npm run lint
npm test
npm run typecheck
npm run cf-typecheck
npm run build:worker
npm run dry-run
```

## Audit execution results (2026-07-28)

The repository contains 53 current test cases across the three suites (39 canonical, 9 edge, 5 frontend).

| Check | Result |
|---|---|
| Backend Pytest | 39 passed |
| Backend Ruff | Passed |
| Backend pip-audit | No known vulnerabilities |
| Alembic heads | `73ff11ca1f26 (head)` |
| Edge Vitest | 9 passed |
| Edge TypeScript | Passed |
| Edge npm audit | Failed: 3 high |
| Frontend ESLint | Passed |
| Frontend TypeScript/route types | Passed |
| Frontend assertions | 5 passed across 2 files |
| Frontend process exit | Failed after tests: Windows `kill EPERM`, local Node 22.11 below required 22.13 |
| Frontend npm audit | Failed: 20 total (2 moderate, 18 high) |
| Worker binding checks/build/dry-run | Not rerun in this audit; prior release report records pass |
| Browser E2E | Not available |

## Coverage

No coverage tool, threshold, or report is configured. Numeric line/branch coverage is **Information not available from repository inspection**.

## Missing critical tests

1. Real PostgreSQL migration, constraints, triggers, RLS, and grants in CI.
2. Edge authenticated integration against a disposable Supabase project.
3. Browser registration/login/confirmation/deep-link/logout.
4. Private upload/signed preview/download.
5. Complete Asset Studio Markdown/Mermaid/image artifact journey.
6. Replay handoff and source linkage in browser.
7. Cross-tenant browser/API tests for every V2 resource.
8. Edge domain/event partial-failure behavior.
9. Project/item Storage cleanup compensation.
10. Accessibility automation.
11. CSP/security-header assertions.
12. Load/performance/rate-limit tests.
13. Contract parity between Pydantic, Worker, and frontend types.
14. Provider refusal, timeout, malformed JSON, and image failures across both runtimes.

## Recommended test strategy

- Generate a canonical OpenAPI/JSON Schema and test both runtimes against fixtures.
- Add Testcontainers/PostgreSQL or a disposable Supabase integration job.
- Add Playwright for the authenticated release journey.
- Add axe checks to key routes.
- Add fault injection around every multi-write edge flow.
- Add coverage reporting without using a percentage as the only quality metric.

---

# 25. Deployment Guide

## Pre-deployment gate

Do not deploy while required validation is red. As of this document’s audit, npm dependency audits are red and should be remediated first.

Required information:

- Commit SHA.
- Expected Alembic head.
- Cloudflare account/session.
- Supabase migration credentials.
- Existing or ready Worker secrets.
- Production Auth Site URL and callbacks.
- Linux with Node 22.13+.

## Step 1: validate source

Run every command in [Testing](#24-testing), including both npm audits, binding checks, Linux OpenNext build, and both dry-runs. Confirm:

```text
Alembic head: 73ff11ca1f26
No unexpected generated binding diff
No secret in source/history
No unreviewed dependency advisory
```

## Step 2: apply schema

Configure `backend/.env` with production values and a migration-capable connection.

```bash
cd backend
python -m alembic current
python -m alembic heads
python -m alembic upgrade head
python -m alembic current
```

Verify:

- Ten application tables.
- Constraints/indexes/triggers.
- RLS on application and Alembic tables.
- Browser privilege revocation.
- Runtime grants, especially original four tables.
- Event SELECT/INSERT-only runtime privileges.
- Private `assets` bucket and limits.

Run Supabase advisors through the current supported CLI/MCP procedure. The repository has no local Supabase config, so do not invent a parallel migration history.

## Step 3: configure API Worker

Non-secrets are committed in `backend/cloudflare/wrangler.jsonc`. Confirm the frontend origin, Supabase URL, and explicit model IDs.

```bash
cd backend/cloudflare
npx wrangler whoami
npx wrangler secret list
npx wrangler secret put SUPABASE_SECRET_KEY
npx wrangler secret put OPENAI_API_KEY
```

## Step 4: deploy API

```bash
npm ci
npm test
npm run typecheck
npm run cf-typecheck
npm run dry-run
npm run deploy
```

Record the Worker version ID.

Public smoke:

```bash
curl -i https://storyops-api.ukexe06.workers.dev/live
curl -i https://storyops-api.ukexe06.workers.dev/health
```

Authenticated smoke must cover project/item/analysis/tasks, console, run steps, artifacts, events, and cross-tenant `404`.

## Step 5: configure frontend build

The same values must be present at build time:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=<public project URL>
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<public publishable key>
NEXT_PUBLIC_API_URL=https://storyops-api.ukexe06.workers.dev/api/v1
```

Generate/check bindings after config changes:

```bash
cd frontend
npm run cf-typegen
npm run cf-typecheck
```

## Step 6: deploy frontend

```bash
npm ci
npm run lint
npm test
npm run typecheck
npm run cf-typecheck
npm run build:worker
npm run dry-run
npm run deploy
```

Record version ID and inspect response headers.

## Step 7: configure Supabase Auth

Repository-recorded values:

- Site URL: `https://storyops.ukexe06.workers.dev`
- Production callback: `https://storyops.ukexe06.workers.dev/auth/confirm`
- Local callback: `http://localhost:3000/auth/confirm`

Test a real confirmation email. Auth settings are external and cannot be proven by source.

## Step 8: acceptance

Follow `docs/demo-walkthrough.md`:

1. Register/sign in.
2. Confirm active provider.
3. Seed demo.
4. Inspect pipeline.
5. Open brief/script/asset analyses.
6. Move a task.
7. Generate report and Mermaid artifact.
8. Generate private visual.
9. Reload workflow steps.
10. Download/copy artifacts.
11. Create replay plan.
12. Sign out/in and verify persistence.
13. Check 320 px and keyboard behavior.
14. Inspect logs for errors/fallbacks and sensitive data.

## Staging

No staging Worker names, URLs, Supabase project, branch mapping, or secret set is committed. A safe staging design should use separate Workers and a separate Supabase project; do not point unreviewed schema/provider code at production.

## Scaling

Before broad access:

- Replace process-local limits.
- Move long work to durable execution.
- Add pagination/batching.
- Add budgets and provider telemetry.
- Set DB pool/connection limits.
- Add alerts and fallback-rate monitoring.

## Rollback

```bash
cd <affected-worker-directory>
npx wrangler versions list
npx wrangler rollback
```

Rollback frontend first for UI/API incompatibility, API second. Keep additive DB changes and forward-fix schema. Re-run smoke tests.

## Optional FastAPI/Render deployment

1. Provide every declared secret/non-secret variable.
2. Confirm real IBM credentials and model entitlement.
3. Validate Docker image as non-root.
4. Apply migration through Render pre-deploy.
5. Verify `/live`, `/health`, OpenAPI disabled in production.
6. Point a test frontend at its `/api/v1`.
7. Verify canonical differences, especially no binary image generation.

Do not route production traffic to this path solely because `render.yaml` exists.

---

# 26. Local Setup Guide

## Prerequisites

Install:

- Git.
- Python 3.11.
- Node.js 22.13.0 or newer and npm.
- A Supabase project.
- Optional Docker.
- Optional IBM Cloud/watsonx credentials for canonical model-backed analysis.
- Optional OpenAI key for local edge hosted inference.
- Optional Cloudflare account only for Worker preview/deploy.

No local database stack is included; setup uses an external Supabase project.

## 1. Clone

```bash
git clone https://github.com/ukexe/Storyops_studio.git
cd Storyops_studio
git status
```

## 2. Create/configure Supabase

1. Create a project.
2. Obtain:
   - project URL;
   - publishable key;
   - secret key;
   - session-pooler connection string on port 5432;
   - JWKS URL.
3. Configure Auth Site URL/callbacks for `http://localhost:3000`.
4. Do not manually create application tables.

## 3. Configure canonical backend

PowerShell:

```powershell
Copy-Item backend\.env.example backend\.env
```

macOS/Linux:

```bash
cp backend/.env.example backend/.env
```

Fill every value. Although IBM deployment is described as optional, current `Settings` requires nonblank watsonx values even for migrations/startup. Without real credentials, placeholders may permit import but health/model analysis will fail; deterministic edit/performance/feedback and CRUD can still be developed.

## 4. Install and migrate backend

PowerShell:

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m alembic heads
python -m alembic upgrade head
```

macOS/Linux activation:

```bash
source .venv/bin/activate
```

Expected head: `73ff11ca1f26`.

## 5. Start FastAPI

```bash
python -m uvicorn app.main:app --reload
```

Verify:

- `http://localhost:8000/live`
- `http://localhost:8000/health`
- `http://localhost:8000/docs` in development

Database must be connected for application use. Watsonx can report error while CRUD remains available.

## 6. Configure/start frontend

In a second terminal:

```powershell
Copy-Item frontend\.env.local.example frontend\.env.local
cd frontend
npm ci
npm run dev
```

Set the frontend Supabase values and:

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
```

Open `http://localhost:3000`.

## 7. Verify user flow

1. Register.
2. Confirm email if required.
3. Sign in.
4. Create a project.
5. Add brief/script/edit/metric data.
6. Run rules-based edit/metric analysis or Granite-backed analysis if configured.
7. Verify task update.

## Optional: local production edge API

```powershell
Copy-Item backend\cloudflare\.dev.vars.example backend\cloudflare\.dev.vars
cd backend\cloudflare
npm ci
npm run dev
```

Fill `SUPABASE_SECRET_KEY`; leave OpenAI absent to exercise rules or provide it locally without committing. Use the URL printed by Wrangler and set frontend `NEXT_PUBLIC_API_URL` to its `/api/v1`. Non-secret Worker vars currently point at the repository’s configured production project/origin; for safe local development, use an explicit local Wrangler environment/config rather than accidentally writing production data.

## Optional: Docker

```bash
docker build -t storyops-backend:local backend
docker run --rm -p 8000:8000 --env-file backend/.env storyops-backend:local
```

Migrate before running the container.

## Local validation

Run the commands in [Testing](#24-testing). On Windows:

- Use Node 22.13+.
- If a process-cleanup `EPERM` follows successful assertions/compilation, verify no child process remains, rerun on the required Node, and use Linux CI as release authority.

---

# 27. Troubleshooting Guide

| Issue | Cause | Diagnosis | Fix |
|---|---|---|---|
| Backend import fails on settings | Missing/blank `.env` value | Read Pydantic error | Fill every `backend/.env` variable |
| Alembic fails before DB access | Same settings coupling | Run from `backend`, inspect env | Fill watsonx/Supabase placeholders plus valid DB |
| DB health `503` | Bad URL/network/schema/pooler | `/live` still 200; backend logs | Use `postgresql+asyncpg`, session pooler 5432, migrate head |
| Watsonx health error | Placeholder key/model entitlement/region | Backend logs, model catalog | Supply valid credentials/model or use rules/local edge |
| Dashboard login loop | Wrong frontend Supabase project/callback/cookies | Check env and Auth redirect | Align project URL/key, allow callback, clear stale cookies |
| API `401` | Missing/expired/wrong-project JWT | Browser network Authorization and API issuer | Sign in again; align frontend/backend Supabase |
| Cross-tenant ID `404` | Expected privacy behavior | Test with owned ID | Use correct project; do not change to `403` |
| Project/item validation `422` | Invalid fixed value or missing type evidence | Read joined detail | Match constants and required text/metadata/file |
| Upload `413`/`422` | >10 MB or unsupported magic | Inspect actual bytes, not filename | Re-encode JPEG/PNG/GIF/WebP under limit |
| Preview unavailable | Expired signing, bad prefix, Storage failure | Reload item; inspect sanitized logs | Verify private bucket/path and backend key; reload for new URL |
| Analysis has `storyops/edge-*` | OpenAI missing/timeout/refusal/invalid output | `/health`, fallback log | Configure model/key; verify provider; fallback is safe |
| Console has rules model ID | Hosted console generation failed/unconfigured | `openai_console_fallback` | Verify key/model/request access |
| Canonical item analysis `502` | Granite failure/invalid JSON | Backend warning | Verify models/credentials; improve prompt/provider; retry |
| Duplicate demo conflict | Concurrent edge seed/read-insert race | Data error and unique index | Retry; improve edge upsert/conflict-read flow |
| Task optimistic move snaps back | PATCH failed/session expired | UI alert/network status | Reauthenticate or fix API; rollback is intentional |
| Event cursor `422` | Corrupt/non-StoryOps cursor | Remove query | Reload first page |
| Mermaid unavailable | Invalid/unsafe source | Expand “View diagram source” | Correct Mermaid; preserve strict mode |
| Artifact image download opens tab | Fetch/CORS failed | Browser console/network | Use opened signed URL; verify Storage CORS |
| `npm audit` fails | Newly disclosed transitive/direct vulnerabilities | Read package/advisory chains | Upgrade direct deps and lockfiles; do not force blindly |
| Vitest `kill EPERM` on Windows | Child process cleanup/Node mismatch | Assertions passed before stack; check `node --version` | Install required Node 22.13+, terminate stale process, use Linux CI |
| OpenNext build lacks env | `NEXT_PUBLIC_*` absent at build | Build throws explicit error | Export all three values before build |
| CORS failure | Origin not exact | Browser console/preflight | Set exact scheme/host without accidental mismatch |
| Edge local run writes production | Committed non-secret vars point to production project | Inspect Wrangler config | Create safe local environment/project before mutations |
| Project delete leaves object | Best-effort cleanup failure | Storage object remains | Remove verified project-prefixed orphan; add reconciliation job |
| Edge mutation lacks event | Independent PostgREST calls failed after mutation | Domain row exists, event absent | Repair through governed process; add transactional RPC/outbox |
| No v2.1 tag | Release metadata incomplete | `git tag --list` | Create/push tag only through approved release procedure |

Useful diagnostics:

```bash
node --version
python --version
npx wrangler --version
python -m alembic current
python -m alembic heads
npm audit --audit-level=moderate
python -m pip_audit -r requirements.txt
```

Never paste JWTs, secrets, DB URLs, private assets, or full provider errors into public issues.

---

# 28. Design Decisions

## Decision record

| Decision | Rationale | Trade-off / rejected alternative |
|---|---|---|
| Preserve StoryOps as first vertical | Existing working creative pipeline was stronger than replacing it | V2 layers onto legacy concepts and increases scope |
| Add reusable control-plane primitives | Conversations/runs/steps/artifacts/events enable explainability and future verticals | More tables/contracts before durable execution exists |
| Production Worker + canonical FastAPI | Live edge reliability plus real IBM SDK path | Duplicate business logic and contract drift |
| OpenAI disclosed in production | Valid available hosted inference and image generation | Must not imply Granite production output |
| Deterministic fallback | Demo/workflows remain useful and auditable | Lower sophistication; heuristics can be simplistic |
| Fixed stages in code | Stable workflow, no join/config overhead | No custom workflow order without coordinated change |
| No public users table | Auth subject supplies identity for MVP | No profile/org lifecycle and no FK cascade |
| Backend-only app tables | One authorization boundary for privileged writes | Every route must implement ownership correctly |
| Private object paths + signed reads | Protect creative assets | Signing overhead and cleanup complexity |
| Synchronous analysis | Simple immediate contract, no polling | Request latency/timeouts and limited scale |
| Events append-only at runtime | Preserve audit and replay semantics | Corrections need forward migration/new event |
| Project is purge boundary | Simple hard-delete/data lifecycle | No legal hold or cross-project audit retention |
| Replay creates a new run | Historical evidence remains immutable | Does not yet re-execute/compensate actions |
| No chain-of-thought | Security/provider correctness | Explainability must use objectives/evidence/receipts instead |
| Strict model schemas | Predictable persistence/UI/tasks | Provider/schema coupling and fallback when slightly malformed |
| Command keyword planner | Deterministic, transparent, cheap | Ambiguous language and duplicated TS/Python route tables |
| No model mutation tools | Prevent unauthorized autonomous changes | Current “agentic” behavior is planning/generation, not arbitrary action |
| Manual deploy, schema first | Keeps hackathon release controlled | No automated staging/promotion |
| Alembic sole authority | One auditable schema chain | Supabase CLI workflows must adapt around Python settings |
| Hard deletes | Simpler MVP lifecycle | Recovery/audit retention relies on backups; Storage orphans possible |
| No drag-and-drop | Accessible/simple task mutation | Less familiar Kanban interaction |

## Lessons learned from repository history

- Production and canonical providers must be named explicitly in every UI/doc.
- Build/test results are time-bound; dependency claims need audit dates.
- V2 foundation labels prevent roadmap simulations from becoming misleading product claims.
- Event provenance is useful only if mutations and events share reliable transaction semantics.
- Dual implementations need generated contracts, not only discipline.
- Windows build cleanup can obscure otherwise successful checks; Linux release parity matters.
- Private Storage requires path validation at every sign/download/delete call, not only bucket privacy.

---

# 29. Known Issues

## Prioritized findings

| Priority | Issue | Impact | Recommended action |
|---|---|---|---|
| P0 | Frontend npm audit: 20 findings including pinned Next 16.2.10 advisory ranges | Potential runtime/build security exposure; release gate red | Upgrade fixed Next/OpenNext/Wrangler chains and fully revalidate |
| P0 | Edge npm audit: 3 high findings through Wrangler/Miniflare/Sharp | Developer/CI supply-chain exposure | Upgrade Wrangler/toolchain and lockfile |
| P1 | Worker multi-write operations are not transactionally atomic with events | Domain mutation can exist without event; partial traces possible | Use transactional Postgres RPC/service or outbox/idempotency pattern |
| P1 | Three manually duplicated API contracts | Runtime drift/security inconsistency | Generate shared OpenAPI/JSON Schema client/server fixtures |
| P1 | Analyses have no source revision/hash and remain “latest” after item edits | Users can act on stale findings that describe old evidence | Persist source revision/hash and expose stale/current state |
| P1 | Edge control-plane `analyzed_items`/analysis-record counts cover only the 24 recent context items while total items can cover 5,000 | Coverage, deterministic confidence, reports, and recommendations are wrong for larger projects | Use project-wide aggregate SQL/RPC and keep context samples separate |
| P1 | Process-local rate limits only | Public abuse/cost exposure under distributed Workers | Durable distributed quotas and project/user budgets |
| P1 | No authenticated browser E2E | Critical Auth/private artifact/replay regressions can escape | Add Playwright + disposable environment |
| P1 | Edge tests do not invoke the Worker `fetch` handler | Production auth, ownership, routing, CORS, persistence, Storage, errors, limits, and pagination are effectively untested | Add workerd/Miniflare route tests plus disposable Supabase integration |
| P1 | Current migrations do not explicitly grant original four tables to backend roles | Fresh-project portability may depend on external defaults | Add reviewed forward grant migration after inspecting live grants |
| P1 | Alembic and FastAPI share `DATABASE_URL` with no encoded migration/runtime role separation | Runtime may retain DDL/grant privileges broader than necessary | Introduce a migration-only credential and reproducible least-privilege runtime role |
| P1 | No backup/recovery/retention/account deletion policy | Data-loss/compliance uncertainty | Define RPO/RTO, PITR, drills, erasure, retention |
| P2 | Worker N+1 project/item/task reads | Latency and Data API subrequests grow | Batch/RPC/relation queries |
| P2 | Legacy lists unpaginated | Large responses/memory/latency | Add cursor pagination and frontend incremental loading |
| P2 | Long AI/image work is request-bound | Timeout/cancellation/retry limits | Cloudflare Workflows/Queues + durable job UI |
| P2 | Frontend `NEXT_PUBLIC_*` values and CSP are build-time, while manual deploy does not deterministically source/pin the production environment | A valid build can target the wrong API/Supabase project or CSP origins | Add explicit environment-specific build configuration and staged promotion |
| P2 | Canonical settings require watsonx for schema/CRUD startup | Onboarding and migration friction | Split provider settings or make optional with explicit mode |
| P2 | Production DB validation still permits SQLite and does not enforce PostgreSQL TLS/port 5432 | Misconfiguration can pass startup validation despite violating deployment policy | Require PostgreSQL+asyncpg, TLS, and approved pooler host/port in production |
| P2 | Canonical URL validation permits credential authority; edge rejects | Contract/security inconsistency | Align canonical validator |
| P2 | Edge metadata validation lacks canonical depth limit | Deep JSON resource risk/drift | Shared validator/depth check |
| P2 | Multipart limits are enforced after/based on buffering and declared length | Chunked oversized bodies can consume memory before rejection | Add an actual streaming/request-cap boundary and lower provider image limits |
| P2 | Edge item signing/vision download accepts any syntactically valid UUID-prefixed path rather than verifying the item’s project prefix | Corrupted/privileged-inserted data could expose another project’s object | Reuse the artifact project-prefix validator for every item Storage operation |
| P2 | Edge invalid task status filter differs from FastAPI | Contract inconsistency | Validate enum at edge |
| P2 | Canonical/edge edit malformed-scene behavior differs | Different analysis semantics | Shared test vectors/rules |
| P2 | Generated-task deduplication is a read-then-insert without a uniqueness constraint | Concurrent analyses can create duplicate open tasks | Add an idempotency/source key or suitable partial uniqueness strategy |
| P2 | Canonical item analysis/demo can hold a DB transaction during external inference | Connection/lock pressure during 90-second provider calls | Commit read state before provider I/O and begin a bounded write transaction afterward |
| P2 | Limited message reads return the oldest messages, not the latest window | Long conversations lose recent context/UI history after the limit | Query newest rows with a cursor, then reverse for display |
| P2 | No global metrics/alerts/SLOs | Provider/data degradation can go unnoticed | Instrument fallback, latency, errors, cost |
| P2 | No v2.1.0 Git tag despite source release | Release provenance ambiguity | Publish approved tag/release evidence |
| P2 | Some homepage “V2 foundation” architecture copy lists approval, undo/compensation, embeddings, retrieval, patterns, graph enrichment, forecasting, and cost audit behavior that is otherwise roadmap | Judges/users can read foundation labels as implemented capability | Split present primitives from future responsibilities and label every future behavior Roadmap |
| P2 | Bob usage is documented through rules/narrative/artifacts, but no genuine Bob session export/screenshot or executable Bob CLI hook is committed | Challenge “primary tool” proof is incomplete | Add genuine permitted evidence to the submission package and remove any unsupported hook claim |
| P3 | Windows Vitest cleanup failure under below-minimum Node | Local developer confusion | Standardize Node 22.13+, document/reproduce upstream issue |
| P3 | Event “reversible” has no undo API | UI wording may overstate capability | Call it receipt/compensatable or build approval/undo service |
| P3 | Pause/approval/status/version fields lack mutation workflows | Foundation fields can imply more behavior | Keep maturity labels; implement only as vertical slices |
| P3 | Artifact SHA-256 excludes image bytes | Incomplete media integrity evidence | Store binary hash/size after upload |
| P3 | Cleanup can orphan Storage or break references | Storage/data inconsistency | Add idempotent reconciliation and safer ordering |
| P3 | Historical docs contain stale details | New maintainers may follow obsolete schema/provider claims | Use this KT/current docs and periodically prune/archive |
| P3 | GitHub Actions use major tags, not commit SHA | Workflow supply-chain drift | Pin reviewed SHAs where policy requires |
| P3 | Edge binding checks use a duplicate `wrangler.types.jsonc` and manually declared secrets | Deployment config can drift while CI type freshness still passes | Generate from/check the actual deployment config or add a parity assertion |

## Known product limitations

- Single owner only.
- No collaboration/approval.
- No streaming.
- No durable execution.
- No semantic intelligence/RAG.
- No image editing/audio/video/PPTX/PDF.
- No staging.
- No automated deployment.
- No public demo video URL committed.
- Optional canonical production is not evidenced as deployed.

## Information not available from repository inspection

- Current live Worker/Supabase health after 2026-07-19.
- Cloudflare/Supabase/OpenAI/IBM account plans, quotas, region details, costs.
- Branch protection and required GitHub checks.
- Actual backup/PITR/restore settings.
- Secret rotation dates.
- Auth MFA/leaked-password settings.
- Production traffic, latency, errors, cost, users, or business outcomes.
- Final challenge submission/video status.

---

# 30. Future Roadmap

## Immediate: security and release integrity

1. Resolve current npm advisories.
2. Re-run all Linux release gates and browser acceptance.
3. Publish coherent v2.1 tag/release evidence.
4. Encode fresh-project database grants.
5. Add E2E for Auth, private images, artifacts, and replay.

## Short term: operational hardening

- Generated shared API contract.
- Batch edge reads and paginate legacy collections.
- Distributed rate limits, budgets, and cost telemetry.
- Fallback/error/latency/SLO dashboards and alerts.
- Storage reconciliation.
- Staging environment and promotion runbook.
- Account deletion, retention, backup, restore drill.

## Medium term: enterprise control plane

- Organizations, memberships, roles, assignments.
- Comments, approvals, artifact state transitions.
- Human-in-the-loop policy and action receipts.
- Durable Agent session for real-time state.
- Durable Workflow/Queue execution for retries, pause/resume/cancel.
- Resumable progress/streaming.
- Provider policy, data residency, SSO/MFA.

## Medium term: intelligence fabric

Dependency order:

1. `sources`
2. `source_versions`
3. `source_chunks` with location/parser metadata
4. retryable embedding jobs
5. vector records/index
6. authorized hybrid retrieval
7. pattern candidates/evidence/scoring
8. duplicate detection/clustering
9. knowledge nodes/edges
10. permission-aware project Knowledge map

Every output must carry source version, evidence location/path, model/tool, prompt/policy, confidence/contradictions/freshness/coverage, and correlation/causation.

## Long term: governed generation and impact

- Sandboxed repository manifests and generation.
- Architecture/security/test review gates.
- Signed/exportable artifact bundles.
- NLE, social, storage, GitHub, and enterprise integrations.
- Impact observations, metric definitions, assumptions, forecasts, confidence ranges, sensitivity analysis.
- Cross-project portfolio intelligence.

## Roadmap exit criteria

A roadmap capability becomes “Live” only when it has:

- durable schema;
- authorized execution;
- failure/retry behavior;
- model/tool audit IDs;
- evidence/confidence contract;
- tests including ownership/failure;
- production UI;
- observability;
- deployment and demo acceptance;
- updated documentation.

---

# 31. Frequently Asked Questions

## Product and judging

### 1. What is StoryOps Studio in one sentence?

An explainable AI operating layer that turns creative evidence into specialist analysis, linked work, reusable project assets, and an auditable timeline.

### 2. Who is the primary user?

Creative operations teams—especially YouTube teams, boutique agencies, studios, and in-house marketing groups—who coordinate briefs, scripts, visuals, edits, reviews, and performance.

### 3. Is this primarily a content generator?

No. Its core value is coordination, quality analysis, accountability, and learning. V2.1 can generate documents, diagrams, code, analytics, and images, but these remain project-grounded workflow artifacts.

### 4. Why is AI necessary?

Briefs, scripts, images, notes, and metrics are heterogeneous and contextual. Fixed forms can store them, while specialist models/rules can identify ambiguity, narrative risk, visual issues, and high-leverage action.

### 5. What makes it more than a chat wrapper?

A command is authorized, grounded in owned evidence, routed, validated, persisted as messages/runs/steps/artifacts/events, and exposed with model/tool/confidence provenance. Chat text is only one projection of the workflow.

### 6. What is the hackathon alignment?

The project targets “Reimagine Creative Industries with AI,” uses IBM Bob visibly across the SDLC, retains a real watsonx/Granite implementation, and demonstrates an end-to-end agentic workflow.

### 7. How was IBM Bob used?

Repository evidence records Bob-assisted problem research, plans, architecture, scaffolding, implementation, debugging, refactoring, tests, CI, and documentation. `.bob/` stores mode constraints; it is not telemetry.

### 8. Does production use IBM Granite?

The recorded live API uses OpenAI and explicit deterministic fallback. Granite is implemented in the canonical FastAPI path and must not be misrepresented as the live provider unless that path is deployed.

### 9. Why use OpenAI at all?

Repository history states it was the available disclosed production provider for structured text, high-detail vision, and image generation. The project preserves IBM alignment through Bob and the canonical Granite runtime.

### 10. What is currently roadmap-only?

Durable background execution, organizations/RBAC, semantic search/RAG, embeddings, pattern clustering, Knowledge map persistence, repository generation, impact forecasting, and enterprise integrations.

## Architecture and runtime

### 11. Why are there two backends?

The Worker is the production adapter optimized for Cloudflare/Supabase/OpenAI. FastAPI is the canonical Python/Granite implementation and optional deployment. They implement the same conceptual contract.

### 12. Do the backends call each other?

No. They are alternatives. The frontend points to one `NEXT_PUBLIC_API_URL`.

### 13. Is this a microservice architecture?

No. It is a modular monorepo with one frontend, one selected API runtime, managed Supabase services, and external model providers.

### 14. Is it Clean Architecture?

Only partially. Boundaries exist, but models depend on SQLAlchemy and legacy business logic remains in routers. It is intentionally pragmatic for MVP scope.

### 15. Why is the production API one large Worker module?

It enabled rapid parity and deployment. The trade-off is maintainability, duplicated validation, and N+1 behavior; domain route/service extraction is recommended.

### 16. What is the source of truth for API contracts?

Today there are three manual representations: Pydantic, Worker TypeScript, and frontend types/client. No generated source exists; current code plus tests is authoritative.

### 17. What happens at FastAPI startup?

Settings and engine initialize at import, lifespan checks DB and required Granite models with timeouts, logs status, then serves. AI/DB check failure does not kill the process; `/health` reports DB readiness.

### 18. What happens at shutdown?

FastAPI disposes the async SQLAlchemy engine. Workers have no explicit shutdown lifecycle.

### 19. Why are stages constants?

The seven-stage order is stable and product-defining. Constants eliminate a table/join/config layer, at the cost of coordinated change when stages evolve.

### 20. Can projects customize stages?

No. Custom stage/order support would require a deliberate product/schema/API/UI migration.

## Authentication and tenancy

### 21. Who issues credentials?

Supabase Auth. StoryOps never implements a password/token issuance endpoint.

### 22. How does the API validate identity?

Worker calls Supabase Auth `getUser`; FastAPI verifies signed JWT claims against cached JWKS.

### 23. Why return `404` for another user’s object?

It avoids revealing whether the resource exists, reducing cross-tenant enumeration.

### 24. Does RLS authorize each user row?

No user-facing table policies are used. RLS is enabled and browser privileges are revoked; privileged APIs perform ownership checks.

### 25. Is the Supabase publishable key safe in source?

Yes; it is intentionally public and constrained by Auth/service policy. The secret/service key must never be exposed.

### 26. Does user deletion remove project data?

Not automatically. `owner_id` has no FK to `auth.users`; an account-erasure workflow is missing.

### 27. Is OAuth or enterprise SSO supported?

No. Current UI implements email/password and email confirmation.

### 28. Is MFA enforced?

No enforcement is represented in source. Supabase account settings are external and not known from inspection.

## Data and files

### 29. Where is durable state stored?

Supabase PostgreSQL stores all domain/control-plane records; private Supabase Storage stores uploaded/generated images.

### 30. Why store an object path rather than a signed URL?

Signed URLs expire. A stable private project path can be authorized and re-signed on every response.

### 31. How long do signed URLs last?

3,600 seconds.

### 32. What image formats are supported?

JPEG, PNG, GIF, and WebP uploads. Generated images are requested as JPEG but JPEG/PNG/WebP output magic is accepted.

### 33. What happens when an item is deleted?

Its analyses cascade, linked tasks become unlinked, an event remains at project scope, and Storage cleanup is attempted.

### 34. What happens when a project is deleted?

All its rows—including events—cascade, and known uploaded/generated object paths are removed. It is the current purge boundary.

### 35. Are events truly immutable?

Runtime roles cannot update/delete them after the head migration. Database owners/migrations and project cascade can still change/remove them; there is no cryptographic chain.

### 36. Are backups configured?

No backup settings/runbook are committed. Supabase operations must define and verify them.

## Agents and AI

### 37. How is an item agent selected?

Exactly by `item.type` through the canonical `AGENT_MAP` or edge switch. There is no model-selected item dispatch.

### 38. Which agents are model-backed?

Production routes every item to OpenAI when configured. Canonical Brief, Script, and Asset are Granite-backed; Edit, Performance, and Feedback are deterministic.

### 39. What happens if OpenAI fails?

Production logs a bounded failure and persists an explicit deterministic `storyops/edge-*` or control-plane rules result.

### 40. What happens if Granite fails?

Canonical Brief/Script/Asset analysis returns a sanitized `502` without committing output. Canonical Asset Studio catches provider/parse failures and uses deterministic generation.

### 41. Does the system store chain-of-thought?

No. It stores objectives, selected tools, safe step summaries, evidence, confidence, failures, and outcomes.

### 42. What is “memory” in the console?

Durable conversation messages and project records. Only a bounded recent subset enters each prompt.

### 43. Is there RAG?

No. Context is direct relational retrieval; no chunks, embeddings, vector search, or citations exist.

### 44. Can the model mutate tasks or projects?

No. Current model-side generation is non-mutating. Server code owns all writes, and UI intents only navigate/highlight/refresh.

### 45. How are prompt injections handled?

Production/control-plane prompts mark creative evidence untrusted, inputs are bounded, outputs are strict, and there are no arbitrary tools. Canonical item prompts should be made equally explicit.

### 46. What does confidence mean?

Hosted confidence is model-returned and range-validated. Deterministic confidence is a transparent evidence-coverage heuristic; neither is externally calibrated.

### 47. How is image generation audited?

Artifact/run/message metadata records image and orchestrator model IDs, response ID, usage, latency, prompt version, revised prompt, size, and quality.

### 48. Does `store:false` mean no data ever leaves StoryOps?

No. Input is still sent to the provider for inference. It instructs the API not to retain the response under that feature; provider contracts/telemetry are external.

## Control plane, timeline, and replay

### 49. What is a workflow run?

A durable record of one console objective, lifecycle state, progress, specialist, model/prompt, confidence, timing, and optional replay source.

### 50. What is a workflow step?

An ordered safe receipt for a selected local tool/specialist, with bounded input/output summaries, confidence, dependencies, and timing.

### 51. Are pause/resume/approval implemented?

The schema has states for them, but there are no endpoints/runtime transitions. They are foundation fields, not live execution.

### 52. What is an artifact?

A versioned project output with type/title/content/format/status and optional private media, plus source message/conversation/run/model/prompt/hash/snapshot lineage.

### 53. What does replay do?

It creates a new run linked to a source run/event, loads persisted source evidence plus current project evidence, and asks the specialist to compare/plan/generate.

### 54. Does replay rerun prior mutations automatically?

No. There is no action receipt executor or compensating-operation engine.

### 55. What does `is_reversible` mean?

It marks that before/after data exists and a compensating action could be designed. No current undo endpoint consumes it.

### 56. Why use correlation and causation IDs?

Correlation groups a complete request/workflow; causation links an event to the direct event that triggered it. Together they support trace/replay explanations.

## Development, testing, and operations

### 57. What should a new engineer read first?

`MASTER_KT.md`, root `AGENTS.md`, current `README.md`, `docs/architecture.md`, and the V2 architecture before changing the control plane.

### 58. How do I make a schema change?

Create one forward Alembic revision, add constraints/indexes/RLS/grants, align models/contracts, compile full SQL, test PostgreSQL behavior, and deploy schema before APIs.

### 59. Why did frontend tests exit nonzero despite passing assertions?

The audit host used Node 22.11, below the required 22.13, and Vitest hit Windows `kill EPERM` during child cleanup after five passing assertions. Fix the runtime and use Linux CI for release judgment.

### 60. Is the current dependency audit clean?

No. Python is clean as of the audit, while edge/frontend npm audits report high findings. The older release report is a historical result.

### 61. Is v2.1 tagged?

No. Source/docs say 2.1.0, but current Git tags stop at v2.0.0.

### 62. How is production deployed?

Manually and schema-first: migrate Supabase, deploy/smoke the API Worker, build/deploy/smoke the frontend Worker, then preserve release evidence.

### 63. Is there a staging environment?

No staging configuration is committed.

### 64. What is the biggest architectural debt?

Duplicated backend contracts/logic plus non-transactional multi-write edge operations. They create drift and audit consistency risk.

### 65. What is the highest-value next feature?

Before product expansion, resolve security advisories and add generated contracts, E2E, distributed limits, and observability. Durable execution follows that foundation.

---

# 32. Glossary

| Term | Meaning in StoryOps |
|---|---|
| Agent | Stateless specialist implementation or control-plane specialist label that analyzes evidence or generates an output. |
| Agentic | Multi-step, tool/role-aware behavior with persisted objectives, traces, and outcomes—not unrestricted autonomy. |
| Alembic | Python schema migration system and sole StoryOps schema authority. |
| Analysis | Persisted specialist result containing summary, recommendations, metrics, and model ID. |
| Analysis coverage | Number of distinct analyzed items divided by total project items. |
| API adapter | Production Cloudflare implementation of the canonical REST contract. |
| App Router | Next.js file-system routing model used under `frontend/app`. |
| Artifact | Durable generated document, diagram, code, JSON, text, analytics, or image with lineage. |
| ASGI | Python async server interface used by FastAPI/Uvicorn. |
| Asset | Image item or a broader generated project artifact, depending on context. |
| Asset Studio | Authenticated project-aware console that creates analyses and reusable artifacts. |
| Audit ID | Fully qualified `model_id`/ruleset identifier persisted with output. |
| Authorization | Decision that an authenticated user owns the project/resource. |
| Bearer token | Supabase access JWT sent in the HTTP Authorization header. |
| Bob | IBM AI SDLC partner used for planning, implementation, testing, and docs. |
| BOLA / IDOR | Broken object-level authorization; mitigated by owned-project checks and cross-tenant `404`. |
| Canonical backend | FastAPI/SQLAlchemy/watsonx implementation retained as reference/optional runtime. |
| Causation ID | Event ID that directly caused another event. |
| CI | GitHub Actions validation on push/pull request. |
| CD | Deployment/promotion process; mostly manual for Cloudflare here. |
| Clean Architecture | Dependency-boundary style; StoryOps uses pragmatic layering, not a strict implementation. |
| Cloudflare Worker | Edge runtime hosting the production frontend or API. |
| Command planner | Deterministic keyword router that selects Asset Studio intent/specialist/tools. |
| Compensation | Best-effort deletion/reversal after a multi-step failure. |
| Confidence | 0–1 output estimate, model-returned or deterministic coverage heuristic. |
| Content Security Policy (CSP) | Browser header restricting executable/content origins. |
| Context snapshot | Bounded owned project evidence supplied to a console specialist. |
| Control plane | Conversations, messages, runs, steps, artifacts, events, routing, and policy around AI work. |
| Correlation ID | UUID grouping events from one request/workflow. |
| CORS | Browser cross-origin access policy, restricted to configured frontend origin. |
| CRUD | Create, read, update, delete domain operations. |
| Cursor pagination | Keyset paging using encoded final timestamp/UUID rather than offsets. |
| Data API | Supabase PostgREST interface used by the Worker. |
| Deterministic fallback | Local rules that return predictable audited output if a hosted provider fails. |
| Durable | Persisted across requests/restarts in Supabase, as opposed to process memory. |
| E2E | End-to-end browser/system testing; currently manual/missing as automation. |
| Embedding | Vector representation planned for semantic retrieval; not implemented. |
| Event ledger | `workspace_events` application append-only history. |
| Evidence | Owned project items, analyses, tasks, messages, artifacts, and prior-run records used to support output. |
| FastAPI | Canonical Python web framework. |
| GFM | GitHub Flavored Markdown support for tables and related syntax. |
| Gitleaks | CI secret-history scanner. |
| Granite | IBM foundation-model family used in the canonical path. |
| Hard delete | Physical row removal rather than soft-delete flagging. |
| HSTS | Header instructing browsers to use HTTPS. |
| Hydration | Client activation of rendered React and, in code, adding signed URL/latest-analysis fields to records. |
| IBM watsonx.ai | IBM model service used through its Python SDK. |
| Idempotent | Repeating an operation yields the same logical result; demo seed uses owner/version uniqueness. |
| Image magic bytes | File signature used to trust actual format rather than filename/MIME claim. |
| Inference | Hosted/local model execution over supplied input. |
| JWKS | JSON Web Key Set used to verify signed Supabase JWTs. |
| JWT | Signed JSON token carrying user subject and required claims. |
| Keyset pagination | See cursor pagination. |
| Knowledge map | Planned graph of project knowledge and evidence; not persisted today. |
| Lineage | Links from output to project, conversation, message, run, model, prompt, and source evidence. |
| Liveness | Whether runtime answers; `/live`. |
| LLM | Large language model. |
| MCP | Model Context Protocol; vendored Supabase skill discusses it, but StoryOps runtime is not an MCP server/client. |
| Metadata | Bounded JSONB attached to items/messages/artifacts/events. |
| Migration head | Latest Alembic revision expected by the API. |
| Multimodal | Model processing of text and image input. |
| N+1 query | One list query followed by one query per record; present in edge hydration paths. |
| NLE | Non-linear video editor; StoryOps accepts guided timeline metadata but no NLE plugin. |
| OpenNext | Adapter that packages Next.js for Cloudflare Workers. |
| OpenAI Responses API | Production hosted endpoint for structured text, vision, and image tool calls. |
| Ownership boundary | Requirement to establish the caller’s owned project before child access. |
| PKCE | Authorization code flow supported by Supabase callback exchange. |
| PostgREST | REST layer exposing PostgreSQL used by Supabase JS. |
| Prompt injection | Untrusted content attempting to override system instructions. |
| Prompt version | Audit label `storyops-asset-studio-v2`. |
| Provider | Hosted model platform such as OpenAI or IBM watsonx.ai. |
| Publishable key | Browser-safe Supabase project key; not the privileged secret key. |
| RAG | Retrieval-augmented generation; not implemented. |
| Rate limiter | Current in-memory sliding-window load control. |
| RLS | PostgreSQL Row-Level Security; enabled while browser table grants are revoked. |
| Readiness | Required dependency status; `/health`. |
| Replay | New source-linked run that compares/generates from historical and current evidence. |
| Repository generator | Planned sandboxed output capability; not implemented. |
| Response schema | Strict JSON shape required from hosted inference. |
| RPO / RTO | Recovery point/time objectives; not defined in repository. |
| Ruleset ID | `storyops/*` model ID identifying deterministic logic. |
| Secret key | Privileged Supabase backend key; never browser-visible. |
| Server Component | React component rendered by Next on server/Worker without client interactivity by default. |
| Session pooler | Supabase PostgreSQL pooled endpoint on port 5432 used by persistent FastAPI. |
| Signed URL | Expiring authorized private Storage read URL. |
| SLO | Service level objective; no current dashboard/target. |
| Specialist | Agent role selected for evidence type or Asset Studio intent. |
| SSR | Server-side rendering/session integration. |
| Storage path | Stable private `<project UUID>/<object>` identifier stored in DB. |
| Structured output | Schema-constrained model response validated before persistence. |
| Supabase | Managed Auth, PostgreSQL, Data API, and Storage platform. |
| Tenant | Current isolation unit represented by one user owning projects. |
| Tool receipt | Safe persisted declaration that a bounded server-side tool step ran. |
| Trace | Run plus ordered workflow steps and audit metadata. |
| Uvicorn | ASGI server for FastAPI. |
| Vector search | Semantic retrieval over embeddings; roadmap only. |
| Vitest | TypeScript unit test runner. |
| Workflow run | Durable record of one Asset Studio objective and result. |
| Workflow step | Ordered persisted tool/specialist receipt within a run. |
| Wrangler | Cloudflare Worker CLI/build/deployment tool. |

---

# 33. Complete Dependency Graph

## Runtime systems

```mermaid
flowchart TB
    Browser --> FrontendWorker
    FrontendWorker --> FrontendAssets
    Browser --> SupabaseAuth
    Browser --> ApiWorker
    ApiWorker --> SupabaseAuth
    ApiWorker --> SupabaseDataAPI
    SupabaseDataAPI --> PostgreSQL
    ApiWorker --> SupabaseStorage
    ApiWorker --> OpenAI

    Browser -. alternate API URL .-> FastAPI
    FastAPI --> SupabaseAuthJWKS
    FastAPI --> PostgreSQLPooler
    PostgreSQLPooler --> PostgreSQL
    FastAPI --> SupabaseStorage
    FastAPI --> Watsonx
```

## Frontend modules

```mermaid
flowchart LR
    Routes[App routes] --> API[lib/api.ts]
    Routes --> ProductComponents[Product components]
    ProductComponents --> UI[UI primitives]
    ProductComponents --> Types[types/index.ts]
    ProductComponents --> Rich[RichContent/Mermaid]
    API --> Env[lib/env.ts]
    API --> BrowserSB[Supabase browser client]
    API --> Types
    Middleware[middleware.ts] --> Session[Supabase middleware client]
    Session --> Env
    AuthCallback[auth/confirm] --> ServerSB[Supabase server client]
    ServerSB --> Env
    AssetPicker --> Catalog[asset-catalog.ts]
    Header --> BrowserSB
```

## Canonical backend modules

```mermaid
flowchart TB
    Main[main.py] --> Routers
    Main --> Config
    Main --> DB
    Main --> Watsonx

    Routers --> Auth
    Routers --> Schemas
    Routers --> Models
    Routers --> DB
    Routers --> Storage
    Routers --> Events
    Routers --> Dispatcher
    Routers --> ControlPlane
    Routers --> RateLimit

    Dispatcher --> AgentMap
    AgentMap --> Specialists
    Specialists --> Watsonx
    Dispatcher --> Models

    ControlPlane --> Watsonx
    ControlPlane --> Models
    ControlPlane --> Events

    Alembic --> Config
    Alembic --> Models
```

## Edge modules

```mermaid
flowchart LR
    Fetch[index.ts fetch] --> Auth[Supabase Auth]
    Fetch --> Routes[CRUD/demo routes]
    Routes --> Data[Supabase Data API]
    Routes --> Store[Storage]
    Routes --> ItemAI[OpenAI item analysis]
    ItemAI --> ItemRules[Edge rules fallback]
    Fetch --> CP[control-plane.ts]
    CP --> Data
    CP --> Store
    CP --> OpenAI[OpenAI text/image]
    CP --> CPRules[Control-plane rules]
    Fetch --> DemoImage[Generated base64 thumbnail]
```

## Data dependencies

```mermaid
flowchart TD
    Project --> Item --> Analysis
    Project --> Task
    Item -. optional .-> Task
    Project --> Conversation --> Message
    Project --> Run --> Step
    Conversation -. optional .-> Run
    Run -. optional self link .-> Run
    Message -. source .-> Artifact
    Conversation -. source .-> Artifact
    Run -. source .-> Artifact
    Project --> Artifact
    Project --> Event
    Run -. reference .-> Event
    Artifact -. reference .-> Event
    Event -. cause .-> Event
    Item -. object path .-> Storage
    Artifact -. object path .-> Storage
```

## Build/deploy dependencies

```mermaid
flowchart LR
    PythonReq[requirements] --> BackendTests
    PythonReq --> Docker
    Models --> AlembicSQL
    Migrations --> AlembicSQL
    AlembicSQL --> SchemaDeploy

    EdgeLock[edge package-lock] --> EdgeTests
    EdgeLock --> EdgeBundle
    EdgeTypes[generated bindings] --> EdgeBundle
    EdgeBundle --> ApiDeploy

    FrontLock[frontend package-lock] --> FrontTests
    FrontLock --> OpenNextBuild
    PublicEnv[public build env] --> OpenNextBuild
    FrontTypes[generated bindings] --> OpenNextBuild
    OpenNextBuild --> FrontDeploy

    SchemaDeploy --> ApiDeploy --> FrontDeploy --> Acceptance
```

## Change-impact matrix

| Change | Required dependent updates |
|---|---|
| Pipeline stage/type | DB check migration, Python constants/schemas/agents, Worker constants/rules/routes, TS constants/forms/UI, tests/docs/demo |
| API request/response | Pydantic, Worker validator/response, TS type/client, pages/components, contract tests/docs |
| New table/column | Alembic, SQLAlchemy, grants/RLS/indexes, Worker selects/writes, Pydantic/TS, tests, deployment order |
| New provider/model | Secrets/vars, health, audit ID, prompt/validation/fallback, tests, Settings UI, docs |
| New artifact format | DB format/storage check, both control planes, TS union, renderer/download, tests |
| New event type | Producer transaction, safe payload, timeline semantics/tests/docs |
| Storage behavior | Bucket migration/policy, path validators, both APIs, CSP/image config, cleanup/tests |
| New frontend origin/service | Env validation, CSP, CORS, Auth redirect, Worker vars, deployment docs |

---

# 34. Complete Lifecycle

## Build-time lifecycle

1. Package manager installs exact lockfile graph.
2. Next config reads public variables.
3. Production build fails if any public variable is absent.
4. CSP/connect/image origins are derived.
5. Next generates route types; TypeScript checks.
6. OpenNext compiles Worker and static assets.
7. Wrangler validates bindings and bundle.
8. API Worker TypeScript compiles/bundles directly.
9. Python dependencies install; modules compile.
10. Alembic imports Settings/models and compiles/applies migrations.

## FastAPI process lifecycle

```mermaid
stateDiagram-v2
    [*] --> ImportSettings
    ImportSettings --> CreateEngine
    CreateEngine --> CreateApp
    CreateApp --> CheckDatabase
    CheckDatabase --> CheckWatsonx
    CheckWatsonx --> Serving
    Serving --> RequestSession
    RequestSession --> Serving
    Serving --> DisposeEngine: shutdown
    DisposeEngine --> [*]
```

If settings fail, process never starts. DB/watsonx readiness failures are recorded but process serves liveness.

## Worker request lifecycle

1. `fetch` receives request and creates URL/privileged Supabase client.
2. `OPTIONS`, `/`, `/live`, `/health` are handled before auth.
3. Protected request token is validated with Supabase.
4. Regex path and method select one route.
5. Body is streamed/bounded and validated if needed.
6. Owned project/resource is established.
7. Data/Storage/provider operations execute.
8. Response gets CORS/security/no-store headers.
9. Expected errors become sanitized `ApiProblem`; unexpected errors are logged and return generic `500`.
10. Isolate may be discarded at any point after request; no durable in-memory state is assumed.

## Frontend browser lifecycle

1. OpenNext serves route shell/static assets.
2. Middleware refreshes cookies for matched routes.
3. Root layout loads fonts/styles/toaster.
4. Client page hydrates.
5. Effect starts data request after a zero-delay timer.
6. API client reads Supabase session and fetches with bearer token.
7. Page renders loading/data/empty/error.
8. User mutations update durable API and local state.
9. Component cleanup aborts in-flight load where implemented.
10. Theme remains in local storage; replay draft remains in tab session storage.

## Analysis lifecycle

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested --> Authorized
    Authorized --> SelectedAgent
    SelectedAgent --> HostedInference
    HostedInference --> ValidatedOutput: success
    HostedInference --> DeterministicOutput: edge failure
    HostedInference --> Failed: canonical item failure
    DeterministicOutput --> ValidatedOutput
    ValidatedOutput --> PersistAnalysis
    PersistAnalysis --> PersistTasks
    PersistTasks --> PersistEvent
    PersistEvent --> Completed
    Failed --> [*]
    Completed --> [*]
```

## Console lifecycle

```mermaid
stateDiagram-v2
    [*] --> Running: create run + user message + start event
    Running --> ContextLoaded
    ContextLoaded --> Provider
    Provider --> RulesFallback: provider/validation failure
    Provider --> Persisting: success
    RulesFallback --> Persisting
    Persisting --> Completed: steps/message/artifact/events
    Persisting --> Failed: storage/data failure
    Failed --> Compensate
    Compensate --> [*]
    Completed --> [*]
```

Current run records may contain schema statuses other than those used by this lifecycle, but no service transitions into pause/approval/cancel.

## Data cleanup lifecycle

- Project create: no Storage.
- Item asset create: Storage then row; failure tries to remove object.
- Generated image: provider bytes then Storage then artifact; later failure tries to remove both.
- Item delete: event + row + object cleanup in runtime-specific order.
- Project delete: collect paths, cascade rows, delete objects.
- No scheduled orphan cleanup or retention job.

## Deployment lifecycle

```text
Source validation
→ schema migration
→ API deploy
→ API smoke
→ frontend build/deploy
→ browser acceptance
→ log inspection
→ release evidence
```

## Secret lifecycle

Creation, rotation, revocation, and age are external. Source only defines:

- examples with empty values;
- ignored local files;
- Worker secret commands;
- Render secret declarations;
- prohibition on exposure.

---

# 35. Code Quality Review

## Overall assessment

StoryOps is a strong production-minded hackathon codebase: real auth, private data, migrations, provider fallbacks, audit metadata, CI, and honest roadmap boundaries. Its main architectural debt is the cost of maintaining two hand-written backends and a hand-written frontend contract.

## Architecture

Strengths:

- Clear browser/trusted-runtime boundary.
- Domain and control-plane records are durable.
- Provider adapters and deterministic fallbacks are explicit.
- Schema constraints defend application validation.
- Replay/event semantics are documented.

Weaknesses:

- Worker route/service concentration.
- No generated shared contract.
- Edge multi-write atomicity gap.
- Foundation schema exposes future states without execution services.

## Maintainability/readability

Strengths:

- Descriptive names and bounded constants.
- Small canonical specialist files.
- Type annotations throughout.
- Current architecture/deployment docs are unusually thorough.
- Tests target high-risk behavior.

Weaknesses:

- `index.ts`, edge `control-plane.ts`, marketing component, and console page are large.
- Keyword route catalogs are duplicated in Python/TypeScript/UI prompts.
- Historical docs can contradict current source.
- File names such as `test_stage_seeding.py` retain obsolete concepts.

## SOLID

- **Single responsibility:** strong in canonical agents/storage/auth; weaker in Worker `index.ts` and console page.
- **Open/closed:** `AGENT_MAP` makes canonical item agents extensible, but fixed literals and duplicated switches require many edits.
- **Liskov:** all canonical agents honor `analyze(Item) → AnalysisResult`; provider requirement flag handles rules agents.
- **Interface segregation:** schemas are focused; control-plane response is necessarily broad.
- **Dependency inversion:** canonical agents depend on concrete `WatsonxClient`, and routers depend on SQLAlchemy; provider abstraction is partial.

## DRY

Good:

- Shared UI primitives.
- Central browser API client.
- Canonical agent contract/dispatcher.
- Shared event helper.

Violations:

- Full domain logic duplicated between Python and Worker.
- Stage/type/status/artifact literals duplicated.
- Command planning and fallback artifacts duplicated.
- Contracts duplicated across three layers.

## KISS

Good:

- Fixed stages.
- Synchronous analysis.
- Local page state.
- No premature orchestration framework.
- Button-based task movement.

Costs:

- Simplicity pushed complexity into large Worker modules and request-bound AI.

## YAGNI

The MVP correctly deferred organizations, queues, RAG, graphs, and repository generation. Some future lifecycle/status fields are present ahead of execution; they are defensible control-plane foundations but require strict maturity labeling.

## Security quality

Strong:

- Ownership, browser grant revocation, private Storage, strict provider output, no-store, request bounds, magic bytes, safe redirects, sanitized rich content, Gitleaks.

Needs work:

- Current vulnerable npm graph.
- Distributed abuse controls.
- Fresh-project grant encoding.
- Prompt parity.
- Backup/account deletion policies.
- SHA-pinned Actions and media hash.

## Performance quality

Strong:

- Async canonical path, indexes, keyset events, bounded context, dynamic Mermaid.

Needs work:

- Edge N+1, pagination, durable jobs, aggregate metrics, caching strategy, load tests.

## Scalability quality

Workers and stateless agents scale horizontally, but provider calls, DB subrequests, local rate limits, and no job queue prevent predictable high-volume operation.

## Recommended refactor order

1. Patch dependencies without architecture changes.
2. Add analysis source revisions/staleness and correct project-wide edge aggregates.
3. Establish generated contract fixtures and route-level Worker tests.
4. Extract Worker resource modules while preserving behavior.
5. Add transactional DB RPC/outbox for mutation+event.
6. Batch list hydration/pagination.
7. Add distributed quotas/observability.
8. Introduce durable execution for long work.

Avoid unrelated visual/domain refactors during security/contract hardening.

---

# 36. Knowledge Required to Continue Development

## Required domain knowledge

- Creative production stages and evidence types.
- Difference between creative generation and creative operations.
- Recommendations must become accountable work.
- Model output varies; demos must promise structure, not exact wording/count.
- Human approval remains the authority.

## Required technical knowledge

- Next.js 16 App Router and OpenNext Workers.
- React 19/TypeScript/Tailwind/Radix.
- Supabase Auth SSR, JWTs, PostgREST, private Storage.
- FastAPI/Pydantic/async SQLAlchemy/Alembic.
- Cloudflare Worker request/runtime constraints and Wrangler.
- OpenAI Responses structured output/image tool.
- IBM watsonx SDK/Granite.
- PostgreSQL constraints/indexes/RLS/grants/triggers.
- Threat modeling and tenant ownership.

## Non-negotiable invariants

1. Fixed stage order.
2. Browser never receives backend secrets.
3. Every child access starts from owned project.
4. Cross-tenant is `404`.
5. Current assets are private paths with signed reads.
6. Analysis recommendations remain structured.
7. Every AI/rules result records an honest model/rules ID.
8. Control-plane mutations retain ownership, lineage, correlation, and event history.
9. Replay creates a new run.
10. No chain-of-thought claim.
11. Roadmap cannot be labeled live.
12. Alembic is the sole schema authority.

## Safe development workflow

1. Read root rules and relevant current architecture.
2. Inspect both backend implementations and frontend consumer.
3. Write/update the contract first.
4. Add a forward migration for persistence changes.
5. Implement ownership and failure behavior.
6. Add audit IDs/events.
7. Add tests in canonical/edge/frontend layers as applicable.
8. Run full local gates and Linux Worker build.
9. Update this KT/current docs/demo/deployment if behavior changes.
10. Deploy schema first and record evidence.

## Tribal knowledge made explicit

- Production is the Worker/OpenAI path, not FastAPI/Granite.
- The canonical backend still matters for IBM evidence and future deployment.
- `file_url` is usually an object path despite its name.
- Artifact image `content` is a text prompt/description; bytes are in Storage.
- Event immutability is runtime privilege-based, not absolute.
- “Reversible” means receipt, not implemented undo.
- Console agents/tools are labels around bounded server logic, not separate services.
- Health “OpenAI configured” is not an inference probe.
- Current Node floor is 22.13.
- npm audit status is currently red.
- v2.1 source is not tagged.
- Historical plans are not runtime authority.

## Before changing the control plane

Read `docs/storyops-v2-control-plane-architecture.md`, then verify:

- source and current snapshot limits;
- run/step/artifact/event contracts;
- replay lineage;
- failure compensation;
- model/prompt IDs;
- UI maturity claims;
- both runtimes and TS consumer;
- migrations/grants/indexes.

---

# 37. LLM CONTEXT

> Copy this section into another LLM when full repository access is unavailable. Repository source still overrides this text.

## Project identity

StoryOps Studio v2.1.0 is an explainable AI creative-operations and AI Asset Studio platform built for the IBM AI Builders Challenge 2026. It unifies creative briefs, scripts, images, edit timing, reviewer feedback, performance metrics, specialist analysis, generated tasks, reusable artifacts, workflow traces, and project event history.

## Current implementation

- Frontend: Next.js 16.2.10, React 19, TypeScript, Tailwind 4, shadcn/Radix, deployed through OpenNext to Cloudflare Worker `storyops`.
- Production API: TypeScript Cloudflare Worker `storyops-api`, Supabase JS, OpenAI Responses API, deterministic edge fallback.
- Canonical API: Python 3.11 FastAPI, async SQLAlchemy/Alembic, Supabase PostgreSQL/Storage, IBM watsonx.ai Granite text/vision, deterministic rules.
- Data: Supabase Auth + ten PostgreSQL application tables + private `assets` bucket.
- Current migration head: `73ff11ca1f26`.
- Current source commit audited: `fbeac916947d2928f75a79af92f093d20daea625`.
- Repository docs assert production was verified on 2026-07-19; do not claim a new live verification without evidence.

## Core domain

Fixed stages, never a table:

```text
Idea → Script → Assets → Edit → Feedback → Publish → Analyze
```

Item types:

```text
brief, script, asset, edit, feedback, metric
```

Tables:

```text
projects → items → analyses
projects → tasks (optional item link)
projects → conversations → conversation_messages
projects → workflow_runs → workflow_steps
projects → artifacts
projects → workspace_events
```

Auth users are external. Project owner is JWT `sub`. Every protected resource must be reached through an owned project and cross-tenant access returns `404`.

## AI behavior

Production:

- OpenAI model from `OPENAI_MODEL`, current config `gpt-5.6-luna`.
- Image model from `OPENAI_IMAGE_MODEL`, current `gpt-image-1.5`.
- Responses API, strict JSON Schema, `store:false`, bounded prompts, low reasoning effort.
- Asset images are high-detail private bytes.
- Any hosted failure produces explicit `storyops/edge-*` or `storyops/control-plane-rules-v2`.

Canonical:

- `ibm/granite-3-8b-instruct` for Brief, Script, control-plane text.
- `ibm/granite-vision-3-2-2b` for Asset.
- Edit/Performance/Feedback are deterministic.
- Canonical visual generation produces a Markdown production brief, not binary image.

Do not call the production output Granite. Do not expose or claim private chain-of-thought. Explainability consists of objective, specialist, tools, safe steps, evidence, confidence, model/prompt IDs, events, and artifacts.

## Control plane

An Asset Studio command:

1. verifies project and optional replay ownership;
2. deterministically plans intent/specialist/tools;
3. creates/resumes conversation;
4. persists user message, running run, and start event;
5. loads bounded current/replay evidence;
6. calls model or fallback;
7. persists steps, assistant message, optional artifact;
8. uploads generated image privately if applicable;
9. completes run and events;
10. returns UI intents and actions.

Replay always creates a new run with `replayed_from_run_id` and causation from selected event. It does not edit old history or automatically re-execute mutations.

## Security invariants

- Secrets are server-only.
- Browser may see only Supabase URL/publishable key/API URL.
- Browser table privileges are revoked; APIs use privileged access.
- Ownership checks are therefore mandatory in every route.
- Private Storage path must begin with the expected project UUID.
- Image max 10 MB, magic-byte checked.
- Signed URLs last one hour.
- CORS is exact-origin.
- Markdown sanitized; raw HTML disabled; Mermaid strict.
- OpenAI `store:false`.
- Events avoid raw source copies.
- Runtime event update/delete is revoked.
- Project deletion is the current purge boundary.

## Coding conventions

- Python 3.11; typed SQLAlchemy 2 mappings; async routes/sessions.
- TypeScript strict mode; Server Components by default where practical; client pages own interactivity.
- Use `frontend/lib/api.ts`; do not add ad hoc fetch wrappers.
- Use `frontend/types/index.ts`, but recognize it is hand-maintained.
- Use `AGENT_MAP` as canonical item dispatch.
- Use `record_workspace_event` and caller transaction.
- Keep external model calls outside DB transactions.
- Await every Worker promise.
- Bound all model/input/output fields.
- Preserve provider/rules IDs.
- Add loading/empty/error/keyboard/reduced-motion UI.
- Use forward Alembic migrations only.

## File conventions

- `frontend/app`: routes/layouts.
- `frontend/components`: reusable UI.
- `frontend/lib`: API/env/catalog/navigation.
- `frontend/utils/supabase`: Auth clients.
- `backend/app/routers`: HTTP.
- `backend/app/schemas`: Pydantic.
- `backend/app/models`: SQLAlchemy.
- `backend/app/agents`: item specialists/provider adapter.
- `backend/app/services`: control plane/events.
- `backend/cloudflare/src`: production API.
- `backend/migrations`: sole schema history.
- `docs`: current plus historical design evidence.

## Naming conventions

- Python: snake_case functions/fields; PascalCase classes.
- TS/React: camelCase functions/state, PascalCase components/types.
- DB: lowercase plural tables, snake_case.
- Event types: dot-separated (`console.turn.completed`).
- Model IDs: provider-qualified (`openai/...`, `ibm/...`, `storyops/...`).
- Storage: `<project UUID>/<randomized filename>`.
- Prompt version: `storyops-asset-studio-v2`.

## API patterns

- Base `/api/v1`.
- Bearer Supabase JWT.
- JSON except multipart item create.
- `404` for absent/cross-tenant.
- `422` validation.
- `429` costly local limits.
- `204` deletes.
- Synchronous analysis/console.
- Events use keyset cursor.

## Database patterns

- DB checks mirror app literals.
- Index every FK/access path.
- RLS on exposed-schema tables.
- Revoke `anon`/`authenticated`.
- Explicitly grant backend roles.
- Event runtime SELECT/INSERT only.
- UUID DB defaults.
- Updated-at triggers.
- Hard deletes/cascades.
- No parallel Supabase migration folder.

## Current known problems

- npm audit red: edge 3 high; frontend 20 (2 moderate, 18 high), including Next 16.2.10 advisory ranges.
- Worker multi-write operations are not transactional with event append.
- Three hand-maintained contracts drift.
- Analysis records have no source revision/hash and remain displayed as latest after item edits.
- Edge control-plane coverage/analysis metrics count only the 24 recent context items against a broader total.
- Edge tests do not call the production `fetch` handler.
- Edge list N+1 and unpaginated legacy lists.
- Edge multipart limits can be bypassed before buffering by chunked bodies; edge item Storage paths lack expected-project validation.
- Process-local rate limits.
- No browser E2E, distributed quotas, dashboards, staging, backup/restore policy.
- Original four table backend grants not explicitly encoded in migrations.
- Canonical settings require watsonx values even for schema/CRUD.
- Local audit Node 22.11 was below required 22.13 and Vitest exited `kill EPERM` after five passing tests.
- Source says 2.1.0 but Git tags stop at v2.0.0.

## Validation status at 2026-07-28

- Backend: 39 tests, Ruff, pip-audit pass.
- Alembic: one head `73ff11ca1f26`.
- Edge: 9 tests and TypeScript pass; npm audit fails.
- Frontend: ESLint/typecheck pass; five assertions pass but Windows process exit fails; npm audit fails.
- Current Worker builds/dry-runs/live services were not revalidated in this audit.

## Roadmap

First harden security/contracts/E2E/quotas/observability. Then durable Agent/Workflow execution and organizations/RBAC/approvals. Only afterward add sources/versions/chunks, embeddings, authorized search, patterns, Knowledge map, sandboxed repository generation, and impact forecasting.

## Project philosophy

AI should protect creative quality and reduce coordination work, not replace human judgment. Every new capability must be honest about maturity, evidence-grounded, bounded, authorized, auditable, resilient, and complete as a vertical slice before it is labeled live.

---

# 38. Appendix

## Command quick reference

### Root/repository

```bash
git status
git log --oneline --decorate -10
git tag --list --sort=-version:refname
```

### Python backend

```bash
cd backend
python -m venv .venv
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m ruff check app tests migrations
python -m pytest tests -q -p no:cacheprovider
python -m pip_audit -r requirements.txt
python -m compileall -q app
python -m alembic heads
python -m alembic current
python -m alembic upgrade head --sql
python -m alembic upgrade head
python -m uvicorn app.main:app --reload
```

### Edge API

```bash
cd backend/cloudflare
npm ci
npm audit --audit-level=moderate
npm test
npm run typecheck
npm run cf-typegen
npm run cf-typecheck
npm run dry-run
npm run dev
npm run deploy
```

### Frontend

```bash
cd frontend
npm ci
npm audit --audit-level=moderate
npm run lint
npm test
npm run typecheck
npm run cf-typegen
npm run cf-typecheck
npm run dev
npm run build:worker
npm run preview
npm run dry-run
npm run deploy
```

### Docker

```bash
docker build -t storyops-backend:local backend
docker run --rm -p 8000:8000 --env-file backend/.env storyops-backend:local
docker image inspect storyops-backend:local
```

### Cloudflare release/rollback

```bash
npx wrangler whoami
npx wrangler secret list
npx wrangler versions list
npx wrangler rollback
```

## Git workflow

```bash
git switch -c feat/short-description
git status
git diff
git add <reviewed-files>
git commit -m "feat: concise reason for change"
git push -u origin HEAD
```

Conventional examples:

```text
feat: add approval-aware workflow step
fix: prevent stale asset upload on type change
docs: clarify production deployment order
test: cover cross-tenant artifact access
```

Never commit env files, `.dev.vars`, tokens, private assets, production exports, or generated build directories.

## Read-only SQL verification snippets

### Tables

```sql
select table_schema, table_name
from information_schema.tables
where table_schema in ('public', 'storage')
order by table_schema, table_name;
```

### RLS

```sql
select schemaname, tablename, rowsecurity
from pg_tables
where schemaname = 'public'
order by tablename;
```

### Constraints

```sql
select conrelid::regclass as table_name, conname, pg_get_constraintdef(oid)
from pg_constraint
where connamespace = 'public'::regnamespace
order by table_name::text, conname;
```

### Indexes

```sql
select schemaname, tablename, indexname, indexdef
from pg_indexes
where schemaname = 'public'
order by tablename, indexname;
```

### Grants

```sql
select grantee, table_schema, table_name, privilege_type
from information_schema.role_table_grants
where table_schema = 'public'
order by table_name, grantee, privilege_type;
```

### Assets bucket

```sql
select id, name, public, file_size_limit, allowed_mime_types
from storage.buckets
where id = 'assets';
```

### Migration version

```sql
select version_num from public.alembic_version;
```

### Event append-only privilege check

```sql
select grantee, privilege_type
from information_schema.role_table_grants
where table_schema = 'public'
  and table_name = 'workspace_events'
order by grantee, privilege_type;
```

Run write/DDL verification only through a reviewed migration or disposable environment.

## Useful API smoke examples

Public:

```bash
curl -i https://storyops-api.ukexe06.workers.dev/live
curl -i https://storyops-api.ukexe06.workers.dev/health
```

Authenticated placeholder:

```bash
curl -H "Authorization: Bearer <temporary-token>" \
  https://storyops-api.ukexe06.workers.dev/api/v1/projects
```

Never paste the token into shell history on a shared machine; use a temporary environment variable or secure client.

## Important regex/patterns

Worker UUID path pattern:

```regex
^[0-9a-f]{8}-[0-9a-f]{4}-[1-5][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$
```

Storage path concept:

```regex
^[0-9a-f-]{36}/[^/]+$
```

Event name convention:

```regex
^[a-z][a-z0-9_-]*(\.[a-z][a-z0-9_-]*)+$
```

Metric key accepted from OpenAI:

```regex
^[a-z][a-z0-9_]{0,49}$
```

These are documentation aids. Reuse the source implementation or a shared validator rather than copying divergent regexes.

## Safe environment examples

Canonical:

```dotenv
WATSONX_API_KEY=<secret>
WATSONX_PROJECT_ID=<secret-project-id>
WATSONX_URL=https://us-south.ml.cloud.ibm.com
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_PUBLISHABLE_KEY=<public-key>
SUPABASE_SECRET_KEY=<secret-key>
SUPABASE_JWKS_URL=https://<project-ref>.supabase.co/auth/v1/.well-known/jwks.json
DATABASE_URL=postgresql+asyncpg://<user>:<password>@<session-pooler>:5432/postgres
ENVIRONMENT=development
CORS_ORIGINS=http://localhost:3000
ALLOW_ANONYMOUS_DEMO_SEED=false
```

Frontend:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<public-key>
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
```

Local edge secret file:

```dotenv
SUPABASE_SECRET_KEY=<secret-key>
OPENAI_API_KEY=<optional-local-secret>
```

## Event catalog

Current producers:

```text
project.created
project.updated
item.created
item.updated
item.deleted
analysis.completed
task.updated
task.deleted
demo.seeded
console.turn.started
console.turn.completed
console.turn.failed
artifact.created
```

Any new event should define owner/project, source, object, safe title/summary/payload, correlation, causation, model ID if relevant, reversibility semantics, transaction behavior, retention, tests, and UI projection.

## Model and ruleset catalog

```text
openai/<OPENAI_MODEL>
openai/<OPENAI_IMAGE_MODEL>
ibm/granite-3-8b-instruct
ibm/granite-vision-3-2-2b
storyops/edge-brief-v1
storyops/edge-script-v1
storyops/edge-asset-v1
storyops/edge-edit-v1
storyops/edge-performance-v1
storyops/edge-feedback-v1
storyops/rules-edit-v1
storyops/rules-performance-v1
storyops/rules-feedback-v1
storyops/control-plane-rules-v2
```

## Reference links

Repository:

- [README](README.md)
- [Architecture](docs/architecture.md)
- [V2 control-plane architecture](docs/storyops-v2-control-plane-architecture.md)
- [Deployment runbook](docs/deployment.md)
- [Demo walkthrough](docs/demo-walkthrough.md)
- [Release report](docs/release-report.md)
- [Contributing](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
- [Research](docs/research.md)

External references already represented in repository:

- Supabase docs: <https://supabase.com/docs>
- Cloudflare Workers docs: <https://developers.cloudflare.com/workers/>
- OpenNext Cloudflare: <https://opennext.js.org/cloudflare>
- FastAPI: <https://fastapi.tiangolo.com/>
- SQLAlchemy: <https://docs.sqlalchemy.org/>
- Alembic: <https://alembic.sqlalchemy.org/>
- IBM watsonx.ai: <https://www.ibm.com/products/watsonx-ai>
- OpenAI API: <https://platform.openai.com/docs>
- IBM Bob: <https://bob.ibm.com/>

Verify current vendor documentation before implementation because APIs, models, settings, and prices change.

## Document maintenance rules

Update `MASTER_KT.md` when:

- an endpoint, schema, env var, provider, route, deployment, or invariant changes;
- a roadmap feature becomes implemented;
- a new known issue/security finding appears or is resolved;
- test/release evidence materially changes;
- source layout changes.

Do not overwrite evidence dates with a claim that was not rerun. Keep historical facts explicitly dated.

## Final quality checklist

- [x] Every repository folder documented.
- [x] Every important source/config/test/doc/generated file documented.
- [x] Every current API endpoint documented.
- [x] Every application database object documented.
- [x] Every configuration file documented.
- [x] Every environment variable found in source/config/CI documented.
- [x] Every current AI workflow/provider/fallback documented.
- [x] Current and optional deployment paths documented.
- [x] Every direct dependency documented; lockfiles identified as complete transitive authority.
- [x] Architecture, data, trust, sequence, lifecycle, and dependency Mermaid diagrams included.
- [x] Important decisions and rejected/deferred alternatives documented.
- [x] At least 50 FAQs included.
- [x] Alphabetical technical glossary included.
- [x] Beginner setup and troubleshooting included.
- [x] LLM continuation context included.
- [x] Unknown external facts explicitly marked as unavailable or repository-asserted.
- [x] No secret value reproduced.
- [x] Live, foundation, and roadmap behavior separated.

---

**End of Master Knowledge Transfer**


