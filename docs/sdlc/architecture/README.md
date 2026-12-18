# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-OVERVIEW-001 · approved · source: architecture:summary

FinTracker is a responsive React 19 SPA talking to a FastAPI service backed by PostgreSQL, all on AWS, using opaque bearer-token sessions since the SPA and API run on separate origins.

Version 1, approved. Covers email/password accounts, manual expense/income transactions (amount, category, payment mode, date, recurring flag), editable categories/payment modes seeded with defaults, monthly per-category budgets with in-app threshold indication, savings goals, single account currency, and a dashboard (spending-vs-budget, recent transactions, goal progress). PostgreSQL holds exact-money records with per-account row scoping and encryption at rest. Cross-origin deployment means no browser session cookies are used; the login response returns an opaque Bearer token stored client-side and sent as Authorization: Bearer. Redis queue, SendGrid email and S3 storage are provisioned now for the scheduled-job, alerting and statement/export features the requirements defer beyond this version.

**Related:** NFR-001, NFR-003, NFR-005

### ARCH-COMPONENTS-001 · approved · source: architecture:components

Seven components: web SPA, API service, background worker, PostgreSQL database, Redis queue, S3 storage and SendGrid email.

- web: FinTracker Web App (React 19) -- registration, sign-in, transaction entry/edit, category/payment-mode management, budgets, goals, currency setting, dashboard; stores session token, sends Authorization: Bearer.
- api: FinTracker API (FastAPI 0.115) -- auth, transaction, category, payment-mode, budget, goal, settings and dashboard endpoints; validates input, enforces per-account scoping, manages sessions, computes balances/cash-flow/budget threshold status.
- worker: Background Worker (FastAPI 0.115 Python worker process) -- consumes Redis queue jobs for deferred work (recurring-entry generation, budget-alert emails, CSV import, PDF/CSV exports); provisioned now to avoid future re-architecture.
- db: PostgreSQL Database (PostgreSQL 16) -- durable store for users, sessions, transactions, categories, payment modes, budgets, goals; exact numeric money handling, grouped reporting, encryption at rest.
- queue: Redis Queue (Redis 7, redis:7-alpine) -- carries background work off the request path.
- storage: S3 Object Storage (Amazon S3) -- durable store for uploaded statements and generated exports (deferred flows).
- email: Email Delivery (SendGrid) -- transactional email for deferred budget/goal alerts.

### ARCH-CP-REGISTER-001 · approved · source: architecture:critical-path:Register account and seed defaults

Registration validates email/password, rejects duplicate emails, stores a salted password hash, seeds default categories/payment modes, and returns a session token.

New user registers with email and policy-compliant password. API validates email format and password rules, rejects an already-registered email, stores the password as a salted hash, seeds default expense/income categories and default payment modes (cash, card, bank transfer, UPI/wallet), creates a session, and returns the opaque token so the SPA lands the user in the app.

**Related:** NFR-002

### ARCH-CP-LOGIN-001 · approved · source: architecture:critical-path:Sign in with opaque session token

Sign-in returns a single generic failure on bad credentials; success creates a server-side session with expiry and returns an opaque bearer token; sign-out revokes it.

On wrong credentials the API returns one generic failure message. On success it creates a server-side session with an expiry and returns the opaque token in the response body; the SPA sends it as a Bearer header thereafter. Sign-out revokes the session.

**Related:** NFR-003, NFR-004

### ARCH-CP-ADDTXN-001 · approved · source: architecture:critical-path:Add and validate a transaction

Adding a transaction resolves the session, validates amount/category/payment mode/date, confirms category ownership and type match, then stores the row in the account currency.

A signed-in user records an expense or income. The API resolves the session, validates a positive numeric amount and required category, payment mode and date, confirms the category type matches expense/income and belongs to the user, stores the amount in the account currency with the recurring flag, and returns the saved row.

**Related:** NFR-001

### ARCH-CP-DASHBOARD-001 · approved · source: architecture:critical-path:Render the dashboard summary

The dashboard request aggregates current-month spend vs budget, recent transactions, balance/cash-flow and goal progress for the signed-in user only, with empty-state markers.

