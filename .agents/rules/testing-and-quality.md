---
paths:
  - server/tests/**
  - "**/*.spec.ts"
  - "**/*.test.ts"

---

# Testing & Code Quality Rules

## Vitest Conventions

- Use **Vitest** for all unit and e2e tests under `server/tests/` (do not introduce Jest any more).
- Write unit tests for new services, utilities, guards, and validation schemas, and e2e tests for new or modified endpoints and critical flows.
- Isolate external dependencies (PostgreSQL, Redis, RabbitMQ, Nodemailer, OAuth providers) cleanly in unit tests using explicit mocks/stubs.
- Test both happy paths and failure/edge cases (invalid Zod payloads, unauthorized access, missing entities, rejected promises).
- Never silence or skip failing tests in committed code.

## TypeScript, Linting & Formatting

- Maintain strict TypeScript typing — avoid `any`, unsafe type assertions (`as any`), and `@ts-ignore` unless genuinely unavoidable and documented or a suggested type are too complicated.
- Comply with `eslint.config.mjs` and `.prettierrc` across all TypeScript files, and `.markdownlint.json` for documentation/rule files.
