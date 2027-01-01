# API Contract Plan — SplitWiseX

Base path: `/api/v1`

This document defines planned endpoints, not implemented endpoints. FastAPI OpenAPI output becomes the executable contract after implementation.

## Conventions
- UUID path identifiers.
- UTC ISO 8601 timestamps.
- Monetary amounts and FX rates are decimal strings.
- Authenticated routes use bearer authentication (JWT access token held in frontend memory; see ADR-009 — no refresh token in Release 1).
- Paginated lists should return `items`, `next_cursor` or equivalent pagination metadata.
- Errors use `{ "error": { "code": "CODE", "message": "Human-readable message", "details": {} } }`.

## Authentication
| Method | Path | Purpose |
|---|---|---|
| POST | `/auth/register` | Register. Rejects passwords under 10 characters (ADR-018). |
| POST | `/auth/login` | Authenticate. Rate-limited to 5 attempts per 15 minutes per email+IP; returns a generic "invalid email or password" message on failure regardless of whether the email exists (ADR-017). |
| GET | `/users/me` | Current user |
| PATCH | `/users/me` | Update profile |

No `/auth/refresh` or `/auth/logout` endpoint exists in Release 1 — there is no server-side session or refresh token to revoke (ADR-009). Logging out is a frontend-only action (discard the in-memory token).

## Currencies
| Method | Path | Purpose |
|---|---|---|
| GET | `/currencies` | List supported ISO 4217 codes with minor-unit precision, sourced from the static backend config (ADR-015). Lets the frontend populate currency selectors without duplicating the backend's list by hand. |

## Groups
| Method | Path | Purpose |
|---|---|---|
| POST | `/groups` | Create group |
| GET | `/groups` | List current user's groups |
| GET | `/groups/{group_id}` | Group details |
| PATCH | `/groups/{group_id}` | Update group name/settings. Rejects a `base_currency` change if the group has any row in `expenses` or `settlements` (ADR-010). |
| GET | `/groups/{group_id}/members` | List members |
| POST | `/groups/{group_id}/members` | Add existing user |
| DELETE | `/groups/{group_id}/members/{user_id}` | Deactivate membership. Returns `409` with the member's current outstanding balance in `error.details.outstanding_balance` if nonzero (ADR-011). Succeeds (sets `status = 'removed'`) only when the balance is exactly zero. |

## Expenses
| Method | Path | Purpose |
|---|---|---|
| POST | `/groups/{group_id}/expenses` | Create expense |
| GET | `/groups/{group_id}/expenses` | List group expenses |
| GET | `/expenses/{expense_id}` | Expense detail |
| PATCH | `/expenses/{expense_id}` | Edit expense. Replaces expense_splits rows in the same transaction. If only the amount changes, preserves the existing FX snapshot and recalculates the base amount using the saved rate. Edits to other fields that do not require conversion also preserve the snapshot. A currency change fetches and saves a new FX quote, except when the new currency is the group's base currency, which uses rate 1. Does not modify prior settlements; balances may change as a normal consequence (see SPEC.md §3a). |
| DELETE | `/expenses/{expense_id}` | Soft-delete expense (sets `deleted_at`); excluded from subsequent balance reads. |

Example create request — **equal split**:
```json
{
  "description": "Dinner",
  "category": "Food",
  "payer_id": "UUID",
  "amount": "100.00",
  "currency": "EUR",
  "expense_date": "2027-01-01",
  "split_method": "equal",
  "participants": [
    {"user_id": "UUID"},
    {"user_id": "UUID"},
    {"user_id": "UUID"}
  ]
}
```

Example create request — **exact split** (each participant's `amount` in the expense's original currency; the sum must equal the expense total exactly):
```json
{
  "description": "Dinner",
  "category": "Food",
  "payer_id": "UUID",
  "amount": "100.00",
  "currency": "EUR",
  "expense_date": "2027-01-01",
  "split_method": "exact",
  "participants": [
    {"user_id": "UUID", "amount": "40.00"},
    {"user_id": "UUID", "amount": "35.00"},
    {"user_id": "UUID", "amount": "25.00"}
  ]
}
```

Example create request — **percentage split** (each participant's `percentage`; the sum must equal 100.00 within the currency's precision; resulting shares are allocated via the floor-then-distribute algorithm in SPEC.md §3):
```json
{
  "description": "Dinner",
  "category": "Food",
  "payer_id": "UUID",
  "amount": "100.00",
  "currency": "EUR",
  "expense_date": "2027-01-01",
  "split_method": "percentage",
  "participants": [
    {"user_id": "UUID", "percentage": "50.00"},
    {"user_id": "UUID", "percentage": "30.00"},
    {"user_id": "UUID", "percentage": "20.00"}
  ]
}
```

Example response fields (all split methods share the same response shape):
```json
{
  "id": "UUID",
  "original_amount": "100.00",
  "original_currency": "EUR",
  "base_amount": "9000.00",
  "base_currency": "INR",
  "fx_rate": "90.000000000000",
  "fx_provider": "provider-id",
  "fx_retrieved_at": "2027-01-01T12:00:00Z"
}
```

The example rate and amounts are illustrative only, not live FX data.

## Balances and settlements
| Method | Path | Purpose |
|---|---|---|
| GET | `/groups/{group_id}/balances` | Net balances, derived live from ledger rows (no stored balance table). |
| GET | `/groups/{group_id}/settlements/suggested` | Suggested transfers |
| POST | `/groups/{group_id}/settlements` | Record completed settlement. Requires a client-supplied `idempotency_key`. Before replaying a stored result, compare the incoming normalized payload's semantically relevant fields with the original request. The same key and same normalized payload return the **original** settlement record and original status code; reuse of that key with a different normalized payload returns HTTP `409` (ADR-014). The outstanding balance is re-verified inside the same transaction as the insert to prevent concurrent over-settlement. |
| GET | `/groups/{group_id}/settlements` | Settlement history (excludes `status = 'reversed'` rows from balance impact, though they may still be listed for audit visibility) |

Example settlement create request:
```json
{
  "payer_id": "UUID",
  "receiver_id": "UUID",
  "amount": "200.00",
  "note": "Cash handed over after dinner",
  "idempotency_key": "client-generated-uuid-or-hash"
}
```

Example balance response:
```json
{
  "group_id": "UUID",
  "currency": "INR",
  "balances": [
    {"user_id": "UUID", "net_balance": "6000.00"},
    {"user_id": "UUID", "net_balance": "-3000.00"},
    {"user_id": "UUID", "net_balance": "-3000.00"}
  ]
}
```

## FX
| Method | Path | Purpose |
|---|---|---|
| GET | `/fx/quote?from=EUR&to=INR` | Obtain a current quote, served from the 120-second in-memory cache when available (ADR-016) |

A quote endpoint is informational. Expense creation must independently validate and persist the actual quote used for that expense — the cache never substitutes for the permanent per-expense snapshot.

## Authorization rules
- Users can access only groups where they are active members.
- Only owners can perform owner-only membership/settings operations.
- Payer and split participants must be active members.
- Expense mutation must be allowed by the documented creator/owner policy.
- Settlement payer and receiver must belong to the group.
- Never rely on frontend visibility as authorization.
