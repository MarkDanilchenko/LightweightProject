# LightweightProject

A lightweight NodeJS project for training, learning, and practicing modern backend development with NestJS.

## High-Level Overview

This project is a full-featured backend application built with NestJS that demonstrates modern architectural patterns including microservices, event-driven architecture, and multiple authentication strategies. The system uses a reverse proxy (Nginx) for SSL termination and request routing.

The application is designed to be containerized using Docker Compose, providing a complete development environment with PostgreSQL, Redis, and RabbitMQ services.

---

## Key Features

- **Multi-Provider Authentication**: Support for local, JWT, and multiple OAuth2 providers (Google, GitHub, Yandex)
- **Event-Driven Architecture**: RabbitMQ integration with dedicated worker for asynchronous event processing
- **Health Checks & Monitoring**: Automated health checks (`@nestjs/terminus`) for PostgreSQL, Redis, RabbitMQ, memory heap, disk space, and external services
- **Test Database**: Separate PostgreSQL instance for testing with isolated data
- **API Documentation**: Auto-generated Swagger/OpenAPI documentation
- **Admin Panel**: AdminJS for database management and content administration
- **Scheduled Tasks**: Cron jobs for periodic operations
- **Caching Layer**: Redis integration for performance optimization and session storage
- **Rate Limiting**: API rate limiting with `@nestjs/throttler`
- **Email Service**: Nodemailer integration with EJS templates
- **SSL/TLS**: HTTPS support with Nginx SSL termination
- **Type Safety**: TypeScript with Zod validation
- **Testing**: Unit and e2e testing with Vitest
- **Code Quality**: ESLint with TypeScript and Prettier formatting
- **Docker Support**: Containerization with Docker Compose

## Tech Stack

- **Core**: Node.js v26, TypeScript v6, NestJS v12
- **Database**: PostgreSQL v16 (primary + test), TypeORM v1, Redis v8
- **Messaging**: RabbitMQ v4 (`amqplib`), dedicated RMQ worker for async processing
- **Auth**: Passport.js (local, JWT, Google/GitHub/Yandex OAuth2), cookie-based sessions
- **API & Validation**: Swagger/OpenAPI, Zod v4
- **Admin**: AdminJS
- **Email**: Nodemailer + EJS templates
- **Health**: `@nestjs/terminus`
- **Proxy**: Nginx (SSL termination, request routing)
- **Tooling**: Vitest, ESLint, Prettier, Docker Compose

## Project Structure

```
LightweightProject/
├── client/                    # Frontend application (currently empty)
├── server/                    # NestJS backend application
│   ├── src/
│   │   ├── admin/            # AdminJS configuration and setup
│   │   ├── auth/             # Authentication module (strategies, guards, controllers)
│   │   ├── common/           # Shared utilities, decorators, and helpers
│   │   ├── configs/          # Configuration files and interfaces
│   │   ├── events/           # Event handling with RabbitMQ consumers
│   │   ├── health/           # Health checks & monitoring module (@nestjs/terminus)
│   │   ├── services/         # External service integrations
│   │   │   ├── cron/        # Scheduled tasks with @nestjs/schedule
│   │   │   ├── redis/       # Redis client configuration
│   │   │   └── rmq/         # RabbitMQ microservice setup
│   │   ├── tokens/           # JWT token management
│   │   ├── users/            # User management module
│   │   ├── utils/            # Utility functions
│   │   ├── main.ts           # Application bootstrap
│   │   └── microservice.rmq.ts # RabbitMQ microservice entry point
│   ├── dist/                 # Compiled JavaScript output
│   ├── migrations/           # TypeORM database migrations
│   ├── tests/                # Test configurations (unit, e2e and coverage)
│   ├── templates/            # Email templates (EJS)
│   ├── nest-cli.json         # NestJS CLI configuration
│   └── tsconfig.json         # TypeScript configuration
├── shared/                    # Shared resources between client and server
├── nginx/                     # Nginx configuration
├── init/                      # Database initialization scripts
│   └── db/                   # SQL scripts for database setup
├── certs/                     # SSL certificates
│   └── selfsigned/          # Self-signed certificates for development
├── compose.yaml              # Docker Compose configuration with health checks
├── compose.development.yaml  # Docker Compose development configuration
├── Dockerfile                # Multi-stage Docker image build configuration (builder + production stages)
├── patches/                  # Package patches for npm modules
├── package.json              # Root package.json with scripts
├── tsconfig.json             # TypeScript configuration
└── .env                      # Environment variables (not committed)
```

