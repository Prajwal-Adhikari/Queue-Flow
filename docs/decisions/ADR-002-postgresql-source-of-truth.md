# ADR-002: Use PostgreSQL as the Source of Truth

**Status:** Accepted  
**Date:** 2026-12-18  
**Project:** Distributed Job Queue

## Context

The system must maintain durable job state independently of message delivery.

Redis is responsible for transporting work, but message brokers should not be the canonical source of application state.

## Decision

Use PostgreSQL as the authoritative persistence layer.

PostgreSQL stores:

- Job records.
- Job execution attempts.
- Job lifecycle state.
- Retry information.
- Execution leases.
- Outbox events.
- Job event history.

Redis contains messages referencing jobs stored in PostgreSQL.

The job lifecycle is:

`pending → running → completed`

Failure paths:

- `running → pending` for retryable failures.
- `running → failed` for permanent failures.
- `running → dead` when retry limits are exhausted.

## Alternatives Considered

| Alternative              | Reason not selected                                                      |
|--------------------------|--------------------------------------------------------------------------|
| Redis as primary storage | Does not provide the required relational transaction and query model.    |
| MongoDB                  | Relational constraints and transactional workflows are central to this design. |
| Kafka as event store     | Introduces unnecessary complexity for the initial persistence model.     |

## Consequences

### Positive

- Durable and queryable job state.
- Strong transactional guarantees.
- Clear separation between persistence and transport.
- Supports dashboard queries and execution history.

### Negative

- Requires database connection management.
- Database writes become part of the worker execution path.
- Database availability affects job lifecycle transitions.
