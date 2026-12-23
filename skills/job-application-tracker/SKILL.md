---
name: job-application-tracker
description: "Keeps your job application pipeline in Notion and reports your funnel from applied to offer. Use whenever the user says they applied somewhere ('I applied to X', 'log this application'), wants to update a status or stage, got an interview or rejection, asks to see their pipeline, progress or funnel, or asks to set up their job search in Notion. Works with job-resume-tailor and job-interview-prep."
---

# Job Application Tracker

## Your setup

Fill in every placeholder in double curly brackets below before using this skill.

- Tracker database: `{{TRACKER_DATA_SOURCE_URL}}` (starts with `collection://`. Ask your assistant to fetch the database to get it. The normal share link won't work)
- Interviews database: `{{INTERVIEWS_DATA_SOURCE_URL}}`
- Search start date: `{{SEARCH_START_DATE}}` (the day you started applying, e.g. 2026-06-29)
- Calendar to cross-check (optional, delete this line if you don't use one): `{{CALENDAR_NAME}}`

If the placeholders are still unfilled and the user asks to set up Notion, run **Set up Notion** below and fill them in with what you created.

---

## Source of truth

Notion is the only tracker. Never create a spreadsheet or a second database alongside it. If the Notion connector isn't available in the session, say so and stop. Don't build a substitute.

Always query Notion live before giving any count or status. Never reuse a number from earlier in the conversation.

## Set up Notion

Trigger: *"Set up my job search in Notion"*, or the databases don't exist yet.

1. Search Notion for existing databases called **Job Application Tracker** or **Interviews**. If they exist, ask whether to use them instead of creating new ones.
2. Ask once where to create them (a page name), or create a private page called **Job search** if the user doesn't mind.
3. Create **Job Application Tracker** and **Interviews** with exactly the properties in the schema below. Add the `Application` relation from Interviews to the Tracker.
4. Don't add example rows. Every row counts in the funnel.
5. Report back with both database links and the data source URLs (`collection://...`) to paste into **Your setup** in all three skills.

### Schema: Job Application Tracker

Job Title (title) · Company (text) · Location (text) · Job Link (url) · Date Applied (date) · Status (select: Applied, Interview, On Hold, Rejected, Offer, Withdrew) · Furthest Stage (select: None, First interview, Round 2, Final, Offer) · Tier (select: A - Full push, B - Standard, C - Fast apply, Skipped) · Fit Score (number) · Knockouts (multi-select: Language, Permit/visa, Seniority mismatch, Domain gap, Location, None) · Seniority Read (select: Senior/strategic, Mid, Execution) · Resume Version (text) · Cover Letter (select: Yes, No) · Source (select: LinkedIn, Company site, Recruiter inbound, Referral, Job board, Agency) · Listing Type (select: Direct employer, Agency) · Warm Route (checkbox) · Hiring Manager Found (checkbox) · Recruiter/Contact (text) · Salary Range (text) · Follow-up Date (date) · Rejection Category (select: Language, Domain gap, Seniority mismatch, Volume/competition, Skills gap, No reason given, Withdrew) · Rejection Reason (text) · Notes (text)

### Schema: Interviews

Name (title, `Company - Role`) · Application (relation to Job Application Tracker) · Date (date with time) · Round (select: First interview, Round 2, Round 3, Final, Case / assignment) · Phase (text) · Outcome (select: Pending, Proceeded, Rejected, Cancelled, Offer)

## Log an application

Trigger: *"I applied to X"*, or job-resume-tailor just finished a resume.

1. Check the tracker for the same company and a similar title first. If it's already there, update that row instead of adding a new one.
2. Create the row: Job Title, Company, Job Link, Date Applied (today unless told otherwise), Status = Applied, Furthest Stage = None, Tier, Resume Version, Source, Warm Route, and Follow-up Date = 7 days after applying.
3. Ask only for what's missing and matters: the link, where they found it (Source), and whether it was a warm route. Don't hold things up for salary or recruiter name.
4. Confirm with the company, the title and the row link.

**Always set Warm Route.** It's the single most useful number in the whole funnel.

## Log an interview

Trigger: *"I have an interview with X"*, *"X invited me to a second round"*, or job-interview-prep runs.

1. Add a row to **Interviews**, linked to the application, with date and time (ask for the time if it wasn't given), round and phase. Round is about the order, not who's in the room: the first interview of any kind is `First interview`, whoever runs it. Put who and the format in Phase.
2. Set the application's Status to `Interview`.
3. **Move Furthest Stage forward** if this round is further than what's recorded:
   - Round = First interview → `First interview`
   - Round = Round 2 or Round 3 → `Round 2` (Furthest Stage has one stage for all middle rounds)
   - Round = Final, or Case / assignment that is the last step → `Final`
4. Never move Furthest Stage backwards.

## Log an outcome

- **Rejection:** set Status = Rejected, pick a Rejection Category, and paste their actual words into Rejection Reason. Leave Furthest Stage as it is. Mark the latest Interviews row's Outcome as Rejected.
- **Offer:** set Status = Offer and Furthest Stage = Offer.
- **Cancelled or not completed** (they cancelled the final, or the user didn't hand in the assignment): keep the stage reached and write what happened in Rejection Reason, so the count stays honest.

## Report the funnel

Trigger: *"Show me my funnel"*, *"how's my search going"*, *"weekly review"*.

Query live and report this, in this order:

```
Screened  →  Applied  →  Got a reply  →  First interview  →  Round 2  →  Final  →  Offer
```

1. **Counts and conversion at each step.** Applied = Tier is not Skipped and Status is set. **An empty Tier counts as not skipped**: in SQL use `COALESCE("Tier",'') != 'Skipped'`, otherwise rows with no tier silently drop out. Got a reply = applied and Status is no longer Applied. Query one database at a time: querying two databases together isn't available on every Notion plan. Each later stage counts Furthest Stage at that level or beyond. Each application counts once per stage (two roles at one company count as two).
2. **The weakest step.** Name it in one sentence and say what it usually means:
   - Applied → First interview low: the CV or the targeting
   - First interview → Round 2 low: the first conversation (story, motivation, fit)
   - Round 2 → Final low: depth on the core of the role
   - Final → Offer low: closing, case work, or positioning for the level
3. **Warm vs cold.** First-interview rate with and without Warm Route.
4. **Top knockout and rejection categories.** Knockouts come from Skipped rows (the field is a list, so count each value), rejection categories from Rejected rows. FUNNEL.md has both queries.
5. **Follow-ups due.** Applications whose Follow-up Date has passed or is in the next 3 days.
6. **One thing to change next week**, based on the weakest step.

Keep it short. Numbers first, one line of interpretation per number.

## Check the funnel against the calendar

Trigger: *"Check my funnel"*, or once a month during a review.

If a calendar connector is available, list events since the search start date whose titles or organisers mention a company in the tracker, or words like interview, call, screen, case or assignment. For each one missing from **Interviews**, show it to the user and offer to log it and update Furthest Stage. Don't add anything without the user's OK, since some of those events won't be interviews.

## Rules

- Notion only. No spreadsheets, no second tracker.
- Live queries only. Never report a cached number.
- Count skipped roles as screened, never as applied.
- Furthest Stage only moves forward.
- Don't invent fields or values the user didn't give. Ask, or leave it blank.
