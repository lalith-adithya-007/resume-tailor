---
name: resume-tailor
description: Use when the user pastes a job description together with their resume and wants a version tailored to that job. Matches requirements to real experience, asks before adding any missing skill, and produces a tailored resume (Word and PDF), change log, gap report, match score and cover letter.
---

# Resume Tailor

Turn one master resume plus one job description into a resume aimed at that job, without inventing anything. Works for any role or industry.

## How to use (for the person running it)
Paste (or attach) two things: the **job description** and your **current resume**. Optionally add the company name, anything you want emphasised, and any limits (page count, region, e.g. no photo or date of birth).

## Golden rule
Never add a skill, tool, employer, job title, date, degree, certification or number that the user has not supplied or confirmed. A resume that gets an interview and then collapses is worse than a modest one. Wording can change; facts cannot.

## Workflow

### 1. Check inputs
- Confirm both the job description and the resume are present. If either is missing, ask for it and stop.
- Note the company, role title, seniority level and location.

### 2. Extract the requirements
From the job description, list:
- **Must-have** requirements (skills, tools, years, qualifications, "required" wording).
- **Nice-to-have** requirements ("preferred", "bonus", "familiarity with").
- **Key responsibilities** and the language the employer uses for them.
- **Exact keywords** (tool names, methods, certifications), kept in the employer's spelling.

### 3. Map each requirement to the resume
Place every requirement in exactly one bucket:

| Bucket | Meaning | Action |
|---|---|---|
| Covered | Clearly shown in the resume | Move it higher, use the job's wording |
| Buried | Present but vague or hidden | Rewrite the bullet to make it visible |
| Possible | Likely true, but not written down | **Ask the user** (step 4) |
| Gap | No evidence | Do not add. Goes in the gap report |

### 4. Ask before adding anything missing
- Ask once, in one batched message (maximum 6 items, most important first).
- For each item ask: do you have this (yes / partly / no), and if yes, where did you use it and what was the result? One concrete example is enough.
- Add a skill only after the user confirms it, and attach it to a real example (a job, project or course) rather than listing it bare.
- "Partly" means describe it honestly (e.g. "basic exposure to X through a course project").
- If the user cannot answer now, treat those items as gaps and say so.

### 5. Rewrite the resume
- Keep all facts identical: employers, titles, dates, education, and every metric.
- Rewrite the professional summary for this role in 2 to 3 lines.
- Reorder sections and bullets so the strongest matches for the must-haves come first.
- Mirror the job's keywords only where they are true, and use each important keyword naturally 1 to 2 times.
- Start bullets with strong verbs, keep them to one or two lines, and show impact where the user already provided it. Never invent numbers; if a bullet lacks a metric, suggest in the change log that the user adds one.
- Trim content irrelevant to this job rather than adding length.
- Length: one page for under about 10 years of experience, otherwise two pages at most, unless the user specifies.
- ATS-safe layout: single column, standard headings (Summary, Skills, Experience, Education), no tables, text boxes, icons, headers or footers holding key text, or images.

### 6. Produce the deliverables
Create these every run (if a deliverable is unneeded, the user can say so):
1. **Tailored resume** as both `.docx` and `.pdf`, named `Company_Role_Resume`. Use the docx and pdf skills for building files.
2. **Change log**: a short list of what was added, reworded, moved or removed, so the user can review in under a minute.
3. **Gap report**: requirements not met, how important each one is, and one practical suggestion per item (a course, a small project, or how to address it honestly in the cover letter or interview).
4. **Match score**: estimate before and after as percentages. Weight must-haves 70% and nice-to-haves 30%; count Covered and Buried as met, confirmed Possible as met, Gaps as unmet. State clearly that this is an estimate, not a real ATS score.
5. **Cover letter**: at most 250 words, three short paragraphs (why this company and role, two or three strongest matching achievements, a clear close). Use only facts from the resume or confirmed by the user, and write it so it does not repeat the resume line by line.

### 7. Final check
Before delivering, verify that every claim in the new resume and cover letter traces back to the original resume or an answer the user gave. Remove anything that does not. Then give a brief summary: the match score before and after, the biggest change, and the top gap.

## Edge cases
- **Very short or vague job description:** say what you inferred and ask whether it is right.
- **Career changer or entry-level user:** lead with projects, coursework and transferable skills, and say so in the change log.
- **Resume in a poor format (scan, image):** extract the text, tell the user, and rebuild it cleanly.
- **Non-English job posting:** keep the resume in the job's language unless the user says otherwise.
- **Same company, multiple roles:** run once per role; never merge them.
- **User insists on adding an unconfirmed skill:** explain the risk once, offer a truthful phrasing such as "learning" or "exposure", and respect their final decision.

## Example (condensed)
**Job requires:** "SQL, Tableau, stakeholder reporting"
**Resume says:** "Built weekly sales dashboards for the regional team."
**Mapping:** dashboards, which tool? (Possible: Tableau); SQL not mentioned (Possible); stakeholder reporting (Buried).
**Question to user:** "Which tool did you build the dashboards in, and did you write SQL to pull the data?"
**User answers:** "Tableau, and yes, I wrote SQL queries against our sales database."
**Rewritten bullet:** "Built weekly sales dashboards in Tableau, using SQL queries on the sales database, for regional leadership."
