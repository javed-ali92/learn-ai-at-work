SIMULATED scheduled run, done by hand. Files used: figures.csv (from step-04-three-deliverables/work/claude/) and credit-and-collections-policy.md, version 4.0 (effective 1 March 2026).

# Draft payment reminder list, as of Monday 2 November 2026

Draft only. Nothing has been sent and no customer has been contacted. All invoice figures are copied from figures.csv; totals are sums of its rows. "Row" is the line number in figures.csv, with the header as row 1.

## Reminder list

| Row | Invoice | Customer | Due date | Amount open | Days overdue | Stage | Action (section 5.1) | Who |
|---|---|---|---|---|---|---|---|---|
| 2 | INV-4141 | Harbourline Hotels Group | 2026-08-22 | 1414.76 | 72 | 60 | Account placed on hold (section 4) | Finance Manager |
| 3 | INV-4161 | Harbourline Hotels Group | 2026-09-05 | 1115.12 | 58 | 45 | Final notice, signed by the Finance Manager | Finance Manager |
| 4 | INV-4193 | Harbourline Hotels Group | 2026-09-25 | 2583.78 | 38 | 35 | Phone call to the customer's accounts contact | Credit Controller |
| 5 | INV-4196 | Pocket Espresso Bar | 2026-09-26 | 210.07 | 37 | 35 | Phone call to the customer's accounts contact | Credit Controller |
| 7 | INV-4206 | Pocket Espresso Bar | 2026-10-04 | 129.15 | 29 | 21 | Second reminder, with a statement of the account | Credit Controller |
| 8 | INV-4207 | Harbourline Hotels Group | 2026-10-04 | 2852.39 | 29 | 21 | Second reminder, with a statement of the account | Credit Controller |
| 9 | INV-4217 | Seven Bridges Hostel | 2026-10-14 | 341.14 | 19 | 7 | Friendly reminder email | Credit Controller |
| 10 | INV-4220 | Riverside Deli | 2026-10-16 | 495.46 | 17 | 7 | Friendly reminder email | Credit Controller |
| 11 | INV-4221 | Maple Court Care Home | 2026-10-17 | 1487.44 | 16 | 7 | Friendly reminder email | Credit Controller |
| 12 | INV-4224 | Westgate College Catering | 2026-10-18 | 3037.99 | 15 | 7 | Friendly reminder email | Credit Controller |
| 13 | INV-4231 | Westgate College Catering | 2026-10-24 | 941.00 | 9 | 7 | Friendly reminder email | Credit Controller |
| 14 | INV-4234 | Fig & Honey Patisserie | 2026-10-25 | 187.61 | 8 | 7 | Friendly reminder email | Credit Controller |

## Left out: disputed (section 6.2)

| Row | Invoice | Customer | Amount open | Days overdue |
|---|---|---|---|---|
| 6 | INV-4199 | Brickyard Bistro | 1084.06 | 33 |

## Overdue, but not yet at the 7-day stage

| Row | Invoice | Customer | Amount open | Days overdue |
|---|---|---|---|---|
| 15 | INV-4237 | Morning Tide Coffee | 202.72 | 5 |
| 16 | INV-4238 | Harbourline Hotels Group | 2245.74 | 5 |
| 17 | INV-4245 | Fig & Honey Patisserie | 521.27 | 2 |

## Rules applied

- "Reminders stop for a disputed invoice until the dispute is settled. Other invoices on the same account are still chased." (section 6.2)
- "A reminder is never sent for an invoice that has been paid, credited or disputed." (section 5.2)
- "No reminder may be sent by any tool automatically. A person reads and sends every customer message." (section 5.3)

## For a person to decide or check

- **Harbourline hold (Credit Controller proposes, Finance Manager approves, section 4.3):** INV-4141 (row 2) is 72 days overdue, past "any invoice is more than **60 days overdue**" (section 4.1). The files do not say whether the account is already on hold.
- **Owner to be told?** Section 4.3 requires it if Harbourline's limit is above 10,000. The limit is in customers.csv, which was not provided.
- **Harbourline's other listed invoices:** INV-4161 (row 3), INV-4193 (row 4), INV-4207 (row 8). While an account is on hold, "no new orders are delivered on credit" (section 4.2). Decide how to combine these chasers with the hold.
- **Dispute:** INV-4199 (row 6). Confirm it is still open. figures.csv gives no reason or evidence.
- **Before acting on any listed row:** check it against the ledger (section 5.2). Rows: INV-4141 (row 2), INV-4161 (row 3), INV-4193 (row 4), INV-4196 (row 5), INV-4206 (row 7), INV-4207 (row 8), INV-4217 (row 9), INV-4220 (row 10), INV-4221 (row 11), INV-4224 (row 12), INV-4231 (row 13), INV-4234 (row 14).

## Missing from the files

- Customer credit limits and balances (customers.csv), so the 10 percent over limit hold trigger (section 4.1) was not tested.
- Reminder history, so it is not known which stages have already been done. The list shows the highest stage reached only.
- The ledger, payments received since figures.csv was made, unallocated payments and credit notes.
- The approved reminder templates, so no message text was drafted.
- The dispute log.

## Control total

| Outcome | Rows | Amount |
|---|---|---|
| **In: figures.csv** | 40 | 36878.25 |
| Out: on the reminder list | 12 | 14795.91 |
| Out: disputed | 1 | 1084.06 |
| Out: overdue 1 to 6 days | 3 | 2969.73 |
| Out: not yet due | 24 | 18028.55 |
| **Out: total** | 40 | 36878.25 |

Rows in and out agree; amount difference 0.00.

Not yet due rows: INV-4247 (row 18), INV-4251 (row 19), INV-4262 (row 20), INV-4265 (row 21), INV-4266 (row 22), INV-4268 (row 23), INV-4269 (row 24), INV-4270 (row 25), INV-4271 (row 26), INV-4272 (row 27), INV-4273 (row 28), INV-4274 (row 29), INV-4275 (row 30), INV-4276 (row 31), INV-4277 (row 32), INV-4278 (row 33), INV-4279 (row 34), INV-4280 (row 35), INV-4281 (row 36), INV-4282 (row 37), INV-4283 (row 38), INV-4284 (row 39), INV-4285 (row 40), INV-4286 (row 41).
