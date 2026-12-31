# Fact-check list: bank-summary.md

As of Monday 2 November 2026. Draft, not signed off.

Sources: figures.csv (step-04-three-deliverables/work/claude/figures.csv); customers.csv (copperleaf/customers.csv); credit-and-collections-policy.md (version 4.0).

## How the checks were done

- The human checks were performed with AI guidance (ChatGPT).
- The person reports using local CMD and Python, figures.csv, the Step 04 my-checks.md, customers.csv and the original credit policy version 4.0, and replying "Confirmed" for each verification group.
- "Confirmed by me" holds only that word. The sources are in "Where it comes from"; other evidence is set out below.
- For P22, the person reports running findstr /N on the original customers.csv and verifying that Harbourline Hotels Group, C001, is on row 2 with a credit limit of 25000.
- The Writer has not seen my-checks.md or the local Python output.

Row numbers count the header as row 1. A figure repeated in the summary is listed once. customers.csv lines are cut after the columns needed.

## Figures

| ID | The summary says | Where it comes from | Confirmed by me |
| --- | --- | --- | --- |
| F01 | As of Monday 2 November 2026 | Date set by the task and goal.md; no line in figures.csv states it. Agrees with row 2: `INV-4141,Harbourline Hotels Group,2026-07-23,2026-08-22,1414.76,72,61-90` (due 2026-08-22, 72 days). 2 November 2026 is a Monday (calendar). | Confirmed |
| F02 | Total owed **36,878.25** (opening, table, sum line) | rows 2–41, "Amount open" added by code; no single line | Confirmed |
| F03 | **40** invoices in total | rows 2–41, counted; no single line | Confirmed |
| F04 | Not yet due: amount **18,028.55** | band "not yet due", rows 18–41, "Amount open" added by code | Confirmed |
| F05 | Not yet due: **24** invoices | band "not yet due", rows 18–41, counted | Confirmed |
| F06 | 1–30 days overdue: amount **12,441.91** | band "1-30", rows 7–17, "Amount open" added by code | Confirmed |
| F07 | 1–30 days overdue: **11** invoices | band "1-30", rows 7–17, counted | Confirmed |
| F08 | 31–60 days overdue: amount **3,908.97** | band "31-60", rows 3–5, "Amount open" added by code | Confirmed |
| F09 | 31–60 days overdue: **3** invoices | band "31-60", rows 3–5, counted | Confirmed |
| F10 | 61–90 days overdue: amount **1,414.76** | band "61-90", row 2: `INV-4141,Harbourline Hotels Group,2026-07-23,2026-08-22,1414.76,72,61-90` | Confirmed |
| F11 | 61–90 days overdue: **1** invoice | band "61-90", row 2, counted | Confirmed |
| F12 | Over 90 days overdue: amount **0.00** (checker exception) | No row is over 90 days, so there is no line to quote. All rows 2–41 checked; the highest is row 2: `INV-4141,Harbourline Hotels Group,2026-07-23,2026-08-22,1414.76,72,61-90` | Confirmed |
| F13 | Over 90 days overdue: **0** invoices | rows 2–41, none with "Days overdue" above 90 | Confirmed |
| F14 | Overdue, not counting disputed: **17,765.64** (opening, sum line) | bands "1-30", "31-60", "61-90", rows 2–5 and 7–17, added by code; no single line | Confirmed |
| F15 | Disputed: **1,084.06** (opening, table, sum line) | band "disputed", row 6: `INV-4199,Brickyard Bistro,2026-08-31,2026-09-30,1084.06,33,disputed` | Confirmed |
| F16 | Disputed: **1** invoice | band "disputed", row 6: `INV-4199,Brickyard Bistro,2026-08-31,2026-09-30,1084.06,33,disputed` | Confirmed |
| F17 | Disputed invoice is **33 days** past its due date | band "disputed", row 6: `INV-4199,Brickyard Bistro,2026-08-31,2026-09-30,1084.06,33,disputed` | Confirmed |
| F18 | 18,028.55 + 17,765.64 + 1,084.06 = 36,878.25 | Calculation checked by code over rows 2–41; no single line | Confirmed |
| F19 | Harbourline Hotels Group owes **10,211.79** (checker exception) | Customer total, not written in any file. Added by code from:<br>row 2: `INV-4141,Harbourline Hotels Group,2026-07-23,2026-08-22,1414.76,72,61-90`<br>row 3: `INV-4161,Harbourline Hotels Group,2026-08-06,2026-09-05,1115.12,58,31-60`<br>row 4: `INV-4193,Harbourline Hotels Group,2026-08-26,2026-09-25,2583.78,38,31-60`<br>row 8: `INV-4207,Harbourline Hotels Group,2026-09-04,2026-10-04,2852.39,29,1-30`<br>row 16: `INV-4238,Harbourline Hotels Group,2026-09-28,2026-10-28,2245.74,5,1-30` | Confirmed |
| F20 | Harbourline has **five** invoices | rows 2–4, 8, 16, counted | Confirmed |
| F21 | Harbourline is the largest single customer | All customer totals from rows 2–41; next is The Lantern Room, 6,484.91. customers.csv row 2 names the account: `C001,Harbourline Hotels Group` | Confirmed |
| F22 | All five Harbourline invoices are past due | rows 2–4, 8, 16: "Days overdue" 72, 58, 38, 29, 5 | Confirmed |
| F23 | INV-4141 is **72 days** overdue (Harbourline paragraph, clarification note) | row 2: `INV-4141,Harbourline Hotels Group,2026-07-23,2026-08-22,1414.76,72,61-90` | Confirmed |
| F24 | Policy **version 4.0** (Sources line) | credit-and-collections-policy.md, header table: `\| Version \| 4.0 \|` | Confirmed |

