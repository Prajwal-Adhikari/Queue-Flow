# Distributed Job Queue — Architecture Specification

**Version:** 0.1.0  
**Status:** Initial architecture baseline  
**Last Updated:** December 18, 2026

---

## 1. System Overview

### 1.1 Purpose

The Distributed Job Queue is a distributed background job processing system built with Rust.

It accepts asynchronous jobs through an HTTP API, persists them in PostgreSQL, distributes execution messages through Redis Streams, and processes jobs using independently scalable worker processes.

A web dashboard provides visibility into job execution, queue health, worker activity, and failures.

### 1.2 Objectives

The system aims to provide:

- Durable job submission.
- Distributed job execution.
- Multiple concurrent workers.
- Priority-based scheduling.
- At-least-once delivery.
- Automatic retries with exponential backoff and jitter.
- Dead-letter handling.
- Worker failure detection and recovery.
- Execution leases and fencing.
- Idempotent job submission.
- Real-time operational monitoring.
- Horizontal worker scaling.

### 1.3 Initial Constraints

| Attribute | Decision |
|---|---|
| Language | Rust 2021 |
| Runtime | Tokio |
| HTTP framework | Axum |
| Database | PostgreSQL |
| Database access | SQLx |
| Message transport | Redis Streams |
| Dashboard | Next.js, TypeScript |
| Styling | Tailwind CSS |
| Visualization | Recharts |
| Live updates | Server-Sent Events |
| Deployment | Docker Compose |
| Initial worker scale | 1–10 workers |
| Delivery guarantee | At-least-once |

---

## 2. Requirements

### 2.1 Functional Requirements

The system must support:

1. Job submission through an HTTP API.
2. Task type validation.
3. Job priority assignment.
4. Delayed job execution.
5. Multiple registered task handlers.
6. Concurrent job execution.
7. Job status tracking.
8. Execution attempt history.
9. Automatic retry scheduling.
10. Dead-letter transitions.
11. Worker registration and heartbeat.
12. Recovery from worker crashes.
13. Queue and worker statistics.
14. Real-time dashboard updates.

### 2.2 Non-Functional Requirements

- Durability: accepted jobs must survive application restarts.
- Reliability: transient failures must not silently lose jobs.
- Scalability: workers must be independently scalable.
- Consistency: job lifecycle transitions must be persisted atomically.
- Observability: execution and infrastructure failures must be inspectable.
- Maintainability: responsibilities must be separated into Rust crates.
- Testability: failure scenarios must be reproducible.

---

## 3. High-Level Architecture

### 3.1 Component Diagram

```mermaid
flowchart TB
    Client[API Client]
    Dashboard[Next.js Dashboard]

    subgraph Application
        API[Axum API]
        Dispatcher[Outbox Dispatcher]
        Reaper[Lease Reaper]
        Worker1[Worker 1]
        Worker2[Worker 2]
        WorkerN[Worker N]
    end

    subgraph Infrastructure
        DB[(PostgreSQL)]
        Redis[(Redis Streams)]
    end

    Client --> API
    Dashboard --> API

    API --> DB
    API --> Redis

    DB --> Dispatcher
    Dispatcher --> Redis

    Redis --> Worker1
    Redis --> Worker2
    Redis --> WorkerN

    Worker1 --> DB
    Worker2 --> DB
    WorkerN --> DB

    Reaper --> DB

    API -. SSE .-> Dashboard
```

The API does not publish job messages directly as the authoritative submission mechanism. Job creation and outbox insertion happen in one PostgreSQL transaction. The dispatcher subsequently publishes committed outbox events to Redis.

### 3.2 Architectural Principles

**PostgreSQL is the source of truth.**

Redis is a transport mechanism. Its stream entries and consumer-group state must not be treated as the canonical job lifecycle.

**Durable submission precedes publication.**

A job is accepted only after its database transaction commits.

**Workers coordinate through durable state.**

Redis delivers messages, while PostgreSQL determines which worker owns the current execution attempt.

**Duplicates are expected.**

The architecture assumes duplicate message delivery and potentially repeated execution attempts.

---

## 4. Component Responsibilities

### 4.1 API Service

Technology: Axum + Tokio.

Responsibilities:

- Accept job submissions.
- Validate task types and payloads.
- Validate priority and retry settings.
- Support idempotency keys.
- Persist jobs and outbox events.
- Expose job retrieval and listing.
- Expose attempt history.
- Expose queue statistics.
- Expose worker status.
- Stream dashboard updates through SSE.

