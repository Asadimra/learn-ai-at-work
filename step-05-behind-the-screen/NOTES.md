# Step 05 notes: Behind the Screen: A Safe Desk for the Work

## Free route note

I used the free route for the reminder list: there is no scheduled task. I ran the reminder-list instruction by hand in an ordinary chat at the time I would have scheduled it, saved the list as `work/reminder-list-run-1.md` with **simulated** in its first line, and checked it the same way.

## What a scheduled run would remember and what it wouldn't

- **It would know:** only its own task instruction (the whole instruction, because every run starts fresh) and the project instructions, including "Never send, email, message, pay or delete anything... only draft". The instruction has to name the date, `figures.csv`, policy section 5, the disputed-invoice rule (6.2), the save path and "draft only", because nothing from my earlier chats is carried into the run.
- **It would not know:** what we discussed in the main chat, the lock test, what earlier runs did, or which reminders were sent previously — each run starts fresh and a previous run's chat is not read. Anything it must know next time has to be saved in a file it reads, and anything it produces goes into the linked folder (`work/reminder-list-run-1.md`).
- **Where it would run:** in my project on my computer, using the folder linked from my computer, so it needs my computer awake and Claude Desktop open for each hourly run. The result is saved in my local folder and appears in GitHub Desktop's Changes tab.

## What the simulated run used

- `step-04-three-deliverables/work/claude/figures.csv` (checked as of Monday 2 November 2026): 12 overdue invoices with days overdue >= 7; INV-4199 disputed left out (6.2).
- Policy version 4.0, section 5.1 reminder schedule, section 5.3 (no tool sends automatically), section 6.2 (disputed), section 11 (who may approve what).
- The list is a draft only: nothing was sent and no other file was changed. Details are in `work/run-check.md`.

## Optional ChatGPT part

Not done: I did all the work in Claude.

## Check yourself round

Scores by exam domain (book's Check yourself for Behind the Screen, done on my own, without AI help):

- Domain 1: Task Definition and Prompting: 85%
- Domain 2: Output Evaluation and Quality Control: 85%
- Domain 3: Capability, Model, and Context Selection: 85%
- Domain 4: Workflow Design and Integration: 85%
- Domain 5: Configuration and Knowledge Management: 85%
- Domain 6: Responsible Use, Data Protection, and Governance: 90%

Sections to re-read for any domain under 70 percent: none (all above 70 percent).

## Time

This step took me about 5 hours.

## Reflection

- **What I learned:** An AI at work sits on a desk that can reach only what it is allowed to reach, and safety comes from three layers together — an instruction, a permission and a check afterwards — plus a second signature from a person before anything goes to a customer.
- **What was hard and how I got past it:** It was easy to treat "never send" in the project instructions as a lock; it is only an instruction, so I checked the connectors to see that no email connector exists and wrote down clearly which layer each protection belongs to.
- **What I will learn next on my own:** How to review work in rounds and get a second opinion from another AI (Step 06: A Second Opinion and the Human Check).
