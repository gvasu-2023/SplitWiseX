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
