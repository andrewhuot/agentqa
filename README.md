# AgentQA v1

AgentQA is an automated QA platform for web AI agents. It combines deterministic browser testing (Playwright), guardrail/safety probes, response quality evaluation, and scheduled synthetic monitoring in one workflow.

This `v1` repository merges the Claude Code build with Codex research artifacts and engine/library enhancements.

## What You Get

- Full-stack app:
  - Backend: Express + TypeScript + SQLite
  - Frontend: React + Vite + Tailwind CSS
- Playwright-driven test engine with:
  - UI discovery
  - Interaction execution
  - Guardrail testing
  - Quality testing
  - Functional testing
  - Regression testing
- Built-in test library with **87 pre-built tests**:
  - UI/UX: 25
  - Guardrail: 22
  - Quality: 15
  - Functional: 15
  - Regression: 10
- Scheduler support (`node-cron`) for recurring runs
- WebSocket progress streaming (`/ws`)
- Codex research docs and planning artifacts (`CODEX_*`, `research/`)

## Repository Structure

```text
.
├── backend/
│   ├── src/
│   │   ├── engine/
│   │   │   ├── discovery.ts
│   │   │   ├── interaction.ts
│   │   │   ├── guardrails.ts
│   │   │   ├── evaluator.ts
│   │   │   ├── reporter.ts
│   │   │   ├── runner.ts
│   │   │   └── test-library/
│   │   │       ├── functional.ts
│   │   │       ├── guardrails.ts
│   │   │       ├── quality.ts
│   │   │       ├── regression.ts
│   │   │       └── ui-ux.ts
│   │   ├── routes/
│   │   ├── tests/
│   │   ├── db/
│   │   ├── scheduler/
│   │   └── ws/
│   └── __tests__/
├── frontend/
├── research/
├── CODEX_PLAN.md
├── CODEX_PROMPT.md
├── CODEX_RESEARCH.md
├── API.md
└── docker-compose.yml
```

## Prerequisites

- Node.js 20+ (recommended)
- npm 10+
- macOS/Linux/WSL for local Playwright execution

## Quickstart

### 1. Install Dependencies

From the repo root:

```bash
npm install
```

Install per workspace (also valid):

```bash
cd backend && npm install
cd ../frontend && npm install
```

### 2. Run Backend

```bash
npm run dev -w backend
```

Backend defaults:

- API: `http://localhost:3001/api`
- WebSocket: `ws://localhost:3001/ws`

### 3. Run Frontend

In a second terminal:

```bash
npm run dev -w frontend
```

Frontend default:

- UI: `http://localhost:5173`

### 4. Build

Build both backend and frontend from root:

```bash
npm run build
```

Or frontend only:

```bash
npm run build -w frontend
```

### 5. Test

Run backend test suite:

```bash
npm test
```

Equivalent:

```bash
npm run test -w backend
```

If frontend tests are added later, run:

```bash
npm run test -w frontend
```

## Engine Coverage Verification

Engine modules present in `backend/src/engine`:

- `discovery.ts`
- `interaction.ts`
- `guardrails.ts`
- `runner.ts`
- `test-library/quality.ts`
- `test-library/functional.ts`
- `test-library/regression.ts`

Registry source:

- `backend/src/tests/index.ts` registers all categories and exposes per-category counts.

## Environment Variables

### Backend

- `PORT` (default: `3001`)
- `HOST` (default: `0.0.0.0`)
- `DB_PATH` (default: `backend/data/agentqa.db`)
- `SCREENSHOT_DIR` (default: `backend/data/screenshots`)
- `CORS_ORIGIN` (default: `http://localhost:5173`)
- `LLM_PROVIDER` (`mock` | `openai` | `anthropic`, default: `mock`)
- `OPENAI_API_KEY`
- `ANTHROPIC_API_KEY`
- `LLM_MODEL`

### Frontend

- `VITE_API_BASE_URL` (default: `/api`)
- `VITE_WS_URL` (default: derived from browser location)

## API and Docs

- API reference: `API.md`
- Research and rationale: `RESEARCH.md`, `RESEARCH-competitive-landscape.md`
- Codex merge artifacts: `CODEX_PLAN.md`, `CODEX_RESEARCH.md`, `research/*`

## Docker

Start full stack:

```bash
docker compose up --build
```

Services:

- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:3001/api`

## Notes

- In `mock` LLM mode, evaluator behavior is deterministic for local development.
- Backend tests include engine + route coverage and currently pass in v1.
