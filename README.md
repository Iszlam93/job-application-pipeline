# Job Application Pipeline

For anyone actively looking for a job.

Searching is only half the work. After that come screening, tailoring, tracking, follow-ups and interview prep for every role, and that's where most of the hours go. This pipeline hands all of it to your AI assistant.

**You have one job: search, and paste the link.** Everything after that is handled.

<p align="center"><img src="assets/pipeline.svg" alt="You search and paste the link. The pipeline screens, tailors, tracks and preps." width="100%"></p>

It's three skills and a Notion pipeline. Built and used with Claude, and tested in ChatGPT. Any AI assistant that can read instructions and connect to Notion can run it.

## Fastest setup: let Claude Code do it

If you have [Claude Code](https://claude.com/claude-code), paste this one line and answer its questions:

```
Set up the Job Application Pipeline for me: https://github.com/Iszlam93/job-application-pipeline. Follow SETUP.md in that repo.
```

It creates a dedicated job search project, installs the three skills, turns your current CV into base resumes, sets up Notion and runs a test on a real job posting. Around 20 minutes, mostly answering questions.

## Download

Not using Claude Code? Set it up by hand instead.

**Using the Claude app?** Download the three skills, one click each:

| Skill | Download |
|---|---|
| Resume tailor | [job-resume-tailor.zip](https://github.com/Iszlam93/job-application-pipeline/raw/main/dist/job-resume-tailor.zip) |
| Application tracker | [job-application-tracker.zip](https://github.com/Iszlam93/job-application-pipeline/raw/main/dist/job-application-tracker.zip) |
| Interview prep | [job-interview-prep.zip](https://github.com/Iszlam93/job-application-pipeline/raw/main/dist/job-interview-prep.zip) |

Then in Claude go to **Settings → Capabilities → Skills → Upload skill** and upload each zip.

**Using ChatGPT or something else?** Download everything at once: click the green **Code** button at the top of this page, then **Download ZIP**. Unzip it and use the three `SKILL.md` files in the `skills` folder.

Then follow [Setup](#setup-by-hand-about-30-minutes-once) below.

## What it helped with

Used across a full six-month search, from first posting to signed offer:

- **Almost 2 in 3 applications got no reply at all.** That's normal, and it's why speed and volume matter.
- **Of the companies that did reply, about 1 in 5 invited me to interview.**
- **More than half of first interviews led to a second round.**
- **Warm introductions converted about 6x better than cold applications.** The tracker measures this from day one.

---

## How to start, every day

1. Search LinkedIn (or any job board) for **your most important keyword**, e.g. `Product Marketing Manager`.
2. Filter to **jobs posted in the last 24 hours**. Fresh postings get read. Week-old ones already have hundreds of applicants.
3. Paste each link into your assistant: *"Here's a job: [link]"*.
4. It checks you haven't applied before, reads the full description, flags knockouts and tells you **apply**, **apply warm** or **skip**. If it's a yes, you get a tailored one-page PDF.
5. Apply, then say *"I applied"* so it's logged.
6. Once a week, ask *"Show me my funnel"* and fix the weakest step.

---

## What's inside

| Skill | What it does | You say |
|---|---|---|
| **job-resume-tailor** | Checks Notion so you never apply twice, screens the posting for knockouts, scores the fit, picks your best base resume and tailors it to one page | *"Here's a job: [link]"* |
| **job-application-tracker** | Logs every application to Notion, updates statuses, and reports your funnel from applied to offer | *"I applied to X"*, *"Show me my funnel"* |
| **job-interview-prep** | Works out which round you're in, researches the company, writes Q&A matched to the job description, and carries prep forward from round to round | *"Prep me for my call with X on Thursday"* |

And in Notion:

| Database | What it holds |
|---|---|
| **Job Application Tracker** | One row per role you screened: status, fit score, tier, knockouts, warm route, furthest stage reached |
| **Interviews** | One row per interview: date, round, outcome |

---

## Setup by hand (about 30 minutes, once)

### 1. Create a dedicated project for your job search

In Claude or ChatGPT, create a **Project** just for this, e.g. "Job search". Do all your job search chats inside it.

Why: a project keeps everything in one place. Your base resumes, your rules and your history stay in its context, so the assistant knows your background in every chat without you explaining it again. It also keeps job search chats out of the rest of your work.

In the project's instructions, add a few lines about you: target roles, where you can work, languages, salary range, and anything you'd never want claimed on a resume.

### 2. Set up Notion

Connect Notion to your assistant, install the tracker skill (step 5), then say:

> *"Set up my job search in Notion."*

It creates both databases with the right fields. To do it by hand instead, follow [`notion/SETUP.md`](notion/SETUP.md).

### 3. Write your base resumes

This is the step that makes the biggest difference, so it's explained in full below: [Base resumes: when, why and how](#base-resumes-when-why-and-how).

### 4. Fill in the setup block in each skill

Each `SKILL.md` opens with a short **Your setup** section: your name, location, knockouts, Notion links, salary range. Fill in every placeholder in double curly brackets.

### 5. Install the skills

- **Claude:** upload the three zips from [Download](#download) as skills (Settings → Capabilities → Skills → Upload skill). In Claude Code, copy the folders in `skills/` into `.claude/skills/` inside your job search folder (they load when you start Claude Code there), or into `~/.claude/skills/` to have them in every folder. The guided setup uses the job search folder.
- **ChatGPT:** in your job search Project (or a custom GPT), connect Notion and add the three `SKILL.md` files as project files or paste them into the instructions.
- **Anything else:** each `SKILL.md` is plain Markdown. Give it to your assistant as instructions.

---

## Base resumes: when, why and how

### Why bases at all

Tailoring from a blank page every time is slow, and it's how mistakes creep in: a number changes, a tool gets added you never used. Tailoring from a strong, finished resume that's already close to the role means changing only a few lines, so it's fast and it stays accurate.

### When to make more than one

Make a separate base for each **kind of role** where one CV can't honestly fit both. The test: if you'd have to rewrite your profile and reorder most of your bullets to fit the posting, that's a different base.

For example, a marketer might have:

| Base | For roles like |
|---|---|
| A: Marketing Manager | Demand gen, campaigns, events, growth |
| B: Product Marketing | PMM, positioning, launches, sales enablement |
| C: Partner Marketing | Channel, partner programmes, alliances |

Start with **one or two**. Add another only when postings keep coming in that neither fits. More than five gets hard to keep up to date.

### How to make them

1. Start from your best current CV.
2. For each role type, copy [`base-template.md`](skills/job-resume-tailor/references/base-template.md) to `base-a.md`, `base-b.md` and so on, in `skills/job-resume-tailor/references/`.
3. Write each one as a **finished one-page resume** you'd happily send unchanged: a headline for that role type, a profile, skills in the order that role cares about, and bullets that lead with results.
4. Put extra true bullets that don't fit any base into [`content-bank.md`](skills/job-resume-tailor/references/content-bank.md). The tailor pulls from there when a posting asks for something specific.
5. Fill in the base table in the tailor's `SKILL.md` (Step 6) so it knows which base is for what.
6. Test: paste three real postings and check it picks the base you would have picked.

Only include what you can defend out loud in an interview.

### Why Markdown, not PDF

Keep your bases as `.md` text files, not PDFs or Word documents:

- **The assistant reads only the base it needs.** It picks the base first, then opens that one small file. It doesn't have to load every resume, or re-read a full PDF, every time you paste a job. That's faster, cheaper, and leaves more room for the actual posting.
- **The text is exact.** PDFs often come out of text extraction with broken lines and lost formatting. A Markdown file is the exact wording you approved, so nothing drifts.
- **Easy to update.** Change one bullet in one file, and every future resume picks it up.

The PDF is the **output**, built fresh for each application from the Markdown. If you want every PDF to look exactly the same, describe your layout once (fonts, margins, section order) in the tailor's Step 9, or keep a small script in your project that turns a base into a PDF, and the assistant only changes the text.

---

## The funnel

```
Screened  →  Applied  →  Got a reply  →  First interview  →  Round 2  →  Final  →  Offer
```

Two things built into the setup that are easy to miss:

1. **The furthest stage is logged on the application itself.** Interviews get missed and calendars get cleared, and months later you can't count how far you got. `Furthest Stage` only ever moves forward, so the funnel stays honest.
2. **`Warm Route` gets ticked on every application.** It's usually the biggest lever in a job search, and you only see it if you track it from day one.

See [`notion/FUNNEL.md`](notion/FUNNEL.md) for how each stage is counted.

---

## Rules the skills follow

- **Read the full job description before giving a verdict.** No fit scores based on a company name.
- **Never invent anything.** No tools, metrics or experience you don't have. Every claim on a resume has to survive an interview question.
- **Notion is the single source of truth.** No side spreadsheets.
- **One page, PDF only.**
- **Log skips too.** You'll see which filters cost you the most roles.

## What it doesn't do

It doesn't find jobs and it doesn't apply for you. You search, you send, and you do the interviews. Everything in between is handled, so your energy goes into the conversations, which is where jobs actually get won.

---

Built by [Islam Elsaeed](https://www.linkedin.com/in/islam-el-saeed). MIT licensed: fork it, change it, make it yours. If it helps you land something, I'd love to hear about it.
