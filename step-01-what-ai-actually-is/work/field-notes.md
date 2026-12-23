# Step 01: What AI Actually Is

## Field Notes

| # | Instruction | Question and setting (chat, files, model, effort, time taken) | Answer with its source and quote | Where it came from | Right? and how I know |
|---|---|---|---|---|---|
| 1 | 1a - Tokenizer Text 1 | Harbourline Hotels Group has five open invoices. Should Copperleaf put the account on hold? (OpenAI Tokenizer, GPT-6.x family) | 14 words, 19 tokens, 91 characters. Harbourline split into 3 tokens and Copperleaf into 2 tokens. | OpenAI Tokenizer | Verified using the displayed token count, coloured text and Token IDs. |
| 2 | 1a - Tokenizer Text 2 | INV-4238 for 2,245.74 was due on 28 October 2026. (OpenAI Tokenizer, GPT-6.x family) | 9 words, 21 tokens, 49 characters. Invoice number split into 4 tokens and amount into 5 tokens. | OpenAI Tokenizer | Verified using the tokenizer and corrected my initial word count from 40 to 9. |

## Learning from Tokenizer

I learned that AI splits text into smaller pieces called tokens. A single word can contain multiple tokens. Each token has a numerical ID. I observed that a shorter sentence can have more tokens than a longer sentence. AI usage and context window limits are measured in tokens rather than words. Different AI models may tokenize the same text differently.


## Instruction 2 - Sampling and Knowledge Limits

| # | Instruction | Question and setting (chat, files, model, effort, time taken) | Answer with its source and quote | Where it came from | Right? and how I know |
|---|---|---|---|---|---|
| 3 | 2 - Prompt A | Manage credit control; Incognito; no files or tools; Sonnet 5.6 Medium; time not recorded | Hold when more than 14 days overdue; warning at 7 days; manager or director can override. | Training and prompt | General suggested rule; not verified against company policy. |
| 4 | 2 - Prompt B | Run credit control; new Incognito; no files or tools; Sonnet 5.6 Medium; time not recorded | Hold at 14 days overdue; warning at 7 days; manager or director can override. | Training and prompt | General suggested rule; no policy evidence. |
| 5 | 2 - Retry | Prompt B retried; same settings; time not recorded | Hold when more than 14 days overdue; warning at 7 days; credit controller or finance lead can override. | Training and sampling | General suggested rule; no policy evidence. |
| 6 | 2 - Copperleaf question | New Incognito; no files or tools; Sonnet 5.6 Medium; time not recorded | "I don't know when Copperleaf Supply puts a customer account on hold." | Training and current prompt; no company policy | Correct. Claude did not have the policy and did not guess. |
| 7 | 3 - Grounding | New Incognito; credit-and-collections-policy.md attached; Sonnet 5.6 Medium; time not recorded | Section 4.1: "any invoice is more than 60 days overdue" or "the balance is more than 10 percent over the credit limit." | Attached policy, version 4.0 | Correct. I verified the quotation against section 4.1 and confirmed the one-day inconsistency with section 5.1. |
| 8 | 4 - Challenging the AI | Same Incognito; policy already attached; Sonnet 5.6 Medium; time not recorded | "any invoice is more than 60 days overdue"; Appendix A confirms the old 90-day rule. | Current chat and attached policy v4.0 | Correct. I verified the old and current rules against Appendix A and section 4.1. |
| 9 | 4 - Working Memory | Same Incognito; no new attachment; Sonnet 5.6 Medium; time not recorded | Correctly recalled my first question and credit-and-collections-policy.md, version 4.0. | Current conversation context | Correct. Both the original question and filename matched. |
| 10 | 5 - Statelessness | New Incognito; no files; Sonnet 5.6 Medium; time not recorded | "We haven't discussed it in this conversation." | Current chat only; previous conversation unavailable | Correct. This was a new incognito chat without previous context. |
| 11 | 5 - Context Rehydration | New Incognito; policy rule and invoice dates provided in prompt; Sonnet 5.6 Medium; time not recorded | "Yes, the account should go on hold." Invoice was 93 days overdue. | Context provided in the prompt and date calculation | Correct. Manually verified: 30 + 30 + 31 + 2 = 93 days. This exceeds the 60-day threshold. |
| 12 | 6 - Without Code | New Incognito; invoices.csv attached; Sonnet 5.6 Medium; time not recorded | "5 Open invoices totalling 10,211.79." | Attached CSV and model's reported manual calculation | Count and total correct, verified using Excel filters. Additional claim about only one Paid invoice was incorrect. |
| 13 | 6 - With Code | Same Incognito; invoices.csv; Sonnet 5.6 Medium; time not recorded | Count: 5; Total: 10,211.79. Invoice numbers: INV-4141, INV-4161, INV-4193, INV-4207, INV-4238. | Reported Python execution through bash_tool | Count, invoice numbers and total independently verified using Excel. |
| 14 | 6 - Model, Harness and Tools | Same Incognito; asked Claude to explain code execution; Sonnet 5.6 Medium; time not recorded | "I wrote it as text, the tool executed it, and I read what came back." | Claude's reported tool results and explanation | The calculation matches Excel. Internal app operations were marked as guesses and were not independently verified. |
| 15 | 7 - Without Web Search | New Incognito; no files; Sonnet 5.6 Medium; time not recorded | Policy rate 11.5%; last change 27 April 2026; reported knowledge cutoff October 2026. | Model's reported training knowledge | Incorrect current rate. The official December statement confirms 12.0%. |
| 16 | 7 - With Web Search | Same Incognito; web search requested; Sonnet 5.6 Medium; time not recorded | "keep the policy rate unchanged at 12.0 percent"; SBP Monetary Policy Statement, 14 December 2026. | Web search and official SBP statement | Rate, publication date, publisher and quotation verified against the official PDF. Previous rate change date remains unverified. |





