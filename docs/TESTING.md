# Testing Strategy — SplitWiseX

## 1. Testing goals
Prove financial invariants, access control, API correctness, and core user workflows. A UI that renders is not sufficient evidence of correctness.

## 2. Backend unit tests
- Equal split with exact division.
- Equal split with minor-unit remainder.
- Exact split sum validation.
- Percentage split validation and rounding.
- FX normalization direction.
- Base-currency rate equals one.
- Balance calculation.
- Settlement ledger direction.
- Debt simplification.
- Negative, zero, and excessive amounts.
- Unsupported currency and unavailable provider.
- Floor-then-distribute rounding: verify both the undershoot case (equal split with a repeating decimal) and the scenario that would overshoot under naive round-then-patch (FX-converted equal split producing a rounding total above target if rounded independently).

## 3. Backend integration tests
- Registration and login.
- Duplicate email rejection.
- Protected route access.
- Group creation and membership.
- Cross-group access denial.
- Expense creation transaction.
- Expense edit/delete balance recalculation.
- Settlement idempotency and over-settlement rejection.
- Member removal rejected while balance is nonzero; succeeds once balance reaches zero.
- Two concurrent settlement requests between the same pair cannot jointly exceed the outstanding balance.
- A repeated settlement request with the same `idempotency_key` and same payload returns the original record; reuse with a different payload returns HTTP 409.
- Editing an expense after a related settlement already exists produces a correctly reversed (not blocked) cross-member balance.
- Migration/schema smoke tests.

## 4. Frontend tests
- Form validation.
- Split preview.
- Currency amount display.
- Authenticated route behaviour.
- Group and expense loading/error/empty states.
- Balance and settlement rendering.

## 5. End-to-end smoke scenarios
1. Register user A, B, and C.
2. A creates a group with INR base currency.
3. A adds B and C.
4. A records a EUR 100 expense shared equally by all three.
5. Verify the stored FX snapshot and three shares.
6. Verify group-base balances sum to zero.
7. Verify suggested settlements preserve each net balance.
8. Record one settlement and verify balances update.
9. Verify a non-member cannot access the group.

## 6. Financial invariants
- Sum of original split shares equals original expense amount.
- Sum of base split shares equals base expense amount.
- Sum of group net balances equals zero.
- No settlement changes the group's total net balance.
- Historical expense FX snapshot does not change after a new quote is fetched.

## 7. Quality gates
Run backend tests, frontend tests, type checking, linting, and migration checks before release. Record actual results and commands; never mark a test passed without running it.