### 4.2 Outbox Dispatcher

Responsibilities:

- Poll unpublished outbox events.
- Claim events for publication.
- Publish messages to Redis Streams.
- Record successful publication.
- Retry failed publication attempts.
- Recover after Redis outages.

The dispatcher must tolerate crashes after publishing but before recording publication success.

This can produce duplicate stream entries, which workers must handle safely.

### 4.3 Worker Service

Responsibilities:

- Join Redis consumer groups.
- Consume job messages.
- Decode messages.
- Attempt conditional database claims.
- Resolve registered handlers.
- Execute jobs.
- Renew execution leases.
- Persist execution outcomes.
- Acknowledge Redis messages after durable outcome processing.

Workers must support bounded concurrency and graceful shutdown.

### 4.4 Lease Reaper

Responsibilities:

- Find expired execution leases.
- Determine whether the previous attempt is still valid.
- Recover abandoned jobs.
- Schedule eligible retries.
- Move exhausted jobs to the dead state.
- Persist recovery events.

The reaper must use conditional database transitions to avoid racing with active workers.

### 4.5 Dashboard

Technology: Next.js + TypeScript.

Responsibilities:

- Display queue overview.
- Show job counts by status.
- Visualize priority queues.
- Monitor worker activity.
- Display recent jobs.
- Display execution history.
- Display failures and dead jobs.
- Receive live updates through SSE.

---

## 5. Job Lifecycle

### 5.1 Job States

The initial lifecycle has five states:

| State | Meaning |
|---|---|
| `pending` | Waiting for execution or retry |
| `running` | Currently owned by a valid execution attempt |
| `completed` | Successfully executed |
| `failed` | Permanently failed |
| `dead` | Retryable execution exhausted its retry allowance |

`completed`, `failed`, and `dead` are terminal states.

### 5.2 State Transitions

```mermaid
stateDiagram-v2
    [*] --> pending

    pending --> running: Worker claims job

    running --> completed: Successful execution
    running --> pending: Retry scheduled
    running --> failed: Permanent failure
    running --> dead: Retry limit exhausted

    pending --> running: Retry execution

    completed --> [*]
    failed --> [*]
    dead --> [*]
```

### 5.3 Transition Rules

- A worker must claim a pending job conditionally.
- A running job must have a valid execution attempt.
- A successful handler result transitions the job to completed.
- A retryable failure transitions the job back to pending when retries remain.
- A non-retryable failure transitions the job to failed.
- An exhausted retryable job transitions to dead.
- Terminal jobs must not be silently re-executed.

Every transition must be persisted in PostgreSQL.

---

## 6. Database Architecture

PostgreSQL owns durable application state.

### 6.1 Initial Tables

#### `jobs`

Stores the canonical job record.

Proposed fields:

- `id`
- `task_type`
- `payload`
- `priority`
- `status`
- `attempts`
- `max_retries`
- `run_at`
- `current_attempt_id`
- `lease_expires_at`
- `result`
- `last_error`
- `created_at`
- `updated_at`
- `completed_at`

#### `job_attempts`

Stores individual execution attempts.

Proposed fields:

- `id`
- `job_id`
- `worker_id`
- `attempt_number`
- `status`
- `started_at`
- `finished_at`
- `error`
- `result`

#### `outbox_events`

Stores events awaiting publication.

Proposed fields:

- `id`
- `aggregate_id`
- `event_type`
- `payload`
- `created_at`
- `published_at`
- `publish_attempts`
- `locked_until`

#### `job_events`

Stores durable job lifecycle events for auditability and dashboard reconciliation.

Proposed fields:

- `id`
- `job_id`
- `event_type`
- `payload`
- `created_at`

### 6.2 Transactional Requirements

Job submission must atomically create:

1. A job record.
2. An outbox event.

The two operations must commit or roll back together.

Worker completion must atomically persist:

1. The final job state.
2. The attempt outcome.
3. The corresponding job event.

Retry scheduling and its next outbox event must also be committed atomically.

### 6.3 Indexing

Initial indexing considerations:

- Jobs by status and run time.
- Jobs by priority and run time.
- Attempts by job ID.
- Outbox events by publication status and creation time.
- Expired leases by lease expiration.
- Job events by job ID and creation time.

Indexes and constraints will be finalized in M1.

