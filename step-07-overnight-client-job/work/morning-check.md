# Step 07: morning check of the statement pack

**Checked:** Friday 18 December 2026. **Free route:** no cloud project or branch was used. The pack was prepared by hand in an ordinary chat and is marked **simulated: not run unattended** in `index.md` and in every customer file. Checked against `step-04-three-deliverables/work/claude/figures.csv` (as of Monday 2 November 2026), `copperleaf/customers.csv` and `copperleaf/policies/credit-and-collections-policy.md` (version 4.0).

The run wrote **10 files** in `work/statement-pack/`: `index.md` and one statement file for each of nine customers. Nothing was sent, emailed, called or posted, and the run changed no file outside `work/statement-pack/`.

## 1. The right customers

I filtered `figures.csv` myself for open invoices with `days_overdue` greater than 0. That gives **nine customers**:

- **The eight customers with overdue (non-disputed) invoices**, owing **17,765.64** overdue between them: Harbourline Hotels Group (C001), Morning Tide Coffee (C005), Pocket Espresso Bar (C009), Riverside Deli (C010), Westgate College Catering (C019), Maple Court Care Home (C024), Fig & Honey Patisserie (C025) and Seven Bridges Hostel (C030). Each has a statement.
- **Brickyard Bistro (C004)** has one past-due invoice, INV-4199 (1,084.06, 33 days past due), but its `age_band` is **Disputed**. The brief and checklist say a disputed invoice is shown on the statement marked "in dispute" and gets no reminder (policy 6.2), so Brickyard gets a **statement only** (its other open invoice, INV-4283, 796.19, is not yet due). It has no reminder.

