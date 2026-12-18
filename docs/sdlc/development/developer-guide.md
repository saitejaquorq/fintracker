# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `475f81e` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
FinTracker is a generated two-app repository: a FastAPI backend and a Vite + React 19 single-page frontend. The frontend is the fully approved, reviewed UI, but it currently runs entirely on seeded sample data and is not wired to the backend. The backend has no approved architecture yet beyond a health check and a sign-in/auth stub (app/auth.py), so most of its generated routes are typed placeholders (StubResponse) scaffolded from an API spec, waiting to be implemented. The backend uses SQLAlchemy models with Alembic migrations (run automatically on startup) and defaults to a local SQLite file so it runs with no external database; PostgreSQL and Redis are available via docker-compose for a fuller local setup or for tests.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js (for Vite 6 / React 19 frontend tooling)
- Python 3.12
- pip
- Docker and docker-compose (for optional PostgreSQL/Redis services, matches backend/Dockerfile base image python:3.12-slim)
- PostgreSQL 16 (required for backend pytest run per TESTING.md)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. Clone the repository
2. Copy .env.example to .env and fill in any required values
3. cd backend && pip install -r requirements.txt
4. cd frontend && npm install
5. (Optional) From the repo root, run docker-compose up to start PostgreSQL and Redis if you want the backend pointed at Postgres instead of its SQLite default
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| backend dev | `cd backend && uvicorn app.main:app --reload` | Starts the FastAPI app; on startup it runs Alembic migrations against DATABASE_URL (SQLite by default) and seeds users (app/seed.py) |
| frontend dev | `cd frontend && npm run dev` | Starts the Vite dev server for the React SPA |
| frontend build | `cd frontend && npm run build` | Bundles the app with Vite (does not typecheck) |
| frontend preview | `cd frontend && npm run preview` | Serves the production build locally |
| docker services | `docker-compose up` | Starts PostgreSQL 16 and Redis 7 containers defined in docker-compose.yml |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `backend/` | FastAPI service: app code, Alembic migrations, scripts, tests |
| `backend/app` | Application package: main entrypoint, database setup, models, schemas, auth, routers, services, seed data |
| `backend/alembic` | Alembic migration environment and versioned migration scripts |
| `backend/tests` | Unit and integration tests (pytest), split into tests/unit and tests/integration |
| `backend/scripts` | Developer scripts: OpenAPI export and a smoke test |
| `frontend/` | Vite + React 19 SPA: approved screens, API client, tests, e2e suite |
| `frontend/src` | Application source: blocks (UI components), api client/schema, lib utilities, entry point |
| `frontend/e2e` | Playwright end-to-end specs and support helpers |
| `.devcontainer/` | Dev container configuration for a consistent local environment |
| `.quorq/` | Platform metadata (handoff.json) used by the Quorq AI SDLC platform |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend Pydantic models extend ApiModel (app/api_model.py) so JSON fields are camelCase while Python code stays snake_case
- One SQLAlchemy model per entity in app/models.py, with a matching Create/Read schema pair in app/schemas.py
- One router per architecture component under app/routers/, one route per endpoint from the approved API spec
- Unimplemented routes return a typed StubResponse (endpoint, status, detail) rather than failing, keeping the OpenAPI document complete before handlers are written
- Database schema changes only via Alembic migrations in backend/alembic/versions/, never via create_all
- Backend session handling is request-scoped via the get_db dependency (app/database.py)
- Frontend API calls go only through the generated client in src/api/client.ts (regenerated with npm run gen:api), not raw fetch
- Frontend session token is stored in localStorage and sent as a bearer token on API calls
- Test and coverage reports are written to fixed reports/junit paths for both frontend and backend so the platform can read them
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| backend tests | `cd backend && pytest` | Runs unit and integration tests; requires PostgreSQL per TESTING.md and writes JUnit XML to reports/junit/pytest.xml |
| backend lint | `cd backend && ruff check .` | Lints the backend code with Ruff |
| backend format | `cd backend && ruff format .` | Formats the backend code with Ruff |
| frontend unit tests | `cd frontend && npm test` | Runs Vitest component tests with coverage, writing JUnit XML to reports/junit/vitest.xml |
| frontend lint | `cd frontend && npm run lint` | Runs ESLint over the frontend app; used as a gate during development |
| frontend typecheck | `cd frontend && npm run typecheck` | Runs tsc --noEmit, not run by build |
| frontend e2e | `cd frontend && npm run test:e2e` | Runs Playwright acceptance tests from e2e/; boots backend and frontend locally unless E2E_BASE_URL is set |
| e2e browser install | `cd frontend && npm run test:e2e:install` | Installs the Chromium browser Playwright needs |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| `pytest` fails because it can't connect to a database | Backend tests require PostgreSQL (see TESTING.md); start it via docker-compose up or point DATABASE_URL at a running Postgres instance |
| Frontend calls to the backend are blocked by CORS | Set the backend's ALLOWED_ORIGINS environment variable to the frontend's origin (comma-separated); defaults to the local Vite dev server origins only |
| Backend fails to start with 'alembic.ini is missing beside app/' | Ensure alembic.ini and the alembic/ directory are present next to app/ (the Dockerfile copies both into the image) |
| `npm run build` succeeds but the app has type errors | Build does not typecheck; run npm run typecheck (tsc --noEmit) separately to catch type issues |
| Playwright e2e run fails because no browser is installed | Run npm run test:e2e:install once before npm run test:e2e |
<!-- sdlc:auto:end troubleshooting -->
