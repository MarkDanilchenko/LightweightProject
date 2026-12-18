# LightweightProject

A lightweight NodeJS project for training, learning, and practicing modern backend development with NestJS.

## High-Level Overview

This project is a full-featured backend application built with NestJS that demonstrates modern architectural patterns including microservices, event-driven architecture, and multiple authentication strategies. The system uses a reverse proxy (Nginx) for SSL termination and request routing.

The application is designed to be containerized using Docker Compose, providing a complete development environment with PostgreSQL, Redis, and RabbitMQ services.

---

## Tech Stack

### Core Framework & Language
- **Node.js v26** - Runtime environment
- **TypeScript v6** - Type-safe JavaScript
- **NestJS v12** - Progressive Node.js framework for building efficient backend applications

### Database & Storage
- **PostgreSQL v16** - Primary relational database
- **PostgreSQL v16 (test)** - Separate test database instance
- **TypeORM v1** - ORM for database operations and migrations
- **Redis v8** - Caching and session storage

### Message Queue & Events
- **RabbitMQ v4** - Message broker for event-driven architecture
- **RabbitMQ Worker** - Dedicated microservice worker for async event processing
- **amqplib** - RabbitMQ client for Node.js

### Authentication & Security
- **JWT** - JSON Web Token authentication
- **Passport.js** - Authentication middleware with multiple strategies:
  - Local (username/password)
  - JWT (bearer tokens)
  - Google OAuth2
  - GitHub OAuth2
  - Yandex OAuth2
  - Keycloak SAML/OIDC *(not implemented yet)*
- **Cookie-based sessions** - Secure cookie management

### API Documentation, Validation & Admin Service
- **Swagger/OpenAPI** - Interactive API documentation
- **AdminJS** - Admin panel for database management
- **Zod v4** - Schema validation for endpoints

### Email & Communication
- **Nodemailer** - Email sending service
- **EJS** - Email template engine

### Monitoring & Health Checks
- **@nestjs/terminus** - Production-grade health check GET endpoint (PostgreSQL, Redis, RabbitMQ, Memory Heap, Disk Space, External HTTP)

### Reverse Proxy & SSL
- **Nginx** - Reverse proxy, SSL termination, and static file serving
- **Self-signed certificates** - HTTPS support

### Development Tools
- **Vitest** - Testing framework (unit and e2e tests)
- **ESLint** - Code linting with TypeScript
- **Prettier** - Code formatting
- **Docker Compose** - Container orchestration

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

## Data Flow & Interactions

### Request Flow

1. **Client Request** → HTTPS request to Nginx (port 443)
2. **SSL Termination** → Nginx decrypts the request using SSL certificates
3. **Routing** → Nginx routes requests based on path:
   - `/api/*` and `/docs/*` → Proxy to NestJS backend (port 3000)
   - `/` → Static content or placeholder response
4. **Backend Processing** → NestJS handles the request:
   - Authentication guards verify JWT tokens or OAuth sessions
   - Controllers process the business logic
   - Services interact with databases and external services
5. **Response** → Response flows back through Nginx to the client

### Authentication Flow

The application supports multiple authentication strategies:

- **Local Strategy**: Username/password with JWT token generation
- **OAuth2 Providers**: Google, GitHub, Yandex with OAuth2 flow
- **SAML**: Keycloak SAML integration for enterprise SSO *(not implemented yet)*
- **JWT Bearer**: Token-based authentication for API calls

## Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        Client[Client Application]
    end
    
    subgraph "Infrastructure Layer"
        Nginx[Nginx Reverse Proxy<br/>SSL Termination<br/>Port 443/80]
    end
    
    subgraph "Application Layer"
        API[NestJS API Server<br/>Port 3000]
        Worker[RabbitMQ Worker<br/>Async Processing]
        Auth[Auth Module<br/>JWT/OAuth2]
        Users[Users Module]
        Events[Events Module<br/>RabbitMQ Consumer]
        Health[Health Module<br/>Terminus]
        Admin[AdminJS Panel]
        Cron[Cron Jobs<br/>Scheduled Tasks]
    end
    
    subgraph "Data Layer"
        PostgreSQL[(PostgreSQL 16.4<br/>Primary Database)]
        PostgreSQL_Test[(PostgreSQL 16.4<br/>Test Database)]
        Redis[(Redis 8.2.2<br/>Cache/Sessions)]
        RabbitMQ[RabbitMQ 4.1.4<br/>Message Broker]
    end
    
    subgraph "External Services"
        Google[Google OAuth2]
        GitHub[GitHub OAuth2]
        Yandex[Yandex OAuth2]
        Keycloak[Keycloak SAML/OIDC<br/>(Not Implemented)]
    end
    
    Client -->|HTTPS| Nginx
    Nginx -->|Proxy /api/*| API
    Nginx -->|Proxy /docs/*| API
    
    API --> Auth
    API --> Users
    API --> Events
    API --> Health
    API --> Admin
    API --> Cron
    API --> Worker
    
    Auth --> Google
    Auth --> GitHub
    Auth --> Yandex
    Auth -.-> Keycloak
    
    API -->|ORM Queries| PostgreSQL
    API -->|Cache Operations| Redis
    Events -->|Publish/Subscribe| RabbitMQ
    Worker -->|Consume Events| RabbitMQ

    Health -->|Ping Check| PostgreSQL
    Health -->|Ping Check| PostgreSQL_Test
    Health -->|Ping Check| Redis
    Health -->|Ping Check| RabbitMQ
    Health -->|HTTP Ping| Google
    
    Auth -->|Session Storage| Redis
    Users -->|ORM Queries| PostgreSQL
    Admin -->|Direct Access| PostgreSQL
    
    style Client fill:#e1f5ff
    style Nginx fill:#fff4e1
    style API fill:#e8f5e9
    style PostgreSQL fill:#f3e5f5
    style Redis fill:#fce4ec
    style RabbitMQ fill:#fff3e0
    style Health fill:#e0f2f1
```

## Key Features

- **Multi-Provider Authentication**: Support for local, JWT, and multiple OAuth2 providers (Google, GitHub, Yandex)
- **Event-Driven Architecture**: RabbitMQ integration with dedicated worker for asynchronous event processing
- **Health Checks & Monitoring**: Automated health checks (`@nestjs/terminus`) and Docker health checks for PostgreSQL, Redis, RabbitMQ, memory heap, disk space, and external services
- **Test Database**: Separate PostgreSQL instance for testing with isolated data
- **API Documentation**: Auto-generated Swagger/OpenAPI documentation
- **Admin Panel**: AdminJS for database management and content administration
- **Scheduled Tasks**: Cron jobs for periodic operations
- **Caching Layer**: Redis integration for performance optimization and session storage
- **SSL/TLS**: HTTPS support with Nginx SSL termination
- **Type Safety**: TypeScript with Zod validation
- **Rate Limiting**: API rate limiting with @nestjs/throttler
- **Email Service**: Nodemailer integration with EJS templates
- **Testing**: Unit and e2e testing with Vitest
- **Code Quality**: ESLint with TypeScript and Prettier formatting
- **Docker Support**: Containerization with Docker Compose

## API Documentation

Once the server is running, access the interactive API documentation at:
- Swagger UI: `https://localhost/docs`
- OpenAPI JSON: `https://localhost/docs/json`
- OpenAPI YAML: `https://localhost/docs/yaml`

## Rate Limiting

The API implements rate limiting. All endpoints may return a `429 Too Many Requests` status code when rate limits are exceeded.

### Response

When rate limits are exceeded, the API returns:
- **Status Code**: `429 Too Many Requests`
- **Description**: Indicates that the user has sent too many requests in a given amount of time

## Health Checks

The application exposes a public health probe endpoint used by Docker, orchestrators, and monitoring systems:
- Health Check Endpoint: `https://localhost/api/v1/health` (or `/api/v1/health`)

## Admin Panel

Access the AdminJS panel for database management (if configured):
- URL: `https://localhost/admin`

## Development Scripts

### Build & Run
- `npm run build:server` - Build the NestJS server
- `npm run start:server` - Start the server
- `npm run start:server:dev` - Start the server (dev mode with watch)
- `npm run start:server:prod` - Start the server from built files
- `npm run start:microservice:rmq` - Start RabbitMQ microservice
- `npm run start:microservice:rmq:dev` - Start RabbitMQ microservice (dev mode with watch)
- `npm run start:microservice:rmq:prod` - Start RabbitMQ microservice (production)

### Testing
- `npm run test:server:unit` - Run unit tests
- `npm run test:server:unit:cov` - Run unit tests with coverage
- `npm run test:server:e2e` - Run e2e tests
- `npm run test:server:e2e:cov` - Run e2e tests with coverage
- `npm run clear:test:server:cov` - Clear test coverage reports

### Code Quality
- `npm run lint:server` - Lint server code with ESLint
- `npm run format:server` - Format server code with Prettier
- `npm run tsc` - Type check TypeScript without emitting files

### Other
- `npm run clear:server` - Remove server dist directory
- `npm run clear:node_modules` - Remove node_modules directory

### Database Migrations
- `npm run typeorm:create` - Create a new migration
- `npm run typeorm:run` - Run pending migrations
- `npm run typeorm:revert` - Revert the last migration
- `npm run typeorm:generate` - Generate migration from entity changes
- `npm run typeorm:show` - Show all migrations

### Agentic Workflow

This repository includes standardized instructions and skills for AI coding assistants (Cursor, Windsurf, Claude Code, GitHub Copilot, Codex, etc.) so generated code follow project conventions.

- **`AGENTS.md`** — Global entry point containing the tech stack, repository layout, local commands, and mandatory Definition of Done rules.
- **`CLAUDE.md` & `.github/copilot-instructions.md`** — Tool-specific bridges referencing `AGENTS.md`.
- **`.agents/rules/*.md`** — Scoped domain rules.
- **`.agents/skills/*.md`** — Reusable skills.

### Using & Maintaining Rules

1. AI tools automatically pick up `AGENTS.md` (or tool bridges) when working in the repository.
2. Before finishing any task or opening a PR, instruct your agent to run the **`verify-and-review`** skill.
3. Whenever you update `package.json` scripts, directory structure, or core architectural patterns, update `AGENTS.md` and the corresponding `.agents/rules/*.md` in the same PR.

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

### Docker Setup

To run the complete stack with Docker Compose:
```bash
docker compose --env-file ./.env -f ./compose.yaml up -d --build
```

## License

UNLICENSED
