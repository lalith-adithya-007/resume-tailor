# Resume Tailor

An AI skill that turns your master resume and a job description into a resume aimed at that specific job, without inventing anything.

You paste a job description and your resume. The skill finds what the employer wants, shows how your real experience matches it, asks you about anything that might be missing, and produces a tailored resume with supporting documents.

## What it produces

Every run returns:

| Deliverable | Purpose |
|---|---|
| Tailored resume (`.docx` and `.pdf`) | Editable Word file plus a ready-to-submit PDF, named `Company_Role_Resume` |
| Change log | What was added, reworded, moved or removed, so you can review in about a minute |
| Gap report | Requirements you don't meet, how important each is, and one practical suggestion per item |
| Match score | Estimated fit before and after tailoring (not a real ATS score) |
| Cover letter | Up to 250 words, three short paragraphs, using only facts from your resume or your confirmed answers |

## How it works

1. **Check inputs.** Confirms the job description and resume are both present.
2. **Extract requirements.** Splits the job description into must-haves, nice-to-haves, key responsibilities and exact keywords.
3. **Map to your resume.** Every requirement goes into one bucket:
   - **Covered:** already clear, so it is moved higher and phrased in the job's wording.
   - **Buried:** present but vague, so the bullet is rewritten to make it visible.
   - **Possible:** likely true but not written down, so the skill asks you.
   - **Gap:** no evidence, so it is not added and goes in the gap report.
4. **Ask before adding.** One batched message (up to 6 questions) asking whether you have each skill and where you used it.
5. **Rewrite.** Facts stay identical. Only wording, order, emphasis and confirmed additions change.
6. **Produce deliverables.** Resume, change log, gap report, match score, cover letter.
7. **Final check.** Every claim in the new resume and letter is traced back to your original resume or your answers. Anything unsupported is removed.

## How to use it

1. Save `SKILL.md` as `resume-tailor/SKILL.md` in your skills folder, or upload it wherever your AI tool accepts skills.
2. Start a chat and say: "Tailor my resume for this job."
3. Paste or attach your **job description** and your **current resume**.
4. Optionally add the company name, things to emphasise, or limits (page count, region-specific rules).
5. Answer the skill's questions about missing skills, then review the outputs.

## Rules the skill never breaks

- It never adds a skill, tool, employer, job title, date, degree, certification or number that you haven't supplied or confirmed.
- It never lists a skill bare. Each confirmed skill is tied to a real example (a job, project or course).
- If you can't answer a question right now, that item is treated as a gap.
- If you insist on adding an unconfirmed skill, it explains the risk once, offers truthful wording such as "learning" or "exposure", and respects your decision.

## ATS-friendly formatting

Single column, standard section headings (Summary, Skills, Experience, Education), and no tables, text boxes, icons, images, or key content in headers and footers. Length defaults to one page for under about 10 years of experience, and two pages at most otherwise.

## Edge cases handled

- Vague or very short job descriptions: the skill states its assumptions and asks you to confirm.
- Career changers and entry-level applicants: leads with projects, coursework and transferable skills.
- Resumes supplied as scans or images: text is extracted and rebuilt cleanly.
- Non-English postings: the resume is written in the job's language unless you say otherwise.
- Multiple roles at one company: run once per role, never merged.

## Novelty

Most resume tools optimise for keyword matching and will happily add whatever the job asks for. This skill differs in these ways:

1. **Honesty built into the workflow.** Missing skills are never auto-added. The skill asks you first and only adds confirmed skills with real evidence. This protects you from failing interviews on claims you can't support.
2. **Four-bucket requirement mapping.** Covered, Buried, Possible and Gap. The "Possible" bucket surfaces skills you have but never wrote down, which is the biggest source of missed matches.
3. **Evidence-linked additions.** A confirmed skill must come with a concrete example, so each addition becomes a credible bullet rather than a keyword stuffed into a skills list.
4. **Gap report with next steps.** Unmet requirements become a useful list (course, small project, or how to address it honestly) instead of being hidden or faked.
5. **Reviewable in about a minute.** The change log shows every edit, so you stay in control and never submit a document you haven't read.
6. **Traceability check.** A final pass confirms every claim traces back to your resume or your answers.
7. **One run, a full application kit.** Resume, change log, gap report, score and cover letter come together, so the letter and resume tell a consistent story.
8. **Transparent scoring.** The match score uses a stated formula (must-haves 70%, nice-to-haves 30%) and is clearly labelled as an estimate, not a fake ATS number.
9. **Portable and shareable.** It is not tied to any industry, tool or person, so anyone can use it on any role.

I haven't compared it against every resume tool on the market, so treat the novelty claims as the design differences above, not a guarantee that nothing similar exists.

## Limitations

- The match score is an estimate and will not equal what any employer's ATS reports.
- The skill can only work with what you give it. A thin resume produces a thin result, and it will say so.
- Always read the final documents before sending them. You are responsible for what you submit.

## Privacy

Your resume and the job description are used only within the conversation. If you share this skill with others, send only `SKILL.md` and this README, and never include your own resume.