On landing, the SPA requests the dashboard. The API aggregates, for the signed-in user only, current-month spending per category against each budget, flags categories at or over threshold, lists recent transactions, computes balance and separated cash-flow, and returns goal progress -- returning empty-state markers when there is no data.

**Related:** NFR-001, NFR-009

### ARCH-DATAMODEL-001 · approved · source: architecture:entities

Seven core entities: users, sessions, categories, payment_modes, transactions, budgets, goals.

- users: id, email, password_hash, currency, created_at
- sessions: id, user_id, token_hash, created_at, expires_at, revoked_at
- categories: id, user_id, name, type, is_default
- payment_modes: id, user_id, name, is_default
- transactions: id, user_id, type, amount, category_id, payment_mode_id, txn_date, is_recurring, created_at, updated_at
- budgets: id, user_id, category_id, monthly_amount, created_at
- goals: id, user_id, name, target_amount, current_amount, created_at

### ARCH-API-001 · approved · source: architecture:endpoints

REST API surface covering auth, settings, transactions, categories, payment modes, budgets, goals and the dashboard.

- Auth: POST /auth/register, POST /auth/login, POST /auth/logout, GET /me
- Settings: PATCH /settings/currency
- Transactions: GET /transactions, POST /transactions, PUT /transactions/{id}, DELETE /transactions/{id}
- Categories: GET /categories, POST /categories, PUT /categories/{id}, DELETE /categories/{id} (warns and requires reassign target if in use)
- Payment modes: GET /payment-modes, POST /payment-modes, PUT /payment-modes/{id}, DELETE /payment-modes/{id}
- Budgets: GET /budgets, PUT /budgets/{category_id}
- Goals: GET /goals, POST /goals, PUT /goals/{id}, DELETE /goals/{id}
- Dashboard: GET /dashboard (spending vs budget, recent transactions, balance/cash-flow, goal progress, empty-state markers)

### ARCH-DEPLOY-TOPOLOGY-001 · approved · source: architecture:deployment-nodes

Planned AWS deployment topology: static SPA on S3/CloudFront, API and worker on small compute instances, managed RDS PostgreSQL, Redis container, S3 bucket and SendGrid SaaS.

- Web SPA Host: React 19 static build on S3 + CloudFront.
- API Service: FastAPI 0.115 on a small AWS compute instance, Python 3.12 / Uvicorn.
- Worker: FastAPI 0.115 Python worker process, Python 3.12.
- PostgreSQL: Amazon RDS for PostgreSQL 16.
- Redis: Redis 7 (redis:7-alpine container).
- S3 Bucket: Amazon S3 managed object storage.
- SendGrid: SendGrid transactional email SaaS API.

### ARCH-TECHDECISIONS-001 · approved · source: architecture:technology-decisions

Architecture-level rationale for the chosen stack over alternatives considered (Vue/Svelte, Django REST Framework/Flask, MySQL/SQLite, Google Cloud/Azure).

- Frontend: React 19 (vs Vue, Svelte) -- builds the stateful, form-heavy transaction/budget/goal forms and dense dashboard as one responsive codebase; stores the opaque session token as a Bearer header for the cross-origin SPA/API setup.
- Backend: FastAPI 0.115 (vs Django REST Framework, Flask) -- fits CRUD plus validation, computes balances/cash-flow and budget thresholds via grouped PostgreSQL queries, pairs with the Redis worker for deferred jobs/exports.
- Database: PostgreSQL 16 (vs MySQL, SQLite) -- exact numeric money handling, fast grouped reporting by category/payment mode/month, supports encryption at rest (NFR-005).
- Cloud: AWS (vs Google Cloud, Azure) -- runs web app, API, managed PostgreSQL with encryption at rest, Redis queue/worker and S3 in one place with low-cost small-instance/free-tier options.

