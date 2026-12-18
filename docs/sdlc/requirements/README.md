# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECH-001 · approved · source: requirements:technology-stack

Product owner approved a fixed technology stack: FastAPI backend, AWS cloud, PostgreSQL database, React frontend. Design must use exactly these, no substitutions.

- Backend: FastAPI 0.115 -- clean fit for record-keeping CRUD plus scheduled jobs (statement parsing, recurring entries, budget-threshold checks/alerts); pairs with Python CSV/PDF libraries; light enough for a free single-user tool.
- Cloud: AWS -- runs the whole stack (web app, FastAPI service, managed PostgreSQL with encryption at rest, scheduled background jobs, object storage) in one place; small-instance/free-tier options keep cost minimal.
- Database: PostgreSQL 16 -- exact money handling and reliable sums for transactions/budgets/goals/categories; fast grouped queries by category, payment mode and time period; supports encryption at rest; comfortably holds thousands of rows per account.
- Frontend: React 19 -- handles the stateful, form-heavy dashboard, CSV import flow (column mapping, row review, duplicate flagging) and filtered reports as one responsive codebase for desktop and mobile browsers, matching the single-user, no-native-app scope.

### REQ-SERVICES-001 · approved · source: requirements:services

Three supporting services approved for runtime: transactional email, a background job queue, and object storage.

- Email: SendGrid (SaaS, env SENDGRID_API_KEY) -- delivers optional budget-threshold and goal alert emails; simple API key, free low-volume tier.
- Queue: Redis as a queue (container redis:7-alpine) -- runs recurring-transaction generation, budget-threshold checks, larger CSV imports and PDF exports off the request path.
- File storage: Amazon S3 (SaaS, env AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION, S3_BUCKET) -- durable storage for uploaded bank/card statement files and generated PDF/CSV exports.
API keys required: AWS_ACCESS_KEY_ID, AWS_REGION, AWS_SECRET_ACCESS_KEY, REDIS_URL, S3_BUCKET, SENDGRID_API_KEY (store as <aws-access-key-id>, <aws-secret-access-key>, <sendgrid-api-key> etc. -- never literal values).

### REQ-SCOPE-001 · approved · source: requirements:scope

Defines delivery scope: a lightweight, manual-entry personal finance tracker; explicitly excludes automatic live bank/card sync.

In scope: email/password registration and sign-in; manual expense/income entry (amount, category, payment mode, date, recurring flag); edit/delete transactions; editable categories and payment modes; account balance and cash-flow tracking; monthly per-category budgets; savings goals; dashboard (spending vs budget, recent transactions, goal progress); single user-chosen currency; pre-loaded default categories and payment modes; private per-account data.
Out of scope: automatic live bank/card account sync (e.g. Plaid connections) -- not to be designed or built in this version.
Delivery scope: lightweight. Requirements version 1, status approved.

### REQ-FEAT-SIGNIN-001 · approved · source: requirements:feature:Sign-in & accounts

Email/password registration and sign-in with sign-out, gating all financial data behind an active session.

- Register a personal account: create account with email + password meeting stated requirements; rejected with guidance if email already in use or email/password invalid; success takes user into the app.
- Sign in and sign out: sign in with email/password lands on dashboard; sign out ends access; after sign-out, must sign in again to reach any financial data.

**Related:** NFR-001, NFR-002, NFR-003, NFR-004

### REQ-FEAT-TRANSACTIONS-001 · approved · source: requirements:feature:Recording transactions

Manual recording, editing and deletion of expense and income transactions with amount, category, payment mode, date and a recurring/one-time flag.

- Add expense: positive amount, category, payment mode, date, recurring/one-time flag, stored in account currency; blocked with prompt if amount blank/non-numeric or a required field missing.
- Add income: same fields with an income category; appears in list marked as income; category choices match expense vs income type.
- Edit transaction: any field editable; invalid new values rejected, original values retained.
- Delete transaction: requires confirmation; cancelling leaves it in place; once deleted, removed from list and excluded from balances/dashboard.
- Mark recurring or one-time: flag stored and shown; in this version the flag is recorded only -- no automatic future-entry generation yet.

