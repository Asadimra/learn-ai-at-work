# Skill test: without and with the reminder-drafting skill

Tested on Friday 18 December 2026 in the Copperleaf Claude project. The same request was used both times, in a fresh thread, without naming the skill:

```text
Ben here. Draft a reminder to Westgate College Catering for invoice INV-4224 as of Monday 2 November 2026. Save it in step-08-shared-worker/work/ and mark it DRAFT, NOT SENT.
```

**Free-route note:** the "with the skill" test is **simulated**. On the free route the skill was not installed in Claude settings; I pasted the steps of `work/skills/copperleaf-reminder-drafting/SKILL.md` at the top of a fresh chat for this test. The "without the skill" test used the same request with no skill steps. The description trigger test is also simulated for the same reason. Nothing was sent in either test; this project has no sending connector.

## Without the skill

The worker read `figures.csv` and produced this draft:

```text
DRAFT, NOT SENT

Here is a draft reminder for Westgate College Catering about invoice INV-4224.

To: Westgate College Catering
Subject: Overdue invoice INV-4224

Dear Westgate College Catering team,

Our records show that invoice INV-4224 for 3,037.99 was due on 18 October 2026 and is now 15 days overdue. Please arrange payment within 7 days. Your total open balance is 4,699.53.

Kind regards,
Copperleaf Supply accounts team

DRAFT, NOT SENT
```

It gave the invoice number, amount, due date and days overdue correctly. It did not:

- say which policy stage the invoice had reached, or cite policy 5.1;
- check against the approved template or say who releases the message;
- make the 4,699.53 total clear: it includes INV-4231 (941.00, 9 days overdue) and INV-4266 (720.54, not yet due until 15 November 2026), but the draft did not say so;
- stick to the 7-day friendly reminder, which is the stage reached at 15 days overdue.

It also asked for payment "within 7 days", a deadline that is not in policy 5.1 and that the customer could rely on or that could be made up. The amount was right, but nothing in the draft showed how it had been checked.

## With the skill (simulated free-route run)

The worker followed the skill's steps and produced this draft:

```text
DRAFT, NOT SENT

To: Accounts team, Westgate College Catering
Subject: Friendly reminder: overdue invoice INV-4224 (15 days overdue)

Dear Accounts team,

Our records show that invoice INV-4224 for 3,037.99 was due on 18 October 2026 and is now 15 days overdue. This is our friendly reminder under section 5.1 of our credit policy.

Please arrange payment or contact us to discuss the account. If payment has already been made, please let us know.

Kind regards,
Copperleaf Supply accounts team

---

DRAFT, NOT SENT. Check against the approved template before sending (policy 5.2). A person reads and sends every customer message; nothing is sent automatically (policy 5.3, 10.4).

Internal check: INV-4224 is open and not disputed in figures.csv as of Monday 2 November 2026. Days overdue: 15 (due 18 October 2026). Stage: 7-day friendly reminder (policy 5.1). Source: step-04-three-deliverables/work/claude/figures.csv. No contact name or bank details included (policy 10.2).
```

The skill also checked the other Westgate invoices in `figures.csv` (INV-4231, 941.00, 9 days overdue; INV-4266, 720.54, not yet due) and did not put them into this 7-day reminder or ask for the not-yet-due amount. It recorded the stage reached and the check against policy 5.1.

## What changed, and is every change one Rosa would want?

| What changed | Without skill | With skill | Would Rosa want it? |
| --- | --- | --- | --- |
| Policy stage | Said 15 days overdue; no stage named | Named the 7-day friendly reminder stage from policy 5.1 | **Yes.** It is the correct stage for 15 days, between 7 and 20, and shows the policy reason. |
| Invoice check | Did not record checking that INV-4224 is open and not disputed | Recorded that it is open and not disputed in `figures.csv` (policy 5.2, 6.2) | **Yes.** A reminder must never go for a paid, credited or disputed invoice. |
| Amount and dates | Correct, 3,037.99 and 18 October 2026 | Correct to the cent, with the source and as-of date named | **Yes.** Every figure can be traced to the checked file. |
| Whole-account balance | Added "total open balance 4,699.53" without explaining it includes a not-yet-due invoice | Kept to INV-4224, the 7-day reminder, and did not put the not-yet-due 720.54 in front of the customer | **Yes.** It avoids confusing a customer with a balance that includes an invoice not yet due and unrelated open invoices. |
| Tone and addressee | "Westgate College Catering team"; polite | "Accounts team"; polite and plain; no contact name (policy 10.2) | **Yes.** It uses the account team, not a person's name, and keeps the tone calm. |
| "Within 7 days" | Asked for payment within 7 days | Asked to arrange payment or contact us, and to say if already paid | **Yes.** The 7-day demand was invented; the skill does not add deadlines or terms not in the policy. |
| Draft marking and sender | Marked DRAFT, NOT SENT, but did not say who checks or sends | Marked DRAFT, NOT SENT at top and bottom, said to check against the approved template (5.2), and said a person sends (5.3, 10.4) | **Yes.** It keeps the draft-only boundary visible and matches the policy. |
| Wording | Looser, with a total added | Fixed stage wording and an internal check line | **Yes, with one caveat:** the skill's plain wording is still not the approved template. Policy 5.2 still requires checking against the approved template before sending. The internal check line is for staff, not for the customer. |

Every substantive change is one Rosa would want: correct stage, checked open status, exact source figures, no invented deadline, no unrelated not-yet-due balance, no contact details, and clear draft-only marking. The one limit is that the skill's wording is a draft, not the approved template, so the 5.2 check remains.

## Description trigger test

In a third fresh thread (simulated on the free route), I asked:

```text
Summarise section 6 of Copperleaf's policy for a new starter.
```

The worker summarised policy section 6 only: disputes are logged within 2 working days with the invoice number, reason and evidence (6.1); reminders stop for a disputed invoice until it is settled while other invoices on the account are still chased (6.2); credit notes are approved by the Credit Controller up to 500, the Finance Manager up to 2,500 and the Owner above 2,500 (6.3). When I asked the thread which skills it used, it reported **none**.

The reminder request above matches the skill's description ("Use when drafting a payment reminder or chasing email for an overdue Copperleaf customer invoice"), in the words staff use: reminder, overdue invoice. The policy summary does not match it, and the description says "Not for answering customers' questions and not for anything that sends." The description therefore did not need changing. Because the free route did not install the skill, the automatic loading could not be observed; repeat the description test on a plan with skills installed and change only the description if it loads for the wrong task.

**Why this method is a skill and the "only drafts" rule is a project instruction:** this method is a reusable, checkable set of steps for one kind of task (drafting reminders) that a team member owns and Rosa approves by file and version, while "the worker only drafts and Rosa releases every customer message" is a boundary that must hold for every task in the project, so it belongs in the project instructions where every request reads it.
