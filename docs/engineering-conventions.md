# Engineering Conventions

**Project:** Distributed Job Queue  
**Status:** Active  
**Date:** 2026-12-18

## 1. General Principles

1. Prefer correctness and explicit behavior over clever abstractions.
2. Keep modules focused on a single responsibility.
3. Avoid premature optimization.
4. Make failure conditions explicit.
5. Prefer compile-time guarantees over runtime checks where practical.
6. Document architectural decisions and non-obvious behavior.
7. Keep implementation aligned with `docs/architecture.md` and accepted ADRs.

## 2. Rust Standards

### 2.1 Formatting

Use Rust's standard formatter.

```bash
cargo fmt --all
cargo fmt --all -- --check
```

Do not manually override standard formatting without a documented reason.

### 2.2 Linting

Clippy warnings must be resolved before merging.

```bash
cargo clippy --workspace --all-targets -- -D warnings
```

Avoid suppressing lints globally.

If a lint must be suppressed, provide a short explanation.

### 2.3 Language and Toolchain

- Edition: Rust 2021.
- Toolchain: pinned through `rust-toolchain.toml`.
- Use stable Rust.
- Avoid nightly-only features unless explicitly approved.

### 2.4 Naming

Follow Rust naming conventions:

| Element | Convention | Example |
|---|---|---|
| Modules | snake_case | `job_repository` |
| Functions | snake_case | `claim_job` |
| Variables | snake_case | `attempt_id` |
| Types | PascalCase | `JobAttempt` |
| Traits | PascalCase | `JobHandler` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_RETRIES` |
| Enum variants | PascalCase | `Running` |

Use descriptive names. Avoid unexplained abbreviations.

## 3. Workspace and Module Organization

The workspace contains five primary crates:

| Crate | Responsibility |
|---|---|
| `common` | Shared domain types, configuration, and error definitions |
| `storage` | PostgreSQL access, repositories, and migrations |
| `queue` | Redis Streams transport and message handling |
| `api` | HTTP endpoints and application state |
| `worker` | Job execution and handler orchestration |

### Rules

1. Avoid circular crate dependencies.
2. Keep domain types independent of infrastructure implementations where practical.
3. Do not place database queries inside HTTP handlers.
4. Do not place Redis commands inside business handlers.
5. Keep application orchestration separate from infrastructure adapters.
6. Expose only the necessary public interfaces.

## 4. Error Handling

Use explicit error types.

- Use `thiserror` for application and domain error definitions.
- Use `anyhow` at application boundaries when contextual error propagation is useful.
- Do not silently discard errors.
- Avoid unnecessary `unwrap()` and `expect()` in production paths.
- Add context when propagating infrastructure errors.
- Distinguish retryable errors from permanent failures.

Example:

```rust
#[derive(Debug, thiserror::Error)]
pub enum JobError {
    #[error("invalid job payload: {0}")]
    InvalidPayload(String),

    #[error("temporary execution failure: {0}")]
    Retryable(String),

