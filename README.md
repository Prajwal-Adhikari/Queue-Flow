# Distributed Job Queue

A distributed job processing system built with Rust, Tokio,
Axum, Redis Streams, and PostgreSQL.

## Overview

The system provides:

- Distributed job execution
- Multiple concurrent workers
- Priority-based scheduling
- Automatic retries with exponential backoff
- Dead-letter handling
- Transactional outbox
- Worker failure recovery
- Real-time monitoring dashboard

## Architecture

- API: Axum + Tokio
- Workers: Rust + Tokio
- Message transport: Redis Streams
- Persistence: PostgreSQL + SQLx
- Dashboard: Next.js + TypeScript
- Deployment: Docker Compose

## Project Status

Currently under development.

## Development

Development instructions will be added as infrastructure
components become available.
