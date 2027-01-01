# Architecture — SplitWiseX

## 1. Architectural style
A modular monolith: one FastAPI backend application organized by domain modules, one React frontend, and one PostgreSQL database. This is simpler to build and deploy than microservices and is appropriate for the MVP.

## 2. Logical architecture

```mermaid
flowchart TB
    U[Browser / User] --> FE[React + TypeScript]
    FE -->|HTTPS REST JSON| API[FastAPI /api/v1]
    API --> AUTH[Authentication & Authorization]
    API --> SVC[Domain Services]
    SVC --> EXP[Expense Service]
    SVC --> FX[FX Service / Provider Adapter]
    SVC --> BAL[Balance & Settlement Service]
    AUTH --> REPO[Repositories / SQLAlchemy]
    EXP --> REPO
    FX --> REPO
    BAL --> REPO
    REPO --> DB[(PostgreSQL)]
    FX --> PROVIDER[External FX Provider]
```

## 3. Backend layers
- `api/routes`: HTTP routing, dependency injection, status codes.
- `schemas`: Pydantic input/output schemas.
- `services`: business rules and orchestration.
- `repositories`: database queries and persistence operations.
- `models`: SQLAlchemy ORM models.
- `core`: settings, security, database session, logging.
- `utils`: narrowly scoped helpers such as currency metadata and decimal handling.

Routes must not contain settlement algorithms or complex financial calculations.

## 4. Frontend organization
Organize by feature:
- `features/auth`
- `features/groups`
- `features/expenses`
- `features/balances`
- `features/settlements`
- `features/dashboard`

Shared UI belongs in `components`. API clients belong in `services`. Shared domain types belong in `types` where feature-local types are insufficient.

## 5. FX provider adapter
Define an internal provider interface that returns:
- base currency
- quote currency
- normalized rate
- provider identifier
- provider's effective timestamp, if supplied
- retrieval timestamp
- raw provider reference/metadata where useful

The selected provider must be replaceable through configuration. Provider selection, rate limits, supported currencies, attribution, and terms must be reviewed before integration. Do not hardwire provider response formats into expense services.

## 6. Transaction boundaries
Expense creation must persist the expense, split rows, and FX snapshot atomically. Expense edits/deletes must update all related rows and balance results within a transaction. Settlement recording must be atomic and idempotency-protected.

## 7. Deployment topology
- Static frontend hosting.
- Managed Python application hosting.
- Managed PostgreSQL database.
- Secrets configured through provider environment settings.
- Database migrations executed as a controlled release step.
- Health endpoint and deployment smoke test.
Free-tier availability and limits are provider-dependent and must be verified at deployment time.

## 8. Observability
- Structured application logs.
- Request correlation identifier.
- Health/readiness endpoints.
- External FX provider failure logs without credentials.
- Basic error monitoring can be added if a suitable free tier is available.
