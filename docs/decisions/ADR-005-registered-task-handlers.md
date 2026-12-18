# ADR-005: Use Registered Task Handlers

**Status:** Accepted  
**Date:** 2026-12-18  
**Project:** Distributed Job Queue

## Context

The queue must support multiple job types without coupling the worker execution engine to individual task implementations.

New job types should be added without rewriting the core worker.

## Decision

Implement a registered task-handler architecture.

Define a common asynchronous handler interface:

```rust
#[async_trait]
pub trait JobHandler: Send + Sync {
    async fn handle(
        &self,
        context: JobContext,
        payload: serde_json::Value,
    ) -> Result<serde_json::Value, JobError>;
}
```

The task registry maps task-type identifiers to handler implementations.

Initial task types:

- `email.send`
- `image.process`
- `report.generate`

The worker resolves a job's task type through the registry before execution.

CPU-intensive operations must use `spawn_blocking` or a bounded CPU execution pool rather than blocking Tokio runtime threads.

## Alternatives Considered

| Alternative                    | Reason not selected                                      |
|--------------------------------|----------------------------------------------------------|
| Large match statement          | Couples the execution engine to every task type.         |
| Dynamic plugin loading         | Unnecessary complexity for the initial implementation.   |
| Separate service per task type | Increases deployment and operational overhead.           |

## Consequences

### Positive

- Extensible task architecture.
- Clear separation between execution infrastructure and business logic.
- Easier unit testing of individual handlers.

### Negative

- Requires handler registration and validation.
- Task payload schemas need explicit versioning or compatibility rules.
