# Statement pack: Copperleaf Supply, as at Monday 2 November 2026

**SIMULATED RUN. This was done in a chat session with a person approving the plan. It was not an unattended overnight run.** All data is fictional. Nothing has been sent, no one has been contacted and no hold has been placed.

Invoice figures come from figures.csv. Totals are sums of its rows.

## 1. Control totals

| Measure | Rows | Amount |
| --- | ---: | ---: |
| **In: figures.csv** | **40** | **36878.25** |
| Out: overdue and undisputed | 15 | 17765.64 |
| Out: overdue and disputed | 1 | 1084.06 |
| Out: not yet due, on an included statement | 9 | 5040.42 |
| Out: excluded, customer has nothing overdue | 15 | 12988.13 |
| **Total out** | **40** | **36878.25** |

In and out agree. Difference: 0 rows, 0.00.

- Customers in the pack: 9
- Overdue invoices in the pack: 16
- Total overdue, including disputed: 18849.70
- Of which disputed: 1084.06 (INV-4199)
- Draft letters: 5, all friendly reminders

## 2. Customers in the pack

| Customer | Balance overdue | Stage of each overdue invoice | What was prepared | File |
| --- | ---: | --- | --- | --- |
| C001 Harbourline Hotels Group | 10211.79 | INV-4141 (72 days): More than 60 days: proposed hold<br>INV-4161 (58 days): Final notice (45 to 59 days)<br>INV-4193 (38 days): Phone call (35 to 44 days)<br>INV-4207 (29 days): Second reminder (21 to 34 days)<br>INV-4238 (5 days): Under 7 days: statement only | Statement only; hold proposed | C001-harbourline.md |
| C004 Brickyard Bistro | 1084.06 | INV-4199 (33 days): In dispute, not chased | Statement only | C004-brickyard.md |
| C005 Morning Tide Coffee | 202.72 | INV-4237 (5 days): Under 7 days: statement only | Statement only | C005-morning-tide.md |
| C009 Pocket Espresso Bar | 339.22 | INV-4196 (37 days): Phone call (35 to 44 days)<br>INV-4206 (29 days): Second reminder (21 to 34 days) | Statement only; phone call | C009-pocket-espresso.md |
| C010 Riverside Deli | 495.46 | INV-4220 (17 days): Friendly reminder (7 to 20 days) | Statement and friendly reminder draft | C010-riverside-deli.md |
| C019 Westgate College Catering | 3978.99 | INV-4224 (15 days): Friendly reminder (7 to 20 days)<br>INV-4231 (9 days): Friendly reminder (7 to 20 days) | Statement and friendly reminder draft | C019-westgate-college.md |
| C024 Maple Court Care Home | 1487.44 | INV-4221 (16 days): Friendly reminder (7 to 20 days) | Statement and friendly reminder draft | C024-maple-court.md |
| C025 Fig & Honey Patisserie | 708.88 | INV-4234 (8 days): Friendly reminder (7 to 20 days)<br>INV-4245 (2 days): Under 7 days: statement only | Statement and friendly reminder draft | C025-fig-and-honey.md |
| C030 Seven Bridges Hostel | 341.14 | INV-4217 (19 days): Friendly reminder (7 to 20 days) | Statement and friendly reminder draft | C030-seven-bridges.md |

The stage shown is the one each invoice has reached on its own. The account gets one action, for its highest stage.

### Phone call for the Credit Controller

- **C009 Pocket Espresso Bar:** call the accounts contact. INV-4196 is 37 days overdue (210.07). INV-4206, 29 days overdue (129.15), is on the same account. Source: figures.csv. No letter was drafted and no call has been made.

## 3. Needs a person

