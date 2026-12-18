# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECH-STACK · approved · source: requirements:technology-stack

Product owner approved a fixed technology stack: FastAPI backend, PostgreSQL database, React frontend, hosted on AWS. These are to be designed against exactly, with no substitutions.

- Backend: FastAPI 0.115 -- handles record-keeping and scheduled jobs (statement parsing, recurring-entry generation, budget-threshold checks, alerts); pairs with Python CSV/PDF libraries; light enough for a free single-user tool.
- Cloud: AWS -- runs web app, FastAPI service, managed PostgreSQL with encryption at rest, scheduled jobs, and object storage; small-instance/free-tier options keep costs minimal.
- Database: PostgreSQL 16 -- structured financial records (transactions, budgets, goals, categories) need exact sums/money handling and fast grouped queries by category/payment mode/time period; supports encryption at rest; handles thousands of rows per account.
- Frontend: React 19 -- responsive, data-dense dashboard, interactive CSV import flow (column mapping, row review, duplicate flagging), on-screen filtered reports; single codebase for desktop and mobile browsers.

### REQ-SERVICES · approved · source: requirements:runtime-services

Three supporting services were approved: SendGrid for optional email alerts, a Redis-backed job queue for scheduled/background work, and Amazon S3 for storing uploaded statements and generated exports.

- Email: SendGrid (SaaS, env SENDGRID_API_KEY) -- delivers optional budget-threshold and goal alert emails; simple API key, free low-volume tier.
- Queue: Redis (as a queue) (container redis:7-alpine) -- runs recurring-transaction generation, budget-threshold checks, CSV imports and PDF exports in the background so requests stay responsive.
- File storage: Amazon S3 (SaaS, env AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION, S3_BUCKET) -- durable storage for uploaded statement files and generated PDF/CSV exports, off the application server.
Required API keys/env vars: AWS_ACCESS_KEY_ID, AWS_REGION, AWS_SECRET_ACCESS_KEY, REDIS_URL, S3_BUCKET, SENDGRID_API_KEY (store actual values as <set-at-first-login>-style secrets, never literal credentials).

### REQ-SCOPE · approved · source: requirements:scope

Delivery scope is 'lightweight', version 1, covering manual transaction tracking, categories/payment modes, budgets, goals, a dashboard, and account privacy, explicitly excluding automatic bank/card sync.

In scope: email/password registration and sign-in; manual entry of expense/income transactions (amount, category, payment mode, date, recurring flag); edit/delete transactions; editable expense/income categories; editable payment modes (cash, card, bank transfer, UPI/wallet); account balance and cash-flow tracking; monthly per-category budgets; savings goals; dashboard (spending vs budget, recent transactions, goal progress); single user-chosen currency; pre-loaded default categories and payment modes; private per-account financial data.
Out of scope: automatic live bank/card account sync (e.g. Plaid connections).

### REQ-FEAT-SIGNIN · approved · source: requirements:sign-in-and-accounts

Covers account registration and sign-in/sign-out, including validation and session-gating of financial data.

- Register a personal account: create account with email + password meeting stated requirements; rejected with guidance if email already in use or email/password invalid; success takes user into the app.
- Sign in and sign out: registered user signs in with email/password, lands on dashboard; can sign out; after sign-out must sign in again to reach any financial data.

### REQ-FEAT-TRANSACTIONS · approved · source: requirements:recording-transactions

Covers manual entry, editing, deletion, and recurring/one-time flagging of expense and income transactions.

- Add expense transaction: positive amount, category, payment mode, date, recurring-or-one-time flag, stored in account's single currency; blocked with prompt if amount blank/non-numeric or required field missing.
- Add income transaction: positive amount, income category, payment mode, date, recurring flag; appears in transaction list marked as income; category choices match expense vs income type.
- Edit a recorded transaction: any field editable; failed validation on new value rejects the change and keeps original stored values.
- Delete a recorded transaction: requires confirmation; cancelling leaves it in place; once deleted, removed from list and no longer counted in balances/dashboard.
- Mark recurring or one-time: flag stored and visible on the transaction; in this version it is recorded only -- future entries are not auto-generated.

### REQ-FEAT-CATEGORIES · approved · source: requirements:categories-and-payment-modes

Covers default categories/payment modes provided at account creation, and the ability to manage (add/rename/remove) them.

