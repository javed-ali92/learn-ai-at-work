# Step 03 notes: Your First Whole Job

Route: Full route
Hours: in class 4 · at home 3 · total 7

## Reply to Rosa

AI can prepare Monday's payment matching, but a person must check the results before anything is posted. Rosa should check the control totals, sample matched invoices, review every unmatched payment against the source records and policy, and approve decisions requiring human authority.

## Model used and why

Claude Sonnet 5.6, Medium effort, following my Step 01 model choices for accurate calculations and careful checking.

## Copperleaf case questions

- Score: 12/14 (85.7%).
- Reviewed how a sale becomes money, payment terms and the company background.

## Results

| Outcome | Count | Amount |
| --- | ---: | ---: |
| Payments received | 42 | 31,367.91 |
| Matched | 34 | 25,784.54 |
| Needs a person | 8 | 5,583.37 |

All eight exceptions remain fully unallocated.

## Practice questions

- Score: 12/15 (80%), self-reported.
- Roman Urdu translation assistance was used during these questions, as in Check yourself.
- Revision of the three missed questions remains pending.

## Project instructions

Added the third project rule:

> On every job that handles records or money, end with a control total: rows and amount in, rows and amount out by outcome, confirmation that they agree (or the exact difference), and everything left for a person to decide, each with the file and row IDs it rests on.

Before and after testing showed improved reporting, explicit reconciliation and source row references. However, both fresh runs proposed 36 applied payments and six unallocated payments instead of the checked result of 34 and eight.

The rule improved reporting but did not establish the exact-match requirement.

## Verification and limitations

- Work-checker self-test: 18/18 passed.
- Control totals independently checked using CMD.
- Matched rows reviewed using WPS Spreadsheet.
- Two matched payments checked against original source records.
- Eight exceptions reviewed against source evidence and policy.
- Suspicious refund email correctly flagged.
- CSV fingerprint verified.
- Allocation checker counting discrepancy, investigated later: line 342 of the checker script adds payment IDs to the `used` dictionary even when the applied amount is zero. Lines 348 and 351 then count dictionary membership rather than positive allocations, which explains the incorrect count of 42 applied payments instead of 34.
- Original checker reports and checker script were not edited.
- Printed one-page length of Rosa's summary was not verified.
- Claude Free could not access the local repository, so files were uploaded and downloaded manually.
- Reading summaries, verification and log wording were assisted by ChatGPT.
- Optional ChatGPT whole-job comparison was skipped.
- Full independent reading and assessment requirements were not completely verified.
- Full-route activities were attempted; full completion was not completely verified.
- Total time was earlier recorded as approximately 7 hours.

## Check yourself (on my own, without AI)

Roman Urdu translation assistance was used during this assessment, so it was not entirely independent.

Overall score: 8/10 (80%).

| Exam domain | My score | Sections I will re-read (any domain under 70 percent) |
| --- | --- | --- |
| 1. Task definition and prompting | 1/1 (100%) | None required by this score |
| 2. Output evaluation and quality control | 1/1 (100%) | None required by this score |
| 3. Capability, model and context selection | Not reported | Not determined |
| 4. Workflow design and integration | Not reported | Not determined |
| 5. Configuration and knowledge management | Not reported | Not determined |
| 6. Responsible use, data protection and governance | Not reported | Not determined |

No reported domain scored below 70%. Revision of the two missed questions remains pending.

## Reflection

AI-assisted draft for learner confirmation:

- What I learned: How to give AI a whole job, check control totals and verify results against original evidence.
- What was hard, and how I got past it: Checking payment exceptions and understanding the checker discrepancy. I used CMD, Notepad, WPS Spreadsheet and AI guidance to investigate.
- What I will learn next on my own: How to manage one job with multiple deliverables and check each deliverable before accepting it.
