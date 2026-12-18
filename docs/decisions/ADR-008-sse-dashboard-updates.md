# ADR-008: Use Server-Sent Events for Dashboard Updates

**Status:** Accepted  
**Date:** 2026-12-18  
**Project:** Distributed Job Queue

## Context

The dashboard needs near-real-time visibility into:

- Job lifecycle changes.
- Queue statistics.
- Worker status.
- Job failures.
- Execution progress.

The browser primarily receives updates rather than sending continuous bidirectional messages.

## Decision

Use Server-Sent Events (SSE) for live dashboard updates.

Expose an SSE endpoint:

```
GET /api/v1/events
```

Use REST endpoints for initial snapshots and historical queries.

The dashboard:

1. Fetches an initial REST snapshot.
2. Opens an SSE connection.
3. Applies incoming events.
4. Reconnects automatically after disconnection.
5. Reconciles its state periodically using REST.

SSE events should include stable event identifiers to support replay where retained event history permits it.

## Alternatives Considered

| Alternative    | Reason not selected                                      |
|----------------|----------------------------------------------------------|
| WebSockets     | Bidirectional communication is unnecessary for the initial dashboard. |
| Short polling  | Adds repeated requests and increases update latency.     |
| Long polling   | More complicated than SSE for this one-way event flow.   |

## Consequences

### Positive

- Simple HTTP-based streaming.
- Automatic browser reconnection support.
- Clear separation between snapshots and live updates.

### Negative

- SSE is one-directional.
- Event replay requires explicit server-side implementation.
- Proxy and connection timeout settings must be configured.
