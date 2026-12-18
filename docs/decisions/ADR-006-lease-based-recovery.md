# ADR-006: Use Lease-Based Worker Recovery

**Status:** Accepted  
**Date:** 2026-12-18  
**Project:** Distributed Job Queue

## Context

A worker may crash after claiming a job but before persisting its final result.

Redis pending-message recovery alone is insufficient because it does not establish whether the PostgreSQL execution is still valid.

The system needs a mechanism to identify abandoned executions and prevent stale workers from overwriting newer results.

## Decision

Use PostgreSQL execution leases.

When a worker claims a job:

- Create a unique attempt identifier.
- Transition the job to `running` conditionally.
- Set the lease expiration timestamp.
- Periodically renew the lease while execution remains active.
- Persist the result only if the attempt is still valid.

A dedicated Lease Reaper scans for expired execution leases and recovers abandoned jobs.

> **Note:** The Reaper is a later reliability-design addition, not a component of the original baseline architecture.

Use attempt fencing so that an expired or stale worker cannot overwrite the outcome of a newer attempt.

Redis `XAUTOCLAIM` and PostgreSQL lease recovery solve different problems:

- `XAUTOCLAIM`: recovers abandoned Redis pending messages.
- Lease Reaper: recovers abandoned PostgreSQL job executions.

## Alternatives Considered

| Alternative                         | Reason not selected                                                      |
|-------------------------------------|--------------------------------------------------------------------------|
| Redis pending-entry recovery alone  | Does not establish authoritative execution ownership in PostgreSQL.      |
| Worker-side lease scanning only     | Couples recovery responsibility to worker availability and deployment.   |
| No lease mechanism                  | Risks jobs remaining indefinitely in `running`.                          |

## Consequences

### Positive

- Abandoned executions can be recovered.
- Stale attempts can be fenced out.
- Execution ownership becomes explicit.

### Negative

- Requires heartbeat and lease-renewal logic.
- Requires a separate recovery process.
- Clock handling and lease-expiration boundaries must be carefully designed.