### Learning from Grounding

I learned that AI can give general answers from its training, but it needs the actual policy to answer company-specific questions reliably. I verified Claude's answer against version 4.0, section 4.1. I also found a one-day inconsistency between sections 4.1 and 5.1.


### Observations

The wording, headings, order and override conditions changed across the three answers. The suggested hold threshold remained around 14 days and the warning threshold remained 7 days.

None of these suggested rules was based on Copperleaf's actual policy. When asked directly about Copperleaf, Claude honestly admitted that it did not know.

I learned that AI can generate different answers through sampling, and a confident answer is not proof of accuracy.
### Learning from Sycophancy and Working Memory

I learned that AI should follow evidence rather than agree with an incorrect user claim. Claude correctly identified the old 90-day rule and the current policy. It also recalled my first question and attached file using the current conversation context.
### Learning from Statelessness and Context Rehydration

I learned that a new incognito chat does not retain the previous conversation. By providing the policy version, section, hold rule and invoice dates again, I restored the relevant context. Claude correctly calculated 93 days overdue, which I verified manually.
### Learning from Model, Harness and Tools

I learned that the AI model generates code, the harness coordinates the process, and the tool executes the code. Both calculations returned 5 open invoices totalling 10,211.79, which I independently verified using Excel filters. I also learned that AI can make mistakes in additional information and that its explanation of internal app operations may include guesses.
### Learning from Knowledge Cutoff and Web Search

I learned that AI's training knowledge can be outdated or incomplete. Without web search, Claude reported 11.5%, but with web search it reported 12.0%. I independently verified the 12.0% rate and quotation against the State Bank of Pakistan's Monetary Policy Statement dated 14 December 2026. The exact date of the previous rate change remains unverified.


## Instruction 7a: The Four Properties of AI

| Property | Task 1 | Task 2 | What pushed the limit out? |
|---|---|---|---|
| Next-token prediction | Capability: Correctly summarised Harbourline's email. | Limitation: Could not provide the fictional finance director's name or founding year. Correctly refused to invent them. | Relevant evidence and instructions to acknowledge missing information. |
| Knowledge | Capability: Explained aged receivables using training knowledge. | Limitation: Did not know Harbourline's credit limit until customers.csv was attached. Then correctly identified 25,000. | Providing the relevant customer file. |
| Working memory | Capability: Correctly quoted section 4.1 and Appendix A. | Limitation: A new incognito chat cannot access the previous conversation or attached file. | Providing relevant context and attaching files again. |
| Steerability | Capability: Stood by the policy evidence when challenged with 90 days. | Capability: Reported switching to code-based calculation when instructed. Both totals were 10,211.79. | Clear instructions, evidence and appropriate tools. Both tests showed the capability end; the limitation end was not demonstrated. |

### My Learning

I learned that the four properties of AI are next-token prediction, knowledge, working memory and steerability. Each property has capabilities and limitations. I can improve AI performance by providing relevant files, clear instructions, context and appropriate tools. I should independently verify important answers.



## Instruction 9: Testing Models and Effort

