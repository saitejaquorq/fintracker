# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Email/password registration and sign-in with per-account privacy of all financial data.

Assumptions: single-user application only, no household/shared/multi-user access; data is private per account and encrypted in transit and at rest; no regional financial regulation (e.g. PSD2/open banking) applies since there are no live bank connections and use is personal; product is free with no payment/billing/subscription features. Session and credential security are stated as checkable outcomes and must not rely on browser session cookies, because the web app and API run on different web addresses.

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

Manual entry of expense and income transactions (amount, category, payment mode, date, recurring flag), with editing and deletion.

Assumptions: MVP is manual entry only -- bulk CSV import with column mapping, review and duplicate flagging is deferred; automatic live bank/card sync (e.g. Plaid) is out of scope; the recurring flag records that a transaction is recurring, but automatic generation of future entries on a schedule is deferred beyond this version; all amounts use the single user-chosen currency with no multi-currency or exchange-rate conversion.

**Related:** US-005, US-006, US-007, US-008, US-009

### EPIC-003 · approved · source: planning:EPIC-003

Ships with pre-loaded default expense/income categories and payment modes (cash, card, bank transfer, UPI/wallet), fully editable by the user.

Assumption: defaults are provided on account creation and are fully editable by the user (add, rename, remove).

**Related:** US-010, US-011, US-012

### EPIC-004 · approved · source: planning:EPIC-004

Monthly per-category spending budgets and savings goals, with progress tracking.

Assumption: budget status is surfaced in-app (dashboard); optional email alerts via a transactional email provider (requiring an email API key, e.g. <your-email-provider-api-key>) are deferred beyond this MVP, so only in-app budget indication is included in this version.

**Related:** US-013, US-014, US-015

### EPIC-005 · approved · source: planning:EPIC-005

Tracks account balance and cash flow from recorded transactions and presents a dashboard landing view summarizing current-month spending vs budget, recent transactions and goal progress, in the single chosen currency.

Assumptions: on-screen reports by category/payment mode/time period with CSV/PDF export are deferred beyond this MVP -- only the dashboard summary is included in this version; the application operates at low scale (single user, up to thousands of transactions) and is a responsive web app for desktop and mobile browsers, with no native mobile app.

**Related:** US-016, US-017, US-018
<!-- sdlc:auto:end narrative -->
