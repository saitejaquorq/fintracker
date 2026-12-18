<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-18

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Svelte

## Decision Outcome

Chosen option: React 19, because React 19 builds the stateful, form-heavy transaction entry, budget/goal forms and the data-dense dashboard as one responsive codebase that adapts to desktop and mobile browsers. It stores the opaque session token and sends it as a Bearer header since the SPA and API are on different origins.

## Consequences

A SPA needs an explicit token-handling and auth-guard layer rather than relying on browser cookies; this is the intended model here.
<!-- sdlc:auto:end adr -->