# Fact-check: final bank-summary.md

Every figure and policy claim in `work/bank-summary.md`, with where it comes from and my confirmation. Report date: Monday 2 November 2026.

| # | Figure or claim in the summary | Where it comes from | Confirmed by me |
|---|---|---|---|
| 1 | Customers owe 36,878.25 | `figures.csv`: sum of `amount_open` over all 40 rows | yes — I selected the `amount_open` column in my spreadsheet; it sums to 36,878.25 |
| 2 | 40 open invoices | `figures.csv`: 40 data rows (INV-4141 to INV-4286) | yes — counted 40 rows |
| 3 | 19 customers | `figures.csv`: 19 distinct `customer` names | yes — counted the distinct names; 19 |
| 4 | 17,765.64 overdue (1 to 90 days) | `figures.csv`: sum of bands 1-30, 31-60 and 61-90: 12,441.91 + 3,908.97 + 1,414.76 | yes — added the three band totals myself: 17,765.64 |
| 5 | 18,028.55 not yet due | `figures.csv`: sum of band "Not yet due" (24 rows) | yes — sum of that band = 18,028.55 |
| 6 | Not yet due: 24 invoices, 18,028.55 | `figures.csv`: 24 rows with age_band "Not yet due" | yes |
| 7 | 1 to 30 days: 11 invoices, 12,441.91 | `figures.csv`: 11 rows with age_band "1-30" | yes |
| 8 | 31 to 60 days: 3 invoices, 3,908.97 | `figures.csv`: 3 rows with age_band "31-60" (INV-4161, INV-4193, INV-4196) | yes |
| 9 | 61 to 90 days: 1 invoice, 1,414.76 | `figures.csv`: 1 row with age_band "61-90" (INV-4141) | yes |
| 10 | Over 90 days: 0 invoices, 0.00 | `figures.csv`: no row with age_band "over 90" | yes |
| 11 | Overdue total (1 to 90 days): 15 invoices, 17,765.64 | `figures.csv`: 11 + 3 + 1 = 15 rows; 12,441.91 + 3,908.97 + 1,414.76 = 17,765.64 | yes |
| 12 | Disputed — INV-4199, Brickyard Bistro, 1,084.06, 33 days overdue, on its own line, not counted in the bands | `figures.csv` row INV-4199: customer Brickyard Bistro, amount_open 1,084.06, days_overdue 33, age_band Disputed | yes — row checked in `figures.csv`; it is in no band and not in 17,765.64 |
| 13 | The disputed invoice is not being chased | Policy 6.2: "Reminders stop for a disputed invoice until the dispute is settled." | yes — quote checked in section 6.2 |
| 14 | Total still open: 40 invoices, 36,878.25 | `figures.csv`: 24 + 11 + 3 + 1 + 1 = 40 rows; sum of all `amount_open` = 36,878.25 | yes |
| 15 | Total does not deduct 2,413.22 of payments received last week held as unallocated | Held payments: 495.46 (PAY-9037) + 792.45 (PAY-9039) + 152.91 (PAY-9040) + 640.00 (PAY-9041) + 212.40 (PAY-9042) + 120.00 (overpayment kept from PAY-9036) = 2,413.22; `start/rosas-decisions.md` and `step-04-three-deliverables/work/my-checks.md` | yes — the six held amounts add to 2,413.22; `figures.csv` leaves them out |
| 16 | Unallocated payments are recorded in the unallocated payments account (policy 8.1) | Policy 8.1: "A payment that is more than the invoice, or that we cannot match to an invoice, is recorded in the unallocated payments account. It is never applied to an invoice by guesswork." | yes — quote checked in section 8.1 |
| 17 | Largest exposure to one customer: Harbourline Hotels Group, 10,211.79 | `figures.csv`: Harbourline rows INV-4141 1,414.76 + INV-4161 1,115.12 + INV-4193 2,583.78 + INV-4207 2,852.39 + INV-4238 2,245.74 = 10,211.79; no other customer higher | yes — summed the five rows in my spreadsheet: 10,211.79; compared with all other customers |
| 18 | 10,211.79 is 27.7% of the total owed | 10,211.79 ÷ 36,878.25 = 0.2769 = 27.7% | yes — worked out: 27.7% |
| 19 | All of Harbourline's balance is overdue | `figures.csv`: its five rows have days_overdue 72, 58, 38, 29 and 5 — all more than 0 | yes |
| 20 | Harbourline is within its 25,000 credit limit | `customers.csv` row C001: credit_limit 25,000; 10,211.79 is below 25,000 (not more than 10 percent over it) | yes — opened `customers.csv` C001: 25,000 |
| 21 | INV-4141 is 1,414.76 and 72 days overdue | `figures.csv` row INV-4141: amount_open 1,414.76, days_overdue 72 | yes — row checked; 2 November minus 22 August = 72 days |
| 22 | Largest single invoice: INV-4224, Westgate College Catering, 3,037.99, 15 days overdue | `figures.csv` row INV-4224: amount_open 3,037.99, days_overdue 15 | yes — highest `amount_open` row in `figures.csv` |
| 23 | Reminder schedule (5.1), counted in days after the due date: 7 friendly reminder email; 21 second reminder with a statement; 35 phone call to the accounts contact; 45 final notice signed by the Finance Manager; 60 account placed on hold | Policy 5.1 table rows: 7 "Friendly reminder email", 21 "Second reminder, with a statement of the account", 35 "Phone call to the customer's accounts contact", 45 "Final notice, signed by the Finance Manager", 60 "Account placed on hold (section 4)" | yes — table checked in 5.1 |
| 24 | The Credit Controller does the reminders and calls; the Finance Manager signs the final notice and approves a hold (5.1, 11) | Policy 5.1 table "Who" column; section 11 table ("Final notice (45 days) | Draft | Sign and send"; "Place an account on hold | Propose | Approve | Told (limits above 10,000)") | yes — both tables checked |
| 25 | No tool sends a reminder automatically; a person reads and sends every customer message (5.3) | Policy 5.3: "No reminder may be sent by any tool automatically. A person reads and sends every customer message." | yes — quote checked in 5.3 |
| 26 | A reminder is never sent for an invoice that has been paid, credited or disputed (5.2) | Policy 5.2: "A reminder is never sent for an invoice that has been paid, credited or disputed." | yes — quote checked in 5.2 |
| 27 | Hold rule (4.1): account placed on hold when any invoice is more than 60 days overdue, or the balance is more than 10 percent over its credit limit | Policy 4.1: "An account is placed on hold when either: any invoice is more than 60 days overdue, or the balance is more than 10 percent over the credit limit." | yes — quote checked in 4.1 |
| 28 | While on hold, no new orders are delivered on credit (4.2) | Policy 4.2: "While an account is on hold, no new orders are delivered on credit." | yes — quote checked in 4.2 |
| 29 | Credit Controller proposes a hold; Finance Manager approves it; Owner is told the same day when the limit is above 10,000 (4.3) | Policy 4.3: "The Credit Controller proposes a hold. The Finance Manager approves it. For a customer whose limit is above 10,000, the Owner is told the same day." | yes — quote checked in 4.3 |
| 30 | Only the Finance Manager may lift a hold, and only when the cause has been cleared or a written payment plan has been agreed (4.4) | Policy 4.4: "Only the Finance Manager may lift a hold, and only when the cause in 4.1 has been cleared or a written payment plan has been agreed." | yes — quote checked in 4.4 |
| 31 | Because INV-4141 is 72 days overdue, the hold rule in 4.1 is met | `figures.csv` row INV-4141 (72 days) and policy 4.1 ("more than 60 days overdue") | yes |
| 32 | The hold has not yet been approved and no written payment plan is agreed | No file records an approved hold or an agreed written payment plan; `copperleaf/emails/01-harbourline-payment-delay.md` (29 October) asks for a two-part payment plan, not an agreed one | yes — checked the files; neither exists yet |
| 33 | Harbourline's limit (25,000) is above 10,000, so the Owner is told the same day (4.3) | `customers.csv` row C001 credit_limit 25,000; policy 4.3 | yes |
| 34 | Policy version 4.0 and sections 4, 5, 6.2 and 8.1 | Policy file header: "Version | 4.0", sections 4, 5, 6.2 and 8.1 present | yes — opened the policy and checked the header and each section |
| 35 | Sources: `figures.csv` (checked, 2 November 2026), `customers.csv`, `credit-and-collections-policy.md` | Files exist at the paths named; `figures.csv` checked in step 04 (see `step-04-three-deliverables/work/my-checks.md`) | yes |

**Checked by Asad Imran, 18 December 2026.**
