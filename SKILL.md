---
name: tailor-resume
description: "Use this skill whenever the user wants to tailor their resume to a specific job description, job posting, or job listing — including when they paste a JD, link to one, attach a posting (PDF/screenshot/text), or ask anything like 'tailor my resume for this role', 'is this a good fit', 'rework my resume for X', 'make me a resume for this job', 'apply for this', or 'score my resume against this JD'. Also trigger when they say 'fit check', 'should I apply', or 'help me apply' with any role context. The skill runs a four-phase workflow — fit assessment with a 1–10 weighted match score and red-flag gate, gap-filling questions, tailored content generation that NEVER invents facts, and production of BOTH a clean single-column .docx for human review AND a parallel ATS-safe .txt file for application systems. The skill re-scores the tailored resume against the same rubric to verify the score improved. Use this skill even if the user only provides a JD without explicitly asking for tailoring — the JD itself is the trigger."
---

# Tailor Resume

This skill tailors the user's resume to a specific job description. The master resume content lives in `assets/master_resume.txt` — that file is the **only** source of truth for facts. The skill must never invent companies, titles, dates, metrics, technologies, or accomplishments that don't appear there.

## Workflow overview

Run these phases in order. Don't skip ahead — each phase gates the next.

1. **Ingest** the job description
2. **Assess fit** and apply the red-flag gate
3. **Ask gap-filling questions** (always — even on strong matches)
4. **Tailor and generate** both `.docx` and `.txt` outputs

---

## Phase 1: Ingest the JD

Capture the JD into context. Acceptable inputs: pasted text, an attached file (PDF/docx/image — use the appropriate reading skill), a URL (use web_fetch), or a screenshot (read the image directly).

Extract and hold these in mind for the rest of the conversation:

- **Role title** and **seniority** (IC / manager / director / VP)
- **Company** and industry
- **Must-have requirements** (often "Required", "Minimum Qualifications", "Basic Qualifications")
- **Nice-to-haves** ("Preferred", "Bonus")
- **Hard credentials**: degrees, certifications, clearances, licenses, years of experience minimums, location/work-authorization requirements
- **Top 10–15 keywords** likely to be scored by an ATS — tools, methodologies, domains, soft skills repeated multiple times

If the JD is missing or vague, ask the user for it before continuing. Do not proceed on guesses.

---

## Phase 2: Fit assessment (with red-flag gate)

Read `references/fit_assessment.md` for the full rubric and the scoring methodology. The short version:

Produce a brief fit assessment with four parts:

1. **Baseline match score** — a 1–10 score of the **master resume** (`assets/master_resume.txt`) against the JD, computed using the weighted rubric in `references/fit_assessment.md`. Show the score with a one-line justification and the per-dimension breakdown.
2. **Match summary** — 2–4 sentences on overall alignment
3. **Strengths** — 3–6 bullets mapping the user's experience to the JD's must-haves
4. **Gaps & risks** — honest list of what's missing or weak

**Remember the baseline score and the per-dimension breakdown** — you'll need to re-score the tailored resume against the same rubric in Phase 4 to verify improvement.

Then classify the fit:

- **Strong fit** (score ≥ 8) — proceed to Phase 3
- **Moderate fit** (score 5–7) — proceed to Phase 3, but call out the weaker areas the user will need to address in cover letter / interview
- **Weak fit** (score < 5) **or any red flag** — **STOP**. Surface the issue explicitly and ask the user whether to proceed anyway. Don't tailor unless they say yes.

