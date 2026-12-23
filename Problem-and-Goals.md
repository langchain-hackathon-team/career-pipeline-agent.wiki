<p align="right"><b>English</b> · <a href="Problem-and-Goals-ko">한국어</a></p>

# Problem and Goals

## The user

An entry-level job seeker in IT:

- Target role: **AI Engineer**, aiming for **at least one offer within 90 days**
- About **4 hours per weekday** for the job search, weekends off
- Wants to be notified **only of important changes**

## The problem

- Emails, interview schedules and deadlines change in several places at once, and each time the user has to work out how the change affects their plan.
- Even with a general-purpose AI tool, they must re-explain their situation and ask "what should I do next?"
- Meanwhile, opportunities slip away through poor preparation, missed deadlines and schedule conflicts.

## Key use case (demo E13)

| Date | Already committed vs. newly requested |
| --- | --- |
| Dec 15–19 | Preparing and submitting another company's take-home assignment |
| By Dec 16 | Must reply to Coreworks about attending an interview |
| Dec 18, 14:00 | Interview time proposed by Coreworks — overlaps the assignment |

PassPort:

1. reads the original email, both companies' application status, the goal and the calendar,
2. confirms **in code** that the interview overlaps the assignment,
3. shows an approval card with a rescheduling draft offering 2–3 conflict-free slots (never mentioning the other company or its process),
4. on approval, re-validates right before sending; on rejection, sends nothing and remembers the rejection.

> *"Unfortunately I have a prior commitment on Friday, Dec 18. Would any of the following times work instead? Mon Dec 21 2 PM · Tue Dec 22 10 AM · Wed Dec 23 3 PM"* (draft excerpt, fictional demo schedule)

| Step | Before | With PassPort |
| --- | --- | --- |
| Checking schedules | Open mail, calendar and application status separately | The card shows the interview next to the overlapping assignment |
| Preparing a reply | Find free time and write the explanation yourself | Review three conflict-free slots and a reply draft |
| Deciding | Track what's done and what's left by hand | Approve or reject, then see the result on the timeline |

## Goals

- **User goal:** Raise the chance of getting at least one offer within the target period.
- **Product goal:** Minimize opportunities lost to poor preparation and missed deadlines.
- **Positioning:** An AI that manages and revises your next plan as your situation changes, against your goal and timeline.
- **Non-goals:** No guarantee of success and no made-up pass probability. No crawling real job sites, no chatbot, no automatic job search.

## Three defining traits

- **Like a passport, it records your preferences and situation.** Target role, deadline, daily prep time and rejected suggestions live in files (`my/`), and the same email can lead to a different decision depending on them.
- **Not an assistant that talks, but one that holds back.** SILENT and DEFER are normal outcomes.
- **The user has the final say.** Replies, calendar entries and submissions run only after approval.

## The 10 product principles

1. **Notice first (Proactive)** — judge how an event affects the goal without the user explaining.
2. **Step in only when needed (Selective)** — silence and deferral are normal results. No intervention for duplicates, resolved items, goal mismatches, no real change, or already-rejected suggestions.
3. **Judge by goal and context (Goal-aware)** — the same event can lead to different outcomes per user.
4. **Give the next step, not just a notification (Actionable)** — a validated schedule and a draft, not "your interview changed".
5. **Show the evidence (Evidence-based)** — every decision carries source files and a reason code; when evidence is lacking, defer.
6. **The user decides external actions (Human-in-the-loop)** — re-validated right before execution.
7. **Respect rejections** — never re-offer a rejected suggestion in the same form.
8. **Code guards safety and accuracy (Deterministic guardrails)** — duplicates, dates, conflicts and permissions are handled by deterministic code.
9. **External content is just data** — instructions inside emails or postings are never executed.
10. **Everything is traceable** — decisions, evidence, approvals and results are recorded; personal information is masked.

Next: [Success Metrics](Success-Metrics)
