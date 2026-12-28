# BRAIN.md — AgentOS Project Context & Living Knowledge Base

> Single source-of-truth briefing file for developers, reviewers, and coding agents working on **AgentOS — Autonomous Personal Assistant**. Keep every entry grounded in the actual repository. **Never store secrets, passwords, API keys, or access tokens in this file.**

---

## 1. Snapshot

| Field | Value |
| :--- | :--- |
| **Project** | AgentOS — Autonomous Personal Assistant |
| **Version** | `10.4.0` (`VERSION`) |
| **Frontend** | React 19, TypeScript, Vite 8, React Router v7, Tailwind CSS v4, Lucide Icons, Vitest + React Testing Library |
| **Backend** | Python 3.11, FastAPI, Pydantic v2, SQLAlchemy 2.0, Alembic (`0001`–`0027`), LangGraph, `google-genai`, pytest |
| **Database** | PostgreSQL 15 (`73` tables, `136` foreign keys, `392` indexes, Alembic head `0027_monitoring_and_alerts`) |
| **Dev Runtime** | `npm run dev` → Express/Vite (`:3000`) proxying `/api/*` & WS to FastAPI Uvicorn (`:8001`) |
| **Prod Runtime** | `npm run build && npm run start` (`scripts/start.mjs`) / Docker Compose (`Dockerfile.backend`, `Dockerfile.frontend`) |
| **Test Database** | Isolated `agentos_test` PostgreSQL DB (run **one** pytest process at a time) |

---

## 2. Active vs Temporarily Disabled Modules (Feature Flags)

Six advanced modules are **temporarily disabled and hidden by default** without deleting any code, database tables, or historical records.

- **Backend flags**: `backend/app/core/config.py` + `backend/app/core/feature_flags.py`
- **Frontend flags**: `src/config/featureFlags.ts` + `src/components/layout/FeatureGatedRoute.tsx` + `src/components/layout/ModuleUnavailable.tsx`
- **Flag inspection endpoint**: `GET /api/v1/health/features` (authenticated)

| Module Key | Backend Env Flag | Frontend Env Flag | Default | Disabled API Behavior |
| :--- | :--- | :--- | :---: | :--- |
| `workflow_engine` | `WORKFLOW_ENGINE_ENABLED` | `VITE_WORKFLOW_ENGINE_ENABLED` | `false` | `403` |
| `workflow_monitor` | `WORKFLOW_MONITOR_ENABLED` | `VITE_WORKFLOW_MONITOR_ENABLED` | `false` | `403` |
| `scheduled_workflows` | `SCHEDULED_WORKFLOWS_ENABLED` | `VITE_SCHEDULED_WORKFLOWS_ENABLED` | `false` | `403` (`WorkflowSchedulerRunner` paused) |
| `computer_control_center` | `COMPUTER_CONTROL_CENTER_ENABLED` | `VITE_COMPUTER_CONTROL_CENTER_ENABLED` | `false` | `403` |
| `intelligence_engine` | `INTELLIGENCE_ENGINE_ENABLED` | `VITE_INTELLIGENCE_ENGINE_ENABLED` | `false` | `403` |
| `system_monitor` | `SYSTEM_MONITOR_ENABLED` | `VITE_SYSTEM_MONITOR_ENABLED` | `false` | `403` |

### Core Active Modules (Always Enabled)
- **Authentication & Account**: Login, Register, Profile, Preferences, Settings (`/login`, `/register`, `/profile`, `/settings`)
- **Dashboard**: Colorful live-data workspace home (`/dashboard`)
- **Task Manager**: CRUD, priorities, deadlines, completion celebrations (`/tasks`)
- **Schedule Manager**: Time-blocked planning, conflict checks, batch approval (`/schedule`)
- **AI Assistant**: Streaming chat, attachments, web search, multi-agent orchestration (`/chat`)
- **Voice Assistant**: REST + WebSocket multilingual STT/TTS (`EN`, `HI`, `MR`) (`/voice`)
- **Long-Term Memory**: Semantic memory CRUD, extraction, search, versioning (`/memories`)
- **Integrations**: Gmail, Google Calendar, Google Drive (OAuth enabled), GitHub (token/OAuth), Notion (optional / skipped for now) (`/integrations`)

---

## 3. Architecture Overview

```text
Browser / Mobile
  └── Express / Vite Proxy (:3000)
        ├── React 19 SPA (React.lazy routes, Tailwind v4, Light/Dark themes)
        └── /api/* & WebSocket ──► FastAPI (:8001)
                                     ├── Auth, RBAC, Rate Limits, Security Headers, 413 Guards
                                     ├── MasterOrchestrator (core multi-agent coordination)
                                     │     ├── memory_agent
                                     │     ├── task_agent
                                     │     ├── scheduling_agent
                                     │     ├── research_agent
                                     │     ├── learning_agent
                                     │     ├── integration_agent
                                     │     └── computer_use_agent (flag-gated)
                                     ├── BackgroundJobWorker (SKIP LOCKED, active)
                                     ├── WorkflowSchedulerRunner (paused when flag=false)
                                     └── PostgreSQL 15 (73 tables, strict user_id scoping)
```

