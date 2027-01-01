# API Contract Plan — SplitWiseX

Base path: `/api/v1`

This document defines planned endpoints, not implemented endpoints. FastAPI OpenAPI output becomes the executable contract after implementation.

## Conventions
- UUID path identifiers.
- UTC ISO 8601 timestamps.
- Monetary amounts and FX rates are decimal strings.
- Authenticated routes use bearer authentication.
- Paginated lists should return `items`, `next_cursor` or equivalent pagination metadata.
- Errors use `{ "error": { "code": "CODE", "message": "Human-readable message", "details": {} } }`.

## Authentication
| Method | Path | Purpose |
|---|---|---|
| POST | `/auth/register` | Register |
| POST | `/auth/login` | Authenticate |
| POST | `/auth/refresh` | Refresh session, if refresh-token design is adopted |
| POST | `/auth/logout` | Revoke session, if supported |
| GET | `/users/me` | Current user |
| PATCH | `/users/me` | Update profile |

## Groups
| Method | Path | Purpose |
|---|---|---|
| POST | `/groups` | Create group |
| GET | `/groups` | List current user's groups |
| GET | `/groups/{group_id}` | Group details |
| PATCH | `/groups/{group_id}` | Update group name/settings |
| GET | `/groups/{group_id}/members` | List members |
| POST | `/groups/{group_id}/members` | Add existing user |
| DELETE | `/groups/{group_id}/members/{user_id}` | Remove member, subject to financial rules |

## Expenses
| Method | Path | Purpose |
|---|---|---|
| POST | `/groups/{group_id}/expenses` | Create expense |
| GET | `/groups/{group_id}/expenses` | List group expenses |
| GET | `/expenses/{expense_id}` | Expense detail |
| PATCH | `/expenses/{expense_id}` | Edit expense |
| DELETE | `/expenses/{expense_id}` | Soft-delete expense |

Example create request:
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

Example response fields:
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
| GET | `/groups/{group_id}/balances` | Net balances |
| GET | `/groups/{group_id}/settlements/suggested` | Suggested transfers |
| POST | `/groups/{group_id}/settlements` | Record completed settlement |
| GET | `/groups/{group_id}/settlements` | Settlement history |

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
| GET | `/fx/quote?from=EUR&to=INR` | Obtain a current quote |

A quote endpoint is informational. Expense creation must independently validate and persist the actual quote used for that expense.

## Authorization rules
- Users can access only groups where they are active members.
- Only owners can perform owner-only membership/settings operations.
- Payer and split participants must be active members.
- Expense mutation must be allowed by the documented creator/owner policy.
- Settlement payer and receiver must belong to the group.
- Never rely on frontend visibility as authorization.