- Default categories and payment modes: account created with a default set of expense/income categories and payment modes (cash, card, bank transfer, UPI/wallet) so the user can record transactions immediately.
- Manage categories: add, rename, remove expense/income categories; new categories available for matching transaction type; rename reflected everywhere including existing transactions; removing a used category warns the user and does not leave transactions uncategorized.
- Manage payment modes: add, rename, remove payment modes beyond defaults; new modes selectable on transactions; rename/removal reflected in selection list while keeping existing transactions consistent.

### REQ-FEAT-BUDGETS · approved · source: requirements:budgets-and-goals

Covers monthly per-category budget setup with threshold indication, and savings goal setup/editing.

- Set monthly category budgets: per-expense-category monthly budget applying to every calendar month, compared against current-month spending; saving blocked with guidance if amount blank, negative or non-numeric.
- Show budget threshold crossings: in-app indication when current-month category spending reaches or exceeds its budget; in-app only in this version (no email alert yet).
- Set up savings goals: create goal with name and positive target amount; edit name/target or remove, with goal-progress updates; saving blocked with guidance if target blank, zero, negative or non-numeric.

### REQ-FEAT-DASHBOARD · approved · source: requirements:dashboard-and-balances

Covers the single-currency setting, balance/cash-flow tracking, and the dashboard landing view.

- Choose the account currency: single currency selection; all transaction amounts, budgets, goals and dashboard figures shown in that currency; no multi-currency entry or exchange-rate conversion.
- Track balance and cash flow: account balance = total income minus total expenses, updates on add/edit/delete; current-month cash flow shows money in and money out separately.
- Dashboard landing view: after sign-in, shows current-month spending vs category budgets, recent transactions list, and savings-goal progress; adapts responsively on narrow screens.

### NFR-001 · approved · source: requirements:NFR-001

Privacy: each account's financial data is visible only to its signed-in owner.

All financial data belongs to one account and is visible only to the signed-in owner; a user sees only their own transactions, budgets, goals, categories, payment modes and settings; any request without a valid signed-in session returns no financial data. Category: privacy.

### NFR-002 · approved · source: requirements:NFR-002

Security: passwords are stored only as salted hashes, never as readable text.

Account passwords are never stored or kept as readable text; inspecting stored credential data shows the password only as a salted hash. Category: security.

### NFR-003 · approved · source: requirements:NFR-003

Security: idle sessions expire, and sign-out fully invalidates the session.

A session left idle beyond its configured lifetime is rejected on the next action needing the user's identity; signing out invalidates the session so it cannot be reused afterwards, forcing a fresh sign-in. Category: security.

### NFR-004 · approved · source: requirements:NFR-004

Security: sign-in failures show a generic message that doesn't reveal which field was wrong.

When sign-in is refused due to wrong email or password, the user sees a generic failure message that does not reveal which field was incorrect. Category: security.

### NFR-005 · approved · source: requirements:NFR-005

Security: financial data is encrypted both in transit and at rest.

All financial data is protected with encryption while traveling between browser and service and while stored. Category: security.

### NFR-006 · approved · source: requirements:NFR-006

Compliance: single-user tool with no sharing, invitation, or collaborative access.

The product is a single-user personal tool: no option to invite, share with, or grant another person access to an account's data; no household or collaborative access. Category: compliance.

### NFR-007 · approved · source: requirements:NFR-007

Compatibility: responsive web app usable on both desktop and mobile browsers, no native app.

The application is delivered as a responsive web app that adapts its layout to narrow mobile screens and remains usable on both desktop and mobile browsers, with no native mobile app. Category: compatibility.

### NFR-008 · approved · source: requirements:NFR-008

Scalability: sized for a single user with up to thousands of transactions per account.

The application is sized for a single user holding up to thousands of transactions per account and should handle that volume comfortably. Target: single user, up to thousands of transactions. Category: scalability.

### NFR-009 · approved · source: requirements:NFR-009

Usability: dashboard shows helpful empty-state guidance instead of errors or blank panels.

When a user has no transactions, budgets or goals yet, the dashboard shows helpful empty-state guidance rather than errors or blank panels. Category: usability.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-18

