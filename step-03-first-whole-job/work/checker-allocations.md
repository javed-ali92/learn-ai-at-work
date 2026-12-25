# Checker report: allocations in step-03-first-whole-job/work/claude/payment-matches.csv

Made by `the work-checker skill (scripts/check.py)` on 2026-12-24 21:36. It is a fixed set of rules, with no AI in it: the same files always give the same report. Don't edit this file; run the checker again instead.

**Inputs:** matches: `step-03-first-whole-job/work/claude/payment-matches.csv`; payments: `copperleaf/payments-week-44.csv`; invoices: `copperleaf/invoices.csv` (open = amount minus amount_paid)

## Exceptions to look into (0)

None found. The checker found nothing to look into; you still make the decisions it can't (the policy, the edges, the reader).

## Results

| Measure | Result |
| --- | --- |
| Payments in the payments file | 42, totalling 31,367.91 |
| Payments with something applied | 42, applying 25,784.54 |
| Payments with nothing applied | 0: none |

## Files read

Each file's size, line count and fingerprint, so you can confirm the checker read your copy:

- `step-03-first-whole-job/work/claude/payment-matches.csv`: 9,015 bytes, 43 lines, sha256 356b8e8aeca7
- `copperleaf/payments-week-44.csv`: 3,061 bytes, 43 lines, sha256 425fee875830
- `copperleaf/invoices.csv`: 10,480 bytes, 188 lines, sha256 48397c694685

Seal (lets `stepcheck` confirm this report is unedited): 0eb2dc0a53132585