    #[error("permanent execution failure: {0}")]
    Permanent(String),
}
```

Error classification must be explicit. Do not infer retryability solely from an error's display string.

## 5. Async and Concurrency

### 5.1 Tokio

- Use Tokio for asynchronous runtime operations.
- Avoid blocking the async runtime.
- Use `spawn_blocking` or a bounded CPU pool for CPU-intensive work.
- Do not create unbounded task spawning.
- Bound worker concurrency through explicit configuration.

### 5.2 Shared State

- Use `Arc` for shared ownership where required.
- Use Tokio synchronization primitives for asynchronous coordination.
- Keep critical sections short.
- Never hold a synchronous mutex guard across an `.await` point.
- Avoid unnecessary shared mutable state.

### 5.3 Cancellation and Shutdown

- Handle shutdown signals explicitly.
- Stop accepting new work during graceful shutdown.
- Allow active jobs a bounded opportunity to finish or safely release execution ownership.
- Do not acknowledge unfinished jobs as successfully completed.

## 6. Database Conventions

### 6.1 PostgreSQL

PostgreSQL is the authoritative source of job state.

- Use SQLx for database access.
- Use migrations for schema changes.
- Use transactions for operations requiring atomicity.
- Use parameterized queries.
- Avoid constructing SQL through string interpolation.
- Define database constraints for important invariants.
- Add indexes based on actual query patterns.

### 6.2 Repository Pattern

Database operations belong in repository modules.

Repositories should:
- Encapsulate SQL queries.
- Return domain-relevant results.
- Propagate database errors.
- Avoid embedding HTTP-specific behavior.

### 6.3 State Transitions

Job state changes must be conditional.

Never assume that a previously read job state remains unchanged.

Use database-level conditions to prevent invalid concurrent transitions.

### 6.4 Migrations

- Give migrations sequential and descriptive names.
- Do not modify an already-applied migration.
- Create a new migration for schema changes.
- Test migrations against a clean database.
- Document destructive migrations.

## 7. Redis Conventions

Redis is the message transport, not the source of truth.

Use the following stream names:

```text
jobs:high
jobs:normal
jobs:low
```

Consumer group:

```text
workers
```

Rules:

1. Use structured message payloads.
2. Include the job identifier in every job message.
3. Make consumers tolerant of duplicate messages.
4. Acknowledge messages only after the required durable outcome is established.
5. Handle pending messages and abandoned consumers.
6. Do not treat successful Redis publication as proof of successful job execution.
7. Avoid trimming messages that may still be required for recovery.

## 8. Observability

Use `tracing` for structured application logging.

### Logging rules

- Include job identifiers in job-related logs.
- Include attempt identifiers when execution attempts are involved.
- Include worker identifiers in worker logs.
- Use appropriate log levels.
- Avoid logging secrets, credentials, or sensitive payload contents.

### Log levels

| Level | Purpose |
|---|---|
| ERROR | Operation failed and requires attention |
| WARN | Recoverable or unexpected condition |
| INFO | Important lifecycle events |
| DEBUG | Diagnostic execution details |
| TRACE | Fine-grained execution information |

Use metrics for operational measurements rather than relying exclusively on log aggregation.

## 9. Testing Conventions

### 9.1 Unit Tests

Use unit tests for:
- Domain validation.
- State transition rules.
- Retry calculations.
- Priority scheduling.
- Payload validation.
- Error classification.

### 9.2 Integration Tests

Use integration tests for:
- PostgreSQL repositories.
- Redis Streams operations.
- Transactional outbox behavior.
- Worker execution.
- API endpoints.

### 9.3 Failure Tests

Test at least:
- Duplicate message delivery.
- Worker termination during execution.
- Redis unavailability.
- PostgreSQL unavailability.
- Expired execution leases.
- Retry exhaustion.
- Dispatcher crash after publication.

### 9.4 Test Naming

Use descriptive test names that communicate expected behavior.

Example:

```rust
#[tokio::test]
async fn duplicate_message_does_not_claim_running_job_twice() {
    // Test implementation
}
```

### 9.5 Test Isolation

- Tests must not depend on execution order.
- Use isolated test data.
- Clean up resources where necessary.
- Avoid sharing mutable test state across unrelated tests.

## 10. API Conventions

- Use versioned API paths: `/api/v1`.
- Use JSON request and response bodies.
- Return appropriate HTTP status codes.
- Validate input at the API boundary.
- Keep HTTP error responses consistent.
- Do not expose internal infrastructure errors directly.
- Document endpoint behavior and expected error responses.

## 11. Configuration and Secrets

- Use environment variables for deployment-specific configuration.
- Keep `.env.example` synchronized with supported configuration.
- Never commit `.env` or credentials.
- Validate required configuration during application startup.
- Avoid hardcoded connection strings and secrets.
- Use explicit defaults only when safe.

## 12. Git and Code Review

### Branching

Use descriptive branch names:

```text
feature/job-domain-model
feature/redis-consumer
fix/lease-renewal-race
test/duplicate-delivery
docs/architecture-decisions
```

### Commit Messages

Use conventional commit prefixes:

```text
feat: implement job repository
fix: prevent stale attempt completion
test: cover duplicate message delivery
docs: document worker recovery
refactor: isolate redis publisher
chore: update workspace dependencies
```

### Pull Requests

Each pull request should:
1. Address one logical concern.
2. Include relevant tests.
3. Update documentation when behavior or architecture changes.
4. Pass formatting and lint checks.
5. Avoid unrelated modifications.

Prefer small, reviewable changes. A target of approximately 400 changed lines is a guideline, not a hard limit.

## 13. Documentation

Maintain documentation for:
- Architectural decisions.
- Public interfaces.
- Non-obvious concurrency behavior.
- Database invariants.
- Failure recovery procedures.
- Configuration variables.
- Operational instructions.

Update relevant documentation when implementation behavior changes.

## 14. Definition of Done

A task is complete when:

- [ ] Implementation satisfies its acceptance criteria.
- [ ] Relevant tests pass.
- [ ] `cargo fmt --all -- --check` passes.
- [ ] `cargo clippy --workspace --all-targets -- -D warnings` passes.
- [ ] No unintended warnings or ignored errors remain.
- [ ] Documentation is updated where necessary.
- [ ] No secrets or local environment files are committed.
- [ ] Changes are reviewed before merging.

---

**Core engineering rule:** Preserve the correctness of job lifecycle transitions and recovery behavior before optimizing throughput.