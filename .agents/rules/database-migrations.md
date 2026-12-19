---
paths:
  - server/src/**
  - server/migrations/**

---

# Database & TypeORM Migration Rules

## TypeORM Conventions

- Define entities and repositories following existing TypeORM v1 patterns in `server/src/`.
- Keep database queries inside dedicated services/repositories rather than controllers.
- Be explicit with relations, indexes, and transactions (`QueryRunner` / `DataSource.transaction`) when mutating multiple tables.
- Never enable `synchronize: true` in production or rely on auto-sync instead of migrations.

## Migration Lifecycle (PostgreSQL v16)

- **Every schema or entity change requires a new corresponding migration** in `server/migrations/`.
- **Never edit or delete already committed/applied migrations.** Always create a new migration to fix or update the schema.
- Every migration must implement both `up` and `down` methods.
- Prefer non-destructive, backwards-compatible schema changes when possible.
- Verify migration compilation and execution against the local PostgreSQL database (`compose.development.yaml`) whenever schema changes are made.
