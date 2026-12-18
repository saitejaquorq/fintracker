# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

EPIC-001 Account Registration, Sign-in & Security + EPIC-002 Record and Manage Transactions

Capacity: 30 points · Committed: 27

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Register a personal account with email and password | 5 | backend-agent | — |
| US-002 | Story | Sign in and sign out | 5 | backend-agent | US-001 |
| US-010 | Story | Start with pre-loaded default categories and payment modes | 3 | backend-agent | US-001 |
| US-005 | Story | Add an expense transaction manually | 5 | backend-agent | US-010 |
| US-006 | Story | Add an income transaction manually | 3 | backend-agent | US-005 |
| US-007 | Story | Edit a recorded transaction | 3 | backend-agent | US-005 |
| US-008 | Story | Delete a recorded transaction | 3 | backend-agent | US-005 |

## Sprint 2: Sprint 2

EPIC-003 Manage Categories and Payment Modes + EPIC-004 Monthly Budgets and Savings Goals

Capacity: 30 points · Committed: 21

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-011 | Story | Add and edit expense and income categories | 5 | backend-agent | US-010, US-005 |
| US-013 | Story | Set a monthly budget per category | 5 | backend-agent | US-011, US-005 |
| US-012 | Story | Add and edit payment modes | 3 | backend-agent | US-010, US-005 |
| US-014 | Story | See when a category budget threshold is crossed | 3 | backend-agent | US-013 |
| US-015 | Story | Set up a savings goal | 5 | backend-agent | US-001 |

## Sprint 3: Sprint 3

EPIC-005 Balances, Cash Flow and Dashboard

Capacity: 30 points · Committed: 16

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-016 | Story | Choose the single currency for the account | 3 | backend-agent | US-001 |
| US-017 | Story | Track account balance and cash flow | 5 | backend-agent | US-005, US-006 |
| US-018 | Story | See the dashboard as the landing view | 8 | frontend-agent | US-014, US-015, US-017 |
| ↳ US-018-T1 | Task | Implement GET /dashboard aggregation endpoint | — | backend-agent | — |
| ↳ US-018-T2 | Task | Build dashboard landing screen | — | frontend-agent | — |
| ↳ US-018-T3 | Task | Implement responsive layout for narrow screens | — | frontend-agent | — |
| ↳ US-018-T4 | Task | Add empty-state views | — | frontend-agent | — |

## Sprint 4: Sprint 4

Non-functional requirements and validation

Capacity: 30 points · Committed: 6

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-004 | Story | Keep each account's financial data private | 3 | security-agent | US-002 |
| US-003 | Story | Session and credential security outcomes | 3 | security-agent | US-002 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
