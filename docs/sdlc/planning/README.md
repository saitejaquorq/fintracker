# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Email/password registration and sign-in with per-account privacy of all financial data; session and credential security as checkable outcomes.

Single-user application only -- no household, shared or multi-user/collaborative access. Data is private per account and encrypted in transit and at rest; no regional financial regulation (e.g. PSD2/open banking) applies since there are no live bank connections and use is personal. Product is free -- no payment, billing or subscription features. Must not rely on browser session cookies because the web app and its API run on different web addresses.

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

Manual entry of expense and income transactions with amount, category, payment mode, date and a recurring-vs-one-time flag, with edit and delete support.

Transactions are entered manually only in this MVP; bulk import from bank/card statement files (CSV) with column mapping, review and duplicate flagging is deferred. Automatic live bank/card sync (e.g. Plaid) is out of scope. The recurring flag records that a transaction is recurring; automatic generation of future entries on a schedule is deferred. All amounts use the single user-chosen currency with no multi-currency or exchange-rate conversion.

**Related:** US-005, US-006, US-007, US-008, US-009

### EPIC-003 · approved · source: planning:EPIC-003

Ships with pre-loaded default expense/income categories and payment modes (cash, card, bank transfer, UPI/wallet), which users can add to and edit.

Defaults are provided on account creation and are fully editable by the user.

**Related:** US-010, US-011, US-012

### EPIC-004 · approved · source: planning:EPIC-004

Users can set monthly per-category spending budgets and savings goals, and track progress against them.

Budget status is surfaced in-app (dashboard) only; optional email alerts via a transactional email provider are deferred beyond this MVP, so only in-app budget indication is included in this version.

**Related:** US-013, US-014, US-015

### EPIC-005 · approved · source: planning:EPIC-005

Tracks account balance and cash flow from recorded transactions and presents a dashboard landing view summarising spending vs budget, recent transactions and goal progress, in the single account currency.

On-screen reports by category, payment mode and time period with CSV/PDF export are deferred beyond this MVP; the dashboard summary is included in this version. The application operates at low scale (single user, up to thousands of transactions) and is a responsive web app for desktop and mobile browsers, with no native mobile app.

**Related:** US-016, US-017, US-018

### PLAN-SPRINT-1 · approved · source: plan:Sprint 1

Sprint 1 targets account registration/sign-in/security and category & payment-mode management.

Goal: EPIC-001 Account Registration, Sign-in & Security + EPIC-003 Manage Categories and Payment Modes. Capacity: 30 points. Planned items: US-001 (5, backend-agent), US-002 (5, backend-agent), US-003 (5, security-agent), US-004 (3, security-agent), US-010 (3, backend-agent), US-011 (5, backend-agent), US-012 (3, backend-agent) -- 29 points planned against 30 capacity.

**Related:** EPIC-001, EPIC-003, US-001, US-002, US-003, US-004, US-010, US-011, US-012

### PLAN-SPRINT-2 · approved · source: plan:Sprint 2

Sprint 2 targets manual transaction recording, editing, deletion and the recurring/one-time flag.

Goal: EPIC-002 Record and Manage Transactions. Capacity: 30 points. Planned items: US-005 (5, backend-agent), US-006 (3, backend-agent), US-007 (3, backend-agent), US-008 (2, backend-agent), US-009 (2, backend-agent) -- 15 points planned against 30 capacity.

**Related:** EPIC-002, US-005, US-006, US-007, US-008, US-009

### PLAN-SPRINT-3 · approved · source: plan:Sprint 3

Sprint 3 targets monthly category budgets, threshold indication, and savings goals.

Goal: EPIC-004 Monthly Budgets and Savings Goals. Capacity: 30 points. Planned items: US-013 (5, backend-agent), US-014 (3, frontend-agent), US-015 (3, backend-agent) -- 11 points planned against 30 capacity.

**Related:** EPIC-004, US-013, US-014, US-015

### PLAN-SPRINT-4 · approved · source: plan:Sprint 4

Sprint 4 targets account currency, balance/cash-flow tracking, and the dashboard landing view.

Goal: EPIC-005 Balances, Cash Flow and Dashboard. Capacity: 30 points. Planned items: US-016 (2, backend-agent), US-017 (5, backend-agent), US-018 (8, frontend-agent) with subtasks US-018-T1 (GET /dashboard aggregation, backend-agent), US-018-T2 (dashboard UI panels, frontend-agent), US-018-T3 (responsive mobile layout, frontend-agent), US-018-T4 (empty-state guidance, frontend-agent) -- 15 story points planned against 30 capacity.

**Related:** EPIC-005, US-016, US-017, US-018

### PLAN-SPRINT-5 · approved · source: plan:Sprint 5

Sprint 5 is reserved for validating non-functional requirements across the system.

Goal: Non-functional requirements and validation. Capacity: 30 points. The plan input lists no specific stories or tasks itemized against this sprint beyond its stated goal; it is scoped to verifying NFR-001 through NFR-009.

**Related:** NFR-001, NFR-002, NFR-003, NFR-004, NFR-005, NFR-006, NFR-007, NFR-008, NFR-009
<!-- sdlc:auto:end narrative -->
