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
6. Backend obtains an FX quote if needed (served from the 120-second in-memory cache when available — ADR-016).
7. Backend stores expense, split rows, and immutable FX snapshot in one transaction.
8. Balances are derived from persisted ledger records on the next read — there is no separate recalculation step or stored balance to update (see §3a).

### Journey C: Settle a debt
1. Member opens group balances.
2. Backend calculates net balances.
3. Backend returns suggested transfers.
4. Members make payment outside the application.
5. An authorized user records the completed transfer; the outstanding balance is re-verified inside the same transaction as the insert to prevent a concurrent duplicate from over-settling.
6. The system stores the settlement; subsequent balance reads reflect it automatically.

## 3. Financial model

### Currency model
- Each group has one base currency, immutable once the group has at least one row in `expenses` or `settlements` (ADR-010).
- An expense has an original amount and currency.
- For an expense in the base currency, applied rate is 1.
- For another currency, the FX provider quote is normalized as `base_currency units per one expense_currency unit`.
- Converted total = original amount × normalized rate.
- The normalized rate and provider timestamp are stored with the expense.
- The original amount and original currency are never overwritten.

### Rounding — floor-then-distribute (ADR-012)
Monetary storage uses PostgreSQL `NUMERIC(20, 6)`; display/allocation precision follows the currency's minor-unit rules (static config, ADR-015). API values are decimal strings to avoid JSON floating-point ambiguity.

**Algorithm:**
1. Compute each participant's true (unrounded) share.
2. **Floor** each true share to the currency's minor-unit precision.
3. Compute the shortfall: `target_total − Σ(floored shares)`. Because flooring never rounds up, this shortfall is always `>= 0` and always less than one minor unit times the number of participants.
4. Distribute the shortfall one minor unit at a time to participants ordered by **largest fractional remainder first**; ties are broken by **ascending user ID**.
5. The resulting shares sum exactly to the target total by construction — no overshoot case can occur, because step 2 never produces a sum greater than the target.

**Worked example — undershoot (the common case):** ₹100.00 split equally 3 ways. True shares: 33.333...repeating each. Floored: 33.33 × 3 = 99.99, shortfall = ₹0.01. Fractional remainders: 0.333... for all three (tied) → ascending-UUID tiebreak assigns the paisa to the lowest UUID. Final: 33.34, 33.33, 33.33 = 100.00 exactly.

**Worked example — why "round each share, then patch" is unsafe, and why flooring first avoids it:** €100 split equally 3 ways at an FX rate of 90.123456 INR/EUR. Base total = ₹9012.3456, target (rounded to paise) = ₹9012.35. True equal shares: 3004.1152 each.
- *Naive round-then-patch:* rounding each share independently gives 3004.12 × 3 = 9012.36 — **one paisa over** the target, and the rule as originally worded ("assign residual minor units deterministically") gives no instruction for which participant gives a paisa back.
- *Floor-then-distribute:* floor each share first: 3004.11 × 3 = 9012.33, shortfall = ₹0.02. Distribute 2 minor units to the two largest-remainder participants (all tied at .1152 here, so ascending UUID picks the first two). Final: 3004.12, 3004.12, 3004.11 = 9012.35 exactly. The algorithm never needs a "give a unit back" rule, because flooring can only undershoot or hit the target exactly — never overshoot.

Any residual distribution step therefore only ever *adds* minor units, never subtracts them. The applied FX rate is retained at full stored precision and is not rounded to display precision for storage.

### Balance convention
Chosen convention (unchanged from original — verified correct by worked proof below):
- Expense contribution: add the expense's group-base amount to the payer's credit.
- Expense obligation: subtract each participant's group-base share from that participant's balance.
- Settlement: if debtor A pays creditor B, add the settlement amount to A's balance and subtract it from B's balance.
- Positive = creditor; negative = debtor.
- Sum of all member balances remains zero.

Equivalent formula:
`balance = paid_contributions - assigned_shares + settlements_paid - settlements_received`

**Proof of zero-sum invariant:** for any single expense, `Σ(paid_contributions) = Σ(assigned_shares)` across all members, because the payer's full contribution equals the sum of all participant shares by construction (expense-split validation enforces this). For any single settlement, `Σ(settlements_paid) = Σ(settlements_received)` across all members, because one settlement of amount X adds X to exactly one payer's `settlements_paid` and X to exactly one receiver's `settlements_received`. Both pairs of terms cancel in aggregate across any number of expenses and settlements, so the group-wide sum of balances is always exactly zero — this holds algebraically, not just in typical cases.

