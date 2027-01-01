# Architecture Decision Records — SplitWiseX

## ADR-001: React + FastAPI + PostgreSQL
**Status:** Accepted for planning.

**Decision:** Use React with TypeScript and Vite, FastAPI, and PostgreSQL.

**Reasoning:** Clear frontend/backend separation, Python ecosystem for business logic, relational integrity for financial records, and a manageable solo-development stack.

## ADR-002: Modular monolith
**Status:** Accepted.

**Decision:** One backend application organized into domain modules rather than microservices.

**Reasoning:** Lower operational complexity and faster iteration for a seven-day MVP.

## ADR-003: Group base currency
**Status:** Accepted.

**Decision:** Each group has one base currency. Every expense stores original currency and amount plus converted base amount and FX snapshot.

**Reasoning:** A single comparison currency is required for coherent group balances.

## ADR-004: Immutable FX snapshot per expense
**Status:** Accepted.

**Decision:** Store normalized rate, provider, and retrieval/effective timestamps with each expense. Do not silently revalue historical expenses.

**Reasoning:** Auditability and stable historical balances.

## ADR-005: Decimal arithmetic
**Status:** Accepted.

**Decision:** Use Python Decimal and PostgreSQL NUMERIC for all monetary/rate operations.

**Reasoning:** Avoid binary floating-point errors in financial calculations.

## ADR-006: Settlement suggestions are not payments
**Status:** Accepted.

**Decision:** Suggested transfers are computed from net balances. A settlement record is created only when a user records a completed off-platform payment.

**Reasoning:** The application does not move money or verify bank transfers.

## ADR-007: Advanced features deferred
**Status:** Accepted.

**Decision:** OCR, recurring reminders, debt graph, and exports are Release 2.

**Reasoning:** Protect the MVP schedule and prioritize financial correctness.

## ADR-008: FX provider not yet selected
**Status:** Open.

**Decision required:** Compare provider coverage, rate direction, update frequency, attribution, API limits, terms, and availability for required currencies before implementation.

## ADR-009: Authentication session strategy
**Status:** Open.

**Decision required:** Select access-token lifetime and refresh-token storage/revocation strategy before implementing authentication. Prefer secure, HttpOnly cookie-based refresh handling where deployment architecture permits; mitigate CSRF appropriately.

## ADR-010: Group base currency changes
**Status:** Accepted for MVP.

**Decision:** Do not allow base-currency changes after the group has financial activity.

**Reasoning:** Revaluation of historical expenses and settlements requires a separate accounting policy.
