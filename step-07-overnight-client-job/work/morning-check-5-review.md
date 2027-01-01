# Morning Check 5 — Policy and approval verification

**Checked on:** 1 January 2027  
**Pack date:** 2 November 2026  
**Result:** PASS after clarification, subject to documented limitations.

## Policy evidence

Source: copperleaf/policies/credit-and-collections-policy.md, version 4.0, effective 1 March 2026.

### Final notice

Section 5.1: "Final notice, signed by the Finance Manager".

Section 11: The Credit Controller drafts the final notice. The Finance Manager signs and sends it.

### Credit hold

Section 4.3: "The Credit Controller proposes a hold. The Finance Manager approves it. For a customer whose limit is above 10,000, the Owner is told the same day."

## Verification results

- Harbourline invoice INV-4141 is 72 days overdue and meets the age-based hold trigger in section 4.1.
- Harbourline's credit limit is 25000, requiring same-day notification to the Owner when a hold is placed.
- The index correctly identifies the Credit Controller and Finance Manager responsibilities.
- The hold remains proposed, not applied.
- The inconsistency between sections 4.1 and 5.1 at exactly 60 days is correctly flagged for the Finance Manager.
- Human sending requirements and missing ledger and approved templates are documented.

## Correction made

The original index did not explicitly state who drafts, signs and sends a final notice.

A clarification was added to statement-pack/index.md immediately before section 4, Limitations.

Three supporting entries were added to statement-pack/fact-check.md. The Confirmed by me column remains empty.

No invoice amounts, reminder stages or approval decisions were changed.

## Verification after correction

- Report: checker-index-updated.md
- Exceptions: 0
- Customers: 9
- Total overdue: 18849.70, unchanged
- Original index fingerprint: ebc28e08f269
- Updated index fingerprint: 317af423c376
- Updated checker seal: e838c74a3039503d

The original checker reports were left unedited.

## Limitations

The learner inspected the original policy and local output files using CMD. Correction and review wording were prepared with AI assistance.

The structural checker does not establish complete policy compliance.

The exactly-60-days policy inconsistency remains unresolved. Actual ledger entries, approved templates, dispute evidence and operational approvals have not been independently verified.

No sending or account hold is authorised by this review.