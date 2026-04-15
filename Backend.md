## Overview
The backend follows a microservices architecture using Spring Boot and Spring Cloud. All client traffic enters through the gateway service, which validates JWTs and routes requests to domain services.

## Core Technologies
- Java 17 (main multi-module project)
- Spring Boot 3.3
- Spring Cloud 2023
- Maven multi-module build
- PostgreSQL (Supabase)
- PGMQ (Postgres queue messaging)
- JWT authentication and role-based access
- Docker + Docker Compose

## Module Layout
```text
common-libs/
  common-messaging/          # Shared queue/messaging utilities

infrastructure/
  auth-service/              # Login, register, token refresh, current user
  gateway-service/           # API gateway, JWT validation, request routing

services/
  prescription-service/      # Doctor prescription creation + queue publish
  pharmacy-service/          # Pharmacy processing + status updates + queue publish
  patient-service/           # Patient domain
  inventory-service/         # Inventory domain
  billing-service/           # Billing domain
  analytics-service/         # Analytics domain
  notification-service/      # Queue consumer, SMS/email dispatch
```

## Service Ports
- Gateway: `8080`
- Auth: `8081`
- Prescription: `8082`
- Pharmacy: `8083`
- Patient: `8084`
- Inventory: `8085`
- Billing: `8086`
- Analytics: `8087`
- Notification: exposed as `8088` in Docker (container listens on `8080`)

## Request Flow
1. Frontend calls gateway endpoints at `http://localhost:8080`.
2. Gateway validates JWT for protected routes.
3. Gateway injects identity headers (`X-User-Id`, `X-User-Role`).
4. Gateway forwards to target service by path.

Current route mappings include:
- `/api/auth/**` -> auth-service
- `/api/doctor/**` -> prescription-service
- `/api/pharmacy/**` -> pharmacy-service

## Auth and Security
Auth service responsibilities:
- User registration and login
- Access/refresh token issuing
- Token refresh and current-user lookup
- BCrypt password hashing

JWT claim set includes values such as:
- `sub`
- `userId`
- `email`
- `role`

## Asynchronous Messaging Flow
The system uses Postgres queue topics for decoupled workflow events:

1. `prescription-service` publishes to `prescription_created`.
2. `pharmacy-service` consumes `prescription_created`, updates state, and publishes to `notification_prescription_status`.
3. `notification-service` consumes notification messages and sends:
- SMS (Twilio)
- Email (SendGrid)

## Data Model Strategy
- Shared PostgreSQL instance (Supabase)
- Schema-per-service isolation (for example: `auth_svc`, `prescription_svc`, `pharmacy_svc`)
- Service ownership per domain schema

## Running the Backend
### Full stack (recommended)
From project root:

```bash
docker compose up --build
```

### Maven build
From project root:

```bash
mvn clean install
```

### Run one service directly (example)
From project root:

```bash
mvn -pl infrastructure/auth-service spring-boot:run
```

## Environment and Integrations
Backend services rely on env-driven configuration for:
- Database connection (Supabase)
- JWT secrets/keys and token TTL
- Inter-service URLs
- Twilio credentials
- SendGrid credentials

## Notes for Contributors
- Keep endpoint path conventions stable (`/api/auth`, `/api/doctor`, `/api/pharmacy`, etc.).
- Enforce role checks at both gateway and service levels where needed.
- Publish and consume queue payloads with explicit versioned contracts when evolving message formats.
- Use `common-messaging` for shared queue behavior instead of duplicating queue plumbing.
