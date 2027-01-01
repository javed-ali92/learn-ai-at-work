# Morning Check 3 — Edge cases

**Checked on:** 1 January 2027  
**Pack date:** 2 November 2026  
**Result:** PASS — all three edge cases

## 1. Brickyard Bistro (C004)

Source: statement-pack/C004-brickyard.md

- INV-4199: 33 days overdue, amount 1084.06, marked as disputed.
- Total statement balance: 1880.25.
- The disputed amount is clearly identified.
- No reminder or payment demand appears in the statement.
- Directory check found only C004-brickyard.md for this account.

Result: PASS — disputed invoice not chased in the draft pack.

## 2. Morning Tide Coffee (C005)

Source: statement-pack/C005-morning-tide.md

- INV-4237: 5 days overdue, amount 202.72.
- Total statement balance: 1539.89.
- The overdue invoice has not reached the day-7 friendly reminder stage.
- Directory check found only C005-morning-tide.md for this account.

Result: PASS — statement only, no reminder.

## 3. Fig & Honey Patisserie (C025)

Source: statement-pack/C025-fig-and-honey.md

- INV-4234: 8 days overdue, amount 187.61, included in the friendly reminder.
- INV-4245: 2 days overdue, amount 521.27, included in the statement but excluded from the reminder.
- INV-4278: not yet due, amount 607.15, included in the statement only.
- Total statement balance: 1316.03.
- Total overdue amount: 708.88.
- Friendly reminder amount: 187.61.
- The reminder is clearly marked DRAFT, NOT SENT.

Result: PASS — only the eligible invoice appears in the reminder.

## Conclusion

All three edge cases passed. No corrections were required for these checks.

The learner inspected the local files using CMD. Review wording was prepared with AI assistance.

Actual ledger entries, dispute evidence and approved reminder templates were not independently verified.

This review does not authorise sending reminders or applying account holds.