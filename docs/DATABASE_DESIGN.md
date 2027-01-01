# Database Design — SplitWiseX

## 1. Conventions
- Primary keys: UUID.
- Timestamps: timezone-aware UTC.
- Money: `NUMERIC(20, 6)` in persistence; currency-specific minor-unit rounding in domain logic.
- Rates: `NUMERIC(24, 12)` or higher precision as provider needs.
- Currency: ISO 4217 three-letter code.
- Use foreign keys and indexes for all common relationship paths.
- Use soft removal or status flags where historical financial records must remain auditable.

## 2. Tables

### users
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| name | VARCHAR(120) | NOT NULL |
| email | VARCHAR(320) | NOT NULL, UNIQUE (normalized) |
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
| created_by | UUID | FK users |
| created_at | TIMESTAMPTZ | NOT NULL |
| updated_at | TIMESTAMPTZ | NOT NULL |

### group_members
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| group_id | UUID | FK groups |
| user_id | UUID | FK users |
| role | VARCHAR(20) | owner/member |
| status | VARCHAR(20) | active/removed |
| joined_at | TIMESTAMPTZ | NOT NULL |
| removed_at | TIMESTAMPTZ | nullable |

Unique constraint: `(group_id, user_id)` for the membership record. Index `(user_id, status)` and `(group_id, status)`.

### expenses
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| group_id | UUID | FK groups |
| created_by | UUID | FK users |
| payer_id | UUID | FK users |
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

The `base_currency` should match the group's base currency at expense creation. Changing a group's base currency after expenses exist is out of MVP scope; if later supported, it requires a migration/revaluation policy.

### expense_splits
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| expense_id | UUID | FK expenses |
| user_id | UUID | FK users |
| original_share | NUMERIC(20,6) | >= 0 |
| base_share | NUMERIC(20,6) | >= 0 |
| percentage | NUMERIC(9,6) | nullable |
| created_at | TIMESTAMPTZ | NOT NULL |

Unique constraint: `(expense_id, user_id)`. The sum of `original_share` must equal expense original amount; the sum of `base_share` must equal expense base amount after allocation. Enforce in service logic and tests because a normal row-level CHECK cannot validate sums across rows.

### settlements
| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| group_id | UUID | FK groups |
| payer_id | UUID | FK users |
| receiver_id | UUID | FK users |
| amount | NUMERIC(20,6) | > 0 |
| currency | CHAR(3) | group base currency in MVP |
| status | VARCHAR(20) | completed/reversed |
| note | VARCHAR(240) | nullable |
| created_by | UUID | FK users |
| idempotency_key | VARCHAR(100) | nullable, unique per creator/group policy |
| settled_at | TIMESTAMPTZ | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |

Constraint: payer and receiver must differ. Application service validates both are group members and that the payment does not exceed the allowed outstanding debt.

## 3. Deferred tables
- `exchange_rates`: optional provider cache, keyed by currency pair and effective timestamp. The expense row itself contains the immutable applied snapshot.
- `receipts`: file metadata and OCR status; deferred to Release 2.
- `recurring_bills`: recurrence definition; deferred to Release 2.
- `notifications`: in-app notification records; deferred to Release 2.
- `refresh_tokens` or `auth_sessions`: depends on final token/session strategy.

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
- Unique idempotency constraint scoped to the chosen policy.

## 6. Deletion and audit policy
Do not hard-delete users or financial records in normal application flows. Group member removal changes membership status. Expense deletion is soft deletion and must be reflected consistently in balances. Settlement reversal should be represented explicitly rather than deleting history.
