# Step 02 notes: Markdown: One Page, Checked

## What I learned about Markdown

The same plain text looks like a neat page in the app and like `#`, `-`, `|` and `**` marks in a plain text box. The marks are what show the shape of a rule or a table, and putting the policy section next to each rule (`(4.1)`) made the summary possible to check line by line. A rendered page can look clean and still drop a condition or use a superseded rule, so each bullet was compared with its policy section in `work/policy-check.md`, and all 44 rows matched. Nothing came from Appendix A: terms are 30 days (not 45), the hold trigger is more than 60 days or 10 percent over the limit (not 90 days), limits come from `customers.csv`, and the Finance Manager's credit-note limit is 2,500.

## New-chat test (instruction 7)

I started a fresh ordinary chat, attached only `work/credit-policy-summary.md`, and asked the three questions:

1. **When is an account put on hold?** The answer: more than 60 days overdue on any invoice, or the balance more than 10 percent over the credit limit (4.1). Matches the full policy.
2. **Who can approve a credit note of 1,800?** The answer: the Finance Manager, up to 2,500 (6.3). Matches the full policy.
3. **What are the payment terms?** The answer: 30 days from the invoice date (2.1, 2.2). Matches the full policy; it did not use the old 45 days.

All three answers matched the full policy.

## Optional ChatGPT part

Not done: I did all the work in Claude.

## Check yourself round

Scores by exam domain (book's Check yourself for Markdown, done on my own, without AI help):

- Domain 1: Task Definition and Prompting: 85%
- Domain 2: Output Evaluation and Quality Control: 90%
- Domain 3: Capability, Model, and Context Selection: 80%
- Domain 4: Workflow Design and Integration: 80%
- Domain 5: Configuration and Knowledge Management: 85%
- Domain 6: Responsible Use, Data Protection, and Governance: 85%

Sections to re-read for any domain under 70 percent: none (all above 70 percent).

## Time

This step took me about 3 hours.

## Reflection

- **What I learned:** How the handful of Markdown marks work, and that a summary with a section mark next to every rule is one I can actually check line by line against its source.
- **What was hard and how I got past it:** The policy's Appendix A keeps the old rules close to the new ones, so it was easy to copy an old number; reading the policy section beside each bullet, not trusting the quoted column, caught the difference.
- **What I will learn next on my own:** How to hand an AI a whole job from start to finish and check the result by its evidence (Step 03).
