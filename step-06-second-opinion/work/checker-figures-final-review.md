# Final figures checker review

**Review date:** 30 December 2026

**Report:** checker-figures-final.md  
**Report seal:** a40bf684448aa4b6  
**Source fingerprint:** 292cb14a36af

## Results

- Figures checked: 9
- Direct matches: 7
- Exceptions: 2

## Exception review

1. **0.00 — False positive.** Previous local Python verification confirmed that no invoice is more than 90 days overdue. The amount for this band is therefore 0.00.
2. **10,211.79 — False positive.** Previous local Python verification confirmed that Harbourline Hotels Group has five outstanding invoices totalling 10,211.79.

The source figures fingerprint is unchanged, and both amounts remain unchanged in the revised bank summary.

## Checker limitations

Although customers.csv was supplied using the --also option, it is not listed under Files read. Credit-limit verification therefore relies on the separate local Python checks recorded in fact-check.md.

## Conclusion

No financial error was identified among the nine monetary figures examined. Both checker exceptions have been explained using source evidence.

All 49 fact-check entries have recorded human confirmations following AI-assisted verification.

The original and final checker reports remain unedited.

The policy inconsistency between sections 4.1 and 5.1 remains unresolved. Actual hold approval or application, reminders sent and unallocated payments remain unverified.

Final PDF verification and human sign-off are still pending. The summary is not approved for release to the bank.