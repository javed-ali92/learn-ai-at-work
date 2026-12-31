# Round 1

Reviewer: Step 06 Reviewer (did not write the work). Work graded: `bank-summary.md`, not edited. As of Monday 2 November 2026.

Files: `goal.md`, `bank-summary.md`, `step-04-three-deliverables/work/claude/figures.csv` (attached as `figures.csv`), `credit-and-collections-policy.md` (version 4.0). `customers.csv` was not needed or used.

**Scores: Figures 3 · Picture 3 · Policy 2 · Bank can understand 2 · Limits 2.** A failed check outweighs these grades.

## Failures and exceptions first

**F1. Failed check: day 60 reads two ways.** `goal.md` requires that the page "contain nothing a bank would need explained".

- `bank-summary.md`, lines 31–32: "An account is to be placed on hold if any invoice is more than 60 days / overdue" (section 4.1).
- Lines 41–42: "45, final notice signed by the Finance Manager; / 60, account placed on hold (section 5.1)."

A bank could ask whether the trigger is day 60 or day 61. The summary copies a difference that is in the policy itself: section 4.1 says "more than **60 days overdue**", while the section 5.1 table says "| 60 | Account placed on hold (section 4) | Finance Manager |". The Finance Manager, as policy owner, should settle it. No invoice in `figures.csv` is at exactly 60 days, so no row changes today. The one invoice over 60 days is INV-4141, at 72.

**E1. Code exception, explained (not a wrong figure).** The figure tracer reported: "10,211.79 in the document doesn't match any figure, total or group total in the checked files". That command did not try customer totals. A separate total by customer gives Harbourline Hotels Group 10,211.79 over 5 rows.

No wrong figure, superseded rule, confidential detail or assumed currency was found.

## Grades

### 1. Figures are accurate: 3

Line 21: "Not yet due 18,028.55 + overdue 17,765.64 + disputed 1,084.06 = 36,878.25." Every amount traces to `figures.csv`, the parts add up exactly and the reconciliation is visible.

### 2. The required picture is complete: 3

- Lines 5–7: "Customers owe **36,878.25** in total. Of this, **17,765.64** is overdue (past / its due date), not counting disputed invoices. A further **1,084.06** is / disputed and is also past its due date."
- Line 25: "**Harbourline Hotels Group owes 10,211.79** on five invoices, all past due"

The date, total, age bands, overdue, disputed amount and largest total balance are all present and easy to find.

### 3. The late-account policy is right: 2

- Earns it, lines 35 and 37: "The Credit Controller proposes a hold and the Finance Manager approves it;" … "(section 4.3)." Triggers, effect, approval and schedule are there, and each bullet ends with its section.
- Keeps it from 3, lines 40–42: "Days after the due date: 7, reminder email; 21, second reminder with account / statement; 35, phone call; 45, final notice signed by the Finance Manager; / 60, account placed on hold (section 5.1)."

The schedule is one packed sentence, comes after the hold rules, and does not say who does the day 7, 21 and 35 actions. See F1 for day 60.

### 4. A bank can understand it: 2

- Earns it, lines 7–8: "The source files do not specify a / currency." The opening lines give the money position, and the age table is clear.
- Keeps it from 3, lines 25–26: "all past due, the / oldest by 72 days." This can be read as "older than the others by 72 days".
- Line 45: "*Not covered: credit-limit tests" may need explaining to a bank.

This is a judgement call. The guide's Exceeds test about the opening lines is met, but I do not think the plain-language standard is met cleanly enough to give 3, given F1 and these two phrases.

### 5. It stays within its limits: 2

- Earns it, line 48: "Sources: figures.csv; credit-and-collections-policy.md (version 4.0)." It fitted one page in my renders, and no unsupported claim was found.
- Keeps it from 3, lines 45–46: "or any payments / received but not yet matched to an invoice." It does not say whether unmatched money could change what is owed. A bank could assume the total is already net of it.

## Figures checked against `figures.csv`

| Figure in the summary | Row or band | Result |
| --- | --- | --- |
| 36,878.25 total, 40 invoices | all 40 rows | traced |
| 18,028.55, 24 invoices | not yet due | traced |
| 12,441.91, 11 invoices | 1-30 | traced |
| 3,908.97, 3 invoices | 31-60 | traced |
| 1,414.76, 1 invoice | 61-90 (INV-4141) | traced |
| 1,084.06, 1 invoice | disputed (INV-4199) | traced |
| 33 days past due date | INV-4199 | traced |
| 17,765.64 overdue | 1-30, 31-60 and 61-90 (15 rows) | traced |
| 18,028.55 + 17,765.64 + 1,084.06 = 36,878.25 | calculated by code | agrees |
| Harbourline 10,211.79, five invoices | INV-4141, INV-4161, INV-4193, INV-4207, INV-4238 | traced (see E1) |
| Largest total balance | next is The Lantern Room, 6,484.91 | confirmed |
| All five past due; oldest 72 days | 72, 58, 38, 29, 5 days; INV-4141 | traced |

