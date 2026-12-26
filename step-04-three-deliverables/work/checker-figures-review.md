# Checker figures review — Step 04

## Results reviewed

- Work-checker self-test: 18/18 passed.
- Open invoices: 40.
- Distinct invoice numbers: 40; no duplicates.
- Total outstanding: 36,878.25.
- Not yet due: 18,028.55.
- 1–30 days: 12,441.91.
- 31–60 days: 3,908.97.
- 61–90 days: 1,414.76.
- Over 90 days: 0.00.
- Disputed: 1,084.06.
- Total overdue excluding disputed: 17,765.64.

All age band totals agree with Claude's reported figures.

## Payment reconciliation

- Applied: 28,954.69.
- Unallocated: 2,413.22.
- Combined: 31,367.91.
- Step 03 checker-payments total: 31,367.91.
- Difference: 0.00.

## Verification evidence

- Report: checker-figures.md
- CSV fingerprint: 292cb14a36af
- Report seal: a01e6d00afa6f37a

## Limitations

The checker independently verified the output CSV totals and invoice uniqueness. It did not independently reconstruct every payment allocation from the original ledger.

The review was completed with AI assistance. The original checker report was not edited.

## Verdict

PASS — totals, invoice uniqueness and payment control total reconciliation.