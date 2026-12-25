# Allocations checker review

- Original payments: 42, totalling 31,367.91.
- Total applied: 25,784.54.
- Automated checker exceptions: 0.
- Manual spreadsheet checking confirmed that all eight payments marked "needs a person" have zero applied amounts and blank invoice numbers.
- Total unallocated: 5,583.37.
- Policy sections 8, 9 and 10 were reviewed with ChatGPT assistance.
- Westgate's remittance and Station Square's suspicious refund request were checked against the original emails.
- No refund, bank-details change or ledger posting was authorised by the AI.
- Report seal: 0eb2dc0a53132585.

## Limitation

The allocation checker reports 42 payments with something applied and zero with nothing applied. This conflicts with the manually verified 34 matched and eight zero-allocation rows. The cause of the counting discrepancy remains unconfirmed.

The original checker report was not edited. Rosa's summary has been reviewed, but its printed one-page length has not been verified.

Verdict: Monetary allocations reconcile. Manual checking confirms eight fully unallocated payments. The automated counting discrepancy remains documented.

## Follow-up investigation

I inspected the work-checker source code with ChatGPT assistance. Line 342 includes zero-value allocations in the used dictionary. Lines 348 and 351 count dictionary membership rather than positive applied amounts.

This explains the incorrect counts of 42 applied and zero unapplied payments. The correct counts are 34 applied and eight unapplied. The monetary totals reconcile.

No changes were made to the checker script, original checker reports or payment-matches.csv. No correction to the payment matching CSV was required for this discrepancy.