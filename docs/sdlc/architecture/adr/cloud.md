<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-18

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Google Cloud
- Azure

## Decision Outcome

Chosen option: AWS, because AWS runs the web app, the FastAPI service, managed PostgreSQL with encryption at rest, the Redis queue/worker and S3 object storage in one place, with small-instance and free-tier options that keep a free single-user tool cheap.

## Consequences

Managing several AWS services adds some operational surface, acceptable for keeping one encrypted, low-cost stack.
<!-- sdlc:auto:end adr -->