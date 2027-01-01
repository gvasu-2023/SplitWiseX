# UI/UX Design Plan — SplitWiseX

## 1. Design direction
A clean, trustworthy financial dashboard. Prioritize clarity of balances, readable numbers, simple expense entry, responsive layouts, and accessible controls.

## 2. Navigation
Primary navigation:
- Dashboard
- Groups
- Activity
- Settlements
- Profile / Settings

## 3. Screens

### Authentication
- Sign in
- Register
- Validation and error states

### Dashboard
- Total amount owed by the current user
- Total amount receivable by the current user
- Group cards
- Recent expenses
- Recent settlements
- Empty state for new users

### Groups
- Group list
- Create group dialog/page
- Group overview
- Member list and owner controls

### Group detail
Tabs or sections:
- Overview
- Expenses
- Balances
- Settlements
- Members

### Add/edit expense
Fields:
- Description
- Category
- Date
- Payer
- Amount
- Currency
- Participants
- Split method, with method-specific inputs:
  - **Equal:** no extra input; live preview of computed shares (floor-then-distribute allocation, so the displayed shares always sum exactly to the total).
  - **Exact:** one amount input per participant; running total shown against the expense amount, with the difference highlighted until it reaches zero.
  - **Percentage:** one percentage input per participant; running total shown against 100%, with the difference highlighted until it reaches zero.
- Original and converted amount preview
- FX rate timestamp/provider disclosure
### Settlements
- A blocked member-removal attempt (nonzero balance) surfaces the outstanding amount inline in the member row, not as a generic error toast.
- Member balance list
- Suggested transfers
- Record settlement action
- Settlement history

## 4. UX requirements
- Clearly distinguish original currency from group base currency.
- Show the FX rate and timestamp used.
- Confirm destructive actions.
- Do not show a suggested settlement as completed.
- Use clear positive/negative balance labels, not color alone.
- Include loading, empty, validation, and server-error states.
- Keep key actions reachable on mobile.
- Use semantic labels and keyboard-accessible dialogs/forms.

## 5. Visual system
Define spacing, typography, colors, borders, and component variants centrally. Use shadcn/ui components consistently. Avoid building custom versions of common controls without a reason.

## 6. MVP exclusions
No complex animation, real-time collaboration indicators, receipt camera workflow, or advanced graph visualization in Release 1.
