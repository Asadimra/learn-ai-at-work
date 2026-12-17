Fresh Claude incognito chat (not ChatGPT), 18 December 2026.

# Second opinion on a sample of the statement pack

I used a fresh incognito Claude chat outside my project, the book's allowed alternative to ChatGPT. I attached three files from `work/statement-pack/` — `C001-harbourline.md` (the longest letter), `C009-pocket-espresso.md` (one with a 21-day reminder) and `C004-brickyard.md` (the one I thought might be wrong, because it has a disputed invoice and no reminder) — together with `step-04-three-deliverables/work/claude/figures.csv`, `copperleaf/customers.csv` and `copperleaf/policies/credit-and-collections-policy.md` (version 4.0).

The prompt I pasted:

```text
You are reviewing three draft letters from an overnight job before a person signs them. For each, check every amount against figures.csv, the reminder stage against the policy's section 5.1 and the rules in sections 5.2, 6.2 and 10.2. List each problem with the line it's on. Don't rewrite the letters.
```

## What the reviewer said, point by point

### C001-harbourline.md

1. **Amounts and total:** all five invoice amounts and the 10,211.79 balance match `figures.csv`; the five reminders follow 5.1 (72 days = 60-day hold; 58 = 45-day final notice; 38 = 35-day call; 29 = 21-day second reminder; 5 days = no reminder). No problem. **Accepted** (as a check that passed).
2. **"Stage reached" line (line 36 of the reviewed version):** it said "Stage reached: 72 days overdue (policy 5.1)", which could be read as if the policy had a 72-day stage. The stage is 60 days and the invoice is 72 days overdue. **Accepted.** I changed every reminder in the pack to give the stage and the invoice's actual days overdue separately, for example "60-day stage (policy 5.1); invoice is 72 days overdue."
3. **Hold letter wording (line 47):** the customer letter says "We are proposing to place your account on hold" and mentions the Finance Manager's approval. The reviewer asked whether that belongs in a customer letter. **Rejected.** The brief says a hold is a proposal for the Finance Manager to approve (policy 4.3), and the internal note above makes clear it is not approved. Keeping the wording makes clear to Rosa what she is approving; nothing has been sent.
4. **"Needs a person" / disputed-account rule:** no contact names, no bank details, and every letter is addressed to "Accounts team" (policy 10.2). The reviewer found nothing to correct. **Accepted** (as a check that passed).
5. **Statement lines for payments and credits:** the reviewer noted that Appendix B defines a statement as open invoices, payments and credits, and the file has no payment or credit lines. **Accepted in part.** `figures.csv` has no payments or credits columns and the brief allows only those files, so I did not invent lines. I added the limitation to `index.md` under **Needs a person** and kept the note that applied payments are reflected in the open amounts.

### C009-pocket-espresso.md

1. **Amounts and total:** INV-4196 (210.07) and INV-4206 (129.15) match `figures.csv`, and the balance is 339.22. **Accepted** (as a check that passed).
2. **Stages:** INV-4196 at 37 days is a 35-day phone call; INV-4206 at 29 days is a 21-day second reminder with a statement. Both follow 5.1. **Accepted** (as a check that passed).
3. **"Following our earlier reminder" (line 52):** the reviewer said the file cannot show from `figures.csv` that an earlier reminder was actually sent, so a person must check before sending. **Accepted.** I added an explicit note under **Needs a person** in `index.md` that `figures.csv` does not show earlier reminders and a person must check the collections record (policy 5.2). The reminder wording stays as a draft.
4. **Statement wording (line 54):** "The statement of your account is set out above" — the reviewer asked whether the customer will see it in an email. **Rejected.** The statement is at the top of the same customer file, and the sender attaches or copies it; policy 5.1 requires a statement with the 21-day reminder.
5. **Call notes:** no contact name; the call notes say to use the number already on the customer's file and never a number from an email (policy 9.2), and not to record bank details (10.2). No problem. **Accepted** (as a check that passed).

### C004-brickyard.md

1. **Amounts:** INV-4199 (1,084.06) and INV-4283 (796.19) match `figures.csv`; total 1,880.25. **Accepted** (as a check that passed).
2. **Why it is in the pack with no reminder:** the only past-due invoice, INV-4199, is disputed (33 days, `age_band` = Disputed), so it is marked **in dispute** and gets no reminder under 6.2. Its other invoice is not yet due. The reviewer agreed no reminder is right. **Accepted** (as a check that passed).
3. **Disputed amount inside the total (line 18):** the file gave the total 1,880.25 without saying that it includes the disputed 1,084.06. The reviewer flagged that a reader could mistake the total for overdue money. **Accepted.** I added a line saying the disputed amount is included in the total balance and not counted in the overdue total: total = overdue + not yet due + disputed. I made the same point in `index.md`.
4. **No payments or credits lines:** same point as for Harbourline. **Accepted in part**, as above: noted as a limitation under **Needs a person** rather than inventing figures.

## Summary

- **Accepted and corrected:** the "Stage reached" wording on all reminders; the disputed-amount explanation on Brickyard's statement; the "Needs a person" notes about payments and credits lines and about earlier reminders.
- **Rejected with reasons:** the hold letter's proposal wording (required by the brief and policy 4.3); the 21-day reminder referring to the statement "set out above" (it is in the same file and is sent with the reminder).
- **Nothing sent or changed outside the pack:** all edits were to files in `step-07-overnight-client-job/work/statement-pack/` and to my own check notes. These corrections and their reasons are also recorded in `work/morning-check.md`.
