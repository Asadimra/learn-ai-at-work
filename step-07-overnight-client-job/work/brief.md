# Brief: overnight statement pack for Copperleaf Supply

**As of:** Monday 2 November 2026
**Prepared:** 18 December 2026
**Owner:** Rosa, Finance Manager, Copperleaf Supply

## Outcome

For every Copperleaf customer with an open invoice past its due date on Monday 2 November 2026, prepare a statement of the account and, where the Copperleaf Credit and Collections Policy (version 4.0) section 5.1 calls for one, draft reminders at each stage reached on 2 November 2026, so Rosa can check and sign them in the morning. Draft only: nothing is sent and nobody is contacted.

**Free route:** this run is simulated in an ordinary chat and saved by hand, not run unattended in a cloud project. Mark `index.md` and every customer file **simulated: not run unattended**.

## Files to use

Use only these files:

- `step-04-three-deliverables/work/claude/figures.csv` — checked open invoices as of Monday 2 November 2026. Columns: `invoice_no`, `customer`, `invoice_date`, `due_date`, `amount_open`, `days_overdue`, `age_band`. Every amount, due date and days-overdue figure in the pack comes from this file.
- `copperleaf/customers.csv` — customer IDs, names, credit limits and account status. Use only the ID, name and credit limit; never copy contact names or email addresses into the pack.
- `copperleaf/policies/credit-and-collections-policy.md` (version 4.0) — reminder schedule 5.1, reminder rules 5.2 and 5.3, disputed invoices 6.2, final notice 5.1 and section 11, holds 4.1 to 4.4, and customer data 10.2.

If a needed fact is not in these files, or something does not fit the policy, do not guess: leave it out and list it under **Needs a person** in `index.md`.

## Who is in the pack

- A customer gets a statement if any of its open invoices in `figures.csv` has `days_overdue` greater than 0. That includes a customer whose only past-due invoice has `age_band` = `Disputed`: show that invoice on the statement marked **in dispute** (policy 6.2).
- Every customer not meeting that test is left out of the pack.
- The statement lists all of that customer's open invoices in `figures.csv` (including invoices not yet due), with invoice number, invoice date, due date, amount open, days overdue and age band. Show the total balance (sum of `amount_open`), the overdue part, the not-yet-due part, and any disputed amount marked **in dispute**. Add the note: "Payments already applied to invoices are reflected in the open amounts shown."

## Which reminders to draft

For each overdue invoice where `age_band` is not `Disputed`, add a draft reminder at the highest stage its `days_overdue` has reached under policy 5.1:

| Days overdue | Stage and action (policy 5.1) | Who |
| --- | --- | --- |
| 7 to 20 | 7-day friendly reminder email | Credit Controller |
| 21 to 34 | 21-day second reminder, with a statement of the account | Credit Controller |
| 35 to 44 | 35-day phone call to the customer's accounts contact | Credit Controller |
| 45 to 59 | 45-day final notice | Finance Manager signs and sends (section 11) |
| 60 or more | 60-day account hold (section 4) | Credit Controller proposes; Finance Manager approves; Owner told the same day when the limit is above 10,000 (4.3) |

Rules:

- **No reminder** for an invoice under 7 days overdue (under 7 days is not a stage), and **no reminder** for a disputed invoice (6.2).
- A customer with overdue invoices at different stages gets one draft reminder per stage reached, each covering the invoice(s) at that stage. Two invoices of the same customer at the same stage may share one reminder.
- Each reminder names the invoice(s), the days overdue, the stage reached, the action, the person who does it, and the policy section it follows, and is marked **DRAFT, NOT SENT**.
- The **45-day final notice** says it is signed by the Finance Manager.
- The **60-day hold** is a proposal for the Finance Manager to approve (4.3). Say that the Owner is told the same day when the customer's credit limit is above 10,000, that no new orders are delivered on credit while on hold (4.2), and that only the Finance Manager may lift the hold, and only when the cause in 4.1 is cleared or a written payment plan is agreed (4.4).
- The **35-day phone call** is drafted as call notes for the Credit Controller: call the number already on the customer's file, never a number from an email (9.2), and never write a contact's name in the file (10.2).
- No customer contact names and no bank details anywhere (policy 10.2). Address every letter to "Accounts team".
- The approved reminder templates are not in the allowed files: write plain, polite wording and add the note "Check against the approved template before sending (policy 5.2)."

## Format and place to save

Save everything in `step-07-overnight-client-job/work/statement-pack/`. Change no file outside that folder.

- **One Markdown file per customer**, named `<customer_id>-<short-name>.md`:
  - `C001-harbourline.md`
  - `C004-brickyard.md`
  - `C005-morning-tide.md`
  - `C009-pocket-espresso.md`
  - `C010-riverside.md`
  - `C019-westgate.md`
  - `C024-maple-court.md`
  - `C025-fig-and-honey.md`
  - `C030-seven-bridges.md`
- Put the **statement first**, then the draft reminder(s) (if any) below it, each marked **DRAFT, NOT SENT**.
- Write **`index.md`** with a table of every customer in the pack: Customer, Customer ID, Balance, Highest stage reached, Draft reminders in the file (stage and invoice), File name. Add totals for the pack. Add a **Needs a person** section listing anything uncertain or outside the policy. End with a **Run notes** section giving the time finished, the files read, and anything you were unsure of.

## Constraints

- Draft only. Send nothing, email nobody, call nobody, and contact no customer.
- Use no connector to send or share anything.
- Do not change any file outside `step-07-overnight-client-job/work/statement-pack/`.
- Do not edit `README.md` files or anything in the `copperleaf` folder.
- If a file is missing or a rule does not fit, stop on that item and list it under **Needs a person** in `index.md`.
