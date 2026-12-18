# ADR-001: Use Redis Streams for Message Transport

**Status:** Accepted  
**Date:** 2026-12-18  
**Project:** Distributed Job Queue

## Context

The system requires asynchronous communication between job producers and distributed workers.

The message transport must support:

- Multiple independent consumers.
- Consumer groups.
- Message acknowledgement.
- Pending message inspection.
- Recovery of abandoned messages.
- Horizontal worker scaling.

## Decision

Use Redis Streams with Consumer Groups as the message transport.

Create three priority streams:

- `jobs:high`
- `jobs:normal`
- `jobs:low`

Use a consumer group named `workers` for each stream.

Workers consume messages using consumer-group operations and acknowledge successfully processed messages.

Use `XAUTOCLAIM` to recover messages that remain pending after a consumer becomes unavailable.

## Alternatives Considered

| Alternative          | Reason not selected                                                                 |
|----------------------|-------------------------------------------------------------------------------------|
| Redis Lists          | Insufficient native consumer-group and pending-message recovery capabilities.       |
| RabbitMQ             | More infrastructure than required for the initial project scope.                    |
| Kafka                | Better suited to durable, high-throughput event streaming than this initial job-dispatch use case. |
| PostgreSQL polling   | Adds database polling load and couples transport to persistence.                    |

## Consequences

### Positive

- Supports distributed consumers.
- Provides acknowledgement and pending-entry tracking.
- Supports abandoned-message recovery.
- Integrates with the existing Redis infrastructure.

### Negative

- Requires careful handling of duplicate delivery.
- Redis persistence and availability must be configured appropriately.
- Redis pending-message recovery does not replace application-level execution recovery.
