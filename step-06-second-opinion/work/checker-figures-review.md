# Review of the figures checker report

**Date:** 30 December 2026

**Report:** checker-figures.md  
**Report seal:** 5dbbc470c5c9519f

## Checker results

- Figures matched: 7
- Exceptions reported: 2
- Exceptions independently investigated: 2
- Confirmed financial errors: 0

## Exception 1 — 0.00

**Result: Checked — not a problem.**

A separate local Python calculation filtered figures.csv for invoices more than 90 days overdue.

Actual results:
- Invoice count: 0
- Total amount: 0.00

The zero balance in the bank summary is correct. The checker did not recognise the empty age band's zero total.

## Exception 2 — 10,211.79

**Result: Checked — not a problem.**

A separate local Python calculation filtered figures.csv for Harbourline Hotels Group and summed its open invoice amounts using exact decimal arithmetic.

| Invoice | Amount open |
| --- | ---: |
| INV-4141 | 1,414.76 |
| INV-4161 | 1,115.12 |
| INV-4193 | 2,583.78 |
| INV-4207 | 2,852.39 |
| INV-4238 | 2,245.74 |
| Total | 10,211.79 |

The customer balance is correct. The checker did not recognise this combined customer total.

## Conclusion

Both exceptions are false positives confirmed through separate local Python calculations. All nine monetary figures reported by the checker are accounted for.

The original checker report remains unedited. No corrections to the bank summary were required as a result of these exceptions.

The full human fact-check, policy clarification and final PDF verification remain pending.