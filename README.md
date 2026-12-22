# Job Application Pipeline

Three skills and a Notion pipeline that take over once you've found a job posting: screening, tailoring, tracking and interview prep, all the way to the offer.

It doesn't find jobs for you. You bring the posting. It handles everything after that.

Built and used with Claude, and tested in ChatGPT too. Any AI assistant that can read instructions and connect to Notion can run it.

**380 applications. 25 interviews. 14 second rounds. 6 finals. 1 offer.**

I lost my Product Marketing Manager role in June 2026 and ran the whole search with AI and Notion. The AI screened every posting, tailored every resume, prepped every interview and logged everything to Notion. Six months later I signed with the company I wanted.

This repo is that system, with my personal data taken out so you can plug in your own.

## How to start, every day

1. Search LinkedIn (or any job board) for **your most important keyword**, e.g. `Product Marketing Manager`.
2. Filter to **jobs posted in the last 24 hours**. Fresh postings get read. Old ones are buried.
3. Paste each posting into your assistant. It screens it, tailors your resume and logs it.

Setup takes about 20 minutes, see below.

---

## What's inside

| Skill | What it does | You say |
|---|---|---|
| **job-resume-tailor** | Checks Notion so you never apply twice, screens the posting for knockouts, scores the fit, picks your best base resume and tailors it to one page | *"Here's a job: [link or paste]"* |
| **job-application-tracker** | Logs every application to Notion, updates statuses, and reports your funnel from applied to offer | *"I applied to X"*, *"Show me my funnel"* |
| **job-interview-prep** | Works out which round you're in, researches the company, writes Q&A matched to the job description, and carries prep forward from round to round | *"Prep me for my call with X on Thursday"* |

And the Notion side:

| Database | What it holds |
|---|---|
| **Job Application Tracker** | One row per role you screened: status, fit score, tier, knockouts, warm route, furthest stage reached |
| **Interviews** | One row per interview: date, round, outcome |

## The funnel

The tracker skill reports your search as a funnel, straight from Notion:

```
Screened  →  Applied  →  First interview  →  Round 2  →  Final  →  Offer
```

Two things I learned the hard way, both built into the setup:

1. **Log the furthest stage on the application itself.** Interviews get missed, calendars get cleared, and six months later you can't count how many finals you had. The tracker has a `Furthest Stage` field, and the skills update it every time something moves.
2. **Tick `Warm Route` on every application.** Mine converted to interviews at 10% when someone introduced me, against 1.6% cold. You only find that out if you track it from day one.

See [`notion/FUNNEL.md`](notion/FUNNEL.md) for how each stage is counted.

---

## Setup (about 20 minutes)

### 1. Set up Notion

Easiest: connect Notion to your AI assistant, install the tracker skill, then say:

> *"Set up my job search in Notion."*

The skill creates both databases with the right fields. To do it by hand instead, follow [`notion/SETUP.md`](notion/SETUP.md).

### 2. Write your base resumes

Strong tailoring starts from a strong base, not a blank page. Write 2 to 5 one-page base resumes, one for each kind of role you go for (for example: Product Marketing, Marketing Manager, Partner Marketing). Use [`skills/job-resume-tailor/references/base-template.md`](skills/job-resume-tailor/references/base-template.md) as the shape.

Only put in achievements you can defend out loud in an interview.

### 3. Fill in the setup block in each skill

Each `SKILL.md` opens with a short **Your setup** section: your name, location, knockouts, Notion links, salary range. Replace every `{{PLACEHOLDER}}`.

### 4. Install the skills

**Claude:** upload the ready-made zips from `dist/` as skills (Settings → Capabilities → Skills). In Claude Code, copy the folders in `skills/` into `~/.claude/skills/`.

**ChatGPT:** create a Project (or a custom GPT), connect Notion, and paste the three `SKILL.md` files into its instructions or add them as files.

**Anything else:** each `SKILL.md` is plain Markdown. Give it to your assistant as instructions.

### 5. Start every day the same way

1. **Find fresh postings.** On LinkedIn (or any job board), search for your single most important keyword, for example `Product Marketing Manager`, and filter to **posted in the last 24 hours**. Early applicants get read. Week-old postings already have hundreds of applicants.
2. **Paste each posting** into your assistant: *"Here's a job: [link or paste]"*.
3. **Let the screen decide.** It checks you haven't applied before, reads the full description, flags knockouts and tells you to apply, apply warm, or skip.
4. **Apply with the tailored PDF**, then say *"I applied"* so it's logged.
5. **Once a week**, ask *"Show me my funnel"* and fix the weakest step.

That's it. The AI takes it from there.

---

## Rules the skills follow

- **Read the full job description before giving a verdict.** No fit scores based on a company name.
- **Never invent anything.** No tools, metrics or experience you don't have. Every claim on a resume has to survive an interview question.
- **Notion is the single source of truth.** No side spreadsheets.
- **One page, PDF only.**
- **Log skips too.** Your knockout filters stay reviewable, and you can see which ones cost you the most roles.

## What it doesn't do

It doesn't apply for you. You still send every application yourself, and you still do the interviews. The system does the screening, tailoring, tracking and prep, so your energy goes into the conversations, which is where jobs actually get won.

---

Built by [Islam Elsaeed](https://www.linkedin.com/in/islam-el-saeed). Product marketer, rebuilding product marketing with AI.

MIT licensed. Fork it, change it, make it yours. If it helps you land something, I'd love to hear about it.
