# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Register a personal account with email and password | US-001 | 1 | POST /auth/register, api, db, users, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-002 | EPIC-001 | Sign in and sign out | US-002 | 1 | GET /me, POST /auth/login, POST /auth/logout, api, db, sessions, users, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-003 | EPIC-001 | Session and credential security outcomes | US-003 | 5 | POST /auth/login, POST /auth/logout, api, db, sessions, users | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-004 | EPIC-001 | Keep each account's financial data private | US-004 | 5 | api, budgets, categories, db, goals, payment_modes, sessions, transactions, users | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-005 | EPIC-002 | Add an expense transaction manually | US-005 | 2 | GET /transactions, POST /transactions, api, categories, db, payment_modes, transactions, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-006 | EPIC-002 | Add an income transaction manually | US-006 | 2 | POST /transactions, api, categories, db, transactions, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-007 | EPIC-002 | Edit a recorded transaction | US-007 | 2 | PUT /transactions/{id}, api, db, transactions, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-008 | EPIC-002 | Delete a recorded transaction | US-008 | 2 | DELETE /transactions/{id}, api, db, transactions, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-009 | EPIC-002 | Mark a transaction as recurring or one-time | US-009 | 2 | POST /transactions, PUT /transactions/{id}, api, db, transactions | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-010 | EPIC-003 | Start with pre-loaded default categories and payment modes | US-010 | 1 | api, categories, db, payment_modes | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-011 | EPIC-003 | Add and edit expense and income categories | US-011 | 1 | DELETE /categories/{id}, GET /categories, POST /categories, PUT /categories/{id}, api, categories, db, transactions, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-012 | EPIC-003 | Add and edit payment modes | US-012 | 1 | DELETE /payment-modes/{id}, GET /payment-modes, POST /payment-modes, PUT /payment-modes/{id}, api, db, payment_modes, transactions, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-013 | EPIC-004 | Set a monthly budget per category | US-013 | 3 | GET /budgets, PUT /budgets/{category_id}, api, budgets, categories, db, transactions, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-014 | EPIC-004 | See when a category budget threshold is crossed | US-014 | 3 | GET /budgets, GET /dashboard, api, budgets, transactions, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-015 | EPIC-004 | Set up a savings goal | US-015 | 3 | DELETE /goals/{id}, GET /goals, POST /goals, PUT /goals/{id}, api, db, goals, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-016 | EPIC-005 | Choose the single currency for the account | US-016 | 4 | PATCH /settings/currency, api, db, users, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-017 | EPIC-005 | Track account balance and cash flow | US-017 | 4 | GET /dashboard, GET /transactions, api, db, transactions, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-018 | EPIC-005 | See the dashboard as the landing view | US-018, US-018-T1, US-018-T2, US-018-T3, US-018-T4 | 4 | GET /dashboard, api, budgets, db, goals, transactions, web | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
<!-- sdlc:auto:end matrix -->