**Capabilities in scope:** Email and password account registration and sign-in, Manual entry of expense and income transactions, Transaction fields: amount, category, payment mode, date, recurring flag, Edit and delete recorded transactions, Editable expense and income categories, Editable payment modes (cash, card, bank transfer, UPI/wallet), Account balance and cash-flow tracking, Monthly per-category budget setup, Savings goal setup, Dashboard with spending vs budget, recent transactions and goal progress, Single user-chosen currency setting, Pre-loaded set of default categories and payment modes, Private per-account financial data

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | Your core work is straightforward record-keeping plus a few scheduled jobs: parsing uploaded statements, generating recurring entries, checking budget thresholds and sending alerts. FastAPI is a clean fit for these API and background tasks, pairs naturally with the Python libraries that read CSV and build PDF exports, and stays light enough for a free, single-user tool. |
| cloud | AWS | AWS runs the whole stack in one place: the web app, the FastAPI service, managed PostgreSQL with encryption at rest, scheduled background jobs for recurring entries and alerts, and object storage for uploaded statements and PDF exports. For a free personal tool at low scale its small-instance and free-tier options keep running costs minimal. |
| database | PostgreSQL | Transactions, budgets, goals and categories are structured financial records where totals must add up exactly, and your reports slice the same data by category, payment mode and time period. PostgreSQL gives reliable sums, exact money handling and fast grouped queries, and comfortably holds thousands of rows per account with room to grow. It also lets financial data be encrypted at rest as you required. |
| frontend | React | The product is a responsive web app with a data-dense dashboard, an interactive CSV import flow (column mapping, row-by-row review, duplicate flagging) and on-screen reports with filters. React handles this kind of stateful, form-heavy interface well and gives you a single codebase that adapts to desktop and mobile browsers, which is exactly the single-user, no-native-app scope you confirmed. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Account Registration, Sign-in & Security

Email/password registration and sign-in with per-account privacy of all financial data. Assumption: single-user application only — no household, shared, or multi-user/collaborative access. Assumption: data is private per account and encrypted in transit and at rest; no regional financial regulation (e.g. PSD2/open banking) applies because there are no live bank connections and use is personal. Assumption: the product is free — there are no payment, billing, or subscription features. Session and credential security are stated as checkable outcomes and must not rely on browser session cookies, because the web app and its API run on different web addresses.

### US-001: Register a personal account with email and password

**Priority:** critical

> As a new user, I want to register an account using my email address and a password, so that I have a private space to track my personal finances.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am on the registration screen and no account exists for my email | I submit a valid email address and a password that meets the stated requirements | my account is created and I am taken into the application |
| AC-002 | I am on the registration screen | I submit an email address that is already registered | registration is rejected and I am told the email is already in use |
| AC-003 | I am on the registration screen | I submit an invalid email or a password that does not meet the stated requirements | registration is rejected and I am shown what to correct |

### US-002: Sign in and sign out

**Priority:** critical

> As a registered user, I want to sign in with my email and password and sign out when finished, so that only I can access my financial data.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | I have a registered account | I submit my correct email and password | I am signed in and taken to the dashboard |
| AC-005 | I am on the sign-in screen | I submit an incorrect email or password | sign-in is refused and I am shown a generic failure message that does not reveal which field was wrong |
| AC-006 | I am signed in | I choose to sign out | my session ends and I must sign in again to access any financial data |

### US-003: Session and credential security outcomes

**Priority:** high

> As a security-conscious user, I want my session to end when expected and my password to be stored safely, so that my financial data is not left exposed.

| ID | Given | When | Then |
|---|---|---|---|
| AC-007 | I am signed in and leave the application idle beyond the configured session lifetime | I next attempt an action that needs my identity | the expired session is rejected and I am required to sign in again |
| AC-008 | a stored account password | the stored credential data is inspected | the password is held only as a salted hash and never as readable text |
| AC-009 | I am signed in | I sign out | the session is invalidated so it cannot be reused afterwards |

### US-004: Keep each account's financial data private

**Priority:** critical

> As a account holder, I want my transactions, budgets, goals and settings visible only to me, so that my personal finances stay confidential.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | I am signed in | I view transactions, budgets, goals, categories, payment modes or reports | I see only records belonging to my own account |
| AC-011 | a request for financial data is made without a valid signed-in session | the request reaches the application | it is refused and no financial data is returned |
| AC-012 | the single-user assumption applies | I use the application | there is no option to invite, share with, or grant another person access to my data |

## EPIC-002: Record and Manage Transactions

Manual entry of expense and income transactions, each carrying amount, category, payment mode, date, and a recurring-vs-one-time flag, with the ability to edit and delete recorded transactions. Assumption: in this MVP transactions are entered manually only; bulk import from bank/card statement files (CSV) with column mapping, category/payment-mode review and duplicate flagging is deferred beyond this version. Assumption: automatic live bank/card sync (e.g. Plaid) is out of scope. Assumption: in this MVP the recurring flag records that a transaction is recurring; automatic generation of future entries on a schedule is deferred beyond this version. Assumption: all amounts use the single user-chosen currency with no multi-currency or exchange-rate conversion.

