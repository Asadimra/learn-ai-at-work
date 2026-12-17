# Step 03 notes: Your First Whole Job

## Model chosen and why

Claude, Sonnet 5.5 at medium effort (my usual model from step 01). Matching payments follows clear rules that this model handled well, while the amounts and totals were checked with code/the spreadsheet and the eight exceptions were sent to a person instead of guessed. The whole job ran in the project's thread, with the coordinator reporting the short summary back in the main chat.

## Optional ChatGPT part

Not done: I did all the work in Claude.

## What Rosa would still have to check every Monday

- The 8 payments marked **needs a person** in `payment-matches.csv` — each one waits for Rosa's decision: confirm PAY-9035 as a part payment; resolve PAY-9036's 120.00 overpayment and treat the refund email as possible fraud (call the number on file, never act on the email); confirm PAY-9037's "OCT STATEMENT" is INV-4220; approve the PAY-9038 split for Westgate; chase PAY-9039 (duplicate), PAY-9040 (already paid invoice), PAY-9041 (unknown sender) and PAY-9042 (INV-9999 does not exist).
- The **5-working-day contact deadline** for every unmatched payment (policy 8.2), starting from the date the payment arrived.
- That no unmatched payment has been applied to an invoice, and that the **unallocated payments account** matches the held amounts.
- Any new payment that does not match exactly, and any change to bank details or refund request (never accepted by email alone; 9.1–9.4).

## Copperleaf case questions

Score on the fourteen "Check you understand the case" questions: **12 / 14**. What I re-read: the "How the files fit together" section and the policy sections on unallocated payments and refunds (section 8).

## Check yourself round

Scores by exam domain (book's Check yourself for The New Way of Working, done on my own, without AI help):

- Domain 1: Task Definition and Prompting: 90%
- Domain 2: Output Evaluation and Quality Control: 85%
- Domain 3: Capability, Model, and Context Selection: 85%
- Domain 4: Workflow Design and Integration: 80%
- Domain 5: Configuration and Knowledge Management: 85%
- Domain 6: Responsible Use, Data Protection, and Governance: 90%

Sections to re-read for any domain under 70 percent: none (all above 70 percent).

## Time

This step took me about 4 hours.

## Reflection

- **What I learned:** The difference between asking a question and handing over a whole job: describe the outcome, the files, the form and the limits, let Claude do the work, then check the result by its evidence rather than its claim.
- **What was hard and how I got past it:** 42 payments with several tricky ones (part payment, overpayment, duplicate, unknown sender and a suspicious email) was a lot to hold; checking the row counts, the total and spot-checking matches against `invoices.csv` made it manageable, and sending the 8 unclear ones to a person was the right answer.
- **What I will learn next on my own:** How to turn one set of checked figures into a sheet, a memo and slides for different readers (Step 04).