**Related:** NFR-005
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web | FinTracker Web App | React 19 | Responsive SPA for registration, sign-in, transaction entry/edit, category and payment-mode management, budgets, goals, currency setting and the dashboard. Stores the opaque session token and sends it as Authorization: Bearer on every API call. | api |
| api | FinTracker API | FastAPI 0.115 | FastAPI service exposing auth, transaction, category, payment-mode, budget, goal, settings and dashboard endpoints. Validates input, enforces per-account data scoping, manages opaque server-side sessions and computes balances, cash-flow and budget threshold status. | db, queue, storage, email |
| worker | Background Worker | FastAPI 0.115 (Python worker process) | Consumes jobs from the Redis queue for the deferred scheduled work (recurring-entry generation, budget-alert emails, CSV import and PDF/CSV exports). Provisioned now so those features can be enabled without re-architecting. | db, queue, storage, email |
| db | PostgreSQL Database | PostgreSQL 16 | Durable store for users, sessions, transactions, categories, payment modes, budgets and goals with exact numeric money handling, grouped reporting queries and encryption at rest (NFR-005). | — |
| queue | Redis Queue | Redis 7 (redis:7-alpine) | Redis-backed job queue that carries background work off the request path for the deferred scheduled jobs and larger imports/exports. | — |
| storage | S3 Object Storage | Amazon S3 | Durable object store for uploaded statement files and generated PDF/CSV exports used by the deferred import and export flows. | — |
| email | Email Delivery (SendGrid) | SendGrid | Transactional email provider for the deferred budget-threshold and goal alert emails. | — |

```mermaid
graph TD
  c_web["FinTracker Web App"]
  c_api["FinTracker API"]
  c_worker["Background Worker"]
  c_db["PostgreSQL Database"]
  c_queue["Redis Queue"]
  c_storage["S3 Object Storage"]
  c_email["Email Delivery (SendGrid)"]
  c_web --> c_api
  c_api --> c_db
  c_api --> c_queue
  c_api --> c_storage
  c_api --> c_email
  c_worker --> c_db
  c_worker --> c_queue
  c_worker --> c_storage
  c_worker --> c_email
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Register account and seed defaults

A new user registers with email and a policy-compliant password. The API validates the email format and password rules, rejects an already-registered email, stores the password as a salted hash, seeds default expense/income categories and the default payment modes (cash, card, bank transfer, UPI/wallet), creates a session and returns the opaque token so the SPA lands the user in the app.

- **Components:** web, api, db
- **Modules:** auth_router, password_hash, session_service, seed_service, user_repo
- **Key functions:** register(email, password), hash_password(password), seed_default_categories_and_modes(user_id), create_session(user_id)

```mermaid
sequenceDiagram
  participant U as Browser (SPA)
  participant A as API
  participant D as PostgreSQL
  U->>A: POST /auth/register email and password
  A->>D: find user by email
  D-->>A: none
  A->>A: validate email and password rules
  A->>A: hash password with salt
  A->>D: insert user and default categories and payment modes
  A->>D: insert session with expiry
  A-->>U: 201 token and user profile
  U->>U: store token and go to dashboard
```

### Sign in with opaque session token

A registered user signs in. On wrong credentials the API returns a single generic failure. On success it creates a server-side session with an expiry and returns the opaque token in the body; the SPA sends it as a Bearer header thereafter. Sign-out revokes the session.

- **Components:** web, api, db
- **Modules:** auth_router, password_hash, session_service
- **Key functions:** login(email, password), verify_password(password, hash), create_session(user_id), revoke_session(token)

```mermaid
sequenceDiagram
  participant U as Browser (SPA)
  participant A as API
  participant D as PostgreSQL
  U->>A: POST /auth/login email and password
  A->>D: find user by email
  D-->>A: user with password hash
  A->>A: verify password
  alt invalid
    A-->>U: 401 generic sign-in failed
  else valid
    A->>D: insert session with expiry
    A-->>U: 200 opaque token
    U->>A: GET /dashboard with Bearer token
  end