---

## 7. Redis Streams Architecture

Redis Streams provides distributed message transport.

### 7.1 Stream Naming

Three initial streams:

| Priority | Stream |
|---|---|
| High | `jobs:high` |
| Normal | `jobs:normal` |
| Low | `jobs:low` |

Consumer group:

`workers`

Each worker has a unique consumer identity.

### 7.2 Message Structure

A stream message should contain:

- `event_id`
- `job_id`
- `task_type`
- `priority`
- `created_at`

The message is a notification to process a job. PostgreSQL remains authoritative for its current state and payload.

### 7.3 Consumer Groups

Consumer groups distribute messages among workers.

Workers must:

- Read new messages.
- Inspect pending entries.
- Acknowledge processed messages.
- Recover abandoned pending entries.
- Handle duplicate messages safely.

`XAUTOCLAIM` can recover abandoned Redis pending entries.

This does not replace PostgreSQL execution lease recovery.

### 7.4 Priority Scheduling

Initial scheduling uses weighted priority:

- High: 5
- Normal: 3
- Low: 1

The worker polling strategy must prevent low-priority starvation.

Aging or another fairness mechanism may be introduced after initial validation.

---

## 8. Worker Execution Model

### 8.1 Registered Task Handlers

Workers execute registered task handlers rather than arbitrary code supplied by job messages.

Conceptual interface:

```rust
#[async_trait]
pub trait JobHandler: Send + Sync {
    async fn execute(
        &self,
        context: JobContext,
        payload: serde_json::Value,
    ) -> Result<serde_json::Value, JobError>;
}
```

The actual interface will be finalized in M4.

### 8.2 Initial Task Types

| Task Type | Purpose |
|---|---|
| `email.send` | Send an email |
| `image.process` | Process an image |
| `report.generate` | Generate a report |

CPU-intensive work must use an appropriately bounded blocking or CPU execution pool rather than blocking Tokio runtime threads.

### 8.3 Execution Sequence

1. Worker receives a Redis message.
2. Worker decodes the message.
3. Worker attempts a conditional PostgreSQL claim.
4. PostgreSQL assigns a unique execution attempt.
5. Worker resolves the registered handler.
6. Worker executes the handler.
7. Worker persists the outcome.
8. Worker acknowledges the Redis message.

If a worker cannot claim a job because it is already terminal or currently owned by another valid attempt, it must not execute that job.

---

## 9. Reliability and Recovery

### 9.1 Delivery Semantics

The system provides at-least-once delivery.

Duplicate messages and repeated execution attempts are possible.

Exactly-once external side effects are not guaranteed.

Handlers must use idempotency wherever possible. External systems should receive idempotency keys when they support them.

### 9.2 Retry Policy

Retryable failures use exponential backoff with jitter.

Conceptual delay:

`delay = min(max_delay, base_delay × 2^attempt) + jitter`

The exact retry limits and jitter distribution will be configured and tested in M5.

### 9.3 Execution Leases

A worker receives a time-limited execution lease when it successfully claims a job.

The worker periodically renews the lease.

If the worker stops renewing it, the lease eventually expires.

### 9.4 Fencing

Every execution attempt has a unique identity.

Database updates must verify that the attempt is still the current valid attempt.

A stale worker must not overwrite the outcome of a newer execution attempt.

### 9.5 Failure Recovery

Two separate recovery mechanisms exist:

**Redis pending-entry recovery**

Recovers messages abandoned in Redis consumer groups.

**PostgreSQL lease recovery**

Recovers jobs whose execution leases expired.

These solve different failure conditions and must be implemented independently.

### 9.6 Graceful Shutdown

Workers should:

- Stop accepting new work.
- Allow active work to finish within a configured shutdown grace period.
- Persist outcomes for completed work.
- Leave unfinished work recoverable through lease expiration.
- Avoid acknowledging messages before durable outcome persistence.

---

## 10. HTTP API