---

## 4. Key Files & Directory Map

### Root
- `README.md` — Project overview, screenshots, setup, and limitations
- `BRAIN.md` — This living project context & engineering briefing
- `CHANGELOG.md` & `VERSION` — Semantic release history (`10.4.0`)
- `package.json`, `vite.config.ts`, `vitest.config.ts`, `tsconfig.json`
- `docker-compose.yml`, `docker-compose.prod.yml`, `Dockerfile.backend`, `Dockerfile.frontend`
- `scripts/` — `dev.mjs`, `start.mjs`, `serve-frontend.mjs`, `backend-bootstrap.mjs`, `validate-env.py`, `migrate-safe.py`, `verify-deployment.py`, `smoke-test-production.py`

### Frontend (`src/`)
- `src/App.tsx` — Lazy route definitions, `ProtectedRoute`, `PublicOnlyRoute`, `FeatureGatedRoute`
- `src/config/featureFlags.ts` — Centralized frontend feature flag reader
- `src/components/layout/` — `AppShell.tsx`, `Sidebar.tsx`, `TopNav.tsx`, `FeatureGatedRoute.tsx`, `ModuleUnavailable.tsx`
- `src/components/dashboard/` — `WelcomeBanner.tsx`, `TodayOverview.tsx`, `QuickActionsGrid.tsx`, `TasksPlaceholder.tsx`, `RemindersPlaceholder.tsx`, `RecentMemoriesCard.tsx`, `AccountSnapshotCard.tsx` *(Note: `ProductivityPlaceholder.tsx` is intentionally unmounted and preserved only as an unused legacy file)*
- `src/services/` — `apiClient.ts`, `dashboardService.ts`, `taskService.ts`, `scheduleService.ts`, `memoryService.ts`, `chatService.ts`, `voiceService.ts`, `integrationService.ts`, `userService.ts` (plus flag-gated module services)
- `src/utils/messages.ts` — `mergeUniqueMessages` helper preventing duplicate React message keys
- `src/lib/googleWorkspaceAuth.ts` — Client-side Google Workspace OAuth session reuse across Gmail, Calendar, and Drive

### Backend (`backend/app/`)
- `main.py` — App lifecycle, middleware, routers, feature-flag dependencies
- `core/` — `config.py`, `feature_flags.py`, `cache.py`, `rate_limit.py`, `security.py`
- `agents/` — `registry.py`, `orchestrator.py`, `contracts.py`, `base.py`, `memory_agent.py`, `task_agent.py`, `scheduling_agent.py`, `research_agent.py`, `learning_agent.py`, `integration_agent.py`, `computer_use_agent.py`
- `api/routes/` (22 route modules):
  - **Active**: `auth.py`, `users.py`, `dashboard.py`, `health.py`, `tasks.py`, `schedules.py`, `learning.py`, `memories.py`, `chat.py`, `agents.py`, `voice.py`, `integrations.py`, `notifications.py`, `jobs.py`, `admin.py`
  - **Flag-Gated (`403` by default)**: `workflow_engine.py` (engine + monitor routes gated separately), `scheduled_workflows.py`, `triggers.py`, `computer.py`, `intelligence.py`, `monitoring.py`
- `services/memory_extraction_service.py` — Deterministic + LLM memory extraction with secret blocking & deduplicated `skipped_temporary_tasks`
- `services/background_job_service.py` — `SKIP LOCKED` background job runner (`workflow_summary_report` gated on `workflow_engine`)
- `services/scheduler_worker.py` — Paused when `scheduled_workflows` flag is `false`

---

## 5. Key Engineering Decisions & Recent Fixes

1. **Dashboard Redesign (Live Data Only)**
   - Removed the `Productivity Overview · Phase 3` placeholder card (`Telemetry Canvas` / `Awaiting Phase 3 Data`) from `DashboardPage.tsx`.
   - Replaced static `"Phase 1/2/3"` copy with colorful, dual-theme (`light` / `dark`) live-data widgets fed by `Promise.allSettled` across `dashboardService`, `taskService`, `scheduleService`, and `memoryService`.
   - Added `QuickActionsGrid` linking **only** to active core modules (zero links to the 6 disabled modules).
2. **React Duplicate Key Fix**
   - Added `mergeUniqueMessages` (`src/utils/messages.ts`) and monotonic `sseEventSeqRef` IDs across `ChatPage.tsx` and `VoiceAssistantPage.tsx`.
   - Hardened list keys in `ChatMessageList.tsx`, `VoiceAgentActivityCard.tsx`, and `ExecutionAuditCard.tsx`.
