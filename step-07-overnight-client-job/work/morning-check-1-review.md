# Morning Check 1 — Control totals and invoice reconciliation

**Checked on:** 1 January 2027  
**Pack date:** 2 November 2026  
**Result:** PASS — numerical reconciliation

## Independent verification

- Source: step-04-three-deliverables/work/claude/figures.csv
- Source fingerprint: 292cb14a36af
- Total source invoices: 40
- Total source outstanding: 36878.25
- Overdue invoices: 16, including one disputed invoice.
- Total overdue: 18849.70
- Customers with overdue invoices: 9
- Customer-wise overdue balances matched: 9/9
- Customer statements checked: 9/9
- Open invoice numbers and amounts matched: 25/25
- Total open balance on included statements: 23890.12
- Missing overdue invoice IDs in index: 0
- Extra overdue invoice IDs in index: 0
- Amount difference: 0.00
- Work-checker exceptions: 0

## Evidence reports

- checker-overdue-totals.md
- checker-harbourline.md
- checker-brickyard.md
- checker-morning-tide.md
- checker-pocket-espresso.md
- checker-riverside.md
- checker-westgate.md
- checker-maple-court.md
- checker-fig-and-honey.md
- checker-seven-bridges.md

All original checker reports were left unedited.

A separate local Python check confirmed that all 16 overdue invoice IDs in the index exactly matched the checked source file.

## Limitations

The index does not contain a separate amount column for each invoice. Individual amounts were therefore checked against the customer statements, and index invoice IDs were checked separately.

The verification was performed locally by the learner using AI-assisted commands and review wording.

Reminder stages, policy compliance, ledger checks and release approval are outside the scope of this numerical check.

No customer communication or account hold was authorised by this check.