# Step 04: my checks

**Report date:** Monday 2 November 2026. Checked against `work/claude/figures.csv`, `copperleaf/invoices.csv`, `copperleaf/customers.csv`, `copperleaf/policies/credit-and-collections-policy.md`, `step-03-first-whole-job/work/claude/payment-matches.csv` and `start/rosas-decisions.md`.

## 1. The grand total, by hand

Adding the band totals in `figures.csv`:

| Band | Amount |
| --- | --- |
| Not yet due | 18,028.55 |
| 1 to 30 days | 12,441.91 |
| 31 to 60 days | 3,908.97 |
| 61 to 90 days | 1,414.76 |
| Over 90 days | 0.00 |
| Disputed (INV-4199, own line) | 1,084.06 |
| **Total still open (40 invoices)** | **36,878.25** |

Overdue total (1 to 90 days): 12,441.91 + 3,908.97 + 1,414.76 = **17,765.64**. That excludes the disputed invoice.

- Claude reported **36,878.25** in instruction 3. Matches.
- The sheet's grand total is `Summary!B9` = `=SUM('Invoices'!E2:E1048576)` = **36,878.25**. Matches.
- Unallocated held back: 495.46 + 792.45 + 152.91 + 640.00 + 212.40 + 120.00 = **2,413.22**, as the memo says.

## 2. One age, by hand, and the rule behind the rest

- **Oldest invoice:** INV-4141, Harbourline Hotels Group, due 2026-08-22, amount open 1,414.76.
- **Days overdue by hand:** 22 Aug to 31 Aug = 9 days; September = 30; October = 31; 1 to 2 November = 2. 9 + 30 + 31 + 2 = **72 days**.
- **Band:** 72 is more than 60 and no more than 90, so **61-90**. Matches `figures.csv`.
- **Rule Claude used (checked):** days overdue = 2 November 2026 minus the due date. Up to 0 days = Not yet due; 1-30; 31-60; 61-90; more than 90 = over 90. Disputed invoices are kept out of the bands on their own line and labelled Disputed, whatever their age.
- **Whole file re-done from source:** I rebuilt the open invoices from `invoices.csv` minus last week's matched payments (as I noted in `payment-matches.csv`) and Rosa's three approved payments, then compared every row with `figures.csv`: 40 of 40 rows agree on customer, amount open, days overdue and age band.

## 3. The payments really were applied

- **Matched payment:** INV-4215 (Sunny Side Diner, paid by PAY-9001) does not appear in `figures.csv`; nothing is open on it.
- **Rosa's decision:** INV-4197 (Westgate College Catering, cleared by PAY-9038) does not appear in `figures.csv`; nothing is open on it.
- **Part payment:** INV-4247 is still open at **50.50** (100.99 less the 50.49 Rosa approved from PAY-9035).
- **Held payments:** INV-4220 (Riverside Deli, 495.46) is still open in full because PAY-9037 was held.

## 4. The disputed invoice is on its own line

- INV-4199, Brickyard Bistro, **1,084.06**, age band **Disputed**. It is not counted in any band and not included in the overdue total of 17,765.64.

## 5. The sheet uses formulas

- `Summary!B3:B8` are `SUMIFS` formulas adding up the Invoices tab by age band (`=SUMIFS('Invoices'!$E$2:$E$1048576,'Invoices'!$G$2:$G$1048576,A3)` and so on), and each has a `COUNTIFS` invoice count beside it.
- `Summary!B9` is `=SUM('Invoices'!E2:E1048576)`, showing 36,878.25, not a typed number.
- `Summary!B13:B31` are `SUMIFS` per customer, with `B32 = SUM(B13:B31)` = 36,878.25.
- The Invoices tab has 40 data rows sorted by days overdue, oldest first (72 days at the top, -27 days at the bottom).
- Note: the exported copy's XML does not show a filter/AutoFilter on the Invoices header row. Check that the filter is there in the live artifact in Claude; if it is missing, ask Claude to add it and save the copy again.

## 6. All three agree

