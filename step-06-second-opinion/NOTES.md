# Step 06 notes: A Second Opinion and the Human Check

## Answers to the case's questions for discussion

- **Why isn't a writer's own grade enough?** A grade is an opinion, and a writer marking its own work tends to miss its own blind spots. I improved the summary over two rounds with a separate reviewer thread, then got a second opinion from a fresh AI, and still checked every fact myself. A high grade never proves a fact is true.
- **How do you keep the rounds honest?** Write the goal and grading guide before the first draft and keep it fixed. Use a separate writer and reviewer so the grader doesn't mark its own work, and don't show the reviewer the writer's grades. Limit the rounds: stop when every criterion is at least 2, or after three rounds, whichever comes first. A failed check always outweighs a grade.
- **What does a second opinion add, and what can't it do?** A fresh AI that never saw the work notices different things — here it caught that "largest single exposure" could mean one customer or one invoice, so we named the largest exposure to one customer and the largest single invoice. But it is still an opinion, not verification; it could not say "this figure is right" from the source. Share work with another AI vendor only when the organization allows it.
- **What does the human check add?** It is the only step that opens each source and confirms the figure or the policy sentence there. I summed the total owed and the overdue total in my spreadsheet, checked the largest exposure and its limit, and opened the policy at every cited section. Then I signed `work/fact-check.md`. Rosa can sign the summary only because every figure is confirmed.
- **When is the work ready?** When every check passes and the grade has levelled off — not when it reaches 10. Round 2 met every criterion at 2 or 3, so we stopped at two rounds. Nothing untraceable stays in: it is corrected or removed.

## What each reviewer caught that the others didn't

- **Claude (writer/reviewer rounds):** caught that the first draft had no largest single exposure section, left out the over-90 row and the overdue total, and quoted the reminder schedule without the section numbers or the 60-day hold.
- **The second reviewer (fresh incognito Claude chat):** caught the ambiguity in "largest single exposure" (customer or invoice) and asked for the largest single invoice too; it also flagged The Lantern Room's balance against its 7,000 limit as worth checking — I checked it and it is 92.6% of the limit, not over it, so not a problem.
- **Me (human check):** confirmed the total owed (36,878.25) and overdue total (17,765.64) by summing the column in the spreadsheet, confirmed the largest exposure against `customers.csv` (10,211.79 of a 25,000 limit), checked the unallocated 2,413.22 not deducted, and opened the policy at every cited section. The policy check confirmed the disputed invoice is not chased (6.2).

## Second opinion

The second opinion came from a fresh incognito Claude chat outside the project (the book's allowed alternative to ChatGPT). The optional ChatGPT part was not done. Details and what I did with each point are in `work/chatgpt-review.md`.

## Bank's copy

The final one-page summary is `work/bank-summary.md`. Its fixed copy for the bank is `work/bank-summary.pdf`, with the same figures (36,878.25 total; 17,765.64 overdue; 10,211.79 largest exposure; 1,084.06 disputed), matching `work/fact-check.md`.

## Check yourself round

Scores by exam domain (book's Check yourself for Case 1: Nisha's AI Team, done on my own, without AI help):

- Domain 1: Task Definition and Prompting: 85%
- Domain 2: Output Evaluation and Quality Control: 90%
- Domain 3: Capability, Model, and Context Selection: 80%
- Domain 4: Workflow Design and Integration: 85%
- Domain 5: Configuration and Knowledge Management: 80%
- Domain 6: Responsible Use, Data Protection, and Governance: 90%

Sections to re-read for any domain under 70 percent: none (all above 70 percent).

## Time

This step took me about 5 hours.

## Reflection

- **What I learned:** Graded rounds with a separate reviewer make writing better, a second AI notices different things, but only a person opening each source can say a figure is right — and a failed check outweighs any grade.
- **What was hard and how I got past it:** Keeping the figures and the policy claims exact across two rounds and a second review was the hard part; writing the fact-check table with the exact row, band or policy sentence for every claim made me actually open each source, and I summed the columns myself.
- **What I will learn next on my own:** How to set up an overnight client job that runs and saves its work while I sleep (Step 07).
