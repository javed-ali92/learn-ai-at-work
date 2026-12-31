# Checker report: figures in step-06-second-opinion/work/bank-summary.md

Made by `the work-checker skill (scripts/check.py)` on 2026-12-30 16:48. It is a fixed set of rules, with no AI in it: the same files always give the same report. Don't edit this file; run the checker again instead.

**Inputs:** document: `step-06-second-opinion/work/bank-summary.md`; checked against: `step-04-three-deliverables/work/claude/figures.csv`; also: copperleaf/customers.csv

## Exceptions to look into (2)

- [ ] 0.00 in the document doesn't match any figure, total or group total in the checked files
- [ ] 10,211.79 in the document doesn't match any figure, total or group total in the checked files

## Results

| Figure in the document | Where it comes from |
| --- | --- |
| 36,878.25 | the total of `Amount open` in `step-04-three-deliverables/work/claude/figures.csv` |
| 17,765.64 | the total of `Amount open` where `Age band` is 1-30, 31-60, 61-90 in `step-04-three-deliverables/work/claude/figures.csv` |
| 1,084.06 | a value in the `Amount open` column of `step-04-three-deliverables/work/claude/figures.csv` |
| 18,028.55 | the total of `Amount open` where `Age band` is not yet due in `step-04-three-deliverables/work/claude/figures.csv` |
| 12,441.91 | the total of `Amount open` where `Age band` is 1-30 in `step-04-three-deliverables/work/claude/figures.csv` |
| 3,908.97 | the total of `Amount open` where `Age band` is 31-60 in `step-04-three-deliverables/work/claude/figures.csv` |
| 1,414.76 | a value in the `Amount open` column of `step-04-three-deliverables/work/claude/figures.csv` |
| 0.00 | **not found in the checked files** |
| 10,211.79 | **not found in the checked files** |

## Files read

Each file's size, line count and fingerprint, so you can confirm the checker read your copy:

- `step-04-three-deliverables/work/claude/figures.csv`: 2,987 bytes, 41 lines, sha256 292cb14a36af

Seal (lets `stepcheck` confirm this report is unedited): a40bf684448aa4b6
