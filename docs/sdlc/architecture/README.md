# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:summary

FinTracker's MVP architecture is a React 19 SPA talking to a FastAPI 0.115 API over separate origins, authenticated via opaque Bearer session tokens, backed by PostgreSQL 16 on AWS. Redis, S3 and SendGrid are provisioned now but only wired up for features the requirements defer past this version.

Single-user personal finance tracker. MVP scope: email/password accounts, manual expense/income transactions (amount, category, payment mode, date, recurring flag), editable categories and payment modes seeded with defaults, monthly per-category budgets with in-app threshold indication, savings goals, a single account currency, and a dashboard summarising spending-vs-budget, recent transactions and goal progress. PostgreSQL holds exact-money records with per-account row scoping and encryption at rest. Redis queue, SendGrid email and S3 storage are approved and provisioned for the deferred scheduled-job, alerting and statement/export features, so they can be enabled without re-architecting. Status: approved, version 1.

### ARCH-002 · approved · source: architecture:components:web

The FinTracker Web App is a responsive React 19 SPA covering registration, sign-in, transaction entry/edit, category and payment-mode management, budgets, goals, currency setting and the dashboard.

Stores the opaque session token returned at login and sends it as an Authorization: Bearer header on every API call, since the SPA and API are served from separate origins.

### ARCH-003 · approved · source: architecture:components:api

The FinTracker API is a FastAPI 0.115 service exposing auth, transaction, category, payment-mode, budget, goal, settings and dashboard endpoints.

Validates input, enforces per-account data scoping, manages opaque server-side sessions, and computes balances, cash-flow and budget threshold status.

### ARCH-004 · approved · source: architecture:components:worker

A Background Worker (FastAPI 0.115 Python worker process) consumes jobs from the Redis queue for scheduled work that the requirements defer beyond this version.

Covers recurring-entry generation, budget-alert emails, CSV import and PDF/CSV exports. Provisioned now so these features can be enabled without re-architecting.

### ARCH-005 · approved · source: architecture:components:db

PostgreSQL 16 is the durable store for users, sessions, transactions, categories, payment modes, budgets and goals.

Uses exact numeric money handling, supports grouped reporting queries, and provides encryption at rest (NFR-005).

**Related:** NFR-005

### ARCH-006 · approved · source: architecture:components:queue

A Redis 7 (redis:7-alpine) queue carries background work off the request path.

Supports the deferred scheduled jobs and larger imports/exports; consumed by the Background Worker.

### ARCH-007 · approved · source: architecture:components:storage

Amazon S3 provides durable object storage for uploaded statement files and generated PDF/CSV exports.

Used by the deferred import and export flows once enabled.

### ARCH-008 · approved · source: architecture:components:email

SendGrid is the transactional email provider for deferred budget-threshold and goal alert emails.

Not active in the MVP; wired for use once alerting features are enabled.

### ARCH-009 · approved · source: architecture:critical_paths:register

Registration validates email and password policy, rejects duplicate emails, hashes the password, seeds default categories and payment modes, and starts a session.

Flow: user registers with email and a policy-compliant password -> API validates email format and password rules -> rejects an already-registered email -> stores the password as a salted hash -> seeds default expense/income categories and default payment modes (cash, card, bank transfer, UPI/wallet) -> creates a session and returns the opaque token so the SPA lands the user in the app.

### ARCH-010 · approved · source: architecture:critical_paths:signin

Sign-in returns a single generic failure message on bad credentials and an opaque session token with an expiry on success; sign-out revokes the session.

On wrong credentials the API returns one generic failure (no detail on which field was wrong). On success it creates a server-side session with an expiry and returns the opaque token in the response body; the SPA sends it thereafter as a Bearer header. Sign-out revokes the session so the token cannot be reused.

### ARCH-011 · approved · source: architecture:critical_paths:add_transaction

Adding a transaction validates amount, category, payment mode and date, confirms category type and ownership, and stores it in the account currency.

API resolves the session, validates a positive numeric amount and required category/payment mode/date, confirms the category type matches expense/income and belongs to the user, stores the amount in the account currency with the recurring flag, and returns the saved row.

### ARCH-012 · approved · source: architecture:critical_paths:dashboard

The dashboard aggregates current-month spend vs budget, recent transactions, balance, cash-flow and goal progress, scoped to the signed-in user, with empty-state markers.

On landing, SPA requests the dashboard; API aggregates current-month spending per category against each budget, flags categories at or over threshold, lists recent transactions, computes balance and separated cash-flow, and returns goal progress -- returning empty-state markers when there is no data.

### ARCH-013 · approved · source: architecture:entities

The data model has seven tables: users, sessions, categories, payment_modes, transactions, budgets and goals, all scoped by user_id.

