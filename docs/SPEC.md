# Product and Technical Specification — SplitWiseX

## 1. Product summary
SplitWiseX helps groups share expenses and settle balances. Every group has a base currency. Expenses retain their original currency and are converted into the group base currency using a saved FX quote.

## 2. Core user journeys

### Journey A: Create a group
1. User registers and signs in.
2. User creates a group with name and base currency.
3. Creator becomes owner and first member.
4. Owner adds existing users.
5. Members see the group in their group list.

### Journey B: Add an expense
1. Member selects a group.
2. Member enters description, category, date, payer, amount, and currency.
3. Member selects participants and split method.
4. Frontend previews shares and conversion.
5. Backend validates membership and split totals.
6. Backend obtains an FX quote if needed.
7. Backend stores expense, split rows, and immutable FX snapshot in one transaction.
8. Balances are recalculated from persisted ledger records.

### Journey C: Settle a debt
1. Member opens group balances.
2. Backend calculates net balances.
3. Backend returns suggested transfers.
4. Members make payment outside the application.
5. An authorized user records the completed transfer.
6. The system stores the settlement and recalculates outstanding balances.

## 3. Financial model

### Currency model
- Each group has one base currency.
- An expense has an original amount and currency.
- For an expense in the base currency, applied rate is 1.
- For another currency, the FX provider quote is normalized as `base_currency units per one expense_currency unit`.
- Converted total = original amount × normalized rate.
- The normalized rate and provider timestamp are stored with the expense.
- The original amount and original currency are never overwritten.

### Rounding
- Monetary storage uses PostgreSQL `NUMERIC(20, 6)` initially; display precision follows the currency's minor-unit rules.
- API values are decimal strings to avoid JSON floating-point ambiguity.
- Currency metadata determines display/minor-unit precision.
- Split allocations are calculated at the currency's minor-unit precision using a deterministic largest-remainder allocation.
- Any residual minor units are assigned deterministically (stable participant ordering) so the sum is exact.
- Converted group-base amounts are rounded to the base currency's minor unit. Participant base-currency shares are allocated so they sum exactly to the converted total.
- The applied FX rate is retained at sufficient precision and is not rounded to display precision for storage.

### Balance convention
For each member:
`net_balance = amount_paid_for_group_expenses - assigned_expense_shares - net_settlement_outflow + net_settlement_inflow` is not the chosen formula because settlement direction can be misinterpreted. The implementation must instead use a clearly tested ledger convention.

Chosen convention:
- Expense contribution: add the expense's group-base amount to the payer's credit.
- Expense obligation: subtract each participant's group-base share from that participant's balance.
- Settlement: if debtor A pays creditor B, add the settlement amount to A's balance and subtract it from B's balance, reducing A's negative balance and B's positive balance.
- Positive = creditor; negative = debtor.
- Sum of all member balances remains zero.

Equivalent formula:
`balance = paid_contributions - assigned_shares + settlements_paid - settlements_received`

A settlement is only valid up to the outstanding amount between the parties under the MVP validation policy. The system must reject over-settlement unless a future explicit credit policy is introduced.

### Debt simplification
- Partition members into creditors (positive balances) and debtors (negative balances).
- Repeatedly match one debtor with one creditor.
- Transfer amount is the minimum of debtor's amount owed and creditor's amount receivable.
- Reduce both remaining amounts and continue until all are zero at currency minor-unit precision.
- Deterministic ordering makes suggestions stable.
- Suggested transfers are recommendations, not actual payment records.
- This greedy approach minimizes the number of transfers for a simple net-balance settlement, but is not guaranteed to find the globally minimum transfer count for every constrained payment scenario.

## 4. Expense split methods
- Equal: divide total among selected participants with deterministic minor-unit remainder allocation.
- Exact: user supplies each participant share; sum must equal total.
- Percentage: user supplies percentages; sum must equal 100% within defined precision; calculated shares are allocated to minor units deterministically.
- Payer is not automatically excluded from participants. A payer can also owe a share.
- MVP supports one payer per expense.

## 5. API conventions
- Prefix: `/api/v1`.
- JSON request/response.
- Money and rates serialized as decimal strings.
- Dates use ISO 8601.
- Timestamps use UTC ISO 8601.
- UUID identifiers.
- Standard error envelope: `{ "error": { "code": "...", "message": "...", "details": {} } }`.
- Pagination is required for list endpoints once datasets can grow.

## 6. Security and privacy
- Password hashing with Argon2id.
- Short-lived access tokens; refresh-token strategy must be selected before auth implementation.
- Validate group membership for every group-scoped request.
- Do not expose other users' private profile fields.
- Apply upload limits and validate content types when receipt upload is introduced.
- Configure CORS for known frontend origins only.
- Use HTTPS in deployed environments.
- Do not log passwords, access tokens, or sensitive receipt contents.

## 7. Failure behaviour
- FX unavailable: reject new non-base-currency expense creation with a clear retryable error; base-currency expenses remain available.
- Database transaction failure: rollback all expense/split writes.
- Duplicate settlement request: return the existing result or a conflict response based on idempotency key policy.
- Unauthorized group access: return 404 or 403 consistently without leaking resource details.
- Invalid split: reject before persistence.

## 8. Release gates
- Gate 1: foundation approved.
- Gate 2: auth and group access tests pass.
- Gate 3: financial engine invariants pass.
- Gate 4: frontend integration passes.
- Gate 5: deployment smoke tests pass.
