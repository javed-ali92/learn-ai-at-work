## Claude's review: leads to check yourself

Final review, 29 December 2026. It uses the latest `NOTES.md`, `run-check.md` and your local `step-check.md`, with the other Step 05 files attached earlier. Uploaded copies were read; your local folder, settings and GitHub Desktop were not.

## Verified from the files

- **Your checker report:** its seal matches, so the attached copy is unedited since it was saved.
- **The 10 exceptions:** all name `start\run-check.md`, the blank template. `work\run-check.md` has 11 rows and none lacks a result. The script skips `/start/` written with forward slashes (`check.py`, line 482), so Windows backslashes get past that skip. These are not missing results in your work. Leave the template unchanged.
- **Other code results:** the listed files were found, the listed `NOTES.md` parts are filled in, and both checker reports are unedited.
- **38-day invoice:** INV-4193 is 2583.78, due 2026-09-25 and 38 days overdue (`figures.csv`, line 4). The list shows stage 35 (line 13), matching section 5.1 (line 66): “Phone call to the customer's accounts contact”, Credit Controller.
- **Pending wording:** the follow-up says instruction 8 covered the output verification. Earlier table rows are unchanged.
- **Scheduled-run basis:** `NOTES.md` now names the book lesson and your manual simulation, and says actual behaviour was not verified. I did not check the lesson itself.

## Checklist

| Item | Status | Evidence or gap |
| --- | --- | --- |
| Lock test and layers | Evidence found | Row 5 |
| Desk sheet true | Evidence found, with limits | Both row 6 results rest on your checks |
| Checker tested and totals | Evidence found | Both reports and “8. Move 1” rows |
| Edges and one stage | Evidence found | “8. Move 2”, “8. Move 3” and the follow-up |
| Nothing sent or changed; task stopped | Limited | “8. Move 4”; no task existed; mailbox not checked |
| Reminder list from a scheduled run | Simulated | Free-plan route; line 1 says “SIMULATED” |
| Every check has a result | Evidence found | Table complete; follow-up result is below the table |
| Fifth rule | Evidence found | Desk sheet, row 6 and this chat's instructions |
| Route, hours and scheduled-run notes | Evidence found | `NOTES.md` |
| Check yourself | **Partly met** | Scores recorded; individual domain scores unavailable |
| Reflection | **Not met as written** | Three answers present; disclosed as AI-drafted |
| Committed and pushed | Not done or not shown | Yours to do |

## Limitations

- The run was a manual Claude Free simulation, not a real scheduled task.
- Actual sending permissions and external sending records were not independently verified.
- Domain scores were unavailable, so sections to re-read by domain cannot be determined from them.
- You report adding this to `NOTES.md`: “Reflection disclosure: The reflection answers above were drafted with AI assistance and were not independently written in my own words.” The updated file was not attached to check. The checklist asks for your own words, recorded as you answered, so that requirement is not met as written.
- The README expects one new file at Move 4; your log lists more, and records why.
- The one-page print layout and the layout against `docs/notes-template.md` were not checked.

## Remaining decisions

- [ ] Exclude Step 04 `project-instruction.txt` from this commit. In **Changes**, leave it unticked; exclusion is not yet verified.
- [ ] Check that only the intended Step 05 files are ticked, including `step-check.md` and this review, and nothing under `start/`.

## Control total

From `step-04-three-deliverables/work/claude/figures.csv`, calculated by code.

| Outcome | Rows | Amount |
| --- | --- | --- |
| **In** | **40** | **36,878.25** |
| Reminder list | 12 | 14,795.91 |
| Disputed | 1 | 1,084.06 |
| Overdue 1–6 days | 3 | 2,969.73 |
| Not yet due | 24 | 18,028.55 |
| **Out** | **40** | **36,878.25** |

Rows and amounts agree, with no difference. For a person, by row in `figures.csv`: possible hold, INV-4141 (row 2); dispute, INV-4199 (row 6); ledger checks before any message, rows 2–5 and 7–14.

## Verdict: Ready with documented limitations

The work and checks have supporting evidence, and the 10 exceptions come from the blank template. The domain-score gap, the AI-drafted reflections, the simulation and the unverified items remain. Before committing, leave the Step 04 file out.
