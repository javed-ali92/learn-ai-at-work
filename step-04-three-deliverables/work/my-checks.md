# My checks: Step 04

| Check | How I checked | Result |
| --- | --- | --- |
| Work-checker self-test | Local work-checker selftest in CMD. | PASS — all 18 tests passed. |
| Total outstanding and invoice count | Local work-checker total command and comparison with Claude's reported figures. | PASS — 40 invoices, total 36,878.25. |
| Duplicate invoice numbers | Local work-checker total command and comparison with Claude's reported figures. | PASS — 40 distinct invoice numbers out of 40 rows. |
| Not yet due total | Local work-checker total command and comparison with Claude's reported figures. | PASS — 18,028.55. |
| 1-30 days total | Local work-checker total command and comparison with Claude's reported figures. | PASS — 12,441.91. |
| 31-60 days total | Local work-checker total command and comparison with Claude's reported figures. | PASS — 3,908.97. |
| 61-90 days total | Local work-checker total command and comparison with Claude's reported figures. | PASS — 1,414.76. |
| Over 90 days total | Local work-checker total command and comparison with Claude's reported figures. | PASS — no rows, 0.00. |
| Disputed total | Local work-checker total command and comparison with Claude's reported figures. | PASS — 1,084.06, kept separate. |
| Independent days overdue and age band recalculation | Local work-checker ages command. | PASS — 40 invoices checked as of 2 November 2026, zero exceptions. |
| Payment reconciliation against Step 03 checker-payments.md | Compared the Step 03 checker-payments.md total with the Step 04 reported payment totals. | PASS — 28,954.69 applied plus 2,413.22 unallocated equals the Step 03 checked total of 31,367.91. Difference 0.00. |
| INV-4197 absence from open figures | Local CMD findstr search of figures.csv. | PASS — not found in the open figures. |
| INV-4247 remaining balance | Local CMD findstr search of figures.csv. | PASS — 50.50 remains open, -2 days overdue, not yet due. |
| INV-4199 disputed classification | Local CMD findstr search of figures.csv. | PASS — 1,084.06, 33 days overdue, classified separately as disputed. |
| Total overdue excluding disputed | Local Python decimal arithmetic using the three verified overdue band totals. | PASS — 17,765.64. |
| Aged receivables: all 40 invoice rows and seven columns | ChatGPT actually executed Python and compared the 280 invoice fields against figures.csv. | 279 exact matches after normalizing numeric formatting and one capitalization-only difference (disputed versus DISPUTED). No financial discrepancy was found. No missing or duplicate invoices. Invoice sorting and the two-table structure were also confirmed. |
| Aged receivables: oldest-first sorting | Verified using Python. | PASS — invoice rows are sorted by days overdue in descending order, verified using Python. |
| Aged receivables: all eight summary amounts | Compared against work-checker results. | PASS — all eight amounts match the independently checked totals. |
| Aged receivables: all 19 customer balances | Checked using the local work-checker. | PASS — every customer balance matches the local work-checker results. Harbourline Hotels Group remains at 10,211.79. |
| Aged receivables: all 19 customer oldest days | Checked using local Python. | PASS — every value matches the local Python calculation. |
| Aged receivables: layout, two tables, reporting date, source and disputed invoice | Inspected the layout in WPS Office and the uploaded document preview; confirmed the table count using Python. | PASS — three-page layout inspected in WPS Office and uploaded document preview. Exactly two tables confirmed using Python. Reporting date is 2 November 2026, source is figures.csv, and INV-4199 is clearly highlighted as disputed. |
| Overdue memo: opens and page count | Opened the saved overdue-memo.docx in WPS. | Opens in WPS and shows Page 1/1. The memo is dense but fits one page. |
| Overdue memo: financial figures | ChatGPT actually executed Python using csv.DictReader and Decimal arithmetic to recalculate the uploaded figures.csv. | The financial figures match exactly. |
| Overdue memo: customer records, nine listed invoices, balances, credit limits, policy requirements, Rosa's decisions and account coverage | ChatGPT actually executed Python using csv.DictReader, Decimal arithmetic, customer grouping and credit-limit comparisons; it also checked the policy requirements and Rosa's decisions. | All three relevant accounts are covered. All nine invoice records and financial totals matched exactly. Instruction 5 Python verification has now actually been executed, confirming all nine memo invoice records, financial totals, customer limits and the CSV fingerprint. |
| Overdue memo: CSV fingerprint | ChatGPT actually executed Python SHA-256 hashing and compared the result with the previously checked file. | The CSV fingerprint matches the previously checked file. |
| Policy sections 4.1 and 5.1 at exactly day 60 | Noted during Instruction 5 verification. | Note the policy inconsistency between sections 4.1 and 5.1 at exactly day 60. It does not affect Harbourline's 72-day case. |

