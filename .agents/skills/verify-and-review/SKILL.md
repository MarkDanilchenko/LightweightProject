---
name: verify-and-review
description: Run post-task verification (TypeScript typecheck, ESLint, Prettier, markdownlint, Vitest) and perform a structured pre-PR diff review against project architecture, TypeORM migrations, and security rules. Use before finishing any coding task or opening a new pull request.

---

# Verify and Review Skill

Use this skill after completing implementation changes and before reporting a task as complete or opening a PR.

## Step 1: Inspect Changed Files

Run `git status` and `git diff` to identify every modified, added, or deleted file and verify no unintended changes
(such as `.env` files, build artifacts, or unrelated edits) are present.

## Step 2: Run Automated Quality Gates

Check `**/package.json` for the exact script names and execute all applicable checks:

1. **TypeScript Check:** Run the type-checking & build command (`tsc --noEmit` & build script).
2. **Lint & Format Check:** Run ESLint, Prettier check, and markdownlint (if `.md` files were modified).
3. **Tests:** Run the Vitest unit & e2e tests.

If any command fails:

- Fix the root cause (do not bypass rules with `eslint-disable`, `@ts-ignore`, or skipped tests).
- Re-run the failed checks until all pass.

## Step 3: Checklist-Driven Diff Audit

Review the full diff against the repository rules:

- **Architecture (`nestjs-architecture.md`):**
    - Clean NestJS module boundaries and DI exports?
    - Typed configs from `server/src/configs/` used instead of raw `process.env`?
    - Zod v4 schemas and Swagger decorators added/updated for endpoints?
- **Database & Migrations (`database-migrations.md`):**
    - If any TypeORM entity changed, was a new migration added in `server/migrations/`?
    - Were existing committed migrations left untouched?
    - Does the new migration implement safe `up` and `down` methods?
- **Events & Jobs (`events-and-jobs.md`):**
    - Are new RMQ consumers registered in `server/src/microservice.rmq.ts` with proper error/ack handling?
- **Security (`auth-and-security.md`):**
    - No hardcoded secrets, leaked tokens/passwords in logs, or exposed internal fields in responses?
- **Tests (`testing-and-quality.md`):**
    - Are new behaviors and edge cases covered?

## Step 4: Final Report

Summarize concisely for the user:

- Files changed, why and what's the current result/behavior.
- Exact verification commands run and their results (pass/fail/skipped with reason).
