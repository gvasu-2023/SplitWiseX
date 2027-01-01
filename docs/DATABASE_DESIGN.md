# Database Design — SplitWiseX

## 1. Conventions
- Primary keys: UUID.
- Timestamps: timezone-aware UTC.
- Money: `NUMERIC(20, 6)` in persistence; currency-specific minor-unit rounding in domain logic.
- Rates: `NUMERIC(24, 12)` or higher precision as provider needs.
- Currency: ISO 4217 three-letter code. Supported codes and their minor-unit precision are a static backend configuration module (`app/core/currencies.py` or equivalent), not a database table (ADR-015).
- Use foreign keys and indexes for all common relationship paths.
- Every foreign key referencing `users`, `groups`, `expenses`, `expense_splits`, or `settlements` uses `ON DELETE RESTRICT` (ADR-013) — no hard-delete path should ever silently cascade through financial history.
- Use soft removal or status flags where historical financial records must remain auditable.
- **Balances are derived, not stored.** No `balances` table exists anywhere in this schema. Net balances and suggested settlements are always computed on read by summing `expenses`, `expense_splits`, and `settlements` (excluding soft-deleted expenses and `reversed` settlements — see §2 `settlements`). An expense edit or deletion never requires a separate "recalculation" write; the next balance read simply reflects the current rows.

## 2. Tables

### users
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| name | VARCHAR(120) | NOT NULL |
| email | VARCHAR(320) | NOT NULL, UNIQUE (normalized: lowercase + trimmed whitespace) |
| password_hash | TEXT | NOT NULL |
| is_active | BOOLEAN | NOT NULL, default true |
| created_at | TIMESTAMPTZ | NOT NULL |
| updated_at | TIMESTAMPTZ | NOT NULL |

### groups
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| name | VARCHAR(120) | NOT NULL |
| base_currency | CHAR(3) | NOT NULL |
| created_by | UUID | FK users, ON DELETE RESTRICT |
| created_at | TIMESTAMPTZ | NOT NULL |
| updated_at | TIMESTAMPTZ | NOT NULL |

`base_currency` is mutable only while the group has zero rows in both `expenses` and `settlements`; once either exists, application logic must reject any change (ADR-010).

### group_members
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| group_id | UUID | FK groups, ON DELETE RESTRICT |
| user_id | UUID | FK users, ON DELETE RESTRICT |
| role | VARCHAR(20) | owner/member |
| status | VARCHAR(20) | active/removed |
| joined_at | TIMESTAMPTZ | NOT NULL |
| removed_at | TIMESTAMPTZ | nullable |

Unique constraint: `(group_id, user_id)` for the membership record. Index `(user_id, status)` and `(group_id, status)`. A member's status may only transition to `removed` if that member's derived net balance in the group is exactly zero at the time of the request (ADR-011); the API enforces this, returning the member's current outstanding balance in the error response if nonzero.

### expenses
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| group_id | UUID | FK groups, ON DELETE RESTRICT |
| created_by | UUID | FK users, ON DELETE RESTRICT |
| payer_id | UUID | FK users, ON DELETE RESTRICT |
| description | VARCHAR(240) | NOT NULL |
| category | VARCHAR(60) | nullable |
| original_amount | NUMERIC(20,6) | > 0 |
| original_currency | CHAR(3) | NOT NULL |
| base_amount | NUMERIC(20,6) | > 0 |
| base_currency | CHAR(3) | NOT NULL |
| fx_rate | NUMERIC(24,12) | > 0 |
| fx_provider | VARCHAR(80) | NOT NULL |
| fx_effective_at | TIMESTAMPTZ | nullable |
| fx_retrieved_at | TIMESTAMPTZ | NOT NULL |
| split_method | VARCHAR(20) | equal/exact/percentage |
| expense_date | DATE | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |
| updated_at | TIMESTAMPTZ | NOT NULL |
| deleted_at | TIMESTAMPTZ | nullable |

The `base_currency` should match the group's base currency at expense creation. Editing an expense updates this row and replaces its `expense_splits` rows in the same transaction. If only the amount changes, preserve the existing FX snapshot and recalculate `base_amount` using the saved `fx_rate`; edits to other fields that do not require conversion also preserve the snapshot. If the expense currency changes to a non-base currency, fetch and save a new FX quote. If it changes to the group's base currency, use `fx_rate = 1` without an external quote. Balance reads exclude rows where `deleted_at IS NOT NULL`.