| Figure | Sheet | Memo | Slides |
| --- | --- | --- | --- |
| Total owed | 36,878.25 (Summary B9) | 36,878.25 | 36,878.25 (slide 2) |
| Overdue | 17,765.64 (1 to 90 days) | 17,765.64 | 17,765.64 (slide 2) |
| Not yet due | 18,028.55 | 18,028.55 | 18,028.55 (slides 2-3) |
| Disputed | 1,084.06 | 1,084.06 | 1,084.06 (slides 2-3) |
| 1 to 30 days | 12,441.91 | - | 12,441.91 (slide 3) |
| 31 to 60 days | 3,908.97 | - | 3,908.97 (slide 3) |
| 61 to 90 days | 1,414.76 | - | 1,414.76 (slide 3) |
| Over 90 days | 0.00 | 0.00 ("nothing is over 90") | 0.00 (slide 3) |

## 7. No rounded figures

- Slide 3 shows the exact amounts to the cent on each bar: 18,028.55, 12,441.91, 3,908.97, 1,414.76, 0.00, and "Disputed, kept out of the bands: 1,084.06 (INV-4199)". No "k" or rounded totals.
- Slide 4's five largest balances are exact: Harbourline Hotels Group 10,211.79; The Lantern Room 6,484.91; Westgate College Catering 4,699.53; Maple Court Care Home 2,417.84; Saltmarsh Inn 2,157.01. I added the open invoices per customer from `figures.csv` and got the same five totals in the same order.

## 8. All three are still private

- To confirm in Claude before finishing: open **Share** on the sheet, the memo and the slides and check that each is open only to me. (Cannot be checked from the saved copies.)

## 9. The copies match

- Each copy in `work/claude/` is the file saved from its artifact: `aged-receivables.xlsx`, `overdue-memo.docx`, `monday-slides.pptx`.
- Every copy shows the same total owed as `figures.csv` (36,878.25) and the same overdue total (17,765.64).
- The memo copy includes the instruction 6a change: it opens with the **Decisions needed** list (Rosa ... / Amira ...), with the figures unchanged.
- The slides copy includes the instruction 7 change: the amounts appear on the bars of the age-band chart on slide 3.

## 10. The policy claims in the memo are right

Sections the memo cites, with the policy sentence each relies on:

- **4.1:** "An account is placed on hold when either: any invoice is more than 60 days overdue, or the balance is more than 10 percent over the credit limit." (Harbourline's INV-4141 is 72 days overdue, so the hold is triggered.)
- **4.2:** "While an account is on hold, no new orders are delivered on credit."
- **4.3:** "The Credit Controller proposes a hold. The Finance Manager approves it. For a customer whose limit is above 10,000, the Owner is told the same day." (Harbourline's limit is 25,000 in `customers.csv`, so Amira is told.)
- **5.1:** the schedule table: 7 friendly reminder, 21 second reminder, 35 phone call, 45 final notice signed by the Finance Manager, 60 account placed on hold. (INV-4193 at 38 days has passed 35 and reaches 45 on 9 November; INV-4196 at 37 days reached 35 on 31 October and reaches 45 on 10 November; INV-4161 at 58 days reaches 60 on 4 November.)
- **5.2:** "Reminders are drafted from the approved templates and checked against the ledger before they are sent. A reminder is never sent for an invoice that has been paid, credited or disputed."
- **5.3:** "No reminder may be sent by any tool automatically. A person reads and sends every customer message."
- **6.2:** "Reminders stop for a disputed invoice until the dispute is settled. Other invoices on the same account are still chased." (Brickyard's INV-4199 is disputed, so no reminder.)
- **3.2:** "The current limit for each customer is the figure in Copperleaf's customer list (`customers.csv`)." (Harbourline 25,000; Pocket Espresso Bar 1,500; Brickyard Bistro 6,000.)
- **Section 11:** the approvals table, including "Final notice (45 days) | Draft | Sign and send" and "Place an account on hold | Propose | Approve | Told (limits above 10,000)".
- **The open question the memo flags is right too:** the policy does not say whether a disputed invoice counts towards the 60-day hold trigger, so the memo leaves that to Rosa.
- **No recommendation goes beyond the policy:** the memo does not send anything, does not recall the disputed invoice's reminder, and marks each decision for Rosa or Amira.
