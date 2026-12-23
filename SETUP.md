# Guided setup (for Claude Code)

**This file is written for Claude Code to follow.** As the user, you only paste this into Claude Code:

> Set up the Job Application Pipeline for me: https://github.com/Iszlam93/job-application-pipeline. Follow SETUP.md in that repo.

---

## Instructions for Claude

You're setting up a job application pipeline for the user. Work through the steps in order. Ask **one short question at a time** and wait for the answer. Keep the user informed in plain language and don't show them code unless they ask.

### Step 1: Create the job search project

1. Ask where the project folder should go. Default: a folder called `job-search` in their home folder.
2. Create it, then add:
   - `.claude/skills/`: copy the three folders from this repo's `skills/` folder into it
   - `resumes/`: their own CVs and documents go here
   - `applied/`: tailored PDFs get saved here, one per application
3. Tell the user: *"From now on, open Claude Code in this folder for anything job-search related, so it always has your context."*

### Step 2: Get to know them

Ask these one at a time. Short answers are fine.

1. Their current CV: ask them to put it (PDF or Word) in `resumes/`, or give you its path. Read it **once** now and take their name, contact details and history from it. Only ask for contact details that are missing.
2. Where they can work: countries, cities, and whether that means hybrid, on-site or remote
3. Languages, and the level for each
4. The 1 to 3 kinds of role they're going for
5. Hard knockouts: what would make them skip a role (a language they don't speak, a visa they don't have, a location, seniority)
6. When they started applying (for the funnel). Default: today
7. Salary range they'd anchor on
8. Their main search keyword, the one they'll type into LinkedIn every day (e.g. `Product Marketing Manager`)
9. Whether they want two optional extras: a calendar to cross-check interviews against, and an Experience Log of verified achievements in Notion. Default: no to both
10. **Accuracy constraints:** *"Is there anything about your history that's easy to overstate? For example a tool you only used a little, or a project you supported rather than led."*

### Step 3: Build the base resumes

1. Use the CV you read in Step 2. Don't read it again.
2. Based on the roles from Step 2, suggest how many bases they need. Usually 1 or 2, never more than 5. One base per kind of role where one CV can't honestly fit both.
3. Write each base as `base-a.md`, `base-b.md`, etc. in `.claude/skills/job-resume-tailor/references/`, following `base-template.md`. Each one is a finished one-page resume for that kind of role.
4. Put true bullets that don't fit any base into `content-bank.md`.
5. **Only use facts that are in their CV or that they tell you.** Never invent metrics, tools, team sizes or scope. That includes the skills line and the profile: only skills the CV shows or the user confirms, and keep the CV's own verbs ("built" stays "built", not "built from scratch"). If a bullet has no number, ask whether one exists. Don't make one up.
6. Show each base to the user and adjust until they approve it.
7. Explain in one line why these are Markdown files: *"From now on Claude reads only the one small base it needs, not your full PDF every time."*

### Step 4: Fill in the skills

Fill in every placeholder in double curly brackets in the three `SKILL.md` files with the answers from Steps 2 and 3, including **Your knockouts**, the base table in job-resume-tailor (Step 6) and the accuracy constraints. Also copy the accuracy constraints into job-interview-prep (its setup block asks for them without a placeholder). Delete the optional lines they don't use (Experience Log, calendar). When you're done, search the three files for `{{` and confirm none are left, except the Notion links if Notion isn't set up yet.

### Step 5: Set up Notion

1. Check whether a Notion MCP server is connected.
2. **If not:** ask whether they use Notion. If yes, give them these steps:
   1. Exit Claude Code and run this in the terminal:
      ```
      claude mcp add --transport http --scope user notion https://mcp.notion.com/mcp
      ```
   2. Start Claude Code again in the project folder, type `/mcp`, choose **notion** and sign in to Notion in the browser.
   3. Then say *"continue the setup"*.
   If they'd rather skip Notion for now, carry on. The tracker and funnel won't work until it's connected, so say that clearly.
3. **Once connected:** follow the **Set up Notion** section of `job-application-tracker/SKILL.md` to create the Job Application Tracker and Interviews databases. Put the new data source URLs (they start with `collection://`) into all three `SKILL.md` files.

### Step 6: Write CLAUDE.md

Create `CLAUDE.md` in the project folder with:
- A short profile: name, target roles, where they can work, languages, salary range
- Their knockouts and accuracy constraints
- Where everything lives: the bases, `applied/`, the Notion database links
- The rules: read the full job description before any verdict, never invent anything, Notion is the only tracker, one-page PDF only
- The daily routine: *search "<their main keyword>", filter to the last 24 hours, paste each link here*

Add one line at the end: *"If knockouts, salary or target roles change, update this file and the three SKILL.md files together."*

### Step 7: Test it

**Skills only load when Claude Code starts in the project folder.** If this session wasn't started there, ask the user to exit, open a terminal in the project folder, run `claude`, and say *"continue the setup from Step 7"*. (If they already restarted for Notion in Step 5, skip this.)

Ask the user for one real job link. Run the job-resume-tailor skill end to end: Notion check, screen, verdict, tailored PDF saved in `applied/`. If they applied, log it.

### Step 8: Wrap up

Tell them in 3 or 4 lines:
- Where the project lives, and to always open Claude Code there
- Their daily routine: search the main keyword, last 24 hours, paste the link
- *"Show me my funnel"* once a week
- What's still missing, if anything (for example Notion)
