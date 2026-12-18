<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-18

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django REST Framework
- Flask

## Decision Outcome

Chosen option: FastAPI 0.115, because FastAPI 0.115 fits the straightforward record-keeping CRUD plus validation, computes balances/cash-flow and budget thresholds with grouped PostgreSQL queries, and pairs with the Redis worker for the deferred scheduled jobs and exports.

## Consequences

Background scheduling and exports require the separate Redis-backed worker rather than in-process threads, which is why the queue is provisioned.
<!-- sdlc:auto:end adr -->