# Model choices for Copperleaf jobs

**Date:** 13 December 2026. Models and settings change, so check these again before relying on them.

**What I used from my app:** Claude, Sonnet 5.5, medium effort.

| Copperleaf job | Claude model | Effort | Why |
|---|---|---|---|
| Matching payments | Sonnet 5.5 | Medium | It can handle the matching rules, but amounts and totals should be worked out with code and the exceptions checked by a person. |
| The month-end report | Sonnet 5.5 | Medium | It combines several figures and explains them, so the totals should come from code and be checked before anyone uses them. |
| Drafting a reminder | Sonnet 5.5 | Medium | It is a short draft, but it goes to a customer, so a person checks the facts and tone before it is sent. |
| Summarising a customer email | Sonnet 5.5 | Medium | It is a short, easy-to-check job, so I see no reason to ask for more effort. |
| A decision note for Amira | Sonnet 5.5 | Medium | It needs judgment, so it should cite the policy and leave the decision to the accountable person. |

These are first choices, tested on two jobs below.

## Tested

**Settings compared:** Haiku 5.5 at its lowest effort (the cheaper setting) against my usual Sonnet 5.5 at medium effort. Each job ran twice in a fresh incognito chat outside the project, so memory could not help.

| Job | Setting | Time | Right? | What it left out |
|---|---|---|---|---|
| A. Count C001's Open invoices in `invoices.csv` with code, and list the numbers | Haiku 5.5, lowest effort | about 15 seconds | Yes — 5 invoices: INV-4141, INV-4161, INV-4193, INV-4207, INV-4238, matching my own spreadsheet count | Nothing |
| A. Same job | Sonnet 5.5, medium effort | about 30 seconds | Yes — same 5 invoices | Nothing |
| B. Harbourline asks Copperleaf to keep delivering while it pays late: using only the policy, what does it require now, and who decides? Cite each section | Haiku 5.5, lowest effort | about 20 seconds | Mostly — got the hold (4.1) and no credit orders on hold (4.2) | Missed that only the Finance Manager may lift a hold, and only once the cause is cleared or a written payment plan is agreed (4.4); did not say the Owner is told the same day because the limit is above 10,000 (4.3) |
| B. Same job | Sonnet 5.5, medium effort | about 45 seconds | Yes — 4.1 (more than 60 days overdue triggers a hold; the balance/limit test too), 4.2 (no new orders on credit while on hold), 4.3 (Credit Controller proposes, Finance Manager approves, Owner told the same day as Harbourline's limit of 25,000 is above 10,000), 4.4 (only the Finance Manager may lift the hold, and only when the cause is cleared or a written payment plan is agreed, so the email's request does not lift it) | Nothing |

**What the test showed**

- **Good enough for the cheaper setting:** simple, checkable, repeated work — a count or list done with code (Job A), summarising a short customer email, reformatting a list into a table. I can check the result quickly and it took half the time.
- **Needs the stronger model:** a judgment from a policy (Job B), long documents, and anything that leaves the company (a draft to a customer, a decision note for Amira). The cheaper model got the obvious rules and missed who decides and the condition for lifting the hold.
- **What always picking the strongest would cost Copperleaf:** slower answers and much more of the usage limit used up on simple jobs that the faster model does just as well, leaving less room for the jobs that need judgment.
- **The limit no setting removes:** no model or effort level knows what is not in its training or its context window. Copperleaf's rule had to be in front of the model, and the count needed a tool.