### expense_splits
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| expense_id | UUID | FK expenses, ON DELETE RESTRICT |
| user_id | UUID | FK users, ON DELETE RESTRICT |
| original_share | NUMERIC(20,6) | >= 0 |
| base_share | NUMERIC(20,6) | >= 0 |
| percentage | NUMERIC(9,6) | nullable |
| created_at | TIMESTAMPTZ | NOT NULL |

Unique constraint: `(expense_id, user_id)`. The sum of `original_share` must equal expense original amount; the sum of `base_share` must equal expense base amount after allocation. Enforce in service logic and tests because a normal row-level CHECK cannot validate sums across rows. Allocation uses the floor-then-distribute algorithm in ADR-012/SPEC.md §3.

### settlements
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| group_id | UUID | FK groups, ON DELETE RESTRICT |
| payer_id | UUID | FK users, ON DELETE RESTRICT |
| receiver_id | UUID | FK users, ON DELETE RESTRICT |
| amount | NUMERIC(20,6) | > 0 |
| currency | CHAR(3) | group base currency in MVP |
| status | VARCHAR(20) | completed/reversed |
| note | VARCHAR(240) | nullable |
| created_by | UUID | FK users, ON DELETE RESTRICT |
| idempotency_key | VARCHAR(100) | NOT NULL, client-supplied |
| settled_at | TIMESTAMPTZ | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |

Constraints:
- `CHECK (payer_id <> receiver_id)`.
- `UNIQUE (group_id, idempotency_key)` (ADR-014). For a repeated key, compare the incoming normalized payload with the original request's semantically relevant fields before returning a stored result. The same key and same normalized payload return the original settlement record and original response status; the same key with a different normalized payload returns HTTP 409. A retry must not create a second settlement.
- In the same database transaction, lock the relevant `group_members` rows in a consistent order, recalculate balances after acquiring the locks, validate that both parties are active group members and the payment does not exceed the outstanding debt, then insert the settlement. This prevents concurrent requests from jointly over-settling; a read-check-insert without these locks and the post-lock recalculation is a race condition.
- Balance reads exclude rows where `status = 'reversed'`.

## 3. Deferred tables
- `exchange_rates`: optional provider cache, keyed by currency pair and effective timestamp — superseded for Release 1 by the in-memory quote cache (ADR-016); the expense row itself still contains the immutable applied snapshot regardless.
- `receipts`: file metadata and OCR status; deferred to Release 2.
- `recurring_bills`: recurrence definition; deferred to Release 2.
- `notifications`: in-app notification records; deferred to Release 2.
- `refresh_tokens` / `auth_sessions`: not needed in Release 1 per ADR-009 (no refresh-token persistence); revisit if refresh tokens are added in Release 2.

## 4. Relationship diagram

```mermaid
erDiagram
    USERS ||--o{ GROUPS : creates
    USERS ||--o{ GROUP_MEMBERS : joins
    GROUPS ||--o{ GROUP_MEMBERS : contains
    GROUPS ||--o{ EXPENSES : records
    USERS ||--o{ EXPENSES : pays
    USERS ||--o{ EXPENSES : creates
    EXPENSES ||--|{ EXPENSE_SPLITS : allocates
    USERS ||--o{ EXPENSE_SPLITS : owes
    GROUPS ||--o{ SETTLEMENTS : contains
    USERS ||--o{ SETTLEMENTS : pays
    USERS ||--o{ SETTLEMENTS : receives
```

## 5. Indexing
- `users(email)` unique.
- `group_members(user_id, status)`.
- `group_members(group_id, status)`.
- `expenses(group_id, expense_date DESC)`.
- `expenses(payer_id)`.
- `expense_splits(user_id, expense_id)`.
- `settlements(group_id, settled_at DESC)`.
- `settlements(group_id, idempotency_key)` unique (ADR-014).

## 6. Deletion and audit policy
Do not hard-delete users or financial records in normal application flows — enforced at the schema level via `ON DELETE RESTRICT` on every financial foreign key (ADR-013), not just by convention. Group member removal changes membership status and is blocked while the member's derived balance is nonzero (ADR-011). Expense deletion is soft deletion (`deleted_at`) and is excluded from balance reads. Settlement reversal is represented by `status = 'reversed'` rather than deleting history, and reversed settlements are excluded from balance reads.
