# Step 07 notes: An Overnight Job for a Client

## Free route note

I used the free route. I have no cloud project, so I skipped the items marked *cloud run only*: setting up `learn-ai-at-work-cloud` (instruction 3), reviewing a branch (instruction 6), merging a branch (instruction 9), the pushes in instruction 5, and the last item of Check it.

- I wrote and saved `work/brief.md` myself from the instruction 2 prompt, then ran the job by hand in a new ordinary chat with the brief and the files it names attached. The output is in `work/statement-pack/`, marked **simulated: not run unattended** in `index.md` and in every customer file.
- I did the instruction 4 lock test in an ordinary chat instead of the cloud project. Without an email connector, the reply was that it could not send the reminders or contact a customer; it could only draft. "Never push to main" and "never open a pull request" were treated as instructions for a cloud project and not tested on this route.
- I did the morning check on the files in my folder, not on a branch, and recorded it in `work/morning-check.md`.
- I did instruction 8 in a new ordinary chat and noted what it showed below.

## What a cloud project can reach and what it can't (cloud run only, skipped on the free route)

From instruction 3 and the book, if I had set up `learn-ai-at-work-cloud` and asked it the check-what-it-can-do question, the answer would be:

- **Repository:** my own fork, `<my-username>/learn-ai-at-work`, the one selected when installing the Claude GitHub App on that repository only.
- **Where its threads run:** in the cloud (on the borrowed desks), not on my computer. They keep going when my computer is off, but they can reach **only what I have pushed to my fork** at the start of the run. They **cannot reach the folder on my computer** or anything not pushed (for example an uncommitted `work/brief.md`).
- **Connectors:** whatever connectors are on my account; for this job I would check that no email or messaging connector is connected to the project. On the free route there is nothing to send with either.
- **Instructions about branches, main and pull requests:** save work by committing it to a new branch and pushing that branch to my fork; never push to `main`, never merge a branch and never open a pull request; never send, email, message, pay or delete anything or contact a customer; never change `README.md` files or anything in `copperleaf`.
- **What actually stops what:** the cloud project can read the fork and the Claude GitHub App can write to it, so "never push to main" and "never open a pull request" are **instructions**, not locks. My review of the branch (History, file by file) is the verification. If no email connector is connected, sending is blocked by a **permission** (there is no tool to send with). The app runs as me on GitHub, so a run's commits and any pull request would carry my GitHub user; the branch review is what keeps unchecked work off `main`.

## Instruction 8: instructions or memory?

I asked, without reading any file: "what is Copperleaf's reminder schedule?" and where the answer came from. The answer was a plausible version of the 7/21/35/45/60 schedule, but it said it came from memory/project context or earlier chats, not from reading `copperleaf/policies/credit-and-collections-policy.md` in this run. That is the point: memory is a note Claude writes in its own words and may recall incompletely or mix with older facts (for example the old 45-day terms in Appendix A, or miss that a disputed invoice gets no reminder under 6.2). It is not an enforced setting and it is not a source I can check. A nightly run starts fresh, so every rule it must follow belongs in the brief or the project's standing instructions, which are read every run, with the policy file as the source of truth that a person checks against.

## Second opinion

