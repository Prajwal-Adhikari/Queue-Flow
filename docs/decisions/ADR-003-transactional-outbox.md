# ADR-003: Use the Transactional Outbox Pattern

**Status:** Accepted  
**Date:** 2026-12-18  
**Project:** Distributed Job Queue

## Context

Job submission requires two operations:

1. Persist a job in PostgreSQL.
2. Publish a corresponding message to Redis.

These operations cannot be committed atomically using a normal PostgreSQL transaction and Redis command.

A failure between the two operations could produce an accepted job that is never dispatched, or a message referencing a job that was not committed.

## Decision

Implement the Transactional Outbox Pattern.

When a job is submitted, create the job record and its corresponding outbox event within the same PostgreSQL transaction.

The Outbox Dispatcher:

- Queries unpublished outbox events.
- Publishes messages to the appropriate Redis priority stream.
- Marks successfully published events as dispatched.
- Retries publication after failures.

### Transaction Boundary

```sql
BEGIN TRANSACTION
  INSERT INTO jobs (...);
  INSERT INTO outbox_events (...);
COMMIT
```

Redis publication happens after the transaction commits.

## Alternatives Considered

| Alternative                   | Reason not selected                                      |
|-------------------------------|----------------------------------------------------------|
| Direct Redis publication      | Creates a database/message consistency gap.              |
| Distributed transaction       | Adds unnecessary coordination complexity.                |
| Periodic full job-table polling | Less explicit and potentially more expensive than an outbox. |

## Consequences

### Positive

- Job creation and dispatch intent are committed atomically.
- Redis outages do not lose accepted jobs.
- Dispatcher failures can be recovered.

### Negative

- Requires an additional dispatcher process.
- Outbox events need cleanup or archival policies.
- Publication can occur more than once.
- The dispatcher must therefore tolerate duplicate publication.
