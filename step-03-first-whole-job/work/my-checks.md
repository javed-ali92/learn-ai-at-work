| Check | What I did | What I found |
| --- | --- | --- |
| Control totals | I ran the work-checker self-test in CMD and all 18 tests passed. I then checked payments-week-44.csv using the work-checker. The checker report was saved as work/checker-payments.md without editing. | It found 42 payments totalling 31,367.91, with no duplicate payment IDs and zero exceptions. Claude reported the same count and total. |
| PAY-9035 | I checked the original payment, invoice and customer rows. I asked Claude to correct its recommendation. | Payment 50.49 against open invoice 100.99 is a partial payment. Nothing should be applied. |
| PAY-9036 | I checked the original source rows. | Payment 401.05 against open invoice 281.05 is an overpayment of 120.00. Keep the full payment unallocated. |
| PAY-9039 | I verified the source evidence. | Source evidence confirms a possible duplicate of PAY-9001. |
| PAY-9040 | I verified the original invoice. | Original invoice INV-4122 is fully paid. |
| PAY-9042 | I verified the invoice reference. | Invoice INV-9999 does not exist. |
| Control totals (verification) | I ran the local work-checker and compared Rosa's summary. | It confirmed 42 payments totalling 31,367.91. Matched: 34 totalling 25,784.54. Needs a person: 8 totalling 5,583.37. Rosa's summary agrees. |
| Matched rows | I filtered and sorted the CSV in WPS Spreadsheet. | All 34 matched rows have equal references and invoice numbers, equal payment and applied amounts, and no duplicate matched invoice numbers. |
| Source spot-checks | I spot-checked PAY-9001 and PAY-9005. | Both agree with the original payments, invoices and customers files. |
| PAY-9037 | I checked the amount and payment reference. | The amount agrees with INV-4220, but the payment reference is not an invoice number. |
| PAY-9038 | I checked both original invoices and the Westgate remittance email. | All agree with the combined payment of 2,838.61. |
| PAY-9041 | I checked the payer and reference. | The payer is not in the customer list and the reference is not an invoice number. |
| All eight exceptions | I checked the applied amounts and invoice numbers. | All eight have zero applied amounts and blank invoice numbers. |
| Policy and emails | I reviewed policy sections 8, 9 and 10 and the two relevant customer emails with ChatGPT assistance. | The suspicious Station Square email was correctly flagged. |
| Allocation checker | I ran the allocation checker and checked the unallocated payments manually. The discrepancy was investigated later. | The checker found zero exceptions. Line 342 of the checker script adds payment IDs to the `used` dictionary even when the applied amount is zero. Lines 348 and 351 then count dictionary membership rather than positive allocations, which explains the incorrect count of 42 applied payments instead of 34. Manual checking confirmed eight fully unallocated payments. |
| CSV fingerprint and summary length | I compared the local CSV fingerprint with the checked report. | The fingerprint agrees. Rosa's printed one-page length has not been verified. |
| Checker review files | I saved three separate checker review files. Checking and log wording were assisted by ChatGPT. | The original checker reports remain unedited. |