Initial API endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/jobs` | Submit a job |
| GET | `/api/v1/jobs` | List jobs |
| GET | `/api/v1/jobs/:id` | Retrieve a job |
| GET | `/api/v1/jobs/:id/attempts` | Retrieve attempts |
| GET | `/api/v1/queues` | Queue statistics |
| GET | `/api/v1/workers` | Worker status |
| GET | `/api/v1/metrics` | Application metrics |
| GET | `/api/v1/events` | SSE event stream |
| GET | `/health` | Health check |

Job submission returns HTTP `202 Accepted` after the durable submission transaction commits.

Unknown task types must be rejected before acceptance.

Idempotency keys prevent accidental duplicate submission when clients retry requests.

---

## 11. Observability

### 11.1 Structured Logging

Use the Rust `tracing` ecosystem.

Logs should contain relevant contextual identifiers:

- `job_id`
- `attempt_id`
- `worker_id`
- `task_type`
- `event_type`

Secrets and sensitive payload fields must not be logged.

### 11.2 Initial Metrics

| Metric | Type |
|---|---|
| `jobs_enqueued_total` | Counter |
| `jobs_completed_total` | Counter |
| `jobs_failed_total` | Counter |
| `jobs_dead_total` | Counter |
| `jobs_pending` | Gauge |
| `jobs_running` | Gauge |
| `job_execution_duration_seconds` | Histogram |
| `job_retry_total` | Counter |
| `worker_active_count` | Gauge |
| `worker_heartbeat_timestamp` | Gauge |

Metric names and labels will be refined during M7.

### 11.3 Dashboard Updates

The dashboard initially loads a REST snapshot and then subscribes to SSE.

It must support reconnection and reconciliation to recover from missed events.

PostgreSQL remains authoritative if the dashboard misses an SSE event.

---

## 12. Dashboard Architecture

The dashboard contains:

1. Overview metrics.
2. Priority queue visualization.
3. Worker monitor.
4. Recent jobs table.
5. Job detail page.
6. Failure monitor.
7. Filtering and pagination.

The dashboard communicates with the Axum API.

It must not access PostgreSQL or Redis directly.

---

## 13. Deployment Architecture

Docker Compose initially manages:

| Service | Responsibility |
|---|---|
| `api` | HTTP API |
| `dispatcher` | Outbox publication |
| `worker` | Job execution |
| `reaper` | Lease recovery |
| `postgres` | Durable database |
| `redis` | Stream transport |
| `dashboard` | Web interface |

Workers must be horizontally scalable.

The dispatcher and reaper run as independent logical services to isolate their responsibilities and failure modes.

The initial deployment uses a single PostgreSQL instance and Redis instance.

Production high availability is outside the initial implementation scope.

---

## 14. Security Considerations

- Never commit secrets.
- Use environment-based configuration.
- Validate all incoming job payloads.
- Restrict task types to registered handlers.
- Avoid arbitrary code execution from submitted payloads.
- Apply request size limits.
- Avoid logging sensitive payload content.
- Restrict database permissions where practical.
- Use authenticated and authorized API access before production deployment.
- Protect dashboard and operational endpoints.

---

## 15. Architectural Invariants

The following properties must remain true throughout implementation.

| ID | Invariant |
|---|---|
| INV-01 | Every accepted job has a durable PostgreSQL record. |
| INV-02 | Job creation and outbox creation are atomic. |
| INV-03 | At most one current valid execution attempt owns a job. |
| INV-04 | Redis acknowledgement occurs only after durable outcome handling or safe determination that execution is unnecessary. |
| INV-05 | Expired execution leases are recoverable. |
| INV-06 | Stale attempts cannot overwrite current job state. |
| INV-07 | Retry counts are bounded. |
| INV-08 | Duplicate message delivery is safe. |
| INV-09 | Terminal jobs are not silently re-executed. |
| INV-10 | PostgreSQL determines canonical job status. |

---

## 16. Explicit Initial Scope Boundaries

The first release does not attempt to implement:

- Multi-region deployment.
- Cross-region replication.
- Exactly-once external side effects.
- Arbitrary user-defined executable code.
- Kubernetes orchestration.
- Multi-tenant billing.
- Advanced workflow DAG execution.
- Job cancellation.

These may be considered after the initial system is reliable and measurable.

---

## 17. Implementation Roadmap

Implementation follows the project milestones:

| Milestone | Focus |
|---|---|
| M0 | Foundation |
| M1 | Domain model and PostgreSQL |
| M2 | Redis transport |
| M3 | Transactional outbox |
| M4 | Worker execution engine |
| M5 | Reliability and recovery |
| M6 | HTTP API |
| M7 | Observability |
| M8 | Dashboard |
| M9 | Containerization and integration |
| M10 | Validation and portfolio release |

The implementation must preserve the architectural invariants defined in this document.

---