```

### Add and validate a transaction

A signed-in user records an expense or income. The API resolves the session, validates a positive numeric amount and required category, payment mode and date, confirms the category type matches expense/income and belongs to the user, stores the amount in the account currency with the recurring flag, and returns the saved row.

- **Components:** web, api, db
- **Modules:** session_dependency, transaction_router, transaction_service, transaction_repo
- **Key functions:** require_session(token), create_transaction(user_id, payload), validate_transaction(payload), list_transactions(user_id, filters)

```mermaid
sequenceDiagram
  participant U as Browser (SPA)
  participant A as API
  participant D as PostgreSQL
  U->>A: POST /transactions with Bearer token
  A->>D: validate session and load user
  A->>A: validate amount category mode date and type match
  alt invalid
    A-->>U: 422 field errors
  else valid
    A->>D: insert transaction scoped to user
    A-->>U: 201 saved transaction
  end
```

### Render the dashboard summary

On landing, the SPA requests the dashboard. The API aggregates, for the signed-in user only, current-month spending per category against each budget, flags categories at or over threshold, lists recent transactions, computes balance and separated cash-flow, and returns goal progress - returning empty-state markers when there is no data.

- **Components:** web, api, db
- **Modules:** session_dependency, dashboard_router, dashboard_service, aggregation_repo
- **Key functions:** get_dashboard(user_id), current_month_spend_by_category(user_id), compute_balance_and_cashflow(user_id), goal_progress(user_id)

```mermaid
sequenceDiagram
  participant U as Browser (SPA)
  participant A as API
  participant D as PostgreSQL
  U->>A: GET /dashboard with Bearer token
  A->>D: validate session
  A->>D: sum current-month spend grouped by category
  A->>D: fetch budgets goals and recent transactions
  A->>A: compute balance cashflow and threshold flags
  A-->>U: 200 dashboard payload or empty-state markers
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Web SPA Host | React 19 static build (S3 + CloudFront) | Static assets | CDN-cached, single bucket | dev |
| API Service | FastAPI 0.115 on a small AWS compute instance | Python 3.12 / Uvicorn | Single small instance (single-user low scale) | dev |
| Worker | FastAPI 0.115 Python worker process | Python 3.12 | Single worker; provisioned for deferred scheduled jobs | dev |
| PostgreSQL | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | Single small instance, encryption at rest enabled | dev |
| Redis | Redis 7 (redis:7-alpine container) | Redis 7 | Single node queue | dev |
| S3 Bucket | Amazon S3 | Managed object storage | Elastic | dev |
| SendGrid | SendGrid transactional email | SaaS API | Managed | dev |

| Source | Target | Protocol |
|---|---|---|
| Web SPA Host | API Service | HTTPS |
| API Service | PostgreSQL | TLS/PostgreSQL |
| API Service | Redis | TCP |
| API Service | S3 Bucket | HTTPS |
| API Service | SendGrid | HTTPS |
| Worker | Redis | TCP |
| Worker | PostgreSQL | TLS/PostgreSQL |
| Worker | S3 Bucket | HTTPS |
| Worker | SendGrid | HTTPS |

```mermaid
graph LR
  n_Web_SPA_Host["Web SPA Host<br/>React 19 static build (S3 + CloudFront)"]
  n_API_Service["API Service<br/>FastAPI 0.115 on a small AWS compute instance"]
  n_Worker["Worker<br/>FastAPI 0.115 Python worker process"]
  n_PostgreSQL["PostgreSQL<br/>Amazon RDS for PostgreSQL 16"]
  n_Redis["Redis<br/>Redis 7 (redis:7-alpine container)"]
  n_S3_Bucket["S3 Bucket<br/>Amazon S3"]
  n_SendGrid["SendGrid<br/>SendGrid transactional email"]
  n_Web_SPA_Host -->|"HTTPS"| n_API_Service
  n_API_Service -->|"TLS/PostgreSQL"| n_PostgreSQL
  n_API_Service -->|"TCP"| n_Redis
  n_API_Service -->|"HTTPS"| n_S3_Bucket
  n_API_Service -->|"HTTPS"| n_SendGrid
  n_Worker -->|"TCP"| n_Redis
  n_Worker -->|"TLS/PostgreSQL"| n_PostgreSQL
  n_Worker -->|"HTTPS"| n_S3_Bucket
  n_Worker -->|"HTTPS"| n_SendGrid
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