### US-005: Add an expense transaction manually

**Priority:** critical

> As a user tracking my spending, I want to record an expense with its amount, category, payment mode, date and recurring flag, so that my spending is captured accurately.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | I am adding a new expense | I enter a positive amount, choose a category, choose a payment mode, set a date and set the recurring-or-one-time flag, then save | the expense is saved and appears in my transaction list |
| AC-014 | I am adding a new expense | I leave the amount blank or non-numeric, or omit the category, payment mode or date | saving is blocked and I am shown which field to complete |
| AC-015 | I save an expense | it is stored | its amount is recorded in the single currency set for my account |

### US-006: Add an income transaction manually

**Priority:** critical

> As a user tracking my earnings, I want to record income with its amount, category, payment mode, date and recurring flag, so that my cash flow reflects money coming in as well as going out.

| ID | Given | When | Then |
|---|---|---|---|
| AC-016 | I am adding a new income transaction | I enter a positive amount, choose an income category, choose a payment mode, set a date and set the recurring-or-one-time flag, then save | the income is saved and appears in my transaction list marked as income |
| AC-017 | I am adding a transaction | I choose whether it is an expense or income | the category choices offered match the selected type |

### US-007: Edit a recorded transaction

**Priority:** high

> As a user who made a mistake or whose details changed, I want to edit any field of an existing transaction, so that my records stay correct.

| ID | Given | When | Then |
|---|---|---|---|
| AC-018 | an existing transaction | I change its amount, category, payment mode, date or recurring flag and save | the updated values are stored and shown in the transaction list |
| AC-019 | I am editing a transaction | I enter a value that fails validation (e.g. blank amount) | the change is rejected and the original stored values remain unchanged |

### US-008: Delete a recorded transaction

**Priority:** high

> As a user, I want to delete a transaction I no longer want recorded, so that my balances and reports reflect only valid entries.

| ID | Given | When | Then |
|---|---|---|---|
| AC-020 | an existing transaction | I choose to delete it and confirm | it is removed from my transaction list |
| AC-021 | I choose to delete a transaction | I am asked to confirm | the transaction is only removed after I confirm, and cancelling leaves it in place |
| AC-022 | a transaction has been deleted | balances and the dashboard are next shown | they no longer include the deleted transaction |

### US-009: Mark a transaction as recurring or one-time

**Priority:** medium

> As a user with regular bills and income, I want to flag whether a transaction is recurring or a one-time entry, so that I can distinguish regular items from ad-hoc ones.

| ID | Given | When | Then |
|---|---|---|---|
| AC-023 | I am adding or editing a transaction | I set the recurring-or-one-time flag and save | the chosen flag is stored and visible on the transaction |
| AC-024 | the MVP scope | I mark a transaction as recurring | it is recorded as recurring without auto-generating future entries, since scheduled auto-generation is deferred beyond this version |

## EPIC-003: Manage Categories and Payment Modes

The application ships with a pre-loaded set of default expense and income categories and payment modes (cash, card, bank transfer, UPI/wallet), which the user can add to and edit. Assumption: defaults are provided on account creation and are fully editable by the user.

### US-010: Start with pre-loaded default categories and payment modes

**Priority:** high

> As a new user, I want sensible default categories and payment modes already present, so that I can start recording transactions without first setting everything up.

| ID | Given | When | Then |
|---|---|---|---|
| AC-025 | my account has just been created | I open the transaction entry screen for the first time | a default set of expense and income categories and the payment modes cash, card, bank transfer and UPI/wallet are already available to select |

### US-011: Add and edit expense and income categories

**Priority:** medium

> As a user with my own way of organising spending, I want to add, rename and remove categories, so that my transactions are grouped the way I think about them.

| ID | Given | When | Then |
|---|---|---|---|
| AC-026 | I am managing categories | I add a new category and save | it becomes available to select when adding or editing a transaction of the matching type |
| AC-027 | I am managing categories | I rename an existing category | the new name is shown wherever that category appears, including on existing transactions |
| AC-028 | I attempt to remove a category that transactions are assigned to | I confirm the removal | I am warned and the affected transactions are not left without a category |

### US-012: Add and edit payment modes

**Priority:** medium

> As a user who pays in different ways, I want to add, rename and remove payment modes beyond the defaults, so that I can record how each transaction was actually paid.

| ID | Given | When | Then |
|---|---|---|---|
| AC-029 | I am managing payment modes | I add a new payment mode and save | it becomes available to select on transactions |
| AC-030 | I am managing payment modes | I rename or remove a payment mode | the change is reflected on the selection list and existing transactions remain consistent |