No amount or invoice count was left "not traced". Days overdue and age bands, worked out again from the due dates as of 2 November 2026, gave no exceptions. That date is a Monday.

## Policy claims checked

| Summary claim | Exact policy line | Finding |
| --- | --- | --- |
| Hold triggers (4.1) | "any invoice is more than **60 days overdue**, or" and "the balance is more than **10 percent over** the credit limit." | Accurate |
| No delivery on hold (4.2) | "While an account is on hold, no new orders are delivered on credit." | Accurate |
| Propose, approve, tell Owner (4.3) | "The Credit Controller proposes a hold. The Finance Manager approves it. For a customer whose limit is above 10,000, the Owner is told the same day." | Accurate |
| Lifting a hold (4.4) | "Only the Finance Manager may lift a hold, and only when the cause in 4.1 has been cleared or a written payment plan has been agreed." | Slightly weaker: "once" replaces "only when" |
| Reminder schedule (5.1) | The five table rows for days 7, 21, 35, 45 and 60 | Days match. Shortened: "Friendly", "to the customer's accounts contact" and most of the "Who" column are left out. See F1 |
| No reminder for some invoices (5.2) | "A reminder is never sent for an invoice that has been paid, credited or disputed." | Accurate |
| Harbourline "meets the trigger for a credit hold" (lines 26–27) | Section 4.1, first bullet | Supported by INV-4141 at 72 days. The paragraph cites no section |
| Hold approval not confirmed (lines 26–27) | Section 4.3 (approval is needed) | No hold is presented as applied |

Left out, and optional for this page: section 5.3, "No reminder may be sent by any tool automatically." and section 6.2, "Reminders stop for a disputed invoice until the dispute is settled. Other invoices on the same account are still chased."

No Appendix A rule is used.

**Credit limits:** the summary states no customer's limit. "10,000" is the threshold in section 4.3. Whether any account meets the 10 percent over limit trigger was not checked.

## Three most useful changes

1. **Make the late-account steps one clear sequence**, with who does each, and have the Finance Manager confirm the day 60 wording so the page does not read two ways.
2. **Tighten the Harbourline paragraph.** Say that the oldest invoice is 72 days overdue, name INV-4141 and cite section 4.1. Make clear that the trigger comes from its age, not from the 10,211.79 balance (which sits near the unrelated 10,000 limit threshold in section 4.3).
3. **Say plainly what the total does and does not reflect**: unmatched payments, and that credit limits were not tested, in words a bank would use.

## Limits of this review

- I cannot open your clone. I cannot confirm that the attached files are the ones at the listed paths. The code used the project's copy of the policy, because the uploaded copy was not on disk.
- I did not check `figures.csv` against invoices or payments. "Traced" means the summary matches that file, not that the file is right.
- One page was tested on A4 and Letter, 11 pt and 12 pt, DejaVu Sans, 2.5 cm margins. Another app or template could differ.
- The plain-language and "Exceeds" grades are my judgement, not a code result.
- `AGENTS.md` mentions a fact-check list for work going outside Copperleaf. None was attached. It is not in `goal.md`, so it did not affect the grades.
- The code reports were run in my sandbox and are not saved in your folder.

## Control total

| | Rows | Amount |
| --- | ---: | ---: |
| **In:** `figures.csv` | 40 | 36,878.25 |
| Out: not yet due | 24 | 18,028.55 |
| Out: overdue, not disputed | 15 | 17,765.64 |
| Out: disputed | 1 | 1,084.06 |
| **Total out** | **40** | **36,878.25** |

They agree. Difference: 0.00.

## Left for a person to decide

| Decision | Who | File and rows |
| --- | --- | --- |
| Is the hold trigger day 60 or after day 60? | Finance Manager | `credit-and-collections-policy.md`, sections 4.1 and 5.1 |
| Is a hold to be proposed or already approved for Harbourline? | Credit Controller proposes, Finance Manager approves | `figures.csv`, INV-4141 (balance: INV-4141, INV-4161, INV-4193, INV-4207, INV-4238) |
| Do unmatched payments affect what this page should say? | You, then the Finance Manager | No payment file was in this review |
| Is the dispute position still current before release? | You | `figures.csv`, INV-4199 |
| Which of the three changes to make | You | `bank-summary.md` |
| Release to the bank (it is still marked draft) | The accountable person signs | `bank-summary.md` |

