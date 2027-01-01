# AGENTS.md — SplitWiseX Engineering Instructions

## Project objective
Build SplitWiseX, a multi-currency group expense and settlement application. The repository documentation is the source of truth. Read `docs/SPEC.md`, `docs/REQUIREMENTS.md`, `docs/ARCHITECTURE.md`, `docs/DATABASE_DESIGN.md`, `docs/DECISIONS.md`, and `docs/TASKS.md` before implementing a feature.

## Current status
Planning only. Do not claim that a feature exists unless it has been implemented and tested. Do not start implementation until the foundation review and M0 acceptance checklist are complete.

## Architecture
- Frontend: React + TypeScript + Vite.
- Backend: Python + FastAPI.
- Database: PostgreSQL.
- ORM and migrations: SQLAlchemy 2.x and Alembic.
- Frontend and backend communicate through a versioned REST API.
- Keep API routing, schemas, business services, repositories, and persistence models separate.

## Engineering rules
1. Use type annotations in Python and strict TypeScript.
2. Validate all external input at API boundaries.
3. Enforce authorization on the server for every group-scoped resource.
4. Never trust a group ID, payer ID, or member ID supplied by the client without checking membership and permissions.
5. Use `Decimal` for money and PostgreSQL `NUMERIC`; never use binary floating point for monetary calculations.
6. Store currency codes as ISO 4217 codes and validate supported currencies.
7. Persist the FX rate, provider, quote/base currencies, and retrieval timestamp used by each expense.
8. Never mutate historical expense conversions when rates refresh.
9. Use database transactions for expense creation/editing and settlement recording.
10. Use Alembic migrations for schema changes. Do not rely on `create_all` in production.
11. Never commit credentials, tokens, local databases, uploaded receipts, or `.env` files.
12. Add tests for business logic and authorization before closing a task.
13. Avoid speculative abstractions and unnecessary dependencies.
14. Keep API error responses consistent and do not expose stack traces or secrets.
15. Update documentation and session logs when decisions or behaviour change.

## Financial invariants
- The sum of participant shares must equal the expense amount in the expense currency.
- The sum of converted participant shares must equal the converted expense total after the defined rounding allocation.
- The sum of net group balances must equal zero, subject only to an explicitly documented minor-unit tolerance (the intended invariant is exact).
- A member's net balance equals paid contributions minus assigned obligations, adjusted for recorded settlements according to the chosen balance convention.
- A settlement must not be recorded twice because of retries.
- Do not mix currencies in one balance calculation. Convert each expense to its group's base currency using its stored snapshot.

## Git workflow
- Use focused commits such as `feat: add group membership`.
- Do not commit broken code or generated secrets.
- Run relevant tests and formatting checks before committing.
- Update `docs/TASKS.md` and `docs/SESSION_LOG.md` as work progresses.

## Definition of done
A task is complete only when acceptance criteria are met, tests pass, authorization is checked, relevant documentation is updated, and the changes are committed.
