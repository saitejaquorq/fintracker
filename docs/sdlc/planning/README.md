# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Covers account registration, sign-in and the security/privacy guarantees around a single-user account.

Goal: deliver email/password registration and sign-in with per-account privacy of all financial data. Stated assumptions: single-user only, no household/shared/multi-user access; data is private per account and encrypted in transit and at rest; no regional financial regulation (e.g. PSD2/open banking) applies since there are no live bank connections and use is personal; the product is free with no payment/billing/subscription features; session and credential security must not rely on browser session cookies because the web app and API run on different web addresses.

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

Covers manual entry, editing and deletion of expense/income transactions, including a recurring-vs-one-time flag.

Goal: manual entry of expense and income transactions carrying amount, category, payment mode, date and a recurring-vs-one-time flag, with ability to edit and delete. Stated assumptions: MVP is manual-entry only (CSV bulk import with column mapping/dedup deferred); automatic live bank/card sync (e.g. Plaid) is out of scope; the recurring flag only records that a transaction recurs, auto-generation of future entries on a schedule is deferred; all amounts use a single user-chosen currency with no multi-currency or exchange-rate conversion.

**Related:** US-005, US-006, US-007, US-008, US-009

### EPIC-003 · approved · source: planning:EPIC-003

Covers pre-loaded default categories/payment modes and the ability to add or edit them.

Goal: ship with a pre-loaded set of default expense/income categories and payment modes (cash, card, bank transfer, UPI/wallet) that the user can add to and edit. Stated assumption: defaults are provided on account creation and are fully editable by the user.

**Related:** US-010, US-011, US-012

### EPIC-004 · approved · source: planning:EPIC-004

Covers monthly per-category budgets and savings goals with in-app progress tracking.

Goal: let the user set monthly per-category spending budgets and savings goals, and track progress against them. Stated assumption: budget status is surfaced in-app (dashboard) only; optional email alerts via a transactional email provider (requiring an email API key such as <your-email-provider-api-key>) are deferred beyond this MVP.

**Related:** US-013, US-014, US-015

### EPIC-005 · approved · source: planning:EPIC-005

Covers balance/cash-flow tracking and a dashboard landing view summarizing budget, transactions and goal progress.

Goal: track account balance and cash flow from recorded transactions and present a dashboard as the landing view, summarising current-month spending vs budget, recent transactions and savings-goal progress, all in a single user-chosen currency. Stated assumptions: on-screen reports by category/payment mode/time period with CSV/PDF export are deferred beyond this MVP (dashboard summary only is included); the application operates at low scale (single user, up to thousands of transactions) as a responsive web app for desktop and mobile browsers, with no native mobile app.

**Related:** US-016, US-017, US-018

### SPRINT-1 · approved · source: planning:Sprint 1

Sprint 1 targets EPIC-001 (auth/security) and EPIC-002 (transaction CRUD) at 30-point capacity.

Goal: EPIC-001 Account Registration, Sign-in & Security + EPIC-002 Record and Manage Transactions. Capacity: 30. Assigned items: US-001 (5pts, backend-agent), US-002 (5pts, backend-agent), US-003 (3pts, security-agent), US-004 (3pts, security-agent), US-005 (5pts, backend-agent), US-006 (3pts, backend-agent), US-007 (3pts, backend-agent), US-008 (3pts, backend-agent) — totals 30 points, matching capacity exactly. Note: US-009 (Mark a transaction as recurring or one-time), part of EPIC-002's story set, has no corresponding plan item, points, or role assignment in the given plan.

**Related:** EPIC-001, EPIC-002, US-001, US-002, US-003, US-004, US-005, US-006, US-007, US-008, US-009

### SPRINT-2 · approved · source: planning:Sprint 2

Sprint 2 targets EPIC-003 (categories/payment modes) and EPIC-004 (budgets/goals) at 30-point capacity.

Goal: EPIC-003 Manage Categories and Payment Modes + EPIC-004 Monthly Budgets and Savings Goals. Capacity: 30. Assigned items: US-010 (3pts, backend-agent), US-011 (5pts, backend-agent), US-012 (3pts, backend-agent), US-013 (5pts, backend-agent), US-014 (3pts, backend-agent), US-015 (5pts, backend-agent) — totals 24 points of 30 capacity.

**Related:** EPIC-003, EPIC-004, US-010, US-011, US-012, US-013, US-014, US-015

### SPRINT-3 · approved · source: planning:Sprint 3

Sprint 3 targets EPIC-005 (balances, cash flow, dashboard) at 30-point capacity, with the dashboard story broken into four tasks.

Goal: EPIC-005 Balances, Cash Flow and Dashboard. Capacity: 30. Assigned items: US-016 (3pts, backend-agent), US-017 (5pts, backend-agent), US-018 (8pts, frontend-agent), plus unpointed tasks US-018-T1 Implement GET /dashboard aggregation endpoint (backend-agent), US-018-T2 Build dashboard landing screen (frontend-agent), US-018-T3 Implement responsive layout for narrow screens (frontend-agent), US-018-T4 Add empty-state views (frontend-agent) — story points total 16 of 30 capacity (tasks carry no points).

**Related:** EPIC-005, US-016, US-017, US-018, US-018-T1, US-018-T2, US-018-T3, US-018-T4

### SPRINT-4 · approved · source: planning:Sprint 4

Sprint 4 is reserved for non-functional requirements and validation work at 30-point capacity, but no backlog items are listed against it in the plan.

Goal: Non-functional requirements and validation. Capacity: 30. No plan items (epics, stories, or tasks) are listed against this sprint in the given input.
<!-- sdlc:auto:end narrative -->