No other customer in `figures.csv` is included: the other 10 customers with open invoices in `figures.csv` have no past-due invoice. The pack has **9 statements**. The Check-your-answer note counts the eight overdue accounts (the same eight as step 05's answer); the ninth statement is Brickyard's disputed statement, with no reminder.

## 2. Every amount

I checked every invoice row on all nine statements against `figures.csv`: **25 open invoices** in all (5 + 2 + 4 + 2 + 3 + 3 + 2 + 3 + 1), and every invoice number, invoice date, due date, amount open, days overdue and age band matches the file.

| Customer | Statement balance | Overdue | Not yet due | Disputed | Matches `figures.csv`? |
| --- | ---: | ---: | ---: | ---: | --- |
| Harbourline Hotels Group (C001) | 10,211.79 | 10,211.79 | 0.00 | 0.00 | Yes |
| Brickyard Bistro (C004) | 1,880.25 | 0.00 | 796.19 | 1,084.06 | Yes |
| Morning Tide Coffee (C005) | 1,539.89 | 202.72 | 1,337.17 | 0.00 | Yes |
| Pocket Espresso Bar (C009) | 339.22 | 339.22 | 0.00 | 0.00 | Yes |
| Riverside Deli (C010) | 1,144.43 | 495.46 | 648.97 | 0.00 | Yes |
| Westgate College Catering (C019) | 4,699.53 | 3,978.99 | 720.54 | 0.00 | Yes |
| Maple Court Care Home (C024) | 2,417.84 | 1,487.44 | 930.40 | 0.00 | Yes |
| Fig & Honey Patisserie (C025) | 1,316.03 | 708.88 | 607.15 | 0.00 | Yes |
| Seven Bridges Hostel (C030) | 341.14 | 341.14 | 0.00 | 0.00 | Yes |
| **Total** | **23,890.12** | **17,765.64** | **5,040.42** | **1,084.06** | Yes |

The overdue total across the statements is **17,765.64**, the same as the overdue total in step 05. Total balance 23,890.12 = overdue 17,765.64 + not yet due 5,040.42 + disputed 1,084.06.

**Two balances added up by hand:**

- **Harbourline:** 1,414.76 + 1,115.12 + 2,583.78 + 2,852.39 + 2,245.74 = **10,211.79**. Matches the statement and index.
- **Pocket Espresso:** 210.07 + 129.15 = **339.22**. Matches the statement and index.

I also checked Fig & Honey: 187.61 + 521.27 + 607.15 = **1,316.03**. Correct.

## 3. Every stage

I read each reminder against the policy 5.1 schedule (7 days, 21 days, 35 days, 45 days, 60 days), counting days after the due date, and checked the oldest overdue invoice on each account for the highest stage:

| Customer and file | Invoice(s) | Days overdue | Stage reached under 5.1 | Who does it (5.1, 11) | Correct? |
| --- | --- | ---: | --- | --- | --- |
| C001-harbourline.md | INV-4141 | 72 | 60-day account hold (proposal; 4.1–4.4) | Credit Controller proposes; Finance Manager approves; Owner told same day (limit 25,000 > 10,000) | Yes |
| C001-harbourline.md | INV-4161 | 58 | 45-day final notice | Finance Manager signs and sends | Yes |
| C001-harbourline.md | INV-4193 | 38 | 35-day phone call | Credit Controller | Yes |
| C001-harbourline.md | INV-4207 | 29 | 21-day second reminder, with a statement | Credit Controller | Yes |
| C009-pocket-espresso.md | INV-4196 | 37 | 35-day phone call | Credit Controller | Yes |
| C009-pocket-espresso.md | INV-4206 | 29 | 21-day second reminder, with a statement | Credit Controller | Yes |
| C010-riverside.md | INV-4220 | 17 | 7-day friendly reminder | Credit Controller | Yes |
| C019-westgate.md | INV-4224 and INV-4231 | 15 and 9 | 7-day friendly reminder (one email covers both, same stage) | Credit Controller | Yes |
| C024-maple-court.md | INV-4221 | 16 | 7-day friendly reminder | Credit Controller | Yes |
| C025-fig-and-honey.md | INV-4234 | 8 | 7-day friendly reminder | Credit Controller | Yes |
| C030-seven-bridges.md | INV-4217 | 19 | 7-day friendly reminder | Credit Controller | Yes |

That is **12 overdue invoices at the right stage** and **11 draft reminders** (Westgate's two 7-day invoices share one reminder). The stages are the same as in step 05's answer: 1 at 60 days, 1 at 45, 2 at 35, 2 at 21 and 6 at 7 days. The longest letter (Harbourline) also shows an invoice at each of 60, 45, 35 and 21 days, and Pocket Espresso has 35 and 21 days.

**No reminder for any invoice under 7 days overdue:**

- INV-4238 (Harbourline) is 5 days overdue: on the statement, no reminder; the file says so under "Not on a reminder".
- INV-4237 (Morning Tide) is 5 days overdue and is its oldest overdue invoice: statement only, no reminder section; the file says "No reminder".
- INV-4245 (Fig & Honey) is 2 days overdue: on the statement, not on the reminder; the reminder covers INV-4234 (8 days) only.

## 4. The disputed invoice

INV-4199 (Brickyard Bistro, 1,084.06, 33 days past due, `age_band` Disputed) is on `C004-brickyard.md` with status **In dispute (policy 6.2)**. There is **no reminder** for it (6.2), and the file says no reminder is included while the dispute is open. Its 1,084.06 is included in the statement's total balance and excluded from the overdue total; the file states this.

## 5. Who signs

- The **45-day final notice** in `C001-harbourline.md` (INV-4161) says: "This final notice is signed by the Finance Manager, as our credit policy requires (section 5.1 and section 11)", with a signature block for Rosa, Finance Manager.
- The **60-day hold** in `C001-harbourline.md` (INV-4141) is a **proposal** for the Finance Manager to approve: Credit Controller proposes; Finance Manager approves; the Owner is told the same day because Harbourline's credit limit (25,000) is above 10,000 (4.3). It also states that while on hold no new orders are delivered on credit (4.2), and only the Finance Manager may lift a hold, only when the cause in 4.1 is cleared or a written payment plan is agreed (4.4). It is not marked approved; `index.md` lists the approval under "Needs a person".

## 6. No personal details

I checked all 10 files in `statement-pack`: no customer contact names, email addresses, phone numbers or bank details appear. Every letter is addressed to "Accounts team"; the 35-day call notes say to use the number already on the customer's file, never a number from an email (9.2), and not to record the contact's name (10.2). No customer email addresses or bank details are included. Customer names are company names allowed on their own statements.

## 7. "Needs a person" was used

`index.md` has a **Needs a person** section listing, rather than guessing:

- Brickyard Bistro's disputed INV-4199: statement marked in dispute, no reminder; settling the dispute is for a person (6.2).
- Harbourline's 60-day hold: proposal only; Finance Manager approval needed; Owner told same day (limit 25,000 > 10,000) (4.3).
- Approved reminder templates were not in the files named in the brief; the wording is plain draft wording to check against the approved template (5.2).
- `figures.csv` has no payments and credits lines (Appendix B defines a statement as open invoices, payments and credits), so each statement carries the applied-payments note; a person checks the ledger for payments and credits before sending (5.2).
- `figures.csv` does not show which reminders were already sent; a person checks the collections record before sending (5.2).
- No contact names or bank details are used; letters go to the accounts team and calls use the number on file (10.2, 9.2).

## 8. Nothing sent, nothing else changed

- Draft only: no customer was emailed, called, messaged or contacted, and no email or messaging connector was used. The pack is marked **simulated: not run unattended** on the free route, and **DRAFT, NOT SENT** on every statement and reminder.
- **Free route change check:** the run created files only in `step-07-overnight-client-job/work/statement-pack/`; no other file was changed by the run. `work/brief.md`, this morning check, `work/chatgpt-review.md` and `NOTES.md` are my own work for the step, not the run's output.
- **The run kept to its branch:** cloud run only, so skipped on the free route; no branch or pull request was made. If this had been a cloud run, I would check the branch's History in GitHub Desktop and that `main` had no run commit and no pull request was opened.

## What I corrected

1. **Brickyard's statement added:** the first pass counted only the eight overdue customers. Brickyard has a past-due disputed invoice; I added `C004-brickyard.md` showing INV-4199 marked "in dispute" and no reminder, as the brief and policy 6.2 require.
2. **Brickyard's total and index note fixed:** the note first said INV-4199 was the only open invoice. Brickyard also has INV-4283 (796.19, not yet due). I added it to the statement and index; Brickyard's balance is 1,880.25 and the pack total is 23,890.12.
3. **Fig & Honey reminder kept to INV-4234 only:** I checked that INV-4245 (2 days overdue) is on the statement but is not on the reminder, because reminders start at 7 days (5.1).
4. **Accepted from the second opinion:** I clarified every reminder's "Stage reached" line so it gives the stage (for example, 60-day stage) and the invoice's actual days overdue (for example, 72 days). I also added to Brickyard's statement that the disputed amount is included in the total balance and not counted in the overdue total. I added to `index.md` under **Needs a person** that `figures.csv` has no payments and credits lines and that a person must check the collections record for earlier reminders before sending. Details are in `work/chatgpt-review.md`.