users(id, email, password_hash, currency, created_at); sessions(id, user_id, token_hash, created_at, expires_at, revoked_at); categories(id, user_id, name, type, is_default); payment_modes(id, user_id, name, is_default); transactions(id, user_id, type, amount, category_id, payment_mode_id, txn_date, is_recurring, created_at, updated_at); budgets(id, user_id, category_id, monthly_amount, created_at); goals(id, user_id, name, target_amount, current_amount, created_at). Stored in PostgreSQL 16 with encryption at rest (NFR-005).

**Related:** NFR-005

### ARCH-014 · approved · source: architecture:endpoints:auth_settings

Auth and account endpoints handle registration, sign-in/out, profile retrieval and currency setting.

POST /auth/register - register, seed defaults, return session token. POST /auth/login - sign in, return opaque session token in body. POST /auth/logout - revoke current session. GET /me - return signed-in user's profile and currency. PATCH /settings/currency - set the single account currency.

### ARCH-015 · approved · source: architecture:endpoints:transactions

Transaction endpoints support listing with filters, creating, full-field editing and deletion.

GET /transactions - list, optionally filtered by type or date range. POST /transactions - create expense/income transaction. PUT /transactions/{id} - edit any field; invalid values leave the stored row unchanged. DELETE /transactions/{id} - delete (client confirms before calling).

### ARCH-016 · approved · source: architecture:endpoints:categories_payment_modes

Category and payment-mode endpoints support listing, adding, renaming and deletion with reassignment/consistency safeguards.

GET/POST /categories, PUT /categories/{id} (rename, propagates everywhere), DELETE /categories/{id} (warns and requires a reassign target if transactions use it, so none is left without a category). GET/POST /payment-modes, PUT /payment-modes/{id} (rename), DELETE /payment-modes/{id} (removes while keeping existing transactions consistent).

### ARCH-017 · approved · source: architecture:endpoints:budgets_goals_dashboard

Budget, goal and dashboard endpoints expose threshold-aware budget status, goal CRUD, and the aggregated dashboard view.

GET /budgets - list monthly per-category budgets with current-month spend and threshold status. PUT /budgets/{category_id} - set/update monthly budget for an expense category. GET/POST /goals, PUT /goals/{id}, DELETE /goals/{id} - savings goal CRUD with positive-target validation on create. GET /dashboard - current-month spend vs budget, recent transactions, balance and cash-flow, and goal progress, with empty-state markers.

### ARCH-018 · approved · source: architecture:deployment_nodes

Deployment topology runs the SPA as a static build on S3+CloudFront, the API and worker on small AWS compute instances, and managed PostgreSQL and Redis alongside S3 and SendGrid.

Web SPA Host: React 19 static build on S3 + CloudFront (static assets). API Service: FastAPI 0.115 on a small AWS compute instance, Python 3.12 / Uvicorn. Worker: FastAPI 0.115 Python worker process, Python 3.12. PostgreSQL: Amazon RDS for PostgreSQL 16. Redis: Redis 7 (redis:7-alpine container). S3 Bucket: Amazon S3, managed object storage. SendGrid: transactional email SaaS API.

### ARCH-019 · approved · source: architecture:technology:frontend

React 19 was chosen for the frontend over Vue and Svelte.

React 19 builds the stateful, form-heavy transaction entry, budget/goal forms and the data-dense dashboard as one responsive codebase for desktop and mobile. It stores the opaque session token and sends it as a Bearer header since the SPA and API are on different origins. Alternatives considered: Vue, Svelte.

### ARCH-020 · approved · source: architecture:technology:backend

FastAPI 0.115 was chosen for the backend over Django REST Framework and Flask.

Fits the straightforward record-keeping CRUD plus validation, computes balances/cash-flow and budget thresholds with grouped PostgreSQL queries, and pairs with the Redis worker for deferred scheduled jobs and exports. Alternatives considered: Django REST Framework, Flask.

### ARCH-021 · approved · source: architecture:technology:database

PostgreSQL 16 was chosen for the database over MySQL and SQLite.

Holds transactions, budgets, goals and categories as structured records with exact numeric money handling and fast grouped reporting by category, payment mode and month; supports encryption at rest for financial data (NFR-005). Alternatives considered: MySQL, SQLite.

**Related:** NFR-005

### ARCH-022 · approved · source: architecture:technology:cloud

AWS was chosen as the cloud provider over Google Cloud and Azure.

Runs the web app, the FastAPI service, managed PostgreSQL with encryption at rest, the Redis queue/worker and S3 object storage in one place, with small-instance and free-tier options that keep a free single-user tool cheap. Alternatives considered: Google Cloud, Azure.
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
