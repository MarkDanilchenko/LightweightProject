---
paths:

- server/src/**

---

# NestJS Architecture & Validation Rules

## Module Boundaries & DI

- Organize features as cohesive NestJS modules under `server/src/<domain>/` (controllers, services, entities,
  schemas/DTOs, module definition).
- Cross-cutting infrastructure integrations belong under `server/src/services/<integration>/` (e.g., `redis/`, `rmq/`,
  `cron/`).
- Do not import internal private helpers across modules directly; export explicit providers from the owning NestJS
  module.
- Keep HTTP entry-point concerns in `server/src/main.ts` and RabbitMQ worker bootstrap logic in
  `server/src/microservice.rmq.ts` so as other worker in separate microservice like RabbitMQ does.

## Configuration

- Access environment variables exclusively through typed config modules and interfaces in `server/src/configs/`.
- Never scatter raw `process.env.*` lookups inside business services or controllers.
- Validate required configuration values at startup so misconfigurations fail fast.

## Validation & API Contracts (Zod v4 + Swagger)

- Use **Zod v4** schemas for validating request payloads, query params, and external inputs (avoid introducing
  `class-validator` unless explicitly required by an existing third-party integration).
- Document all public HTTP endpoints, request schemas, responses, and auth requirements with Swagger/OpenAPI decorators.
- Use consistent NestJS HTTP exceptions or shared filters from `server/src/common/`
- Never swallow errors silently or
  leak stack traces in responses.