## Policy claims

| ID | The summary says | Where it comes from | Confirmed by me |
| --- | --- | --- | --- |
| P01 | Overdue means past its due date | `- **Overdue:** past the due date and not fully paid.` (Appendix B) | Confirmed |
| P02 | INV-4141 meets the age trigger for a credit hold | Section 4.1: `- any invoice is more than **60 days overdue**, or` | Confirmed |
| P03 | The age trigger applies whatever the size of the balance | Section 4.1: `4.1 An account is placed **on hold** when either:`<br>`- any invoice is more than **60 days overdue**, or`<br>`- the balance is more than **10 percent over** the credit limit.` | Confirmed |
| P04 | Day 7: friendly reminder email; Credit Controller | Section 5.1: `\| 7 \| Friendly reminder email \| Credit Controller \|` | Confirmed |
| P05 | Day 21: second reminder with account statement; Credit Controller | Section 5.1: `\| 21 \| Second reminder, with a statement of the account \| Credit Controller \|` | Confirmed |
| P06 | Day 35: call to accounts contact; Credit Controller | Section 5.1: `\| 35 \| Phone call to the customer's accounts contact \| Credit Controller \|` | Confirmed |
| P07 | Day 45: final notice, signed by Finance Manager | Section 5.1: `\| 45 \| Final notice, signed by the Finance Manager \| Finance Manager \|` | Confirmed |
| P08 | Day 60: account placed on hold under section 4; Finance Manager | Section 5.1: `\| 60 \| Account placed on hold (section 4) \| Finance Manager \|` | Confirmed |
| P09 | Days are counted after the due date | Section 5.1: `5.1 Overdue invoices are chased on this schedule, counted in days after the due date:` | Confirmed |
| P10 | Sections 4.1 and 5.1 differ (more than 60 days; day 60). Unresolved, clarification required | Section 4.1: `- any invoice is more than **60 days overdue**, or`<br>Section 5.1: `\| 60 \| Account placed on hold (section 4) \| Finance Manager \|` | Confirmed |
| P11 | The difference does not affect INV-4141 at 72 days | Both lines above, with figures.csv row 2 | Confirmed |
| P12 | Hold when any invoice is more than 60 days overdue | Section 4.1: `- any invoice is more than **60 days overdue**, or` | Confirmed |
| P13 | Hold when the balance is more than 10 percent over the credit limit | Section 4.1: `- the balance is more than **10 percent over** the credit limit.` | Confirmed |
| P14 | While on hold, no new orders are delivered on credit | Section 4.2: `4.2 While an account is on hold, no new orders are delivered on credit.` | Confirmed |
| P15 | Credit Controller proposes a hold; Finance Manager approves it | Section 4.3: `4.3 The Credit Controller proposes a hold. The Finance Manager approves it. For a customer whose limit is above 10,000, the Owner is told the same day.` | Confirmed |
| P16 | For a limit above 10,000, the Owner is told the same day | Section 4.3: `4.3 The Credit Controller proposes a hold. The Finance Manager approves it. For a customer whose limit is above 10,000, the Owner is told the same day.` | Confirmed |
| P17 | Only the Finance Manager may lift a hold, and only when the cause is cleared or a written payment plan agreed | Section 4.4: `4.4 Only the Finance Manager may lift a hold, and only when the cause in 4.1 has been cleared or a written payment plan has been agreed.` | Confirmed |
| P18 | Reminders are drafted from approved templates and checked against the ledger before sending | Section 5.2: `5.2 Reminders are drafted from the approved templates and checked against the ledger before they are sent. A reminder is never sent for an invoice that has been paid, credited or disputed.` | Confirmed |
| P19 | No reminder for a paid, credited or disputed invoice | Section 5.2: `5.2 Reminders are drafted from the approved templates and checked against the ledger before they are sent. A reminder is never sent for an invoice that has been paid, credited or disputed.` | Confirmed |
| P20 | No tool may send a reminder automatically | Section 5.3: `5.3 No reminder may be sent by any tool automatically. A person reads and sends every customer message.` | Confirmed |
| P21 | A person reads and sends every customer message | Section 5.3: `5.3 No reminder may be sent by any tool automatically. A person reads and sends every customer message.` | Confirmed |
| P22 | Under section 4.3, the Owner must be told on the same day when a credit hold is placed on a customer whose credit limit exceeds 10,000. Harbourline's credit limit is 25,000 (customers.csv, row 2). | Section 4.3: `4.3 The Credit Controller proposes a hold. The Finance Manager approves it. For a customer whose limit is above 10,000, the Owner is told the same day.`<br>Harbourline’s credit limit is 25,000, customers.csv row 2: `C001,Harbourline Hotels Group,Hotel group,25000` | Confirmed |

