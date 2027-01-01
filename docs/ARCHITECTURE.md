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
- `core`: settings, security, database session, logging, static currency metadata (`core/currencies.py`, ADR-015).
- `utils`: narrowly scoped helpers such as currency metadata and decimal handling.

Routes must not contain settlement algorithms or complex financial calculations. **No `balances` table or model exists.** Net balances and suggested settlements are computed on read by summing `expenses`, `expense_splits`, and `settlements` (excluding soft-deleted expenses and reversed settlements). An expense edit or deletion never requires a separate balance-recalculation write.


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

The selected provider must be replaceable through configuration. Provider selection, rate limits, supported currencies, attribution, and terms must be reviewed before integration (ADR-008, still open). Do not hardwire provider response formats into expense services. Quote lookups are cached in-memory (process-local, 120-second TTL — ADR-016) to reduce provider call volume; this cache never affects an already-persisted expense's FX snapshot, since each expense stores its own immutable rate at creation time regardless of cache state.


## 6. Transaction boundaries
Expense creation must persist the expense, split rows, and FX snapshot atomically. Expense edits/deletes must update all related rows within a transaction; because balances are derived, this does not include any separate "balance row" update. Settlement recording must be atomic, idempotency-protected (ADR-014), and must re-verify the outstanding balance between the two parties inside the same transaction as the insert — for example via `SELECT ... FOR UPDATE` on the relevant `group_members` rows at the database's default read-committed isolation — to prevent two concurrent settlement requests from jointly exceeding the outstanding debt.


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

## 9. Authentication
Access tokens are JWTs held in frontend memory only — not localStorage, not cookies. No refresh-token persistence exists in Release 1 (ADR-009); re-authentication happens via a new login after the 45-minute access-token lifetime expires or the frontend reloads. This avoids cross-origin HttpOnly-cookie complexity (SameSite/Secure/CSRF configuration) given the separate-host deployment topology in §7. Refresh-token functionality is deferred to Release 2, not abandoned.
