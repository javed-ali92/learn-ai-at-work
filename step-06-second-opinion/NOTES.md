# Step 06 notes: A Second Opinion and the Human Check

Route: Full route
Hours: in class 0 · at home 11 · total 11

## My answers to the case's questions for discussion

I studied all five core and nine optional questions with my AI tutor. The five
core answers are below. Each is AI-assisted, and I agree with it.

### 1. What problem was Nisha really trying to solve, and can one book solve it?

I think Nisha was trying to solve three connected problems: financial pressure,
career uncertainty and fear of AI. Writing a book was a useful first step, but
one book alone cannot solve all three problems.

### 2. Which score would I trust?

I would not blindly trust either score. I would use ChatGPT's independent review
to identify weaknesses, then check the evidence and grading criteria myself
before making a final decision.

### 3. Which decisions did Nisha make herself?

Nisha decided the scope of the book, selected which AI suggestions to accept,
checked the facts and approved the final version herself.

I think her decision to keep final verification under human control made the
biggest difference because AI-generated grades alone could not guarantee
accuracy.

### 4. Why did the AI tools keep adding more, and how did Nisha keep control?

AI tools sometimes try to make their output more comprehensive by adding
material beyond the original request. This causes scope creep.

Nisha maintained control by setting clear boundaries, stopping unnecessary
additions, reviewing suggested changes and keeping final decisions in her own
hands.

### 5. What should Nisha do next?

I think Nisha should improve her existing method and test it on another chapter
before writing the whole book or starting a company.

Evidence: The independent reviewer identified weaknesses that the original AI's
grading had missed.

Risk: Repeated reviews and human fact-checking could make the process
time-consuming and difficult to scale.

## What each reviewer caught that the others didn't

**Claude reviewer (AI-assisted, found by comparing the review records):** The
Claude reviewer caught the ambiguous phrase "the oldest by 72 days" in Round 1,
under criterion 4, "A bank can understand it." The wording could be
misunderstood as meaning that the invoice was 72 days older than the other
invoices. This was corrected before the independent ChatGPT review.

**Second opinion, ChatGPT (AI-assisted, based on the review records):** The
independent ChatGPT reviewer caught two missing requirements from section 5.2:
reminders must be prepared using approved templates and checked against the
ledger before being sent. The Claude reviewer had not flagged these omissions.
Both requirements were subsequently added to the bank summary.

**Me (AI-assisted):** During my human fact-check, I used local Python with AI
guidance to compare the outstanding balances of all 19 customers against their
actual credit limits in customers.csv. I confirmed that none exceeded its credit
limit by more than 10 percent. Neither AI reviewer had performed this check.
This was an additional human verification, not a financial error that I
independently discovered.

## Check yourself (on my own, without AI)

| Exam domain | My score | Sections I will re-read (any domain under 70 percent) |
| --- | --- | --- |
| 1. Task definition and prompting | 1/1 | None |
| 2. Output evaluation and quality control | 2/2 | None |
| 3. Capability, model and context selection | Not displayed | Not known |
| 4. Workflow design and integration | Not displayed | Not known |
| 5. Configuration and knowledge management | Not displayed | Not known |
| 6. Responsible use, data protection and governance | Not displayed | Not known |

Second attempt: single questions 6/7 (85.71%), case-based questions 4/4 (100%).
Combined 10/11 (90.91%), calculated manually; this is not an official platform
combined score. I reviewed the explanation for the incorrect answer.

## Reflection

- What I learned: I learned that a high AI grade does not guarantee factual
  accuracy. Independent reviews, source verification and human approval are
  essential before using an AI-generated document. (AI-assisted)
- What was hard, and how I got past it: The hardest parts were verifying 49
  facts, understanding checker exceptions and managing Claude Free's
  limitations. I overcame these difficulties by breaking the work into small
  steps, using local Python, checking the original source files and manually
  transferring files between AI tools. (AI-assisted)
- What I will learn next on my own: I will learn to use Python and the
  Work-checker more independently to verify financial records, investigate
  exceptions and check AI-generated documents against their original sources.
  (AI-assisted)

## Results

- Theory: 9 readings completed. Quizzes 31/32 (96.88%); one quiz score was not
  saved on the learning platform.
- The goal and grading guide were prepared before the first draft.
- Claude reviewer: Round 1, 12/15; Round 2, 14/15.
- Independent ChatGPT review: 8 findings accepted, none rejected, 1 checked with
  no correction needed.
- Human fact-check: 49/49 confirmations, with AI guidance.
- Human fact-check sign-off: Javed Ali, 30 December 2026.
- Work-checker: 7 direct matches and 2 explained false positives.
- Total owed 36,878.25; overdue excluding disputed 17,765.64; disputed 1,084.06;
  largest customer Harbourline Hotels Group, 10,211.79.
- Word document and one-page PDF created. The PDF was reviewed and no
  substantive content differences were found, but exact punctuation was not
  fully confirmed.
- Sixth project rule added. Before it, no separate fact-check list was produced.
  After it, 11 claims were listed with source references and empty human
  confirmation cells. The before-and-after test is recorded in my local
  fact-check.md.

## Teacher discussion

- I accepted including section 5.3, because automatic customer reminders are
  prohibited and human control must be preserved. (AI-assisted, confirmed by me)
- I rejected no findings. The draft-status finding needed no correction because
  the summary was not approved for release. (AI-assisted, confirmed by me)
- I checked the Harbourline total and the zero amount over 90 days using local
  Python and the source files.
- A checker exception does not necessarily mean that a figure is wrong. (My own
  answer)

## Limitations

- Policy sections 4.1 and 5.1 remain inconsistent about day 60.
- Actual hold approval, reminders sent and unallocated payments remain
  unverified.
- Claude Free could not access the local repository directly.
- The sixth rule passed a structural test, but not every source ID was
  independently rechecked.
- The five-minute verification time was not measured.
- The bank summary remains a draft and is not approved for release.

## AI assistance disclosure

Claude drafted and revised the bank summary and fact-check list, made the Word
and PDF copies, and compiled these notes. A Claude reviewer graded the summary,
and ChatGPT gave the second opinion and guided my human fact-check. I studied
the discussion questions with an AI tutor. Answers and reflections marked
AI-assisted were not written independently.