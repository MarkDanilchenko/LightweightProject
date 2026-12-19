---
paths:
  - server/src/events/**
  - server/src/services/rmq/**
  - server/src/services/cron/**
  - server/src/microservice.rmq.ts

---

# Events, RabbitMQ & Background Jobs Rules

## RabbitMQ Messaging (`events/`, `services/rmq/`, `microservice.rmq.ts`)

- Define explicit, typed event names and payload contracts (and validate incoming payloads with Zod v4 where appropriate).
- Ensure consumers handle failures gracefully: avoid infinite requeue loops on malformed payloads, log structured error context, and handle `ack`/`nack` semantics intentionally.
- Design handlers to be idempotent wherever possible, as at-least-once delivery can produce duplicate messages.
- When adding a new queue, exchange, or consumer, verify registration in `server/src/microservice.rmq.ts`.

## Scheduled Tasks (`services/cron/`)

- Keep cron job definitions thin - delegate business logic to domain services.
- Guard long-running or multi-instance-sensitive jobs against overlapping executions (e.g., via Redis locks from `server/src/services/redis/`) and wrap execution in structured try/catch logging.