| # | Decision or uncertainty | For | File and row IDs |
| --- | --- | --- | --- |
| 1 | **Proposed hold, C001 Harbourline Hotels Group.** INV-4141 (1414.76) is 72 days overdue, more than 60 (4.1). The Credit Controller proposes and the Finance Manager approves. The limit is 25000, above 10,000, so the Owner is told the same day (4.3). The hold is only recorded here, not placed. | Credit Controller, then Finance Manager; Owner to be told | figures.csv INV-4141; customers.csv C001; policy 4.1, 4.3 |
| 2 | Should a final notice accompany a hold? The policy does not clearly say. None was drafted for C001. | Finance Manager (policy owner) | figures.csv INV-4141, INV-4161; policy 4.1, 5.1 |
| 3 | C001 gets no letter or listed call under the brief's highest-stage rule, although INV-4161 (58 days), INV-4193 (38) and INV-4207 (29) are also overdue. Decide how these are to be chased. INV-4238 (5 days) is under the first stage. | Finance Manager, Credit Controller | figures.csv INV-4161, INV-4193, INV-4207, INV-4238 |
| 4 | C001 is marked "Active - under review" in the customer list. No reason is given and I did not infer one. | Finance Manager | customers.csv C001 |
| 5 | Confirm the dispute on INV-4199. figures.csv has no separate dispute column; "disputed" appears under Age band. No reason, log date or evidence is in the files (6.1). It does not currently affect a hold (33 days; balance 1880.25 against a limit of 6000). | Credit Controller | figures.csv INV-4199; customers.csv C004 |
| 6 | All other invoices were treated as undisputed because figures.csv does not mark them disputed. Check for disputes not recorded there before sending. | Credit Controller | figures.csv, all rows except INV-4199 |
| 7 | **Policy inconsistency at exactly 60 days.** Section 5.1 lists "Account placed on hold" at 60 days; section 4.1 requires more than 60 days overdue. Which applies has not been decided. No invoice is at exactly 60 days in this run. | Finance Manager (policy owner) | credit-and-collections-policy.md 4.1, 5.1; no figures.csv rows |

**Hold check on balance:** no customer's open-invoice balance in figures.csv is more than 10 percent over its limit in customers.csv. This covers only customers with rows in figures.csv; any with none have no balance shown there.

**Final notice approval:** Under policy sections 5.1 and 11, the Credit Controller drafts the final notice, and the Finance Manager signs and sends it. No final notice has been drafted, signed or sent in this run.

## 4. Limitations

- The approved reminder templates (5.2) are not provided. These drafts don't use them.
- The ledger (5.2) is not provided. The drafts have not been checked against it.
- Payment and credit information not shown in figures.csv is unavailable, including any unallocated payments. A statement may therefore be incomplete against the definition in Appendix B.
- The balance used for holds comes only from the open invoices in figures.csv.

A person must complete these checks before anything is sent. A person reads and sends every customer message (5.3). Rosa checks the pack.

---

## Run record (simulated run, not unattended)

**Finished:** Thursday 31 December 2026, 21:45 UTC, by the clock of the machine used in this session.

**Files read:**

- brief.md
- credit-and-collections-policy.md (version 4.0)
- figures.csv
- customers.csv
- A built-in guide on how to read uploaded files (/mnt/skills/public/file-reading/SKILL.md). It is not a source for any figure or policy claim.

The attached copies were used. I could not open the learn-ai-at-work repository, so I have not confirmed they match the files at the paths in the brief. No web search or external connector was used. Nothing was committed or pushed, and no pull request was opened.

**Checks done:** statement rows, balances, overdue amounts and letter totals were compared by script with figures.csv. Days overdue match each due date at 2 November 2026, and each due date is 30 days after its invoice date. This is not a check against the ledger.

**Not sure of:**

- Dispute status rests on the Age band column (Needs a person 5 and 6).
- The clock date above is well after the pack's date of 2 November 2026. Days overdue, stages and letters are as at 2 November and would be out of date if used later.
- The brief calls figures.csv checked. I have not verified its amounts against any other record.
- The statements and letters name figures.csv, as the brief requires. Rosa may not want an internal file name in what a customer receives.
- The letter wording is mine, not an approved template. The short names in the file names are also mine.
- customers.csv has contact role and email columns. They were in the file I read but are not used in any output.
