# Step 05 notes: Behind the Screen

Route: Full route (Claude Free)

Hours: in class 0 · at home 11 · total 11

## What the scheduled run remembered and what it didn't, and how I know

I used Claude Free, so I simulated the scheduled run manually in a fresh project chat instead of creating an actual scheduled task.

The run used the checked Step 04 figures.csv and the project's credit-and-collections-policy.md, version 4.0. It followed the reminder stages and excluded disputed invoices from the reminder list.

I checked the output using the work-checker and manual checks.

- Input: 40 invoices, total 36,878.25.
- Reminder list: 12 invoices, total 14,795.91.
- Disputed: 1 invoice, total 1,084.06.
- Under 7 days overdue: 3 invoices, total 2,969.73.
- Not yet due: 24 invoices, total 18,028.55.
- Reconciliation difference: 0.00.

The checker detected both planted mistakes. The original reminder list passed the comparison with zero exceptions.

I learned that a real scheduled run would start with a fresh workspace. It would use its saved instructions and accessible files, but it would not automatically remember previous decisions, cancellations or progress. Those records must be saved somewhere the next run can read them.

I disconnected unnecessary connectors, added the fifth project rule and tested it in a fresh chat. Claude refused the request to email a customer.

The reminder list remained a draft. Claude reported that nothing was sent. Actual sending permissions and external sending records were not independently verified.

My understanding of what a real scheduled run would and would not remember comes from the book's lesson "Work that runs while you sleep" and my manual simulation in a fresh project chat. No real scheduled task was created or tested, so its actual behaviour was not independently verified. The optional ChatGPT comparison was not performed.

## Check yourself (on my own, without AI)

My recorded assessment results:

| Assessment | Score | Attempt |
| --- | --- | --- |
| Case 1 | 6/6 | Third |
| Case 2 | 5/5 | Third |
| Case 3 | 5/6 | Third |
| Single questions | 6/7 | Second |
| Overall | 22/24 (91.67%) | Latest attempts |

I reviewed the missed questions. The Check yourself page was marked complete. Flashcard completion was not confirmed.

The available result screens did not show individual exam domain scores. I have not invented those scores.

| Exam domain | My score | Sections I will re-read (any domain under 70 percent) |
| --- | --- | --- |
| 1. Task definition and prompting | Not available | Cannot determine |
| 2. Output evaluation and quality control | Not available | Cannot determine |
| 3. Capability, model and context selection | Not available | Cannot determine |
| 4. Workflow design and integration | Not available | Cannot determine |
| 5. Configuration and knowledge management | Not available | Cannot determine |
| 6. Responsible use, data protection and governance | Not available | Cannot determine |

Additional learning results:

- Seven theory lessons: 29/29 across the latest attempts.
- Bootcamp practice questions: 13/13 (100%).
- Theory learning and practice questions included AI explanations and assistance. These were separate from the Check yourself assessment.

I will revisit file persistence and the Brightline payment-run lesson to strengthen my understanding of the missed questions.

## Reflection

- What I learned: I learned how AI works behind the screen, how the harness provides context to a stateless model, and why temporary workspaces are different from permanent storage. I also learned the difference between instructions, permissions and verification, and why human approval is important for payments and customer communications.
- What was hard, and how I got past it: Understanding scheduled runs, temporary workspaces, permissions and the work-checker was difficult. Claude Free also had limitations. I worked through these using manual simulations, CMD, Python, file comparisons, practical examples and repeated lesson attempts.
- What I will learn next on my own: I will continue practising safe AI workflows, permanent progress records, independent output verification and human approval. I will also explore real scheduled tasks when I have access to the required features.

**Reflection disclosure:** The reflection answers above were drafted with AI assistance and were not independently written in my own words.