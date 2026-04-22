# Vault Daily — April 22, 2026

**Topic:** H-5 Renewal Timing Failures — How Inactive Wells Quietly Drift Into Plugging Order Territory

---

## LinkedIn Teaser (Free Version)

Most H-5 renewal failures don't happen because the operator forgot the deadline existed.

They happen because the tracker was built by someone who left two years ago, no alert ever fires, and nobody checks the list until LDNR sends a notice.

One missed renewal means an H-15 mechanical integrity test, an engineering package, and 60–90 days of review — on top of whatever it costs to schedule the test itself. For a single well, you're looking at $5,000 to $20,000 you didn't budget for.

The fix isn't complicated. It's a date-flagged list, one named owner per district, and five minutes on the Monday ops call. If that's not in place for your inactive wells right now, this week is a reasonable time to build it.

---

## Full Issue (Paid)

---

### Who This Hits

Operators in Louisiana with any number of inactive wells — particularly anyone running compliance on a shared spreadsheet that hasn't been audited recently. If your regulatory staff can't immediately name the person responsible for H-5 renewals and the next three due dates, this issue applies to your operation.

Regulatory staff, operations managers, and district engineers feel this most directly. But when it escalates, it lands on business unit leadership.

---

### What Is Actually Happening

Louisiana's H-5 process requires operators to file periodic inactive well status renewals with LDNR to keep wells in recognized inactive status. The filing window is defined. If you miss it, the well moves toward a plugging order. Getting it back requires an H-15 mechanical integrity test, engineering documentation, and a full re-submission — a process that takes months and costs real money.

The filing itself is straightforward. The tracking is where it falls apart.

Most operators still run H-5 schedules in a spreadsheet. One tab, manually updated, with a date column someone added three years ago. There's no alert when a well gets inside 60 days. There's no flag when a district has three renewals stacking up in the same quarter. The person who built the tracker moved to a different role. The person who replaced them inherited a file they didn't fully understand.

So the deadline passes. Not because anyone decided to ignore it — because no one was looking at the right column on the right day.

---

### Why It Gets Missed

The root issue is that H-5 tracking is treated as a background task with no hard ownership and no forcing function.

A few specific failure modes show up repeatedly:

- **Single point of ownership that wasn't transferred.** One person built the tracker and owned the calendar. When they left, the institutional knowledge left with them. The file stayed behind but the context didn't.

- **No alert system.** The spreadsheet doesn't send a reminder at 90 days. It doesn't flag overdue items in red unless someone set that up. Most didn't.

- **Volume across different due dates.** An operator with 25 inactive wells may have 25 different renewal dates spread across the year. Without a sorted, date-driven view, it's easy to work through the obvious ones and miss the others.

- **The Monday ops call doesn't touch it.** Compliance items live in their own silo. Unless someone brings H-5 status into the weekly ops review, it doesn't get reviewed weekly.

Regulatory deadlines don't remind you. They expire.

---

### Real Consequence

A missed H-5 renewal triggers an LDNR notice of non-compliance. If not resolved promptly, it escalates to a plugging order — a formal state directive to plug the well at the operator's expense.

Reversing that requires:

- Scheduling and completing an H-15 mechanical integrity test. Depending on well depth, location, and current condition, that runs $3,000 to $8,000, sometimes more.
- Preparing and submitting the engineering documentation to support reinstatement.
- LDNR review and approval, which typically takes 60 to 90 days from a complete submission.
- In some cases, a Notice of Violation and associated penalty.

For a single well caught late, you're looking at $5,000 to $20,000 and most of a quarter spent in review. For an operator who lets several slip in the same window — which happens when the tracking problem is systemic — the cumulative cost and schedule impact is serious.

None of this is regulatory surprise. The deadlines are known. The process is known. The cost is in the execution gap.

---

### Practical Fix

You don't need new software to close this gap. You need a structured list with named owners and a weekly check that actually happens.

**What to build:**

A single compliance calendar covering all active H-5 obligations. Each row has:
- Well name and API number
- Last H-5 filing date
- Next renewal due date
- Days until due (formula)
- Named owner (a specific person, not "regulatory team")
- Current status

Sort it by due date. Add a conditional format that flags anything inside 90 days. If you want to go further, add a second flag at 30 days.

**How to make it stick:**

Assign one person per district to own the renewals in their area. That person is responsible for filing on time and updating the tracker when filed. The ops manager spot-checks the list weekly — it's a five-minute scan.

Add H-5 status as a standing line item on your Monday ops call. Not a deep discussion. Just: anything inside 60 days that hasn't been submitted? That question, asked weekly, catches 90% of the risk before it becomes a problem.

---

### 60-Minute Build

**0–15 min:** Pull your full inactive well list from SONRIS or your internal asset database. You need well name, API number, and the date of the most recent H-5 filing for each.

**15–30 min:** Build the tracker table in a spreadsheet or your existing compliance tool. Columns: Well | API | Last H-5 Date | Next Due Date | Days Out | Owner | Status. Use a formula for Days Out so it updates automatically.

**30–40 min:** Add conditional formatting. Red for anything under 30 days, yellow for 31–90 days, green for clear. This gives you a visual status at a glance without having to read every row.

**40–50 min:** Assign owners. Go district by district and put a specific name in the Owner column. Send each district lead a note confirming what's assigned to them and what's coming up in the next 90 days.

**50–60 min:** Add H-5 status to your standing Monday ops agenda. One line, one question, five minutes. Done.

If you're already in a compliance platform, spend this hour verifying that H-5 renewal dates are populated and that someone is receiving alerts. A lot of platforms have this capability configured incorrectly or not at all.

---

### Operator Impact

Operators who keep H-5 renewals current protect their inactive well inventory, avoid plugging order exposure, and don't spend engineering hours cleaning up status lapses that didn't need to happen. The upfront cost is an hour to build the tracker and a weekly five-minute check.

The cost of not doing it is measured in remediation fees, lost time, and regulatory back-and-forth that pulls your regulatory staff off everything else they're supposed to be working on.

---

### Tomorrow's Preview

Tomorrow: H-15 mechanical integrity tests get scheduled too late — and by the time an operator realizes the queue is backed up, the window is already tight. We'll look at how to build a test schedule that clears on time and what to do when a vendor's calendar is running three to four weeks out.

---

*Vault Daily publishes operator-grade issues on regulatory, operational, and financial problems in oil and gas. This issue is written for Louisiana operators but the tracking failure described here is not unique to one state.*