A settlement is only valid up to the outstanding amount between the parties (re-verified transactionally at insert time to prevent concurrent over-settlement — see §3a).

### §3a — Expense edits, deletions, and settlement interaction
Balances are **derived, not stored** (see DATABASE_DESIGN.md §1). Balance queries sum `expenses` (excluding `deleted_at IS NOT NULL` rows) joined to `expense_splits`, and `settlements` (excluding `status = 'reversed'` rows). Editing or deleting an expense requires no separate "recalculation" write — the next balance read reflects the current state of these rows automatically.

If only an expense amount changes, preserve its existing FX snapshot and recalculate the base amount using the saved rate. Edits to fields that do not require conversion also preserve the snapshot. A currency change fetches and saves a new FX quote unless the new currency is the group's base currency, which uses rate 1.

If an expense is edited after a settlement referencing the same pair of members already exists, the system does **not** retroactively block the edit or attempt to reconcile the prior settlement against the new amount. Example: A owes B ₹500 for an expense; B records a ₹500 settlement; A then edits the expense down to ₹300. The derived balance now correctly shows B owing A ₹200 (the settlement overshot the corrected amount). This is expected, correct behavior for a ledger with an immutable settlement history — the UI must present this as a normal balance, not an error, since nothing is actually broken: the books are simply re-balanced by the edit.

### Debt simplification
- Partition members into creditors (positive balances) and debtors (negative balances).
- Repeatedly match one debtor with one creditor.
- Transfer amount is the minimum of debtor's amount owed and creditor's amount receivable.
- Reduce both remaining amounts and continue until all are zero at currency minor-unit precision.
- Deterministic ordering makes suggestions stable.
- Suggested transfers are recommendations, not actual payment records.
- This greedy approach minimizes the number of transfers for a simple net-balance settlement, but is not guaranteed to find the globally minimum transfer count for every constrained payment scenario.

## 4. Expense split methods
- Equal: divide total among selected participants using the floor-then-distribute algorithm in §3.
- Exact: user supplies each participant share; sum must equal total exactly (see API_DOCUMENTATION.md for request schema).
- Percentage: user supplies percentages; sum must equal 100% within defined precision; calculated shares are allocated using the same floor-then-distribute algorithm (see API_DOCUMENTATION.md for request schema).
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
- Password hashing with Argon2id; minimum 10-character password length, no further complexity rule enforced in Release 1 (ADR-018).
- JWT access tokens held in frontend memory only; no refresh-token persistence in Release 1; access-token lifetime is 45 minutes (ADR-009).
- Login attempts rate-limited to 5 per 15-minute window per email+IP pair; authentication failures return a generic message regardless of whether the email exists (ADR-017).
- Validate group membership for every group-scoped request.
- Do not expose other users' private profile fields.
- Apply upload limits and validate content types when receipt upload is introduced.
- Configure CORS for known frontend origins only.
- Use HTTPS in deployed environments; database connections use `sslmode=require` (or provider equivalent) in production.
- Do not log passwords, access tokens, or sensitive receipt contents.

## 7. Failure behaviour
- FX unavailable: reject new non-base-currency expense creation with a clear retryable error; base-currency expenses remain available.
- Database transaction failure: rollback all expense/split writes.
- Duplicate settlement request: compare the incoming normalized payload's semantically relevant fields with the original request. The same group key and same normalized payload return the original settlement record and original response status; a different normalized payload for that key returns HTTP 409 (ADR-014).
- Concurrent settlement requests: the outstanding balance is re-verified inside the same transaction as the insert, preventing two concurrent requests from jointly exceeding it.
- Unauthorized group access: return 404 or 403 consistently without leaking resource details.
- Invalid split: reject before persistence.
- Member removal with nonzero balance: reject with the member's current outstanding balance included in the error response (ADR-011).

## 8. Release gates
- Gate 1: foundation approved.
- Gate 2: auth and group access tests pass.
- Gate 3: financial engine invariants pass.
- Gate 4: frontend integration passes.
- Gate 5: deployment smoke tests pass.
