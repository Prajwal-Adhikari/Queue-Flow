# ADR-007: Use Weighted Priority Scheduling

**Status:** Accepted  
**Date:** 2026-12-18  
**Project:** Distributed Job Queue

## Context

Jobs have different urgency levels.

The system must process high-priority work promptly without permanently starving lower-priority jobs.

## Decision

Implement three priority levels:

- High
- Normal
- Low

Use three Redis Streams:

- `jobs:high`
- `jobs:normal`
- `jobs:low`

Initially use weighted scheduling:

| Priority | Scheduling weight |
|----------|-------------------|
| High     | 5                 |
| Normal   | 3                 |
| Low      | 1                 |

Workers select work according to the configured scheduling policy.

Add priority aging so that jobs waiting for extended periods can receive increased scheduling preference.

The scheduling policy must be configurable and independently testable.

## Alternatives Considered

| Alternative          | Reason not selected                                      |
|----------------------|----------------------------------------------------------|
| Strict priority      | Can starve lower-priority jobs indefinitely.             |
| FIFO only            | Does not account for job urgency.                        |
| Single global stream | Makes priority-aware consumption less explicit.          |

## Consequences

### Positive

- Supports differentiated job urgency.
- Provides predictable initial scheduling behavior.
- Aging helps reduce starvation.

### Negative

- Scheduling logic is more complex than FIFO.
- Actual scheduling fairness depends on worker polling and concurrency.
- Weights and aging parameters require testing and tuning.
