# Check of planted.md

Checked on 2026-12-27 with the work-checker skill. The exceptions come from `checker-test.md`, run locally by the learner and left unedited. The leads in part 2 are Claude’s reading: check each quote yourself.

**What I checked:** `planted.md` (table 1) against `figures.csv`, keeping Days overdue >= 7 and Age band not disputed, as of 2 November 2026.
**How the files reached the code:** run by the learner in CMD; the files were then uploaded here. Their sizes and fingerprints match the report’s *Files read*.

## 1. What the code found

[`checker-test.md`](checker-test.md): 4 exceptions. They come from **two individual errors** and their **two effects**.

**Individual errors**

- [ ] **“INV-4141: `Amount open` is '1414.79' in the first file and '1414.76' in the second”**. A changed amount (`planted.md` line 11; `figures.csv` row 2). A separate calculation by code gives 0.03 too much.
- [ ] **“INV-4234 is only in the second file”**. Its row is missing from the reminder table (`figures.csv` row 14; line 22 of the original list). The amount there is 187.61.

**Effects of those errors, not further invoice errors**

- [ ] **“The row counts differ: 11 against 12”**. Caused by the missing INV-4234 row.
- [ ] **“The totals differ by -187.58”**. The net effect of both: 0.03 added and 187.61 removed (checked by code).

A line-by-line file comparison of the original and the copy shows only these two changed places.

## 2. Claude’s review: leads to check yourself

- [ ] **The copy now contradicts itself.** Its control total still reads “| Out: on the reminder list | 12 | 14795.91 |” (`planted.md`, Control total), but the code counted 11 rows and 14,608.33 in the table. The comparison did not report this.
- [ ] **INV-4234 is still named outside the table**, under “Before acting on any listed row”. A text search for the number alone would not show that its row is gone.

## 3. Not checked

Only invoice numbers, amounts, row count and total in table 1 were compared. Customers, due dates, days, stages, actions, responsibilities, other tables, prose and sending activity were not.

## 4. Your decisions

- [ ] Did the test find both changes you planted? You know what you changed; confirm it yourself.
- [ ] The README asks for “nothing else that isn't also in `checker-run-1.md`”. The count and total lines are not in that report. Decide whether, as effects of your two changes, they meet the test. Log it in `work/run-check.md`.