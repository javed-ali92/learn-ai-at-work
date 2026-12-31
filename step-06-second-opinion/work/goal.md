# Step 06 goal and grading guide

## Goal

Produce a one-page summary, for Copperleaf Supply's bank, of what
Copperleaf's customers owe as of Monday 2 November 2026.

The summary must:

- give the total owed, and the amounts by age band;
- report overdue excluding disputed invoices, and show the disputed amount
  separately, saying that it is also past its due date;
- name the customer with the largest total outstanding balance;
- say what the credit policy does about late accounts (sections 4 and 5);
- say that the source files do not specify a currency;
- contain nothing a bank would need explained.

## Sources and limits

- Figures: step-04-three-deliverables/work/claude/figures.csv. Totals are
  calculated by code from its rows, exact and unrounded.
- Policy: copperleaf/policies/credit-and-collections-policy.md (rules in
  force only).
- No credit limit or limit test unless copperleaf/customers.csv is provided.
- Meeting a hold trigger is not the same as a hold being approved or applied.
  Actual hold status is not stated unless confirmed.
- The summary ends with a short "Sources" line naming the files used.
- No contact names or bank details.

## Grading guide

The Writer does not grade this work.

### 1. Figures are accurate

- **1 (not yet):** A figure is wrong, rounded, missing its basis or does not
  reconcile.
- **2 (meets):** Every figure other than a credit limit matches figures.csv or
  is an exact calculation from it, and the parts add up to the total. Any
  credit limit is verified separately against the customer's row in
  customers.csv, if that file is provided and used; the file is named
  separately in "Sources" and the row is cited.
- **3 (exceeds):** Meets 2, and the page makes the reconciliation visible:
  not yet due, plus overdue, plus disputed, equals total owed.

### 2. The required picture is complete

- **1 (not yet):** The as-of date, total, age bands, overdue amount, disputed
  amount or largest customer exposure is missing or confused.
- **2 (meets):** All are present. Overdue excludes disputed invoices, the
  disputed amount is separate and said to be past due, and the largest
  exposure is a customer's total balance.
- **3 (exceeds):** Meets 2, and a reader can find the total, overdue,
  disputed amount and largest exposure at a glance.

### 3. The late-account policy is right

- **1 (not yet):** A rule is wrong, superseded or important to the picture but
  missing, or a hold is presented as applied without confirmation.
- **2 (meets):** The hold triggers, the effect and approval of a hold, and the
  reminder schedule are accurate, and each rule line ends with its section.
- **3 (exceeds):** Meets 2, and the steps read as a clear sequence that
  separates what triggers a hold from who must approve it.

### 4. A bank can understand it

- **1 (not yet):** The reader would need to ask what a term, figure or
  statement means.
- **2 (meets):** Plain language; age bands and disputed amounts are clear; the
  missing currency is stated.
- **3 (exceeds):** Meets 2, and the main position can be grasped from the
  opening lines without reading the whole page.

### 5. It stays within its limits

- **1 (not yet):** It runs past one page, adds an unsupported claim, assumes a
  currency, limit or hold status, includes confidential details or lacks the
  "Sources" line.
- **2 (meets):** It fits one page, every claim is supported by the named
  sources, and the "Sources" line is correct.
- **3 (exceeds):** Meets 2, and it says plainly what the sources do not
  establish where a bank could otherwise assume it, with no unneeded detail.