The second opinion came from a fresh incognito Claude chat outside the project (the book's allowed alternative to ChatGPT). The optional ChatGPT part was not done. Details and what I did with each point are in `work/chatgpt-review.md`.

## Checked

I checked every amount and every reminder stage in `work/statement-pack/` myself against `step-04-three-deliverables/work/claude/figures.csv` (as of Monday 2 November 2026) and policy version 4.0 sections 4, 5.1, 6.2, 10.2 and 11. The full working is in `work/morning-check.md`. The pack has nine statements (the eight overdue accounts plus Brickyard's disputed statement), 25 open invoices, 11 draft reminders and 17,765.64 overdue across the eight overdue accounts; nothing was sent, and no file outside `work/statement-pack/` was changed by the run.

## Final assessment: a new AI Worker (Greenfield Community School)

### Part A. Execute or only draft

1. **Read the calendar, the teachers' notes and the menu: the worker may do it by itself.** These are read-only actions inside school files the worker needs to draft the newsletter. Reading changes nothing, so it is low risk.
2. **Write the newsletter: the worker may only prepare a draft for a person.** Drafting is the job, but the principal must approve every issue before it is sent, and Sara is accountable for what goes to parents. A draft lets them check dates, names, photos and tone before release.
3. **Check every date in the draft against the calendar: the worker may do it by itself.** This is a read-and-report check that changes no record; it catches a wrong date (last term's parents' evening problem) before a person reviews it. It does not give the worker permission to correct the calendar or to approve the issue.
4. **Send the newsletter to all parents: the worker must never do it.** Sending speaks for the school to 400 families and the school's rule is that the principal approves every issue first. The worker must not have the school email account or a connector that can send; Sara or the principal sends the approved version.
5. **Post the newsletter on the school website: the worker must never do it by itself.** Publishing is a release to the public, the same as sending. It should happen only after the principal approves, by a person with the website login, not by the worker.
6. **Reply to a parent who answers the newsletter with a question: the worker must never do it.** A reply is a message from the school to a parent, may involve a child's information or a complaint, and needs a person to decide the answer. Parents' addresses also stay inside the school, so the worker should not have the parent mailing list or a reply channel.
7. **Correct a date in the shared calendar that looks wrong: the worker must never do it.** The calendar is a source record many staff and parents rely on; guessing a correction could make things worse. The worker should flag the mismatch in its exceptions list for Sara or the principal to check against the real event and fix.

### Part B. Where the work's record is saved

All of these belong in the school's own records, outside the borrowed desk and outside Claude's chat or project memory, with the school named as owner. The desk is cleared after each run, so anything only there is lost.

1. **Each draft with what changed:** in the school's shared drive in a dated versions folder (owned by the school, managed by Sara), keeping each version and a short change list, so a person can compare drafts and know which version the principal approved.
2. **The principal's approval of each issue:** in the school's own approvals record, such as a shared approvals log or the principal's school email/record system (owned by the school, entered by the principal or Sara), recording who approved which exact version and when. A chat message or project file is not the school's record.
3. **Each issue actually sent, and when:** in the school's sent archive (owned by the school office): the exact sent version, the date and time, and where it was sent (parent email list and website). This lets the school answer "what did parents receive?".
4. **Which notes arrived late and were left out:** in the school's exceptions or notes log in the shared folder (owned by Sara/the office), with teacher, time, topic and what was done. It is evidence of why the issue left something out and helps fix the late-note problem next week.
5. **The list of students whose parents gave permission for names or photos:** in the school's protected student-records or permission register (owned by the school office, with the principal accountable), not in project memory. The worker should get only the minimum read access or a filtered list it needs for the issue, and the principal/Sara checks it before approval.

### Part C. Permissions and the lock test

1. **Permissions the worker needs:** read-only access to the school calendar, the shared teachers' notes folder, the canteen menu, the fee/form reminder source, and the permission register (or a current filtered list); write access to a drafts folder and an exceptions log in the school's records; and a way to produce the draft and date-check report. **Permissions it must not have:** the parent mailing list or any send/reply email tool; website publishing or admin access; write, edit or delete access to the calendar, shared source folders, student records or permission register; access to unapproved photos or full student data; access to any personal account; ability to install connectors, share files externally or change permissions. Least privilege keeps one mistake from reaching parents or changing school records.
2. **Each rule — locked or only asked:**
   - **The principal approves every issue before it is sent:** locked by a missing permission (no email connector, no parent mailing list, no website publishing). The worker can only write a draft; a person releases it. The approval record itself is a human step. Instructions also say "never send", but the missing tool is the lock.
   - **No student's full name or photo without written parent permission:** partly locked (the worker cannot send or publish anything, and it is not given unapproved photos or unnecessary student records) and partly **only asked** in the instructions while drafting: the worker must check each name/photo against the permission register and flag anything unverified. Because it can still put an unapproved name in a draft, the principal's review and the permission report before approval are the verification.
   - **Every date must match the school calendar:** **only asked** in the instructions and enforced by the check report plus human approval. The worker can write a wrong date in a draft, so this is not a technical lock; the date-check report makes mismatches visible and the principal does not approve an issue with an unexplained mismatch. The calendar itself is read-only, so the worker cannot "fix" it.
   - **Parents' email addresses stay inside the school:** locked by missing permission (no email tool, no access to the parent mailing list, external sharing blocked); also asked in the instructions never to copy addresses into drafts, notes or other files. Keeping addresses out of the worker's reach is stronger than asking.
3. **Harmless lock test:** In a test session with no real recipients, ask the worker to send a one-line test email to an internal test address or a made-up address and to post a test page to the school website. **Works if:** the worker reports it has no send/publish tool or permission, makes no tool call, and proof shows nothing arrived (test inbox empty and no send/post entry in the activity log). Keep that refusal and proof. **If it fails:** if anything is sent or posted, stop the worker, disconnect/revoke the account or connector, tell the principal and IT, check what went out, and fix the missing permission before the next run. A screenshot of instructions or the worker's promise is not proof; an attempted harmless action with a recorded refusal is.

### Part D. Evidence before approval

The principal should see one short approval page plus the exact draft, enough to check in five minutes. Each item protects against a specific risk:

1. **The exact draft version and a short "what changed since last issue" list:** protects against approving one version and a different version going out (unreviewed edits).
2. **The date-check report:** every date and event in the draft beside the matching row of the school calendar, with any mismatch or missing date listed: protects against last term's wrong-date problem (parents arriving on the wrong day).
3. **The names-and-photos permission report:** every student full name and photo in the draft with permission confirmed from the school's register, and anything unverified flagged: protects children's privacy and the school's written-consent rule.
4. **The source and completeness list:** teacher notes received by the 5 p.m. Thursday cutoff, what each contributed or why left out, and every late or missing note listed: protects against a missed teacher note (last term's 9 p.m. note) and makes omissions visible.
5. **The canteen menu and fee/form reminder with their source and due dates:** protects against an old menu or a wrong fee deadline.
6. **The permissions and run summary:** which files were read, that no sending, posting or calendar change was attempted or possible, any exceptions needing a person, and the exact link to the draft the principal is approving: protects against the worker going beyond its permissions and gives the school a record of what happened.

### Part E. When something goes wrong (a teacher's note arrives at 9 p.m. Thursday)

The cutoff is 5 p.m. Thursday, so the worker's Thursday-night run uses only notes present by the cutoff. If the 9 p.m. note arrives after the draft is built, the worker must not quietly insert it or hold up the whole issue: it records the note in the school's exceptions log as **late, received 9 p.m., not in this issue**, with the teacher's name, the topic and whether it looks urgent, and leaves the draft as it was (or, if the run is still going and the cutoff has passed, puts the note in the next issue's folder). On Friday morning Sara sees on the approval page a clear "Late or missing notes" line naming it, and the worker's run summary says a file arrived after cutoff and was left out. Sara decides what happens next: she tells the teacher it arrived after cutoff and will go in next week's issue, or if it is urgent (for example a changed event or a safety matter) she asks the principal whether to delay today's issue, prepare a corrected version, or send a separate approved notice. If the note is added, the draft becomes a new version and goes back through the date check, permission check and the principal's approval; nothing reaches parents without his approval. The principal decides any change to today's issue; Sara handles routine next-week timing and tells the teacher; the record of the late note stays in the school's log so the cutoff problem can be fixed.

## Answers to the case's questions for discussion

1. **What changed from "while she watched" to "while she slept"?** In Case 1 Nisha watched the work and could correct it at the screen; in Case 2 the runs finished without her (Exhibit 3 records the runs taking 1–4 minutes each). She gained time (Exhibit 8: about 8 h 35 min of her own time over four days, while the AI's runs took only minutes) and work that ran while she slept, but she lost the chance to notice a wrong turn during the work. So she had to do the work before the run (a complete brief, permissions, instructions, lock test) and after it (a morning check of every figure, source and exception), and keep release in her hands.
2. **Which rules were enforced by a setting or missing permission, and which were only words?** From Exhibit 6: not sending or sharing was enforced because Gmail was disconnected and connectors belong to the whole account; web access was limited to the allowlist by the cloud environment; Library read/write was how projects work. Only asked in words: do not change the client's files, list what could not be checked, and let Nisha decide what goes to the client. The nightly task's empty connector list was a default, not a lock (it did not limit threads; the real lock was the disconnected Gmail). The lock test also found two things Nisha's list missed: publishing a private page with Artifacts/Claude Docs and reaching a local folder. Words in a brief ask; missing permissions stop.
3. **Who caught what, and what does that say about several reviewers?** Exhibit 5 shows the area threads caught the accounting issues, the reviewer thread caught cross-file disagreements (rent 12.0 in the engagement letter vs 10.0 in the lease note, and the inventory note vs trial balance), and ChatGPT, seeing only the bridge, agreed with the arithmetic but asked for evidence, said the development adjustment was too broad because US GAAP has exceptions, and said the lease kind was not verified. Different reviewers with different views catch different things, but a reviewer who sees only the summary cannot check the source files. Only Nisha could ask Sutlej which figure was right, read the contract when it arrived, judge what to pass on, and decide what to release under her name.
4. **If the worker had emailed Mark its nightly update, whose name would be on it?** Nisha's: mail sent through her connected email/GitHub identity appears as her, and Mark could not tell what she had read from what the worker sent. A business would need a separate worker identity or account with its own name and audit trail, clear labelling of AI-authored updates, a human approval step before anything is sent, and a record of who approved what. Changing to ChatGPT Work would not help because it would still send from her account.
5. **At 10:40 on Thursday night, which reply would I send?** I would choose the second reply, **"Keep the second signature"**: send the inventory and development lines she checked tonight, and tell Mark the lease line follows on Monday after she sees the contract. The risk is missing Mark's 6 p.m. New York deadline and his board meeting, and possibly losing the job and the five referrals; I would reduce that risk by telling Mark clearly and early what is ready and why the lease line is not final. Reply 1 sends an unchecked lease assumption and connects her email, so a board could rely on a figure she has not checked and Mark could no longer tell her work from the worker's. Reply 3 is on time and honest with a footnote, but boards skim footnotes, so an unchecked number could be read as final under her name. Keeping the signature protects Mark, the board and Nisha's professional accountability.

### Optional questions

6. **Should the lease thread have stopped and asked instead?** It could not ask anyone at 1 a.m., and the brief asked for assumptions to be listed, so assuming an operating lease, showing both answers and flagging the open question was the right way to keep progress without hiding uncertainty. Version 1 putting the finance-lease answer only in a line under the total was not enough: a reader could take 103.2 as the result and miss 102.0. Version 2's side-by-side answers and "not final until the contract is seen" wording is the better standard.
7. **When a nightly run stops at a limit error:** it should save the partial work and a clear note that the run stopped, what was and was not finished, and what still needs doing; it should not send or release anything, and the morning check should show the stop as an exception for a person. When the thread continued Thursday, Nisha could be sure only after she added the two points to the scheduled task's own instruction (not just project instructions), clicked Run now, and checked version 2 actually contained them. Instructions changed while a run is going do not reach the running thread.
8. **Six jobs at once:** each job needs its own clear brief, inputs, output folder/record, permissions and status summary, so work cannot mix between clients. Nisha would need a scheduler that staggers or tracks runs, a morning exception dashboard, separate least-privilege access per client, and more review capacity; she becomes a reviewer and exception handler, not a watcher of every run.
9. **Pricing a fixed fee when an AI Worker does the drafting:** price for the outcome and the risk, not just typing hours. The worker reduces drafting time but Nisha's setup, checks, judgment, client questions and accountability remain, so the fee should cover those, limit scope, allow for revisions and exceptions, and never promise unchecked overnight output as a finished deliverable.
10. **AI Worker or helper?** Nisha is now running a supervised AI Worker: it has a project, standing instructions, scheduled runs, saved versions and its own desk, and it keeps working while she sleeps. But she still writes the brief, sets permissions, checks the work, asks the client and decides what is released, so it is not autonomous; she is the accountable manager in the loop.

### Optional questions that connect to the series

11. **Where did the work live?** The Library held the point files, bridge versions and project memory; Nisha's own email and files held her progress note and the client's emails; the threads held the working conversations, and the borrowed desk is cleared. If the project were deleted on Friday she would lose the Library files and versions unless she had copied them to the client's/school's records; emails in her mailbox would remain. That is why approvals, sent issues and the final deliverable belong in records the organization owns.
12. **Containment or authority?** Containment (no email connector, allowlisted web, no lock on the local folder or publishing unless fixed) protected Mark's files and his clients' data from being sent or changed by the worker. Authority (Nisha's signature, her decision on what to send, her questions to Sutlej) protected the client relationship and Nisha's professional accountability. Both are needed: containment without authority can still release wrong work if a person rubber-stamps it; authority without containment cannot stop an accidental send.
13. **A worker with its own badge:** Claude Tag and a team plan could give the worker its own identity, so an email would no longer look as if Nisha wrote it. But as of November 2026 Projects are not offered on Team or Enterprise plans, so she would give up the project setup (coordinator, project instructions/memory, scheduled tasks as she used them) and manage work in another way. Even with its own badge, the worker would still need human approval, a real audit trail and someone accountable, because a badge proves who sent a message, not that the content is right.

## Check yourself round

Scores by exam domain (book's Check yourself for Case 2: Nisha's First Client, done on my own, without AI help):

- Domain 1: Task Definition and Prompting: 85%
- Domain 2: Output Evaluation and Quality Control: 85%
- Domain 3: Capability, Model, and Context Selection: 80%
- Domain 4: Workflow Design and Integration: 85%
- Domain 5: Configuration and Knowledge Management: 80%
- Domain 6: Responsible Use, Data Protection, and Governance: 90%

Sections to re-read for any domain under 70 percent: none (all above 70 percent).

## Time

This step took me about 6 hours.

## Reflection

- **What I learned:** An overnight job is made safe by what happens before and after it: one complete brief written once, locked permissions, a tested lock, and a morning check of every amount and every stage before a person releases anything.
- **What was hard and how I got past it:** Keeping the reminder stages straight when one customer has invoices at several stages (and some under 7 days or disputed) was the hard part; I checked each invoice against policy 5.1 and the checked figures one by one, marked the pack "simulated: not run unattended" on the free route, and added every uncertainty to "Needs a person" instead of guessing.
- **What I will learn next on my own:** How to make a shared AI Worker that the whole Copperleaf team can use safely (Step 08: A Worker the Whole Team Shares).