## Architecture Diagram

```mermaid
graph TB
    Client["Client Application"] -->|"HTTPS"| Nginx["Nginx Reverse Proxy<br/>SSL Termination :443/:80"]
    Nginx -->|"/api/* /docs/*"| API["NestJS API Server :3000"]

    subgraph "Application Modules"
        Auth["Auth: JWT/OAuth2"]
        Users["Users"]
        Events["Events: RMQ Consumer"]
        Health["Health: Terminus"]
        Admin["AdminJS"]
        Cron["Cron Jobs"]
        Worker["RMQ Worker: Async Processing"]
    end

    API --> Auth
    API --> Users
    API --> Events
    API --> Health
    API --> Admin
    API --> Cron
    API --> Worker

    Auth --> Google["Google OAuth2"]
    Auth --> GitHub["GitHub OAuth2"]
    Auth --> Yandex["Yandex OAuth2"]
    Auth -.-> Keycloak["Keycloak SAML/OIDC not implemented"]

    subgraph "Data Layer"
        PG[("PostgreSQL 16 — Primary")]
        PGTest[("PostgreSQL 16 — Test")]
        Redis[("Redis 8 — Cache/Sessions")]
        RMQ[("RabbitMQ 4 — Message Broker")]
    end

    API -->|"ORM queries"| PG
    API -->|"cache"| Redis
    Events <-->|"publish/subscribe"| RMQ
    Worker <-->|"consume"| RMQ

    Health -->|"ping"| PG
    Health -->|"ping"| PGTest
    Health -->|"ping"| Redis
    Health -->|"ping"| RMQ
    Auth -->|"sessions"| Redis
    Users -->|"ORM queries"| PG
    Admin -->|"direct access"| PG
```

## API Documentation

Once the server is running, access the interactive API documentation at:
- Swagger UI: `https://localhost/docs`
- OpenAPI JSON: `https://localhost/docs/json`
- OpenAPI YAML: `https://localhost/docs/yaml`

## Rate Limiting

The API implements rate limiting. All endpoints may return a `429 Too Many Requests` status code when rate limits are exceeded.

## Health Checks

The application exposes a public health probe endpoint used by Docker, orchestrators, and monitoring systems:
- Health Check Endpoint: `https://localhost/api/v1/health` (or `/api/v1/health`)

## Admin Panel

Access the AdminJS panel for database management (if configured):
- URL: `https://localhost/admin`

## Agentic Workflow

This repository includes standardized instructions and skills for AI coding assistants (Cursor, Windsurf, Claude Code, GitHub Copilot, Codex, etc.) so generated code follow project conventions.

- **`AGENTS.md`** — Global entry point containing the tech stack, repository layout, local commands, and mandatory Definition of Done rules.
- **`CLAUDE.md` & `.github/copilot-instructions.md`** — Tool-specific bridges referencing `AGENTS.md`.
- **`.agents/rules/*.md`** — Scoped domain rules.
- **`.agents/skills/*.md`** — Reusable skills.

---

## Getting Started

### Prerequisites

- Docker and Docker Compose
- Node.js >= 26

### Local Development Setup

1. Clone the repository
2. Install dependencies: `npm install`
3. Copy environment file: `cp .env.public .env`
4. Build the server: `npm run build:server`
5. Start the server: `npm run start:server` or `npm run start:server:dev`

All available scripts (build, test, lint, migrations, etc.) are defined in `package.json`.

### Docker Setup

To run the complete stack with Docker Compose:
```bash
docker compose --env-file ./.env -f ./compose.yaml up -d --build
```

## License

UNLICENSED