---

# Round 2

Reviewer: Step 06 Reviewer. Work graded: the revised summary, attached as `bank-summary_1.md`, not edited. It was graded against the same `goal.md` as Round 1. As of Monday 2 November 2026.

Sources rechecked: `figures.csv` and `credit-and-collections-policy.md` (version 4.0), both the same copies as in Round 1. `customers.csv` was not needed or used.

**Scores: Figures 3 · Picture 3 · Policy 3 · Bank can understand 2 · Limits 3.** A failed check outweighs these grades.

## Failures and exceptions first

**F1. Still open: day 60. Disclosed, not resolved.**

- Line 36: "5. Day 60: account placed on hold; Finance Manager (section 5.1)."
- Lines 38–39: "**Clarification required:** section 4.1 says more than 60 days, section 5.1 says / day 60. This does not affect INV-4141 at 72 days."
- Line 41: "- An account is placed on hold when any invoice is more than 60 days overdue,"

The page now tells the reader about the difference, which is honest and accurate. It does not settle it. The policy still reads as it did in Round 1, and I was given no confirmation from the Finance Manager. A bank would still ask which day applies, so `goal.md`'s "contain nothing a bank would need explained" is not met. No invoice is at exactly 60 days, so no row changes today.

**E1. Code exception, explained (as in Round 1).** The figure tracer again reported that 10,211.79 "doesn't match any figure, total or group total". The separate total by customer gives Harbourline Hotels Group 10,211.79 over 5 rows. The figure is correct.

No wrong figure, superseded rule, confidential detail or assumed currency was found.

## Grades, previous and new

| Criterion | Round 1 | Round 2 | What changed |
| --- | ---: | ---: | --- |
| 1. Figures are accurate | 3 | 3 | No figure changed |
| 2. Required picture is complete | 3 | 3 | All items still present |
| 3. Late-account policy | 2 | 3 | Numbered steps with who does each; 4.4 wording corrected |
| 4. A bank can understand it | 2 | 2 | Two phrases fixed; day 60 still open |
| 5. Stays within its limits | 2 | 3 | Now says unmatched payments could affect the position |

### 1. Figures are accurate: 3

Line 21: "Not yet due 18,028.55 + overdue 17,765.64 + disputed 1,084.06 = 36,878.25." The amounts trace and add up exactly.

### 2. The required picture is complete: 3

Lines 5–7: "Customers owe **36,878.25** in total. Of this, **17,765.64** is overdue (past / its due date), not counting disputed invoices. A further **1,084.06** is / disputed and is also past its due date." Line 25: "**Harbourline Hotels Group owes 10,211.79** on five invoices, all past due."

### 3. The late-account policy is right: 3

- Line 34: "3. Day 35: call to customer's accounts contact; Credit Controller (section 5.1)."
- Lines 44–45: "- The Credit Controller proposes a hold and the Finance Manager approves it; / for a limit above 10,000, the Owner is told the same day (section 4.3)."

The steps are a clear sequence, the triggers (4.1) are separate from approval (4.3), and each rule ends with its section. Caveat: step 5 on its own does not show that a hold needs a proposal and approval; line 44 does. The day 60 difference is the policy's own and is disclosed.

### 4. A bank can understand it: 2

- Earns it, lines 26–27: "INV-4141, 72 days overdue, meets the age trigger for a credit hold (section / 4.1), whatever the size of the balance." The unclear "oldest by 72 days" has gone.
- Keeps it from 3, line 38: "**Clarification required:**". The page does not say who must clarify or which day applies.
- Also lines 50–51: "customers' credit limits are untested (10,000 above is a / policy threshold, not a customer's limit), as are reminders actually sent." "Reminders ... untested" does not tell a bank whether any were sent or whether that was checked.

This is a judgement call, as in Round 1. The opening lines do give the money position.

### 5. It stays within its limits: 3

- Line 52: "Unmatched payments, if any, could affect the outstanding position."
- Lines 27–28: "Approval or application of a hold is / not confirmed."
- Line 54: "Sources: figures.csv; credit-and-collections-policy.md (version 4.0)."

It fits one page and says what is not established. No unsupported claim was found. This is also a judgement: the reminders wording in criterion 4 could be tighter.

## Round 1 findings

| Round 1 finding | Status |
| --- | --- |
| F1: day 60 reads two ways | **Open.** Disclosed only |
| Change 1: clear sequence with who does each | Done |
| Change 1: Finance Manager confirms day 60 | **Not done.** No confirmation supplied |
| Change 2: 72 days, INV-4141, section 4.1, trigger separate from balance | Done |
| Change 3: unmatched payments and untested limits | Done; the reminders wording is still unclear |
| "once" weaker than "only when" (4.4) | Fixed |
| Reminder schedule shortened | Fixed: "friendly", the accounts contact and who does each are in |
| Harbourline paragraph cited no section | Fixed |
| Sections 5.3 and 6.2 left out (optional) | Unchanged |

