# AgentOS — Autonomous Personal Assistant

**AgentOS** is a full-stack autonomous personal operating system powered by collaborating specialized AI agents, PostgreSQL persistence, long-term semantic memory, task & schedule management, an autonomous workflow engine, a multilingual real-time voice assistant, external integrations (**Gmail**, **Google Calendar**, **Google Drive**, **GitHub**, **Notion**), an isolated computer-use control center, unified Phase 9 intelligence engines (9.1–9.8), and Phase 10 production hardening, CI/CD, monitoring, and QA.

---

## 1. Problem & Solution

- **Problem**: Everyday personal workflows are fragmented across separate tools (tasks, calendars, notes, email, repos, scripts), while many "AI assistant" demos rely on a single prompt and mock data without persistence, permissions, approval gates, or reliable failure reporting.
- **Solution**: AgentOS unifies these capabilities under a **PostgreSQL-backed multi-agent architecture** where typed specialized agents collaborate through `MasterOrchestrator` and `UnifiedIntelligenceOrchestrator`, every sensitive mutation is gated behind explicit human approval, and every failure or unconfigured dependency is reported honestly.
- **Objectives**: Verifiable task/workflow execution, strict per-user data isolation, explainable Phase 9 intelligence, resilient automation, and production-ready observability.

---

## 2. Key Features

- **Core OS (Phases 1–4)**: JWT auth + rotating `HttpOnly` refresh cookies, profile & preferences, AI Chat, Tasks (priorities, deadlines, lifecycle), Time-Blocked Scheduling (conflict detection), Learning Roadmaps, and Semantic Long-Term Memory.
- **Workflow Engine & Automation (Phase 5)**: Natural-language planning, DAG validation, SSE streaming execution, retries with idempotency keys, event triggers, timezone-aware cron/interval schedules, notifications, and crash recovery.
- **Multilingual Voice Assistant (Phase 6)**: REST + WebSocket STT/TTS orchestration (`EN`, `HI`, `MR`), editable transcripts, ephemeral audio (`VOICE_RETAIN_RAW_AUDIO=false`), and text fallback on mic denial.
- **External Integrations (Phase 7)**: Gmail, Google Calendar, Google Drive, GitHub, and Notion with Fernet-HKDF encrypted credentials, `read_only`/`read_write` modes, tool locks, repo allowlists, and approval-gated mutations.
- **Computer Use Control Center (Phase 8)**: Isolated Playwright Chromium automation, visual understanding & accessibility extraction, allowlisted desktop workspace apps, SSRF & path-traversal protection, and emergency stop.
- **Phase 9 Intelligence Engines (9.1–9.8)**: Advanced Planning, Self-Evaluation, Adaptive Learning, Intelligent Decision Engine, Predictive Intelligence, Workflow Optimization, Personal Intelligence, and Unified Integration (`correlation_id`, checkpoints, Unified Approval Center).
- **Phase 10 Production Readiness (10.1–10.8)**: System audit, RBAC & security hardening, FK indexing & `SKIP LOCKED` background jobs, Docker/Compose/GitHub Actions CI/CD, backup/restore scripts, structured JSON logging & `/system-monitoring`, full QA/security/UAT suite (`288/289` backend, `65/65` frontend), and complete documentation.

---

## 3. System Architecture & Technology Stack

```mermaid
flowchart LR
    Browser["Browser / Mobile"] --> Proxy["Express Proxy (`scripts/start.mjs` :3000)"]
    Proxy --> SPA["React 19 + TS + Vite 8 + Tailwind v4"]
    Proxy -->|/api/* & WS| API["FastAPI (:8001) + GZip + Rate Limits"]
    API --> Orch["MasterOrchestrator & UnifiedIntelligenceOrchestrator"]
    Orch --> Agents["7 Registered Agents"]
    Orch --> P9["Phase 9 Engines (9.1–9.8)"]
    API --> Workers["WorkflowSchedulerRunner · BackgroundJobWorker"]
    Agents --> DB[("PostgreSQL 15 · 73 Tables · 136 FKs")]
    Workers --> DB
```

| Layer | Stack |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite 8, React Router v7, Tailwind CSS v4, Lucide Icons, Vitest + React Testing Library |
| **Backend** | Python 3.11, FastAPI, Pydantic v2, SQLAlchemy 2.0, Alembic (`0001`–`0027`), LangGraph, `google-genai`, pytest |
| **Database** | PostgreSQL 15 (73 tables, 136 foreign keys, 392 indexes, `0` unindexed FKs) |
| **Runtime & DevOps** | Node/Express keep-alive proxy (`scripts/start.mjs`), Docker/Compose, GitHub Actions CI/CD/DB-migrate |

- **7 Registered Agents** (`backend/app/agents/registry.py`): `memory_agent`, `task_agent`, `scheduling_agent`, `research_agent`, `learning_agent`, `integration_agent`, `computer_use_agent`. See [`docs/agents/AGENT_ARCHITECTURE.md`](docs/agents/AGENT_ARCHITECTURE.md).
- **Full Diagrams & Internals**: [`docs/architecture/SYSTEM_ARCHITECTURE.md`](docs/architecture/SYSTEM_ARCHITECTURE.md).

---

## 4. Genuine Application Screenshots

Captured directly from the live running application via headless Playwright Chromium using a temporary demo account (deleted immediately after capture):

| Dashboard (`/dashboard`) | System Monitor (`/system-monitoring`) |
| :---: | :---: |
| ![AgentOS Dashboard](docs/screenshots/dashboard.png) | ![AgentOS System Monitor](docs/screenshots/system-monitoring.png) |

| Task Manager (`/tasks`) | Long-Term Memory (`/memories`) |
| :---: | :---: |
| ![AgentOS Tasks](docs/screenshots/tasks.png) | ![AgentOS Memories](docs/screenshots/memories.png) |

