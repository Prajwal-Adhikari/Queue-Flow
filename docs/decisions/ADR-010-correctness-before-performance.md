# ADR-010: Prioritize Correctness Before Throughput Optimization

**Status:** Accepted  
**Date:** 2026-12-18  
**Project:** Distributed Job Queue

## Context

Distributed job execution introduces failure modes involving:

- Duplicate delivery.
- Concurrent workers.
- Worker crashes.
- Lease expiration.
- Database outages.
- Redis outages.
- Retry storms.
- Stale execution attempts.

Optimizing throughput before establishing correctness can make these failure modes difficult to detect and reproduce.

## Decision

Prioritize correctness, durability, and recoverability before performance optimization.

Implementation order:

1. Define domain invariants.
2. Implement durable state transitions.
3. Implement transactional outbox.
4. Implement duplicate-safe message processing.
5. Implement worker execution and acknowledgement ordering.
6. Implement leases and recovery.
7. Add failure-injection tests.
8. Measure throughput and latency.
9. Optimize identified bottlenecks.

Performance claims must be supported by reproducible benchmarks.

## Alternatives Considered

| Alternative                      | Reason not selected                                      |
|----------------------------------|----------------------------------------------------------|
| Optimize throughput first        | Risks optimizing an incorrect execution model.           |
| Add infrastructure prematurely   | Increases complexity before bottlenecks are known.       |
| Rely only on happy-path tests    | Does not validate distributed failure behavior.          |

## Consequences

### Positive

- More reliable system behavior.
- Clearer correctness guarantees.
- Easier diagnosis of concurrency bugs.
- Performance decisions are based on measurements.

### Negative

- Initial development may appear slower.
- Failure testing requires additional implementation effort.
- Some optimizations will be deferred.