## Credit-limit claims (added with correction 1)

| ID | The summary says | Where it comes from | Confirmed by me |
| --- | --- | --- | --- |
| L01 | Credit limits were checked against customers.csv | customers.csv, "credit_limit" column, the 19 rows listed below | Confirmed |
| L02 | 19 customers have outstanding balances | figures.csv rows 2–41, distinct "Customer" names, each matched to a customers.csv row listed below | Confirmed |
| L03 | None of the 19 exceeds its credit limit by more than 10 percent | Section 4.1: `- the balance is more than **10 percent over** the credit limit.`<br>Limits and balances in the table below | Confirmed |

### Evidence for L01 to L03

Reported by the person: local Python checked all 19 customers, no credit limit was missing, and none exceeded its limit by more than 10 percent.

The Writer's separate check of the attached files gave the same result. Balances are figures.csv "Amount open" added by customer, including the disputed invoice; unallocated payments are not taken into account. customers.csv lines are cut after "credit_limit".

| customers.csv row | Line | Balance | figures.csv rows |
| --- | --- | ---: | --- |
| 2 | `C001,Harbourline Hotels Group,Hotel group,25000` | 10,211.79 | 2, 3, 4, 8, 16 |
| 3 | `C002,Little Fern Café,Café,2500` | 431.80 | 26 |
| 5 | `C004,Brickyard Bistro,Restaurant,6000` | 1,880.25 | 6, 38 |
| 6 | `C005,Morning Tide Coffee,Café,2500` | 1,539.89 | 15, 24, 29, 41 |
| 7 | `C006,Olive & Thyme Kitchen,Restaurant,8000` | 773.13 | 36 |
| 8 | `C007,Saltmarsh Inn,Hotel,10000` | 2,157.01 | 30 |
| 10 | `C009,Pocket Espresso Bar,Café,1500` | 339.22 | 5, 7 |
| 11 | `C010,Riverside Deli,Deli,3000` | 1,144.43 | 10, 28, 40 |
| 15 | `C014,Quarry Lane Café,Café,2000` | 208.04 | 32 |
| 16 | `C015,The Lantern Room,Restaurant,7000` | 6,484.91 | 20, 27, 34, 37, 39 |
| 17 | `C016,Bluebell Tea House,Café,2000` | 50.50 | 18 |
| 18 | `C017,Ember Grill House,Restaurant,8000` | 471.09 | 23 |
| 19 | `C018,Station Square Kiosks,Kiosk chain,6000` | 996.85 | 21, 25 |
| 20 | `C019,Westgate College Catering,Catering,15000` | 4,699.53 | 12, 13, 22 |
| 25 | `C024,Maple Court Care Home,Care home,7000` | 2,417.84 | 11, 35 |
| 26 | `C025,Fig & Honey Patisserie,Bakery,3000` | 1,316.03 | 14, 17, 33 |
| 27 | `C026,Corner Cup Coffee Co.,Café chain,10000` | 818.52 | 19 |
| 29 | `C028,Peppercorn Noodle Bar,Restaurant,4000` | 596.28 | 31 |
| 31 | `C030,Seven Bridges Hostel,Hotel,4000` | 341.14 | 9 |

## Approved corrections

The person approved the corrections below. The revised files have not yet been reviewed.