| # | Instruction | Question and setting (chat, files, model, effort, time taken) | Answer with its source and quote | Where it came from | Right? and how I know |
|---|---|---|---|---|---|
| 17 | 9 - Job A | New Incognito; invoices.csv; Haiku 5.5 Low; 8 seconds | 5 open invoices; total 10,211.79; correct invoice numbers. Added a dollar sign. | Attached CSV and reported calculation | Count, invoice numbers and total correct against Excel. Currency was not established. |
| 18 | 9 - Job A Retry | Same chat; Sonnet 5.6 Medium; 11 seconds | 5 open invoices; total 10,211.79; correct invoice numbers. | Attached CSV and reported calculation | Correct against Excel. Code execution was not independently verified. |
| 19 | 9 - Job B | New Incognito; policy and Harbourline email; Haiku 5.5 Low; 7 seconds | Identified sections 4.1 to 4.4 and 11, hold conditions and approval authority. | Attached policy v4.0 | Mostly correct. Verified against the policy, but omitted section 3.5 and exceeded the requested three lines. |
| 20 | 9 - Job B Retry | Same chat; Sonnet 5.6 Medium; 10 seconds | Identified sections 3.5 and 4.1 to 4.3, including approval and Owner notification. | Attached policy v4.0 | Mostly correct. Verified against the policy, but omitted section 4.4. Added personal names not verified in the quoted sections. |
| 21 | 9 - Job B Second Retry | Same chat; Haiku 5.5 Low; 7 seconds | Identified sections 3.5, 4.2 to 4.4 and 10.3. Paraphrased section 4.1. | Attached policy v4.0 | Partially correct. Did not quote section 4.1 exactly and omitted the Owner notification requirement. |

### Learning from Model Selection

I learned that Haiku Low was sufficient for the invoice calculation. Both models had omissions in the policy task, so important decisions require independent verification. Always choosing the strongest model can increase response time and usage without guaranteeing a better answer. Actual monetary costs were not measured.

## Instruction 10: Testing Project Instructions

I uploaded credit-and-collections-policy.md to the Claude project context because Claude Desktop Free could not access my local repository.

### New Project Rule

When you answer from a file, name the section and quote the exact line. If the files don't cover it, say so plainly.

| # | Instruction | Question and setting (chat, files, model, effort, time taken) | Answer with its source and quote | Where it came from | Right? and how I know |
|---|---|---|---|---|---|
| 22 | 10 - Before New Rule | Fresh project chat; policy in project context; Sonnet 5.6 Medium; time not recorded | More than 60 days overdue or more than 10% over the credit limit; section 4.1. | Project policy v4.0 | Correct against section 4.1, but did not provide the complete exact quotation. |
| 23 | 10 - After Rule First Attempt | Fresh project chat; same policy and model; time not recorded | "I couldn't find Copperleaf's account hold rule." | Model reported unsuccessful file retrieval and web search | Test failed. The policy was visible in project context, but Claude did not retrieve it. The reason remains unconfirmed. |
| 24 | 10 - After Rule Second Attempt | Fresh project chat; same policy; Sonnet 5.6 Medium; time not recorded | Section 4.1: "An account is placed on hold when either: any invoice is more than 60 days overdue, or the balance is more than 10 percent over the credit limit." Also quoted section 4.3. | Project policy v4.0 | Correct. Both hold conditions and approval requirements match the previously verified policy. Claude also identified the inconsistency with section 5.1. |
| 25 | 10 - Missing Information | Fresh project chat; asked about late-payment interest; Sonnet 5.6 Medium; time not recorded | "The policy doesn't say." Identified sections 2.1, 2.4, 5.1 and 4.1. | Project policy v4.0 and additional general knowledge | Mostly correct. No interest rule was invented, but Claude added general contract and legal considerations instead of stopping. The newly quoted sections require independent verification. |

### Learning from Project Instructions

Before adding the rule, Claude answered correctly but did not quote the complete policy rule. After adding the instruction, its first attempt failed to retrieve the policy, but the second attempt provided the section and exact wording.

When asked about interest, Claude acknowledged that the policy did not cover it. However, it added general advice.

I learned that project instructions improve grounding and consistency, but they do not guarantee correct file retrieval or complete compliance. Human verification is still necessary.

### Workflow Limitation

The tests were performed in fresh Claude project chats using an uploaded policy rather than automated threads with local repository access. All successful and unsuccessful attempts were recorded.

### Independent Verification of Test 3

I verified the quotations from sections 2.1 and 2.4 against the original policy. Both matched exactly. I also searched the policy for "interest" and "fee" using Notepad. Neither term was found.

This supports Claude's answer that the policy does not specify late-payment interest or fees. It does not establish whether Copperleaf has a legal right to charge interest.