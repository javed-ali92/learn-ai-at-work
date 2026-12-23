# Step 01: Model Choices

Date: 23 December 2026
App: Claude Desktop
Plan: Free

## Available Models and Effort

- Sonnet 5.6
- Haiku 5.5
- Effort options shown: Low, Medium, High, Extra, Max.
- Fable 5.2 and Opus 5.6 require an upgrade.

## My Model Choices

| Job | Model | Effort | Reason |
| --- | --- | --- | --- |
| Matching payments | Sonnet 5.6 | Medium | Accurate calculations and careful checking. |
| Month-end report | Sonnet 5.6 | High | Detailed analysis of multiple financial records. |
| Drafting a payment reminder | Haiku 5.5 | Low | Simple writing task with limited reasoning required. |
| Summarising a customer email | Haiku 5.5 | Low | Straightforward reading and summarisation. |
| Decision note for Amira | Sonnet 5.6 | High | Policy interpretation, risk assessment and evidence-based reasoning. |

## My Learning

I should choose a model and effort level according to the complexity of the task. Using the strongest model for every task may waste time and usage limits.

These are AI-assisted choices that I agreed with before practical testing. Low effort on Haiku has not yet been confirmed.


## Instruction 9: Tested Model Choices

Date: 23 December 2026

| Job | Model and effort | Time | Right? | Sections right? | Left out or added |
| --- | --- | --- | --- | --- | --- |
| A | Haiku 5.5 Low | 8 sec | Yes: 5 invoices, total 10,211.79 | N/A | Added an unverified dollar sign and reported a status-check error. |
| A | Sonnet 5.6 Medium | 11 sec | Yes: 5 invoices, total 10,211.79 | N/A | Added invoice dates and due dates. |
| B | Haiku 5.5 Low | 7 sec | Correct but incomplete | 4.1-4.4 and 11 verified | Omitted section 3.5 and exceeded three lines. |
| B | Sonnet 5.6 Medium | 10 sec | Correct but incomplete | 3.5 and 4.1-4.3 verified | Omitted section 4.4. |
| B | Haiku 5.5 Low Retry | 7 sec | Correct but incomplete | 3.5, 4.2-4.4 and 10.3 verified | Omitted the exact 4.1 quote and Owner notification. |

## What I Learned from Testing

- Haiku Low was sufficient for Job A because it produced the correct count, invoice numbers and total in less time.
- For Job B, Sonnet Medium provided useful additional details, but it also missed a relevant rule. Both models required human verification.
- Retrying the same prompt can produce different answers.
- Using the strongest model for every task may consume unnecessary time and usage limits.
- I should choose the model according to the task and verify important results against the original evidence.

## Test Limitations

These conclusions are based on a small number of tests. Actual token usage and monetary costs were not measured. Code execution was not independently verified. Haiku Low availability was confirmed during testing.
