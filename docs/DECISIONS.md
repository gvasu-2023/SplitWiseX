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

## ADR-008: FX provider selection
**Status:** Open — the sole remaining blocking decision in this foundation.
**Decision required:** Compare provider coverage, rate direction, update frequency, attribution, API limits, terms, and availability for required currencies before implementation. This requires the developer's own research against actual required currency pairs and cannot be resolved by documentation alone.
**Blocks:** M4 (FX integration). Must be closed before M4 begins.

## ADR-009: Authentication session strategy
**Status:** Accepted.
**Decision:** JWT access tokens held in frontend memory only (not localStorage, not cookies). No refresh-token persistence in Release 1. Access-token lifetime is 45 minutes.
**Reasoning:** The deployment topology (separate static frontend host and backend host, per ADR-001/Architecture §7) makes cross-origin HttpOnly-cookie refresh handling nontrivial to get right under a one-week solo schedule (SameSite/Secure configuration, CSRF mitigation). A memory-held bearer token avoids that entire class of risk. The tradeoff — a user is logged out on page reload or after 45 minutes idle — is an acceptable UX cost for an MVP being judged on correctness, not session durability. Refresh-token functionality is explicitly deferred to Release 2, not abandoned.

## ADR-010: Group base currency changes
**Status:** Accepted.
**Decision:** A group's base currency becomes immutable the moment the group has at least one row in `expenses` **or** at least one row in `settlements`. A group with zero rows in both tables may freely change its base currency with no special handling, since no financial row yet references it.
**Reasoning:** Revaluation of historical expenses and settlements requires a separate accounting policy that is out of scope for Release 1; pinning the trigger to either table (not just expenses) closes the edge case of a settlement somehow existing before any expense.

## ADR-011: Member removal and outstanding balances
**Status:** Accepted.
**Decision:** A member cannot be removed from a group while their net balance in that group is nonzero. Removal is implemented as membership deactivation (`group_members.status = 'removed'`), not deletion, preserving all historical financial records and foreign-key references.
**Reasoning:** Removing a member with an outstanding balance would orphan a financial obligation with no owner. Deactivation with a balance gate is the simplest rule that preserves ledger integrity without requiring a transfer-of-obligation feature.

## ADR-012: Rounding and deterministic tie-breaking
**Status:** Accepted.
**Decision:** Split and FX-converted shares are computed by **flooring** each participant's true share to the currency's minor-unit precision, then distributing the shortfall (target total minus the sum of floors) one minor unit at a time to participants ordered by largest fractional remainder first, breaking ties by ascending user ID.
**Reasoning:** Flooring first guarantees the sum of floors never exceeds the target, so the distribution step only ever needs to *add* minor units, never subtract them. A naive "round each share, then patch the difference" approach can overshoot the target (demonstrated in SPEC.md §3), requiring an undefined "give a unit back" rule; flooring first removes that ambiguity entirely.

## ADR-013: Foreign-key deletion policy
**Status:** Accepted.
**Decision:** Every foreign key referencing `users`, `groups`, `expenses`, `expense_splits`, or `settlements` uses `ON DELETE RESTRICT`.
**Reasoning:** Consistent with the existing no-hard-delete audit policy; RESTRICT makes an accidental destructive cascade impossible at the database level rather than relying on application-code discipline alone.

## ADR-014: Settlement idempotency
**Status:** Accepted.
**Decision:** `settlements.idempotency_key` is supplied by the client and enforced by a `UNIQUE (group_id, idempotency_key)` constraint.

A repeated request with the same key and the same normalized payload returns the original settlement record and original response status. Reusing the key with a different normalized payload returns HTTP 409.

The implementation must compare the incoming normalized payload with the original request's semantically relevant fields before returning the stored result.

**Reasoning:** This makes retries safe while preventing accidental reuse of an idempotency key for a different financial transaction.

## ADR-015: Currency metadata location
**Status:** Accepted.
**Decision:** Supported ISO 4217 currency codes and their minor-unit precision are a static backend configuration module, not a database table.
**Reasoning:** A small, rarely-changing reference list does not justify the migration/seeding overhead of a table for a one-week solo MVP; adding a currency requires a code change and deploy, which is an acceptable tradeoff at this scale.

## ADR-016: FX quote caching
**Status:** Accepted.
**Decision:** FX quote lookups are cached in-memory (process-local, not persisted) for 120 seconds to reduce external provider call volume during development, testing, and normal use. This cache never affects what is permanently stored in an expense's FX snapshot — each expense still persists its own immutable rate, provider, and timestamp at creation time.
**Reasoning:** Protects against exhausting a free-tier provider's daily call limit during a demo or test run without weakening the "never silently revalue a historical expense" invariant (ADR-004), since the cache only shortens the window between quote retrieval and snapshot persistence for *new* expenses.

## ADR-017: Login rate limiting and authentication error messages
**Status:** Accepted.
**Decision:** Login attempts are rate-limited to 5 attempts per 15-minute window per email+IP pair. Authentication failures return a generic "invalid email or password" message regardless of whether the email exists.
**Reasoning:** Prevents brute-force credential guessing and account enumeration with minimal implementation cost.

## ADR-018: Password policy
**Status:** Accepted.
**Decision:** Passwords must be at least 10 characters. No character-class complexity rule (uppercase/symbol/etc.) is enforced in Release 1.
**Reasoning:** Length-over-complexity is consistent with current password-security guidance and avoids contrived frontend validation rules that add implementation time without a corresponding real security gain at this scale.
