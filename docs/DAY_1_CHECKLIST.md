# Day 1 — Foundation and Planning Checklist

**Rule:** No application feature coding until the foundation review is complete. Repository initialization and documentation setup are allowed after approval.

## Phase A — Product definition
- [ ] Confirm SplitWiseX name and product description.
- [ ] Confirm Release 1 scope.
- [ ] Confirm Release 2 deferred scope.
- [ ] Review functional requirements.
- [ ] Review non-functional requirements.
- [ ] Confirm acceptance criteria.

## Phase B — Architecture
- [ ] Approve modular monolith.
- [ ] Approve frontend/backend responsibilities.
- [ ] Approve service/repository separation.
- [ ] Approve API versioning and error format.
- [ ] Confirm authentication/session design.
- [ ] Confirm FX provider adapter contract.

## Phase C — Financial rules
- [ ] Confirm group base currency policy.
- [ ] Confirm rate direction and normalization.
- [ ] Confirm FX snapshot fields.
- [ ] Confirm currency precision metadata source.
- [ ] Confirm deterministic remainder allocation.
- [ ] Confirm balance ledger sign convention.
- [ ] Confirm settlement validation and idempotency.
- [ ] Review examples with hand-calculated expected results.

## Phase D — Database design
- [ ] Review users, groups, group_members.
- [ ] Review expenses and expense_splits.
- [ ] Review settlements.
- [ ] Review indexes and uniqueness constraints.
- [ ] Review soft-delete and audit policy.
- [ ] Confirm deferred Release 2 tables.

## Phase E — Development environment
- [ ] Verify Git installation.
- [ ] Verify Python version.
- [ ] Verify Node.js and npm versions.
- [ ] Verify PostgreSQL availability or managed database plan.
- [ ] Select package/dependency locking approach.
- [ ] Define `.env.example` without secrets.
- [ ] Define formatting, linting, and test commands.

## Phase F — Repository foundation
- [ ] Create GitHub repository.
- [ ] Add `.gitignore` and `.editorconfig`.
- [ ] Add `README.md` and `AGENTS.md`.
- [ ] Add all approved documentation.
- [ ] Add issue/task labels or a GitHub Project if useful.
- [ ] Review staged diff.
- [ ] Commit the documentation baseline.

## Day 1 exit criteria
- [ ] No unresolved critical financial rule.
- [ ] No unresolved schema ambiguity that blocks implementation.
- [x] API and auth decisions needed for M1/M2 are resolved (ADR-009 accepted). FX provider selection (ADR-008) remains the one explicitly tracked open item, scoped to block only M4.
- [ ] Documentation agrees across files.
- [ ] Repository baseline is committed.
- [ ] `docs/TASKS.md` and `docs/SESSION_LOG.md` reflect actual status.

## Suggested Day 1 timebox
| Activity | Time |
|---|---:|
| Requirements and scope review | 60 min |
| Financial rules and examples | 90 min |
| Architecture and API review | 60 min |
| Database design review | 60 min |
| Environment verification | 45 min |
| Repository/documentation setup | 90 min |
| Final review and session log | 30 min |
