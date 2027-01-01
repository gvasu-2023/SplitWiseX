# Task Plan — SplitWiseX

Statuses: `TODO`, `IN_PROGRESS`, `BLOCKED`, `DONE`. Do not mark work DONE without evidence.

## M0 — Foundation and planning
- [ ] M0.1 Confirm product name and scope.
- [ ] M0.2 Approve requirements and acceptance criteria.
- [ ] M0.3 Approve architecture.
- [ ] M0.4 Review database entities and financial invariants.
- [x] M0.5 Finalize API conventions and auth strategy. (Resolved: ADR-009, memory-held JWT, no refresh token in Release 1.)
- [ ] M0.6 Select FX provider after checking coverage, terms, and rate semantics.
- [ ] M0.7 Confirm local runtime versions and environment.
- [ ] M0.8 Create repository and documentation baseline.
- [ ] M0.9 Review Day 1 foundation checklist.

## M1 — Project bootstrap
- [ ] M1.1 Initialize React + TypeScript + Vite.
- [ ] M1.2 Initialize FastAPI backend.
- [ ] M1.3 Configure PostgreSQL connection.
- [ ] M1.4 Configure SQLAlchemy and Alembic.
- [ ] M1.5 Add health endpoint and smoke test.
- [ ] M1.6 Add lint/type/test tooling.

## M2 — Authentication and groups
- [ ] M2.1 Implement user model and migration.
- [ ] M2.2 Implement registration and login.
- [ ] M2.3 Implement password hashing and token/session handling.
- [ ] M2.4 Implement group and membership models.
- [ ] M2.5 Implement group APIs and authorization tests.

## M3 — Expense engine
- [ ] M3.1 Implement expense and split models.
- [ ] M3.2 Implement decimal and currency utilities.
- [ ] M3.3 Implement equal split.
- [ ] M3.4 Implement exact split.
- [ ] M3.5 Implement percentage split.
- [ ] M3.6 Implement expense CRUD and transactional tests.

## M4 — FX, balances, settlements
- [ ] M4.1 Implement FX provider interface.
- [ ] M4.2 Integrate and test selected provider.
- [ ] M4.3 Persist FX snapshots.
- [ ] M4.4 Implement balance ledger calculation.
- [ ] M4.5 Implement settlement suggestions.
- [ ] M4.6 Implement settlement recording and idempotency.
- [ ] M4.7 Test all financial invariants.

## M5 — Frontend core
- [ ] M5.1 Build app shell and navigation.
- [ ] M5.2 Build authentication screens.
- [ ] M5.3 Build group screens.
- [ ] M5.4 Build expense form and split preview.
- [ ] M5.5 Build balances and settlement screens.
- [ ] M5.6 Build dashboard and responsive states.

## M6 — Release validation
- [ ] M6.1 Integration and end-to-end tests.
- [ ] M6.2 Security and configuration review.
- [ ] M6.3 Deploy database, backend, and frontend.
- [ ] M6.4 Run production smoke tests.
- [ ] M6.5 Complete README and screenshots.
- [ ] M6.6 Tag MVP release.

## Deferred — Release 2
- [ ] Receipt upload and OCR.
- [ ] Recurring bills and reminder scheduler.
- [ ] Debt graph visualization.
- [ ] Reports and exports.
- [ ] Email and real-time notifications.
