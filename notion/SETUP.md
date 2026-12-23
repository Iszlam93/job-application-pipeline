# Notion setup

You need two databases. The quickest way: connect Notion to your AI assistant, install the `job-application-tracker` skill, and say *"Set up my job search in Notion."* The skill creates both databases with these fields.

To build them by hand, create two full-page databases with exactly these property names. The skills look for properties by name, so the spelling matters.

---

## 1. Job Application Tracker

One row per role you screened, including the ones you skipped.

| Property | Type | Options / notes |
|---|---|---|
| Job Title | Title | |
| Company | Text | |
| Location | Text | |
| Job Link | URL | |
| Date Applied | Date | Leave empty for skipped roles |
| Status | Select | Applied, Interview, On Hold, Rejected, Offer, Withdrew |
| Furthest Stage | Select | None, First interview, Round 2, Final, Offer |
| Tier | Select | A - Full push, B - Standard, C - Fast apply, Skipped |
| Fit Score | Number | 0 to 10, set at screening |
| Knockouts | Multi-select | Language, Permit/visa, Seniority mismatch, Domain gap, Location, None |
| Seniority Read | Select | Senior/strategic, Mid, Execution |
| Resume Version | Text | Which base, e.g. `Base B` or `Base A +hybrid: Base D` |
| Cover Letter | Select | Yes, No |
| Source | Select | LinkedIn, Company site, Recruiter inbound, Referral, Job board, Agency |
| Listing Type | Select | Direct employer, Agency |
| Warm Route | Checkbox | Ticked if someone introduced you or you reached the hiring manager first |
| Hiring Manager Found | Checkbox | |
| Recruiter/Contact | Text | |
| Salary Range | Text | |
| Follow-up Date | Date | |
| Rejection Category | Select | Language, Domain gap, Seniority mismatch, Volume/competition, Skills gap, No reason given, Withdrew |
| Rejection Reason | Text | The actual words they used, if any |
| Notes | Text | The skills append prep links here |

**Applied** means `Tier` is not `Skipped` and `Status` is set. Everything else is a role you screened but didn't send.

## 2. Interviews

One row per interview (not per company).

| Property | Type | Options / notes |
|---|---|---|
| Name | Title | `Company - Role`, e.g. `Acme - Product Marketing Manager` |
| Application | Relation | Links to the Job Application Tracker row |
| Date | Date | Include the time |
| Round | Select | First interview, Round 2, Round 3, Final, Case / assignment. The first interview of any kind is `First interview`, whoever runs it |
| Phase | Text | Free text: who you met and the format, e.g. `Hiring manager + CPO, 60 min` |
| Outcome | Select | Pending, Proceeded, Rejected, Cancelled, Offer |

The `Application` relation is what makes the funnel reliable: every interview is tied to the application it belongs to, so nothing gets double-counted.

---

## Optional: Experience Log

A third database for your verified achievements, so every resume and every interview answer draws from the same reviewed facts.

| Property | Type |
|---|---|
| Achievement | Title |
| Role | Select (one option per job you've held) |
| Metric | Text |
| Status | Select: Draft, Verified |

The skills only use rows marked `Verified`.

---

## After setup

Each skill needs the database's **data source URL**, which starts with `collection://`. The normal share link won't work. Ask your assistant: *"Fetch my Job Application Tracker and Interviews databases and give me their collection:// URLs"*, then paste them into the **Your setup** block at the top of each skill.