## EPIC-004: Monthly Budgets and Savings Goals

The user can set monthly per-category spending budgets and set up savings goals, and track progress against them. Assumption: budget status is surfaced in-app (on the dashboard); optional email alerts via a transactional email provider (requiring an email API key such as <your-email-provider-api-key>) are deferred beyond this MVP, so only in-app budget indication is included in this version.

### US-013: Set a monthly budget per category

**Priority:** high

> As a user trying to control spending, I want to set a monthly spending budget for each expense category, so that I can measure my spending against a target.

| ID | Given | When | Then |
|---|---|---|---|
| AC-031 | I am setting budgets | I enter a monthly amount for an expense category and save | that budget is stored for the category and applies to each calendar month |
| AC-032 | I enter a budget amount | the value is blank, negative or non-numeric | saving is blocked and I am shown what to correct |
| AC-033 | a category has a monthly budget | I record expenses in that category during the current month | the amount spent is compared against the budget for that month |

### US-014: See when a category budget threshold is crossed

**Priority:** medium

> As a user, I want an in-app indication when my spending reaches or exceeds a category budget, so that I know to slow down in that category.

| ID | Given | When | Then |
|---|---|---|---|
| AC-034 | a category with a monthly budget | my current-month spending in that category reaches or exceeds the budget | the application shows an in-app indication that the budget threshold has been crossed |
| AC-035 | the MVP scope | a budget threshold is crossed | notification is in-app only, since optional email alerts are deferred beyond this version |

### US-015: Set up a savings goal

**Priority:** medium

> As a user saving towards something, I want to create a savings goal with a target amount, so that I can track how close I am to reaching it.

| ID | Given | When | Then |
|---|---|---|---|
| AC-036 | I am setting up a savings goal | I enter a goal name and a positive target amount and save | the goal is stored and available to view its progress |
| AC-037 | an existing savings goal | I edit its name or target amount, or remove it | the change is saved and reflected in goal progress on the dashboard |
| AC-038 | I enter a savings goal target | the target is blank, zero, negative or non-numeric | saving is blocked and I am shown what to correct |

## EPIC-005: Balances, Cash Flow and Dashboard

The application tracks account balance and cash flow from recorded transactions and presents a dashboard as the landing view, summarising current-month spending versus budget, recent transactions and savings-goal progress, all in the single user-chosen currency. Assumption: on-screen reports by category, payment mode and time period with CSV/PDF export are deferred beyond this MVP; the dashboard summary is included in this version. Assumption: the application operates at low scale (a single user with up to thousands of transactions) and is a responsive web application for desktop and mobile browsers, with no native mobile app.

### US-016: Choose the single currency for the account

**Priority:** high

> As a user, I want to choose the currency my finances are tracked in, so that all amounts are shown consistently in my currency.

| ID | Given | When | Then |
|---|---|---|---|
| AC-039 | I am setting up or editing my account settings | I select a currency | all transaction amounts, budgets, goals and dashboard figures are displayed in that single currency |
| AC-040 | a currency is set for my account | I record or view any amount | no multi-currency entry or exchange-rate conversion is offered |

### US-017: Track account balance and cash flow

**Priority:** high

> As a user, I want my balance and cash flow to update from my recorded income and expenses, so that I always know my current position.

| ID | Given | When | Then |
|---|---|---|---|
| AC-041 | I have recorded income and expense transactions | I view my balance | it reflects total income minus total expenses across my recorded transactions |
| AC-042 | I add, edit or delete a transaction | I next view balance and cash flow | the figures update to include the change |
| AC-043 | I view cash flow for the current month | the figures are shown | money in (income) and money out (expenses) for the period are presented separately |

### US-018: See the dashboard as the landing view

**Priority:** critical

> As a user, I want a dashboard summarising my current-month spending vs budget, recent transactions and goal progress, so that I get an at-a-glance picture as soon as I sign in.

| ID | Given | When | Then |
|---|---|---|---|
| AC-044 | I sign in successfully | the application loads | I land on the dashboard |
| AC-045 | I am on the dashboard | it renders | it shows current-month spending against each category budget, a list of my most recent transactions, and progress towards each savings goal |
| AC-046 | I view the dashboard on a mobile browser | the screen is narrow | the layout adapts responsively and remains usable without a native app |
| AC-047 | I have no transactions, budgets or goals yet | I view the dashboard | it shows empty-state guidance rather than errors or blank panels |
<!-- sdlc:auto:end epics -->
