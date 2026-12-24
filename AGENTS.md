# AGENTS.md

This file is the single source of truth for AI coding agents working in current repo - `LightweightProject`.
Follow these instructions, load the relevant scoped rules for the files you touch, and complete the verification gate before reporting any task as done.

## Tech Stack

- **Runtime & Language:** Node.js v26, TypeScript v6 (strict mode; see `tsconfig.json`)
- **Backend Framework:** NestJS v12 (HTTP API in `server/src/main.ts`, worker (RMQ) in `server/src/microservice.rmq.ts`)
- **Database & ORM:** PostgreSQL v16, TypeORM v1
- **Cache & Messaging:** Redis v8, RabbitMQ v4 (`amqplib`)
- **Validation & API Docs:** Zod v4, Swagger / OpenAPI
- **Auth & Admin:** Passport.js (Local, JWT, Google/GitHub/Yandex OAuth2), AdminJS
- **Email & Health:** Nodemailer + EJS (`server/templates/`), `@nestjs/terminus`
- **Testing & Quality:** Vitest (unit & e2e), ESLint (`eslint.config.mjs`), Prettier (`.prettierrc`), markdownlint (`.markdownlint.json`)
- **Infrastructure:** Docker / Docker Compose (`compose.yaml`, `compose.development.yaml`), Nginx (`nginx/`)

## Repository Map

- `server/src/admin/` — AdminJS setup and customizations
- `server/src/auth/` — Auth controllers, Passport strategies, guards
- `server/src/common/` — Shared decorators, filters, pipes, interceptors, helpers
- `server/src/configs/` — Typed configuration modules and interfaces
- `server/src/events/` — Event handlers
- `server/src/health/` — Terminus health-check endpoints
- `server/src/services/cron/` — Scheduled cron jobs
- `server/src/services/redis/` — Redis client/service integration
- `server/src/services/rmq/` — RabbitMQ producers, consumers, messaging helpers
- `server/src/tokens/` — JWT token, refresh, and validation
- `server/src/users/` — User domain module
- `server/src/utils/` — Stateless utility functions
- `server/migrations/` — TypeORM database migrations
- `server/templates/` — EJS email templates
- `server/tests/` — Vitest unit and e2e tests
- `shared/` — Cross-package shared types/utilities
- `nginx/`, `init/db/`, `certs/` — Proxy config, DB init scripts, local certs
- `client/` — Frontend placeholder (currently empty)

## Commands & Local Environment

> Check root `package.json` for exact script names before running commands.

Run the project's `package.json` scripts for:
  - Development server & worker
  - Production build
  - TypeScript check
  - Linting & formatting
  - Unit & e2e tests

## Scoped Rules

When working in a specific domain, read and follow the matching file in `.agents/rules/`:

| Scope | Rule File |
| --- | --- |
| `server/src/**` | `.agents/rules/nestjs-architecture.md` |
| `server/migrations/**` | `.agents/rules/database-migrations.md` |
| `server/src/events/**`, `server/src/services/rmq/**`, `server/src/services/cron/**`, `server/src/microservice.rmq.ts` | `.agents/rules/events-and-jobs.md` |
| `server/src/auth/**`, `server/src/tokens/**` | `.agents/rules/auth-and-security.md` |
| `server/tests/**`, `**/*.spec.ts`, `**/*.test.ts` | `.agents/rules/testing-and-quality.md` |

## Reusable Skills

- **Post-task verification & pre-PR review:** `.agents/skills/verify-and-review/SKILL.md`

## Global Guardrails

- Keep changes minimal, focused, and aligned with existing patterns in `server/src/`.
- Never commit secrets, credentials, `.env` files or private certificates.
- Do not modify files ignored by `.codeiumignore` or `.gitignore` unless explicitly asked.
- Run & update existing or add tests whenever behavior changes.

## Definition of Done (Mandatory Verification Gate)

A task is **not complete** until all applicable checks pass after your final edit:

1. **TypeScript check** completes with zero (0) errors.
2. **Linting & formatting** (ESLint, Prettier, and markdownlint for `.md` changes) pass with zero (0) errors.
3. **Tests** (Vitest unit tests & e2e tests when endpoints/DB/auth/events are affected) pass with zero (0) errors.

If any check fails, diagnose and fix the issue before reporting completion. If a check cannot be run (e.g., missing Docker container for e2e), explicitly report what was skipped and why.