### REQ-FEAT-CATEGORIES-001 · approved · source: requirements:feature:Categories & payment modes

Accounts start with default categories and payment modes, both of which users can add to, rename and remove.

- Default categories/payment modes: new account has default expense/income categories and payment modes cash, card, bank transfer, UPI/wallet from creation.
- Manage categories: add, rename, remove expense/income categories; new ones available to matching transaction type; rename reflected everywhere incl. existing transactions; removing a used category warns the user and avoids leaving transactions uncategorized.
- Manage payment modes: add, rename, remove modes beyond defaults; new modes selectable; rename/removal reflected in selection list while keeping existing transactions consistent.

### REQ-FEAT-BUDGETS-GOALS-001 · approved · source: requirements:feature:Budgets & goals

Monthly per-category budgets with in-app threshold indication, and savings goals with editable targets and progress tracking.

- Set monthly category budgets: per expense category, applies every calendar month; current-month spend compared against it; blocked with guidance if amount blank, negative or non-numeric.
- Show budget threshold crossings: in-app indication when current-month category spend reaches or exceeds budget; in-app only in this version (no email alert yet).
- Set up savings goals: name + positive target amount; editable name/target; removable; changes reflected in goal progress; blocked with guidance if target blank, zero, negative or non-numeric.

### REQ-FEAT-DASHBOARD-001 · approved · source: requirements:feature:Dashboard & balances

Single-currency account settings, running balance/cash-flow tracking, and a responsive dashboard landing view.

- Choose account currency: single currency selection; all transaction amounts, budgets, goals and dashboard figures shown in it; no multi-currency entry or exchange-rate conversion.
- Track balance and cash flow: balance = total income minus total expenses, updates on add/edit/delete; current-month cash flow shows money in and money out separately.
- Dashboard landing view: shown after sign-in; current-month spending vs each category budget, recent transactions, savings-goal progress; adapts responsively on narrow screens.

**Related:** NFR-007, NFR-009

### NFR-001 · approved · source: requirements:NFR-001

Each account's financial data is private to its signed-in owner.

[privacy] All financial data belongs to one account and is visible only to the signed-in owner; a user sees only their own transactions, budgets, goals, categories, payment modes and settings; any request without a valid signed-in session returns no financial data.

### NFR-002 · approved · source: requirements:NFR-002

Passwords are never stored or kept as readable text.

[security] Account passwords are stored only as salted hashes; inspecting stored credential data never reveals a readable password.

### NFR-003 · approved · source: requirements:NFR-003

Idle sessions expire and sign-out invalidates sessions immediately.

[security] A session idle beyond its configured lifetime is rejected on the next identity-requiring action. Signing out invalidates the session so it cannot be reused afterwards, forcing a fresh sign-in.

### NFR-004 · approved · source: requirements:NFR-004

Sign-in failures show a generic message that does not reveal which field was wrong.

[security] When sign-in is refused due to wrong email or password, the user sees a single generic failure message, never indicating which field was incorrect.

### NFR-005 · approved · source: requirements:NFR-005

Financial data is encrypted both in transit and at rest.

[security] All financial data is protected with encryption while travelling between browser and service and while stored (e.g. PostgreSQL encryption at rest).

### NFR-006 · approved · source: requirements:NFR-006

The product is strictly single-user with no sharing or collaborative access.

[compliance] No option exists to invite, share with, or grant another person access to an account's data; no household or collaborative access of any kind.

### NFR-007 · approved · source: requirements:NFR-007

Delivered as a responsive web app usable on both desktop and mobile browsers, with no native app.

[compatibility] The application adapts its layout to narrow mobile screens and remains usable on both desktop and mobile browsers; there is no native mobile app.

### NFR-008 · approved · source: requirements:NFR-008

Sized for a single user with up to thousands of transactions per account.

[scalability] The application is sized for a single user holding up to thousands of transactions per account and should handle that volume comfortably. Target: single user, up to thousands of transactions.

### NFR-009 · approved · source: requirements:NFR-009

Dashboard shows helpful empty-state guidance instead of errors or blank panels when there is no data yet.

[usability] When a user has no transactions, budgets or goals yet, the dashboard shows empty-state guidance rather than errors or blank panels.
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