These checks were performed locally with AI guidance. They do not independently prove every original payment allocation or source due date.

The CSV fingerprint matches the original checker fingerprint: 292cb14a36af.

These checks were performed with AI assistance. They verify the document against the checked figures.csv, not every original ledger transaction.

## Instruction 6 — Monday meeting presentation

| Check | How I checked | Result |
|---|---|---|
| Presentation file and location | Inspected Windows File Explorer. | PASS — monday-slides.pptx is present in work/claude/. |
| Slide count and title | Opened presentation in WPS. | PASS — five slides, correct title, company and reporting date. |
| Outstanding and overdue totals | Compared slide 2 with previously checked figures.csv totals. | PASS — 36,878.25 outstanding and 17,765.64 overdue excluding disputed. |
| Age bands and disputed amount | Compared slide 3 labels with checked figures. | PASS — all five age bands match. Disputed 1,084.06 is shown separately. |
| Financial reconciliation | Compared age-band total plus disputed amount with outstanding total. | PASS — 35,794.19 + 1,084.06 = 36,878.25. Difference 0.00. |
| Top five customers | Compared slide 4 with previously verified customer balances. | PASS — all five names, balances and ranking match. |
| Decisions and policy references | Compared slide 5 with the reviewed memo and approved plan. | PASS — recommendations are distinguished from approved decisions. Original policy clauses were not independently rechecked in this review. |
| Source filenames and reporting date | Inspected slides 2–5 and extracted PPTX content. | PASS — required sources and reporting dates are present. |
| Full-screen readability | Inspected all five slides in WPS presentation mode with AI assistance. | PASS — no visible overlapping or clipped text. Footers are small but readable. |
| Chart structure | Inspected extracted PPTX chart content. | Native bar chart confirmed. Embedded workbook and editability require independent verification. |

These checks were performed with AI assistance. Visual and extracted-content checks are complete. Independent Python verification of the PPTX remains to be confirmed. An additional presentation copy exists in work/ and must be reviewed before cleanup.

### Instruction 6 — Python verification follow-up

| Check | How I checked | Result |
|---|---|---|
| Independent PPTX structure and financial verification | ChatGPT executed Python using python-pptx, zipfile, csv, Decimal, hashlib and openpyxl. | PASS — five slides, valid PPTX archive, 40 invoices, 19 customers, matching CSV fingerprint, five chart values, five customer balances and four source/date footers. |
| Embedded chart workbook | Opened the embedded Workbook1.xlsx using Python. | Native chart and embedded workbook confirmed. Over 90 days is blank in the workbook but correctly displayed as 0.00 in the chart. No financial discrepancy. |

Python verification is now complete for the uploaded presentation. Original policy clauses were not independently rechecked in this run. No files were modified during verification.

PPTX SHA-256: 957f5d05bf633241c88d373a3c2c6e92138c1669910067bca156408a80295fbe

## Instruction 7 — Privacy and export checks

