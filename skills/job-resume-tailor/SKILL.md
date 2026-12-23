---
name: job-resume-tailor
description: "Screens a job posting and builds a tailored one-page resume. Use whenever the user pastes a job posting, job description or job link, or asks to tailor their resume for a role. Checks Notion first so they never apply twice, screens for knockouts, scores the fit, picks the best base resume, tailors it, and logs the application."
---

# Job Resume Tailor

## Your setup

Fill in every placeholder in double curly brackets below before using this skill.

- Name on the resume: `{{YOUR_NAME}}`
- Contact line: `{{CITY, COUNTRY | EMAIL | PHONE | LINKEDIN URL}}`
- Where you can work: `{{e.g. Amsterdam area hybrid, or remote within the EU}}`
- Languages you speak, and how well: `{{e.g. English (fluent), Arabic (native)}}`
- Your knockouts (always skip): `{{e.g. fluent German required, needs visa sponsorship, on-site more than 1 hour away, Director level}}`
- Tracker database: `{{TRACKER_DATA_SOURCE_URL}}`
- Experience Log (optional, delete this line if you don't use one): `{{EXPERIENCE_LOG_DATA_SOURCE_URL}}`
- Your bases: list each file in `references/` and the roles it's for (see Step 5)
- Your accuracy constraints: see the section near the end of this file

---

## Step 1: Check Notion first

Before anything else, query the tracker for the company and for similar role titles.

- **Already applied to this role:** stop. Report the date, status and resume version. Don't build a second resume.
- **Applied to a different role at the same company:** say so. If it was rejected, give the reason and whether it applies here too.
- **New:** carry on.

If the Notion connector isn't available, say so and ask whether to go ahead without the check. Don't skip it silently.

## Step 2: Read the full posting

Read the whole job description before giving any verdict. If the link won't load, try another route (a browser, the company's careers page, a job board copy) or ask the user to paste it. Never judge a role from the company name or title alone.

## Step 3: Knockout screen

Check the posting against **Your knockouts** in the setup block first, then against these general ones:

| Knockout | What to look for |
|---|---|
| Language | A language required that you don't speak at that level. Check the careers page and the language of the posting itself, not just the requirements list |
| Permit/visa | Sponsorship, clearance or nationality restrictions you don't meet |
| Seniority mismatch | Titled senior but scoped junior, or the reverse |
| Domain gap | Specialist domain experience listed as **required** (not "a plus") that you don't have |
| Location | On-site outside your commutable range, or remote outside where you can work |

A domain listed as "preferred" or "a plus" is a soft gap, not a knockout.

Any hard knockout → recommend skipping, and log the role with `Tier = Skipped` and the knockout recorded. Log skips too, so you can see later which filter costs you the most roles.

## Step 4: Seniority read

Decide what level the posting is really written at, whatever the title says.

- **Senior/strategic:** owns strategy or roadmap, budget, reports to VP/CMO, words like "define", "shape", "own".
- **Execution:** "execute", "support", task lists instead of outcomes, tools as the headline requirement.

This sets the register of the resume. Senior positioning on an execution role reads as overqualified, and the reverse reads as junior.

## Step 5: Fit score and recommendation

Score it out of 10, then recommend one of:

- **Apply** (Tier A or B)
- **Apply, warm route first:** find the hiring manager or a connection before submitting
- **Skip:** with the reason

Then write **three reasons this application should beat the pile.** If you can't write three convincing ones, the fit is weaker than the score says. Say so.

## Step 6: Pick the base

Match on the **responsibilities**, not the job title. Read the right base file from `references/` and only that one.

| Base | Use for |
|---|---|
| `{{base-a.md}}` | `{{e.g. Marketing Manager, Demand Gen, Campaigns, Events}}` |
| `{{base-b.md}}` | `{{e.g. Product Marketing, GTM, Positioning, Enablement}}` |
| `{{add more rows}}` | |

For a role that genuinely blends two, start from the base that matches most of the responsibilities and import one or two bullets from the other. Record both in Resume Version, e.g. `Base B +hybrid: Base A`.

## Step 7: Tailor

Start from the base as written and change only what the posting needs:

- **Headline:** use the posting's job title only if you've done that job's core work, even under another title. Otherwise use your own title. Format: `JOB TITLE | THREE DIFFERENTIATORS`.
- **Profile:** rewrite the middle two sentences for this role.
- **Skills:** reorder so the posting's priorities come first.
- **Bullets:** reorder, and swap at most two. Rewriting everything is how mistakes creep in.
- **Keywords:** make sure the 8 to 10 terms the posting is scanning for appear in context, not as a list.

**Bullet style:** start with a strong verb, then the result with a number. Context goes mid-sentence, never first.

- ✅ "Built the partner programme from scratch, growing active partners from 12 to 40 in a year."
- ❌ "The partner programme had no owner. Built..."

Use: Built, Led, Owned, Launched, Drove, Grew, Scaled, Delivered, Shaped. Avoid: helped, supported, assisted, was responsible for.

If an Experience Log is set up, use only its `Verified` entries.

## Step 8: Tier the effort

| Tier | What happens |
|---|---|
| A - Full push | Tailored resume, hiring manager found, warm message sent, follow-up set for day 7 |
| B - Standard | Tailored resume, logged |
| C - Fast apply | Best base sent unchanged, logged |
| Skipped | Logged with the knockout, no resume |

Sending a strong base unchanged is fine when the fit is obvious. Twenty minutes of cosmetic edits rarely changes the outcome.

## Step 9: Build and check

- **One page. PDF only.**
- Clean, single-column, ATS-readable layout. No tables, text boxes, icons or photos.
- Body text 10 to 11 pt. If it runs over a page, cut a bullet. Never shrink the font or the margins to make it fit.
- Convert to PDF. If you can run commands, write the resume as HTML with print styles (A4, about 16 mm margins) and print it to PDF with headless Chrome (`google-chrome --headless --no-pdf-header-footer --print-to-pdf=out.pdf resume.html`, plus `--no-sandbox` if it runs as root. Without `--no-pdf-header-footer`, Chrome prints the date and file path onto the resume) or LibreOffice. In the Claude or ChatGPT apps, use the built-in document and PDF tools.
- **Confirm it's exactly one page**, and re-read the extracted text against your accuracy constraints. Every round of edits is a chance for a wrong claim to slip in.
- File name: `Firstname_Lastname_Resume_Company.pdf`, e.g. `Jordan_Lee_Resume_Acme.pdf`. Save it in the `applied/` folder if there is one.

## Step 10: Deliver and log

- Send the PDF.
- Log the application through job-application-tracker (or directly in the tracker): Tier, Fit Score, Seniority Read, Knockouts, Resume Version, Warm Route. If the user hasn't sent it yet, log it once they confirm.
- Cover letter only when the user asks for one.

---

## Your accuracy constraints

List the facts that are easy to get wrong about your own history, so no resume ever overstates them. Examples of the kind of thing that belongs here:

- `{{Tool X was used at Company A, not Company B}}`
- `{{International / multi-market experience was at Company A only}}`
- `{{"Supported" this launch, didn't lead it}}`
- `{{Working knowledge of Salesforce, not certified}}`

**Never invent tools, metrics, domain experience, team sizes or geographic scope.** If you're unsure whether a claim is true, ask the user before using it. A wrong claim on a resume falls apart at the first interview question.