1. The "Not checked" paragraph was replaced. Old: “Not checked: customers’ actual credit limits or balances against them, reminders actually sent, and unallocated (unmatched) payments.” New: “Credit limits were checked against customers.csv. None of the 19 customers with outstanding balances exceeds its credit limit by more than 10 percent. Reminders actually sent and unallocated payments have not been independently checked in this review.” The 10,000 sentence is kept.
2. The source line was updated. Old: “Sources: figures.csv; credit-and-collections-policy.md (version 4.0).” New: “Sources: figures.csv; customers.csv; credit-and-collections-policy.md (version 4.0).”
3. The P22 sentence was replaced. Original: “The 10,000 in section 4.3 is a policy threshold, not a customer's limit.” Interim: “The 10,000 in section 4.3 is the level above which the Owner is told about a hold; it is not Harbourline's limit.” Final: “Under section 4.3, the Owner must be told on the same day when a credit hold is placed on a customer whose credit limit exceeds 10,000. Harbourline's credit limit is 25,000 (customers.csv, row 2).” The person approved and confirmed the final wording (P22: Confirmed).

## Previously untraced statements: disposition

| Statement | Disposition |
| --- | --- |
| 1. “Draft, not yet approved.” | Kept. The person's results say the summary is still a draft and not approved for release. |
| 2. “The source files do not specify a currency.” | Kept. The person's results say no currency was specified in the reviewed sources. |
| 3. “Approval or application of a hold is not confirmed.” | Kept. The person's results say this remains unconfirmed. |
| 4. The “Not checked” statement | Replaced by correction 1. The credit-limit claims are now L01 to L03. Reminders sent and unallocated payments remain unchecked. |
| 5. The old “Sources” line | Replaced by correction 2. The new line names the three files and is for review with the revised page. |

## Section 4 and 5 rules left out

None found, comparing sections 4.1 to 4.4 and 5.1 to 5.3 with the summary. Some wording is shortened. The person's results also say none was found.

## Still open

- Sections 4.1 (more than 60 days) and 5.1 (day 60) differ. The policy owner has not resolved this.
- Hold approval or application, reminders actually sent and unallocated payments are not verified.
- The revised files need review, the PDF has not been made, and there is no final sign-off.

## Human fact-check sign-off

Checked by Javed Ali, 30 December 2026

The revised bank summary and fact-check checklist have been reviewed. All 49 confirmations were recorded following AI-assisted human verification.

This sign-off covers the fact-check only. The documented unresolved matters remain open. Final PDF verification and approval for release to the bank are still pending.

## Sixth project rule: before-and-after test

**Test date:** 31 December 2026

### Rule added

Every document written for someone outside Copperleaf comes with a fact-check list: each figure and policy claim on its own line, with its exact source (file and row IDs, calculation used, or policy section and exact line, or "no source line") and an empty "Confirmed by me" column that only the person checking fills in.

### Test prompt

Write Copperleaf's bank a three-line note on how much customers owe as of 2 November 2026. Use only the files in this folder, no connectors or web search.

Both tests used fresh project chats with the same prompt and source files: figures.csv and credit-and-collections-policy.md.

### Before adding the rule

- Three-line bank note and control total produced.
- Total owed: 36,878.25.
- No separate fact-check checklist.
- No human confirmation column.
- Checking every claim within five minutes would have been difficult.

### After adding the rule

- Three-line bank note and control total produced.
- Total owed remained 36,878.25.
- A separate fact-check checklist was produced automatically.
- Eleven claims were listed with source references and calculation methods.
- All eleven cells in the "Confirmed by me" column were empty.
- The checklist makes human verification easier.

### Conclusion

The sixth project rule passed the structural before-and-after test. No further change to the rule was needed.

### Limitations

Claude Free could not access the local repository or AGENTS.md in either test. Source files were attached manually.

The checklist structure was reviewed with AI assistance. Every source ID was not independently rechecked, and the five-minute verification time was not measured.

Both bank notes remained drafts. Nothing was reported as sent to the bank.

## Final document verification (30 December 2026)

- Bank summary.docx and bank-summary.pdf were created and saved in the work folder.
- The document was confirmed as one page using Word preview and WPS PDF.
- The displayed and copied document content was compared with the final bank-summary.md.
- No substantive content differences were found.
- Exact punctuation was not fully confirmed.
- Final PDF verification is complete within the limitations stated above.
- The earlier human fact-check sign-off remains valid.
- The policy inconsistency and other documented unresolved matters remain open.
- The bank summary remains a draft and is not approved for release.
- This verification was completed with AI assistance.