# Requirements — SplitWiseX

## 1. Purpose
Provide a reliable way for groups to record shared expenses, calculate individual obligations, and settle debts across multiple currencies.

## 2. Users and roles
- **Registered user:** Can manage their profile, create groups, and participate in groups.
- **Group owner:** Creates a group, manages group settings, and manages membership.
- **Group member:** Can view group data and create expenses according to group policy.
- **Expense payer:** The member who actually paid an expense. Payer and expense creator may differ if authorized.

For the MVP, group ownership and member permissions are simple. Fine-grained role management is deferred.

## 3. Functional requirements

### Authentication
- FR-AUTH-01: A user can register with name, email, and password.
- FR-AUTH-02: Email addresses must be unique after normalization (lowercase + trimmed whitespace).
- FR-AUTH-03: A user can log in and receive an authenticated session/token.
- FR-AUTH-04: A user can retrieve and update permitted profile fields.
- FR-AUTH-05: Passwords must be securely hashed; plaintext passwords must never be stored.
- FR-AUTH-06: Passwords must be at least 10 characters. No further character-class complexity rule is enforced in Release 1 (ADR-018).

### Groups
- FR-GRP-01: An authenticated user can create a group with a name and ISO 4217 base currency.
- FR-GRP-02: A group creator becomes its owner and member.
- FR-GRP-03: An authorized owner can add an existing registered user to a group.
- FR-GRP-04: An authorized owner can deactivate a member's membership. Deactivation is blocked while that member's net balance in the group is nonzero; the rejection response includes the current outstanding balance (ADR-011).
- FR-GRP-05: A member can list and view only groups they belong to.
- FR-GRP-06: Group membership changes must not erase historical financial records.

### Expenses
- FR-EXP-01: An authorized group member can create an expense.
- FR-EXP-02: An expense records description, category, date, payer, amount, currency, group, creator, and split method.
- FR-EXP-03: The payer must be an active member of the group.
- FR-EXP-04: Participants must be active group members at expense creation.
- FR-EXP-05: An expense can be split equally, by exact amounts, or by percentages.
- FR-EXP-06: Split totals must reconcile exactly to the expense total in its original currency.
- FR-EXP-07: Authorized users can view expense history for their groups.
- FR-EXP-08: The creator or an authorized group owner can edit/delete an expense under the MVP policy.
- FR-EXP-09: Editing/deleting an expense must recalculate balances transactionally.

### Currency and FX
- FR-FX-01: Each group has one base currency.
- FR-FX-02: Expenses may be entered in a supported currency different from the group base currency.
- FR-FX-03: The system obtains an FX quote automatically through a provider adapter.
- FR-FX-04: Each expense stores the applied rate, source currency, target/base currency, provider, and retrieval timestamp.
- FR-FX-05: Historical expense conversions remain unchanged when new rates are fetched.
- FR-FX-06: If the FX provider is unavailable, the system must not silently invent a rate. The user receives a clear error; a future manual-rate override may be enabled only under an explicit policy.
- FR-FX-07: The system displays the original amount and converted group-base amount.

### Balances and settlements
- FR-BAL-01: The system calculates each member's net balance in the group base currency.
- FR-BAL-02: Positive balance means the member is owed money; negative means the member owes money.
- FR-BAL-03: Net balances across a group must sum to zero.
- FR-SET-01: The system generates a simplified set of suggested payments from net balances.
- FR-SET-02: Suggestions must preserve the net amount owed by each member.
- FR-SET-03: An authorized member can record a completed settlement between two group members.
- FR-SET-04: Settlement records include payer, receiver, amount, currency (group base currency for MVP), date, status, and creator.
- FR-SET-05: Settlement creation must be idempotent or protected against duplicate submission.
- FR-SET-06: Users can view settlement history.

### Dashboard
- FR-DASH-01: The dashboard shows the user's groups and recent expenses.
- FR-DASH-02: The dashboard shows the user's aggregate amount owed and amount receivable, with group context.
- FR-DASH-03: Group detail shows expenses, balances, and suggested settlements.
- FR-DASH-04: Empty, loading, and error states must be designed.

## 4. Non-functional requirements
- NFR-SEC-01: All non-public API routes require authentication.
- NFR-SEC-02: Group data access must be authorized server-side.
- NFR-SEC-03: Passwords use a modern password hashing algorithm such as Argon2id.
- NFR-SEC-04: Secrets are environment variables and are never committed.
- NFR-DATA-01: Monetary values use exact decimal storage and arithmetic.
- NFR-DATA-02: Financial writes use database transactions.
- NFR-REL-01: Errors from external FX providers are handled gracefully.
- NFR-REL-02: Historical records remain auditable.
- NFR-UX-01: Core workflows are usable on desktop and mobile viewport sizes.
- NFR-MAINT-01: Code is modular, typed, testable, and documented.
- NFR-TEST-01: Financial calculations and authorization rules have automated tests.
- NFR-PERF-01: Normal CRUD requests should be responsive under small-MVP usage; performance targets will be measured after deployment.
- NFR-ACCESS-01: Forms have labels, keyboard support, and readable contrast.

## 5. Out of scope for Release 1
- OCR and receipt parsing.
- Recurring bill scheduler and reminders.
- Real-time WebSocket updates.
- Payment gateway integration or moving money.
- Bank account linking.
- Multi-currency settlement payments.
- Advanced roles and invitations by email.
- Native mobile applications.
- Tax, accounting, or regulated financial advice.

## 6. Acceptance criteria
Release 1 is accepted when the authentication, group, expense, FX snapshot, balance, settlement, and dashboard requirements pass their tests; group authorization is enforced; migrations can create the schema; and the application can be deployed with documented configuration.
