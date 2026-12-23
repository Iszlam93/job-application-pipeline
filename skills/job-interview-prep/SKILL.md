---
name: job-interview-prep
description: "Prepares the user for a job interview. Use whenever they say they have an interview, call, screen or case coming up, ask to 'prep me' or 'get me ready' for a company or role, or ask what to expect from a round. Works out the interview stage from Notion, researches the company, writes Q&A matched to the job description, carries earlier rounds forward, and saves the prep to Notion."
---

# Job Interview Prep

## Your setup

Fill in every placeholder in double curly brackets below before using this skill.

- Tracker database: `{{TRACKER_DATA_SOURCE_URL}}`
- Interviews database: `{{INTERVIEWS_DATA_SOURCE_URL}}`
- Experience Log (optional, delete this line if you don't use one): `{{EXPERIENCE_LOG_DATA_SOURCE_URL}}`
- Salary range you'd anchor on: `{{e.g. EUR 70K to 85K base}}`
- Your accuracy constraints: copy the list from job-resume-tailor, since an interview answer is said out loud and a wrong claim there costs more than on paper

---

## Step 1: Get the full job description

Use the posting the user pasted, or the Job Link / Notes on the tracker row. If neither has it, ask for it. Don't prep from a guess of what the role covers.

Save it close to word for word with the prep, so later rounds use the same source.

## Step 2: Work out the stage from Notion

Before asking anything, check the tracker row (Status, Furthest Stage, Notes) and the **Interviews** rows for this company. Then state your read for the user to confirm:

> "This is the round 2 with the hiring manager. Round 1 was the recruiter screen on the 12th. Right?"

Only ask outright if Notion has nothing. The stage changes everything:

| Stage | What it tests |
|---|---|
| Recruiter screen (usually the first interview) | Motivation, logistics, salary, basic fit |
| Hiring manager | Scope, depth, how you'd approach the first 90 days |
| Panel / peers | Working style, collaboration, specific proof points |
| Case / assignment | How you think: structure, judgment, clarity |
| Final / executive | Business impact, level, whether you'd raise the bar |

## Step 3: Carry earlier rounds forward

If there was an earlier round, read its prep page (linked in the tracker's Notes) and summarise in 3 or 4 lines what was covered and what you learned about the interviewers. Build this round to go **deeper**, not repeat it. If you don't know what came up last time, ask the user before assuming.

## Step 4: Understand the company and the role

Do this before writing a single answer.

**Company:** from its own site, product pages, press releases and careers page, not memory:
- What it does, in two sentences a friend would follow
- What it sells and how it makes money
- Who buys and who uses it
- Competitors, and how it positions against them
- Size, stage and funding (mark which numbers are the company's own claims)
- Recent moves in the last 6 months
- Why this role likely exists now (mark it as a guess if they don't say)

**Role:** read the full description, then say back in plain language:
- What the person actually does day to day
- The real level, based on scope, who owns strategy, and years asked. Compare it honestly with the user's level.
- Must-haves vs nice-to-haves
- What success looks like in 90 days
- A table: **requirement | what it really means | your proof | gap**

Put any level, salary or scope mismatch at the top.

## Step 5: Write the prep

Open with these two, always:
1. **Tell me about yourself:** about 90 seconds, strongest number first, ending on why this role.
2. **Why this company:** specific to what you found in Step 4, not generic praise.

Then, for each important requirement in the job description:
- The question they'd likely ask to test it
- A tight, honest answer from the user's real experience (only `Verified` entries if there's an Experience Log)
- If it's a real gap, say so plainly and bridge it with the closest related experience. Never stretch a claim to fit.

Keep each answer to about 90 seconds spoken, outcome first.

**Know which side the role needs.** Before a hiring-manager round or a final, decide whether this role mainly wants a strategist or a hands-on doer, and lead with that side. Candidates often lose finals by landing between the two.

Then add the stage layer:

| Stage | Add |
|---|---|
| Recruiter screen | Salary anchor (a real number), availability, notice period, a sharp "why us" |
| Hiring manager | One prepared story per gap, a short 30/60/90 view, questions about team and success metrics |
| Panel / peers | Harder follow-ups, proof-point numbers ready to use unprompted |
| Case / assignment | A structure for the case, the assumptions to state, what "good" looks like, and a reminder to hand it in on time |
| Final / executive | Business impact, level, questions about next steps and timeline |

Finish with **questions to ask them** and **logistics** (format, length, who's in the room).

## Step 6: Save to Notion

1. Create a page under the tracker row: `Interview Prep - Round [N] - [Stage]`, with the company and role deep dives, the Q&A and the stage layer.
2. Append to the row's Notes: `Interview Prep: [page link] (Round [N], [Stage], [date])`. Keep earlier lines.
3. Add or update the **Interviews** row (linked to the application, with date and time, round and phase, Outcome = Pending). Round follows the order, not the stage name: the first interview is `First interview` even if it's with the hiring manager, and move **Furthest Stage** forward if this round is further than what's recorded. Never move it back.

The Notion page is what makes the next round's prep possible without starting over.

## Rules

- Never invent an interviewer's name, a question they asked, or a company fact. Mark unknowns as unknown.
- Read the full job description before judging fit.
- If Notion isn't connected, say so and ask whether to continue without saving. Don't build a substitute.
- This skill doesn't touch the resume. For that, use job-resume-tailor.