| Intelligence (`/intelligence`) | Workflow Monitor (`/workflow-monitor`) |
| :---: | :---: |
| ![AgentOS Intelligence](docs/screenshots/intelligence.png) | ![AgentOS Workflow Monitor](docs/screenshots/workflow-monitor.png) |

Additional live screenshots are stored in `docs/screenshots/`: `agent-activity-chat.png`, `schedule.png`, `workflows.png`, `integrations.png`, and `approval-intelligence.png`.

---

## 5. Quick Start (Installation, Config & Running)

```bash
# 1. Install frontend dependencies
npm install

# 2. Configure backend environment (never commit secrets)
cp backend/.env.example backend/.env

# 3. Install backend Python dependencies & apply migrations
python3 -m venv backend/.venv
backend/.venv/bin/pip install -r backend/requirements.txt
backend/.venv/bin/python -m alembic -c backend/alembic.ini upgrade head

# 4. Run development stack (PostgreSQL + FastAPI :8001 + Vite :3000)
npm run dev

# Or build & run production supervisor
npm run build
npm run start
```

Full setup, Docker Compose, environment templates, backup/restore, and deployment checklist: [`docs/deployment/INSTALLATION_AND_DEPLOYMENT.md`](docs/deployment/INSTALLATION_AND_DEPLOYMENT.md).

---

## 6. Testing & Verified Results

```bash
backend/.venv/bin/pytest backend/tests -q   # Isolated agentos_test DB
npm test                                    # Vitest (maxWorkers: 2)
npm run lint && npm run build               # TypeScript + Vite build
python3 scripts/smoke-test-production.py    # Live smoke checks
```

| Verification | Result |
| :--- | :---: |
| Backend Tests (55 files) | **288 / 289 passed** (`1` preview-only `tesseract-ocr` OS binary note) |
| Frontend Tests (Vitest, 11 files) | **65 / 65 passed** |
| Live Smoke Suite | **27 / 27 passed** |
| Dependency Audits | `bun audit`: **0 vulnerabilities** (421 packages) · `pip check`: clean |
| API Reference | **538 paths / 616 operations** ([`docs/api/API_REFERENCE.md`](docs/api/API_REFERENCE.md)) |
| DB Schema | **73 tables / 136 FKs / 392 indexes** ([`docs/database/DATABASE_SCHEMA.md`](docs/database/DATABASE_SCHEMA.md)) |

---

## 7. Security Summary

In-memory JWT access tokens + rotating `HttpOnly` refresh cookies, RBAC (`user`/`admin`), strict `user_id` ownership and cache isolation, Fernet-HKDF encrypted external credentials, login rate limiting (`429`), prompt-injection rejection (`422`), `413` payload limits in both proxy and backend, production failure-simulation guards (`403`), approval-gated mutations, secret-redacted structured logs, and Computer Use SSRF/workspace sandboxing. Details & disclosures: [`docs/security/SECURITY_DOCUMENTATION.md`](docs/security/SECURITY_DOCUMENTATION.md). *(Internal verification only — no independent third-party security certification claimed.)*

---

## 8. Documentation & Portfolio Hub

- **Project Brain**: [`BRAIN.md`](BRAIN.md)
- **Index**: [`docs/README.md`](docs/README.md)
- **Architecture & Agents**: [`SYSTEM_ARCHITECTURE.md`](docs/architecture/SYSTEM_ARCHITECTURE.md) · [`AGENT_ARCHITECTURE.md`](docs/agents/AGENT_ARCHITECTURE.md)
- **API & Database**: [`API_REFERENCE.md`](docs/api/API_REFERENCE.md) · [`DATABASE_SCHEMA.md`](docs/database/DATABASE_SCHEMA.md)
- **Phases & QA**: [`DEVELOPMENT_PHASES.md`](docs/phases/DEVELOPMENT_PHASES.md) · [`TESTING_AND_PERFORMANCE.md`](docs/testing/TESTING_AND_PERFORMANCE.md) · [`PHASE_10_7_QA_SECURITY_UAT_REPORT.md`](docs/PHASE_10_7_QA_SECURITY_UAT_REPORT.md)
- **Demo, Case Study & Interviews**: [`DEMO_SCRIPT.md`](docs/demonstrations/DEMO_SCRIPT.md) · [`PORTFOLIO_CASE_STUDY.md`](docs/demonstrations/PORTFOLIO_CASE_STUDY.md) · [`INTERVIEW_PREP.md`](docs/demonstrations/INTERVIEW_PREP.md)

---

## 9. Known Limitations & Future Improvements

- **Known Limitations**:
  - `tesseract-ocr` is not installed in the lightweight preview OS image (already included in `Dockerfile.backend`).
  - Rate limiters, OAuth state maps, and Stage 8.7 cleanup plans are process-local; horizontally scaled multi-worker deployments should back them with Redis.
  - Built-in Google Drive PDF reader extracts embedded text streams only (scanned PDFs require external OCR).
  - Live GitHub/Notion OAuth popups require configured client ID/secret env vars (PAT fallback supported); client-side Google tokens expire in ~1 hour.
  - Starlette emits harmless deprecation warnings for `HTTP_422_UNPROCESSABLE_ENTITY` (rename to `HTTP_422_UNPROCESSABLE_CONTENT`).
- **Future Improvements**: Redis-backed rate limiting/OAuth state/caching for multi-replica scaling, automated off-host encrypted backup scheduling, cross-browser Playwright visual regression CI, and optional local OCR microservice.

---

## 10. License

No explicit `LICENSE` file is currently committed in the repository root. All rights reserved by the project author until an open-source or commercial license is added.
