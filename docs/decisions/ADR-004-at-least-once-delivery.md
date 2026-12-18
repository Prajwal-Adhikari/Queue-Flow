# ADR-004: Guarantee At-Least-Once Delivery

**Status:** Accepted  
**Date:** 2026-12-18  
**Project:** Distributed Job Queue

## Context

Distributed workers can crash, lose network connectivity, or become unavailable during execution.

The system must avoid silently losing accepted jobs.

Exactly-once execution across PostgreSQL, Redis, and arbitrary external services cannot generally be guaranteed.

## Decision

Adopt at-least-once message delivery.

Messages remain pending until acknowledged.

Workers acknowledge a message only after its execution outcome has been durably persisted in PostgreSQL.

Duplicate messages are expected and must be handled safely.

Job execution is protected through:

- Conditional PostgreSQL state transitions.
- Unique execution attempt identifiers.
- Execution leases.
- Attempt fencing.
- Idempotency keys where applicable.

External side effects should use provider-supported idempotency mechanisms or their own deduplication records.

## Alternatives Considered

| Alternative              | Reason not selected                                                      |
|--------------------------|--------------------------------------------------------------------------|
| At-most-once delivery    | Can lose jobs after failures.                                            |
| Exactly-once execution   | Cannot be guaranteed across arbitrary external side effects and independent systems. |

## Consequences

### Positive

- Jobs can recover from worker crashes.
- Message loss is reduced.
- Duplicate delivery becomes an explicit, testable condition.

### Negative

- Handlers must account for duplicate execution attempts.
- Some external side effects require additional deduplication.
- Recovery logic increases implementation complexity.