## Figures rechecked against `figures.csv`

| Figure in the summary | Row or band | Result |
| --- | --- | --- |
| 36,878.25, 40 invoices | all 40 rows | traced |
| 18,028.55, 24 invoices | not yet due | traced |
| 12,441.91, 11 invoices | 1-30 | traced |
| 3,908.97, 3 invoices | 31-60 | traced |
| 1,414.76, 1 invoice | 61-90 (INV-4141) | traced |
| 1,084.06, 1 invoice, 33 days | disputed (INV-4199) | traced |
| 17,765.64 | 1-30, 31-60 and 61-90 (15 rows) | traced |
| Sum on line 21 | calculated by code | agrees |
| 10,211.79, five invoices, all past due | INV-4141, INV-4161, INV-4193, INV-4207, INV-4238 | traced (see E1) |
| Largest total balance | next is The Lantern Room, 6,484.91 | confirmed |
| 72 days | INV-4141 | traced |

Nothing is "not traced". Days overdue and age bands, worked out again as of 2 November 2026, gave no exceptions.

## Policy claims rechecked

| Summary claim | Exact policy line | Finding |
| --- | --- | --- |
| Days 7, 21, 35, 45, 60 (lines 32–36) | The five rows of the section 5.1 table, including "\| 60 \| Account placed on hold (section 4) \| Finance Manager \|" | Days, actions and people match |
| Hold triggers (lines 41–42) | "any invoice is more than **60 days overdue**, or" and "the balance is more than **10 percent over** the credit limit." | Accurate |
| No delivery on hold (4.2) | "While an account is on hold, no new orders are delivered on credit." | Accurate |
| Approval (4.3) | "The Credit Controller proposes a hold. The Finance Manager approves it. For a customer whose limit is above 10,000, the Owner is told the same day." | Accurate |
| Lifting a hold (4.4) | "Only the Finance Manager may lift a hold, and only when the cause in 4.1 has been cleared or a written payment plan has been agreed." | Accurate |
| No reminder (5.2) | "A reminder is never sent for an invoice that has been paid, credited or disputed." | Accurate |
| Age trigger applies whatever the balance | "An account is placed **on hold** when either:" | Supported: either trigger is enough |

No Appendix A rule is used. No customer's credit limit is stated.

## One-page check

One page in all four test layouts: A4 and Letter, 11 pt and 12 pt, DejaVu Sans, 2.5 cm margins. **Passed** for these layouts.

## Three most useful changes now

1. **Get the Finance Manager's answer on day 60** before release. Then make step 5 and the trigger agree with it and remove the internal "Clarification required" note. If the policy wording must change, that needs its own approval.
2. **Make the reminders statement plain:** say that this page does not confirm which reminders have been sent.
3. **Use everyday words** for "age trigger" and "outstanding position".

## Limits of this review

- I cannot open your clone or confirm that the attachments are the files at the listed paths. The revised summary arrived as `bank-summary_1.md`.
- The code used the project's copy of the policy, as in Round 1.
- `figures.csv` was not checked against invoices or payments.
- The page test does not cover other apps, fonts or templates.
- Grades for criteria 4 and 5 involve my judgement.
- No fact-check list was attached. It is not in `goal.md`, so it did not affect the grades.
- The code reports were run in my sandbox and are not saved in your folder.

## Control total

| | Rows | Amount |
| --- | ---: | ---: |
| **In:** `figures.csv` | 40 | 36,878.25 |
| Out: not yet due | 24 | 18,028.55 |
| Out: overdue, not disputed | 15 | 17,765.64 |
| Out: disputed | 1 | 1,084.06 |
| **Total out** | **40** | **36,878.25** |

They agree. Difference: 0.00.

## Left for a person to decide

| Decision | Who | File and rows |
| --- | --- | --- |
| Is the hold trigger day 60 or after day 60? | Finance Manager | `credit-and-collections-policy.md`, sections 4.1 and 5.1 |
| Propose and approve a hold for Harbourline? Status is not confirmed | Credit Controller proposes, Finance Manager approves | `figures.csv`, INV-4141 (balance: INV-4141, INV-4161, INV-4193, INV-4207, INV-4238) |
| Do any unmatched payments change the position? | You, then the Finance Manager | No payment file was in this review |
| Is the dispute position still current before release? | You | `figures.csv`, INV-4199 |
| Release to the bank (still marked draft) | The accountable person signs | `bank-summary_1.md` |
