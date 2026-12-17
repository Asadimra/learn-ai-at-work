**Claude (fresh incognito chat outside the project), 18 December 2026** — ChatGPT not used.

It saw only `goal.md`, `bank-summary.md`, `figures.csv` and the credit policy. Prompt: "You are a second reviewer, independent of the AI that wrote and graded this. Read goal.md and bank-summary.md. List anything that is wrong, unclear, missing or not supported by figures.csv or the policy. For each point, quote the line, say what is wrong and how sure you are. Don't rewrite the summary."

## Points from the second reviewer, and what I did with each

**1.** Quote: *"The largest exposure to one customer is Harbourline Hotels Group, which owes 10,211.79."* The goal says "largest single exposure"; a bank could read that as one invoice rather than one customer. Medium-high confidence. Add which one is meant, or give the largest single invoice too.
**Accepted.** The summary now says "largest exposure to one customer" and also names the largest single invoice: INV-4224, Westgate College Catering, 3,037.99, 15 days overdue.

**2.** Quote: *"The total still open does not deduct 2,413.22 of payments received last week..."* This note about unallocated payments is not needed for the bank; drop it to keep the page simpler. Medium confidence.
**Rejected.** The 36,878.25 total is gross of money already received; removing the note would let the bank read it as net. Policy 8.1 records these receipts in the unallocated payments account, and it belongs on the page.

**3.** Quote: *"The largest exposure to one customer is Harbourline Hotels Group..."* Are you sure no other account meets the hold rule: balance more than 10 percent over the limit? The Lantern Room at 6,484.91 against a 7,000 limit looks close. Medium confidence.
**Checked, not a problem.** I added every customer's open balance from `figures.csv` and compared it with `credit_limit` in `customers.csv`. Only Harbourline meets either limb of 4.1 (INV-4141, 72 days overdue); The Lantern Room is at 92.6% of its limit — under it, not 10 percent over.

**4.** Quote: *"Disputed — INV-4199, Brickyard Bistro, 1,084.06 (33 days overdue; shown on its own line and not counted in the bands)."* Is the disputed invoice included in the overdue total? Low-medium confidence.
**Checked, not a problem.** It is on its own line, outside the bands and outside the 17,765.64 overdue total, which adds only 1–30, 31–60 and 61–90. And policy 6.2 stops reminders for it; the summary says it is not being chased.

**5.** Quote: *"Reminder schedule (5.1), counted in days after the due date..."* Make sure "days after the due date" is clear, and that the 45-day notice says who signs it. Medium confidence.
**Accepted.** The summary already says "counted in days after the due date" and "a final notice signed by the Finance Manager" at 45 days; I checked that against the section 5.1 table and left the wording.