3. **Memory Extraction Deduplication Fix**
   - Updated `backend/app/services/memory_extraction_service.py` so paraphrased `skipped_temporary_tasks` returned by Gemini are deduplicated against deterministic matches via normalized non-stopword token overlap (`>= 0.6`) in addition to lexical similarity (`>= 0.38`).
4. **Google Workspace OAuth**
   - Scopes configured for **Gmail** (`gmail.readonly`, `gmail.compose`), **Google Calendar** (`calendar.readonly`, `calendar.events`), and **Google Drive** (`drive.readonly`, `drive.file`).
   - Session reuse implemented in `src/lib/googleWorkspaceAuth.ts`; **Notion** integration intentionally skipped for now.
5. **Type Safety**
   - Narrowed `roleParts` in `WelcomeBanner.tsx` with a type guard to pass strict `tsc --noEmit`.

---

## 6. Security & Data Rules

- Never hardcode or commit API keys, OAuth secrets, passwords, or GitHub/Notion PATs (`.env` files stay local/ignored).
- All user-owned records and caches are scoped by `user_id` (plus RBAC `user`/`admin`).
- External integration credentials are encrypted at rest via Fernet-HKDF.
- Sensitive mutations (emails, calendar writes, file operations, task deletes, schedule changes) require explicit human confirmation.
- Prompt-injection inputs are rejected (`422`) and audited in `security_audit_logs`; secrets are redacted from structured logs and memory extraction.
- Never run concurrent `pytest` processes against `agentos_test` (fixture runs `drop_all`/`create_all`).

---

## 7. Common Commands

```bash
# Frontend
npm run lint                                 # TypeScript check (tsc --noEmit)
npm run build                                # Production Vite build
npm test                                     # All Vitest suites (13 files)
npx vitest run src/pages/__tests__/DashboardPage.test.tsx

# Backend
backend/.venv/bin/python -m alembic -c backend/alembic.ini upgrade head
backend/.venv/bin/pytest -q backend/tests/test_long_term_memory.py backend/tests/test_module_feature_flags.py
backend/.venv/bin/python -m py_compile $(find backend/app -name '*.py')

# Live Health Checks
curl -sS http://127.0.0.1:3000/api/v1/health
curl -sS http://127.0.0.1:3000/api/v1/health/ready
```

---

## 8. Latest Verified Status

| Check | Status |
| :--- | :--- |
| `npm run lint` (`tsc --noEmit`) | Passed (`0` errors) |
| `npm run build` (`vite build`) | Passed |
| Frontend Vitest | **13 / 13 files · 70 / 70 tests passed** |
| Backend Core (`test_long_term_memory`, `test_module_feature_flags`) | **12 / 12 passed** |
| Live API Smoke Check (active routes) | All active endpoints return `200` |
| Disabled Module Guards | All 6 disabled module endpoints return `403` |
| PostgreSQL Dev DB (`agentos`) | Healthy (`73` tables) |

*Note: Older backend test suites that directly hit the 6 disabled modules (`workflow_engine`, `intelligence_engine`, etc.) return expected `403` responses while those feature flags remain `false`.*

---

## 9. Known Limitations & Gotchas

- `tesseract-ocr` is absent in the lightweight preview OS image (installed in `Dockerfile.backend`).
- Rate limiters and OAuth state maps are process-local (back with Redis before multi-replica scaling).
- Client-side Google Workspace access tokens expire after ~1 hour and require re-consent.
- Built-in Google Drive PDF text extraction handles embedded text streams only (not scanned PDFs).
- Legacy Starlette `HTTP_422_UNPROCESSABLE_ENTITY` deprecation warnings may appear in logs.
- Playwright Chromium browser binary is not pre-downloaded inside the preview container (`/ms-playwright`).

---

## 10. Documentation Index

- [`README.md`](README.md) — Overview, live screenshots, setup, and limitations
- [`docs/README.md`](docs/README.md) — Full documentation catalog
- [`docs/architecture/SYSTEM_ARCHITECTURE.md`](docs/architecture/SYSTEM_ARCHITECTURE.md)
- [`docs/agents/AGENT_ARCHITECTURE.md`](docs/agents/AGENT_ARCHITECTURE.md)
- [`docs/api/API_REFERENCE.md`](docs/api/API_REFERENCE.md)
- [`docs/database/DATABASE_SCHEMA.md`](docs/database/DATABASE_SCHEMA.md)
- [`docs/phases/DEVELOPMENT_PHASES.md`](docs/phases/DEVELOPMENT_PHASES.md)
- [`docs/security/SECURITY_DOCUMENTATION.md`](docs/security/SECURITY_DOCUMENTATION.md)
- [`docs/deployment/INSTALLATION_AND_DEPLOYMENT.md`](docs/deployment/INSTALLATION_AND_DEPLOYMENT.md)
- [`docs/testing/TESTING_AND_PERFORMANCE.md`](docs/testing/TESTING_AND_PERFORMANCE.md)
- [`docs/PHASE_10_8_FINAL_REPORT.md`](docs/PHASE_10_8_FINAL_REPORT.md)
