# Session Log — SplitWiseX

## 2027-01-01 — Foundation planning initiated

### Objective
Finalize the initial product configuration and define requirements, architecture, database design, API conventions, documentation, and Day 1 checklist before writing application code.

### Confirmed configuration
- Project: SplitWiseX.
- Stack: React + TypeScript + Vite, FastAPI, PostgreSQL.
- Scope: Core MVP first, advanced features later.
- Deployment: Free-tier cloud deployment, subject to provider verification.
- FX: Automatic conversion with saved per-expense rate snapshots.

### Planning decisions
- Modular monolith.
- One base currency per group.
- Original expense amount and currency retained.
- FX snapshot persisted per expense.
- Decimal arithmetic and PostgreSQL NUMERIC.
- Release 1 excludes OCR, recurring reminders, debt graph, and advanced exports.
- Settlement suggestions are distinct from recorded completed settlements.

### Files prepared
- README.md
- AGENTS.md
- docs/REQUIREMENTS.md
- docs/SPEC.md
- docs/ARCHITECTURE.md
- docs/DATABASE_DESIGN.md
- docs/API_DOCUMENTATION.md
- docs/UI_UX_DESIGN.md
- docs/TESTING.md
- docs/DEPLOYMENT.md
- docs/TASKS.md
- docs/DECISIONS.md
- docs/SESSION_LOG.md

### Current status
Planning baseline drafted. No application code, database migration, or deployment has been created.

### Open decisions
- FX provider selection.
- Token refresh/session strategy.
- Exact local Python and Node.js runtime versions.
- Deployment provider selection after checking current free-tier constraints.

### Next action
Review and approve the foundation. Then create the Git repository and bootstrap the development environment.

## 2027-01-01 — Foundation remediation (prepared, not yet applied)

### Objective
Close documentation gaps identified in the foundation audit before application coding begins.

### Decisions added or clarified
- Member removal blocked on nonzero balance; deactivation preserves history (ADR-011).
- Floor-then-distribute rounding algorithm, ascending-user-ID tiebreak (ADR-012).
- ON DELETE RESTRICT on financial foreign keys (ADR-013).
- Client-supplied settlement idempotency key; same-key/same-payload replay returns original record, same-key/different-payload returns HTTP 409 (ADR-014).
- Static currency metadata configuration (ADR-015).
- 120-second in-memory FX quote cache; permanent per-expense snapshot (ADR-016).
- Login rate limiting and generic authentication errors (ADR-017).
- Minimum 10-character password policy (ADR-018).
- ADR-009 resolved: memory-held JWT access tokens, no refresh token in Release 1.
- ADR-010: base currency locks on first row in either `expenses` or `settlements`.
- Expense edits preserve the saved FX rate when only the amount changes; a new quote is fetched only when the original currency changes.

### Files prepared for update
DECISIONS.md, DATABASE_DESIGN.md, SPEC.md, API_DOCUMENTATION.md, ARCHITECTURE.md, UI_UX_DESIGN.md, REQUIREMENTS.md, TESTING.md, DEPLOYMENT.md, .env.example, TASKS.md, DAY_1_CHECKLIST.md.

### Current status
These corrections are packaged but have not yet been applied to the working repository or committed. The existing repository remains unchanged until the apply script is run and the resulting diff is reviewed.

### Remaining open item
ADR-008 (FX provider selection) requires independent research against required currency coverage and current provider terms; it blocks M4 only.

### Next action
Apply the package, review `git diff --check` and `git diff`, then commit the accepted documentation changes. Begin M1 only after the foundation checklist is reviewed.
