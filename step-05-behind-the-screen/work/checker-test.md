# Checker report: step-05-behind-the-screen/work/planted.md against step-04-three-deliverables/work/claude/figures.csv

Made by `the work-checker skill (scripts/check.py)` on 2026-12-27 05:38. It is a fixed set of rules, with no AI in it: the same files always give the same report. Don't edit this file; run the checker again instead.

**Inputs:** first: `step-05-behind-the-screen/work/planted.md`; second: `step-04-three-deliverables/work/claude/figures.csv` where Days overdue>=7, Age band!=disputed; matched on `Invoice` = `Invoice number`

## Exceptions to look into (4)

- [ ] The totals differ by -187.58
- [ ] The row counts differ: 11 against 12
- [ ] INV-4234 is only in the second file
- [ ] INV-4141: `Amount open` is '1414.79' in the first file and '1414.76' in the second

## Results

| | First | Second |
| --- | --- | --- |
| Rows | 11 | 12 |
| Total of `Amount open` / `Amount open` | 14,608.33 | 14,795.91 |
| Keys in both | 11 | |

## Files read

Each file's size, line count and fingerprint, so you can confirm the checker read your copy:

- `step-05-behind-the-screen/work/planted.md`: 5,265 bytes, 73 lines, sha256 2a137f0be276
- `step-04-three-deliverables/work/claude/figures.csv`: 2,987 bytes, 41 lines, sha256 292cb14a36af

Seal (lets `stepcheck` confirm this report is unedited): f75d550fe4262c7e
