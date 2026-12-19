---
paths:
  - server/src/auth/**
  - server/src/tokens/**

---

# Auth & Security Guardrails

## Authentication & Tokens

- Keep authentication strategies (Local, JWT, Google/GitHub/Yandex OAuth2) and route guards aligned with Passport.js patterns in `server/src/auth/`.
- Keep token generation, verification, rotation, and revocation logic centralized in `server/src/tokens/`.
- Protect sensitive endpoints explicitly with guards; clearly mark intentionally public routes.
- Enforce secure cookie/token settings (HTTP-only, Secure in production, appropriate `SameSite` and expiration/TTL).

## Secrets & Data Protection

- Never hardcode API keys, JWT secrets, OAuth client secrets, or database passwords in code, tests, or documentation.
- Never log raw passwords, JWT/refresh tokens, OAuth secrets, or full authorization headers.
- Do not expose internal user fields (e.g., password hashes, internal tokens) in API responses or Swagger examples.