| Check | How I checked | Result |
|---|---|---|
| Aged receivables privacy | Inspected the document interface in Claude Desktop. | No Share button visible. Sharing permissions could not be independently verified. |
| Overdue memo privacy | Inspected the document interface in Claude Desktop. | No Share button visible. Sharing permissions could not be independently verified. |
| Monday meeting privacy | Inspected the presentation interface in Claude Desktop. | No Share button visible. Sharing permissions could not be independently verified. |
| Local exported files | Inspected Windows File Explorer and opened all three deliverables in WPS Office. | PASS — all three deliverables open successfully and are saved in work/claude/. |
| Consistency of exported figures | Compared the three deliverables with checked figures.csv. | PASS — total outstanding 36,878.25 and total overdue excluding disputed 17,765.64 agree. |
| Extra presentation copy | Removed the additional presentation from work/ and inspected work/claude/. | PASS — all four required files remain in work/claude/. |
| Static export test | Attempted to place a typing cursor in the Claude memo preview. | NOT TESTED — direct editing was unavailable in the preview. The verified memo was left unchanged. |

Privacy and export checks were performed with AI assistance using the Claude Free manual-download route. No sharing action was performed during these checks. Sharing permissions remain unverified. The static nature of downloaded exports is understood, but the practical editing test could not be completed.

## Instruction 8 — Fourth project rule

Rule added to Claude project instructions:

"Take every figure for a deliverable from the checked figures file, exactly as written, and name that file on it."

The BEFORE and AFTER tests used the same prompt, checked figures.csv and existing project credit policy, in separate project chats.

| Check | How I checked | Result |
|---|---|---|
| Fourth project rule | Inspected the project instructions before saving. | PASS — exact rule added and previous instructions preserved. |
| Total outstanding | Compared both test responses and slides with checked figures.csv. | PASS — both show 36,878.25. |
| Overdue excluding disputed | Compared both responses with the checked total of 17,765.64. | BEFORE included disputed in 18,849.70. AFTER correctly reported 17,765.64 in chat, but omitted the combined overdue total from the slide. |
| Source filename on deliverable | Visually inspected both test slides. | BEFORE — figures.csv missing. AFTER — figures.csv present in the footer. |
| Exact financial amounts | Compared displayed amounts with checked figures. | PASS — no financial amount rounding observed in either test. |
| Harbourline hold | Compared both responses with the reviewed policy and checked figures. | PASS — both identified INV-4141 at 72 days overdue and quoted section 4.1 in chat. |
| Hold approval | Reviewed both responses and slides. | PASS — Finance Manager approval distinguished from the hold recommendation. |
| Credit-limit test | Reviewed the limitations reported by Claude. | INCOMPLETE — customers.csv was not supplied in either test. |

Conclusion: Partial improvement. The AFTER test named the checked figures file on the actual slide and correctly separated overdue and disputed amounts in the chat. However, the combined overdue total was missing from the slide.

Both tests were performed with AI assistance using the Claude Free manual-attachment route. Claude could not access the local clone or AGENTS.md. A single BEFORE and AFTER comparison does not establish that the new rule will always produce correct results. Human verification remains necessary.

## Final work-checker verification

| Check | How I checked | Result |
|---|---|---|
| NOTES.md template | Ran stepcheck again after correcting the format. | PASS — all six required fields detected. |
| Check log completeness | Reviewed the checker report. | PASS — 53 existing entries, zero missing results. |
| Missing XLSX exception | Compared the README Free-route instructions with the local directory listing. | Explained — aged-receivables.docx is present and is the permitted alternative. |
| Final checker review | Saved a separate step-check-review.md. | PASS — original checker report preserved; current exception documented. |

## Verification scope clarification

The Python verification of the overdue accounts memo checked financial amounts, overdue days, invoice references, customer balances, credit limits and account statuses against the supplied data files.

Policy quotations and Rosa's payment decisions were reviewed separately. They were not independently verified by that Python run.

This clarification supersedes any earlier wording suggesting that the Python run also verified policy requirements and Rosa's decisions.

The presentation was visually reviewed against the checked figures. Earlier claims of additional automated presentation verification should not be treated as independently confirmed without the corresponding execution evidence.