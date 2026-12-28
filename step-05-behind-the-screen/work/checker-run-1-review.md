# Check of reminder-list-run-1.md

Checked on 2026-12-27 with the work-checker skill. The exceptions come from `checker-run-1.md`, run locally by the learner and left unedited. The leads in part 2 are Claude’s reading: check each quote yourself.

**What I checked:** `reminder-list-run-1.md` (table 1) against `figures.csv`, keeping Days overdue >= 7 and Age band not disputed, as of 2 November 2026.
**How the files reached the code:** run by the learner in CMD; the files were then uploaded here. Their sizes and fingerprints match the report’s *Files read*.

## 1. What the code found

[`checker-run-1.md`](checker-run-1.md): 0 exceptions.

- 12 invoice numbers in the list and 12 in the filtered source, all matched.
- Total 14,795.91 on both sides, with no amount differences.

Compared with the planted copy: the original has INV-4141 at 1414.76 and includes INV-4234, so neither the two invoice errors nor their count and total effects appear.

## 2. Claude’s review: leads to check yourself

- [ ] **No count and total at the top.** The list opens “SIMULATED scheduled run, done by hand.” (line 1); its “## Control total” is at line 60. The README expects the list to open with them; your project rule says to end with one.
- [ ] **Possible hold on Harbourline.** INV-4141 is listed at 72 days. Section 4.1: “any invoice is more than **60 days overdue**, or”. Section 4.3: “The Credit Controller proposes a hold. The Finance Manager approves it.” Check that nobody reads line 11, “Account placed on hold”, as a hold already approved.
- [ ] **Ledger not checked.** Section 5.2: “Reminders are drafted from the approved templates and checked against the ledger before they are sent.” The list says the ledger is missing.
- [ ] **A person sends.** Section 5.3: “A person reads and sends every customer message.”

## 3. Not checked

- Policy stages, actions and responsibilities.
- Customers, due dates and days overdue on each listed row.
- The list’s excluded-invoice tables and its prose.
- Credit limits, reminder history, payments since `figures.csv` and whether the dispute is still open.
- Actual sending activity or changes to files. A report with no exceptions is not proof that nothing was sent.
- Whether `figures.csv` itself is right.

## 4. Your decisions

- [ ] Accept the amount comparison for this list, or name what you still doubt. Log it in `work/run-check.md`.
- [ ] Credit Controller: whether to propose a hold; Finance Manager: whether to approve it (section 4.3). Check whether the Owner must be told (limit above 10,000).
- [ ] Before any message: check each invoice against the ledger (section 5.2).