<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-18

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- SQLite

## Decision Outcome

Chosen option: PostgreSQL 16, because PostgreSQL 16 holds transactions, budgets, goals and categories as structured records with exact numeric money handling and fast grouped reporting by category, payment mode and month, and supports encryption at rest for financial data (NFR-005).

## Consequences

A managed instance is more setup than a file database, but gives durability, encryption and exact sums the tool requires.
<!-- sdlc:auto:end adr -->