# ADR-009: Use Docker Compose for Local Deployment

**Status:** Accepted  
**Date:** 2026-12-18  
**Project:** Distributed Job Queue

## Context

The system consists of multiple independently running components:

- API.
- Workers.
- Outbox Dispatcher.
- Lease Reaper.
- PostgreSQL.
- Redis.
- Dashboard.

Development and integration testing require a reproducible environment.

## Decision

Use Docker Compose for local development and integration deployment.

Define separate services for:

- PostgreSQL.
- Redis.
- API.
- Worker.
- Outbox Dispatcher.
- Lease Reaper.
- Dashboard.

Use environment variables for service configuration.

Use persistent volumes for PostgreSQL and Redis data where appropriate.

Support worker horizontal scaling through Compose service scaling.

## Alternatives Considered

| Alternative                 | Reason not selected                                      |
|-----------------------------|----------------------------------------------------------|
| Manual local processes      | Less reproducible and harder to onboard.                 |
| Kubernetes                  | Unnecessary operational complexity for the initial project. |
| Single monolithic container | Reduces service isolation and makes independent scaling difficult. |

## Consequences

### Positive

- Reproducible local environment.
- Clear service boundaries.
- Easier integration and failure testing.
- Supports multiple worker instances.

### Negative

- Requires container configuration and health checks.
- Local Compose is not a substitute for production orchestration.
- Service dependencies and startup ordering must be handled correctly.