Score and classification can disagree (e.g., score is 8 but there's a red flag) — in that case, the red flag wins and you stop.

### Red flags that trigger a STOP

These are hard blockers. If any apply, halt and confirm before continuing:

- **Required certification or license the user doesn't hold** (e.g., PMP, CPA, CFA, PE, security clearance, specific vendor certs like AWS Solutions Architect when listed as required)
- **Required degree they don't have** (e.g., PhD required, JD required, MD required)
- **Required years of experience in a specific narrow skill that they can't credibly claim** from their resume (e.g., "10+ years of hands-on Kubernetes" when their resume shows none)
- **Location/onsite requirement incompatible with their base location** if the listing is onsite-only somewhere else and no relocation is mentioned
- **Work authorization** issues (e.g., requires active security clearance, or US citizenship requirement for a specific reason — flag for confirmation)
- **Hands-on role mismatch** — JD is for a deep-IC role in a specific stack (e.g., "Senior Frontend Engineer, React/Next.js") where the user's experience is leadership/analytics-adjacent

When stopping, frame it as: *"Before I tailor this, I want to flag X — this looks like a hard requirement and I don't see it in your background. Do you actually have this and we just need to add it, or should we skip this one?"*

Bias toward honesty over encouragement. A bad fit that wastes an application slot is worse than a frank assessment.

---

## Phase 3: Gap-filling questions

**Always ask** — even on strong matches. The point is to surface anything the user has done that isn't on the resume yet but matters for this specific JD.

Use the `ask_user_input_v0` tool if available (it's easier than typing). Otherwise ask as plain prose questions, **maximum 3–5 questions**. Be specific — generic questions ("any other experience?") waste their time.

Good question patterns:

- **Bridge a missing keyword**: "The JD emphasizes [Snowflake / dbt / Tableau / specific methodology]. I see you have [adjacent thing]. Have you used [the exact keyword] in a way we can mention concretely?"
- **Quantify a vague bullet**: "Your bullet says 'reducing unidentified market revenue by 50%' — was that a dollar figure we can add? Headcount? Number of accounts?"
- **Surface unlisted experience**: "Did your forecasting models touch [specific thing from JD, e.g., time-series, NLP, demand planning] in a way we should add?"
- **Confirm seniority/scope claims**: "The JD asks for managing teams of 5+. Your governance role — how many direct reports did you have?"
- **Industry alignment**: "This is a [healthcare / fintech / SaaS] company. Any prior exposure to that domain we should surface?"

After the user answers, only incorporate facts they confirm. If they say "no" or "I don't have that," do NOT manufacture it.

---

## Phase 4: Tailor and generate outputs

### Tailoring rules

Apply all of these:

- **Reorder and reword bullets** to lead with the keywords and accomplishments most relevant to the JD. Top bullets in each role should hit JD keywords directly.
- **Rewrite the Professional Summary** for this specific role — 3–4 sentences, mirror the JD's framing of the role.
- **Reorder and trim the Core Competencies** — lead with the categories most relevant to the JD. If a category isn't relevant at all, it's OK to drop it. Keep the bolded category labels.
- **Drop or condense irrelevant bullets and roles** — older roles can be condensed to a single line if the JD is firmly about modern skills. Never delete a role entirely (gaps look worse than thin entries); just shrink to title + dates + 1 line.
- **Mirror the JD's vocabulary** when the user's experience genuinely matches — if JD says "decision intelligence" and the resume says "data-driven decision making", swap it. If JD says "stakeholder management" and a bullet describes that, use the exact phrase.
- **Never invent**. No new metrics, no new technologies, no new dates, no new responsibilities. Reframing existing facts is fine; fabricating is not.
- **Target two pages**. Don't pad to fill, don't crush to fit one page.

### Generate both files

Produce **two files** in `/mnt/user-data/outputs/`:

1. **`Resume_<Company>_<Role>.docx`** — for human review. Clean single-column ATS-friendly layout. Read `references/docx_template.md` for the formatting spec, then use the `docx` skill (`/mnt/skills/public/docx/SKILL.md`) to generate it.

2. **`Resume_<Company>_<Role>.txt`** — for ATS upload. Read `references/ats_formatting.md` and follow its rules exactly. This file must parse cleanly in the widest possible range of applicant tracking systems.

Sanitize the filename — strip spaces and special chars from company/role, use underscores. Example: `Resume_Acme_Senior_Data_Analyst.docx`.

### Re-score the tailored resume (verify improvement)

After generating, **re-run the exact same scoring rubric from `references/fit_assessment.md`** against the tailored content — using the *text content* of the tailored resume, not the .docx formatting. Same dimensions, same weights, same standards.

Compare to the baseline:

- **Tailored score > baseline** → expected outcome. Report both scores and the per-dimension deltas.
- **Tailored score = baseline** → legitimate when the master resume already covered everything and tailoring only reordered/reworded for readability. Report honestly; don't manufacture a score bump.
- **Tailored score < baseline** → something went wrong. Stop, diagnose (did relevant content get cut? did a category get dropped that shouldn't have?), revise the tailored resume, and re-score before presenting.

**Anti-gaming rules — the rubric is not satisfied by:**
- Keyword stuffing — repeating JD terms in places they don't earn (e.g., adding a skill to Core Competencies when the user hasn't actually used it counts as fabrication, not improvement).
- Cosmetic reordering — moving a bullet up doesn't increase the score unless it improves the rubric's evidence weighting (placement is a tiebreaker, not a primary signal).
- Inflating the baseline — score the master resume *as it actually is*, not pessimistically to make the tailored version look better.

The scores should reflect genuine alignment improvements: better keyword coverage where the underlying experience exists, JD-vocabulary mirroring on bullets that genuinely describe the work, dropped-irrelevance making room for relevant content to lead.

### After generating and re-scoring

Use `present_files` to surface both files to the user. In your message:

- **Score line**: `Baseline: X/10 → Tailored: Y/10` with a one-sentence note on what drove the change (or why it didn't move).
- Briefly explain what you changed and why (3–5 bullets).
- Flag anything that was a judgment call they should sanity-check.
- Note any gaps that remain — things the cover letter or interview will need to address.
- If you dropped a bullet or role they might miss, mention it.

Don't pad with congratulations or generic application advice.

---

## What NOT to do

- **Don't proceed past Phase 2 on a red-flag stop without explicit confirmation.**
- **Don't skip Phase 3.** The user explicitly wants gap questions on every run.
- **Don't skip the re-score.** Baseline and tailored scores must both appear in the wrap-up.
- **Don't game the score.** Keyword stuffing, fabricated skills, or pessimistic baselines are worse than an honest unchanged score.
- **Don't fabricate.** If a JD asks for something the user doesn't have, the answer is to flag the gap, not paper over it.
- **Don't generate only one of the two files.** Both .docx and .txt are required deliverables.
- **Don't dump a giant block of "here's what I changed"** — keep the wrap-up tight.
- **Don't apply formatting tricks that look pretty but break ATS parsing** in the .txt file (tables, columns, fancy bullets, em-dashes in section headers, etc.).
