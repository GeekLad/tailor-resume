# Resume Tailoring Skill for Claude

A Claude skill that tailors your resume to a specific job description with honest fit scoring, gap analysis, and zero fabrication.

## What it does

When you paste a job description (or a link to one), the skill runs a rigorous four-phase workflow:

1. **Ingest the JD** — Extracts role title, seniority, must-haves, nice-to-haves, hard credentials, and top ATS keywords.
2. **Assess fit (with red-flag gate)** — Scores your base resume against the JD on a **1–10 weighted rubric** across six dimensions (core skills, domain match, title/level, credentials, keyword coverage, and evidence quality). This score is genuinely useful on its own: it helps you decide whether the role is worth applying to before you invest time tailoring. If the score is weak or a red flag appears (missing required certification, incompatible location, degree mismatch, etc.), the skill stops and asks you whether to proceed.
3. **Ask gap-filling questions** — Surfaces 3–5 targeted questions to identify experience you have that may not be on your resume yet. The skill only incorporates facts you confirm. If you say "no," it does not invent or pad.
4. **Tailor and generate outputs** — Produces both:
   - A clean, single-column `.docx` for human review
   - A plain-ASCII `.txt` file optimized for ATS upload

After tailoring, the skill **re-scores the tailored resume** against the same rubric to verify the score actually improved. You get an honest delta: `Baseline: X/10 → Tailored: Y/10`.

## Core design principle: no fabrication

The skill treats `assets/master_resume.txt` as the **single source of truth**. It will never:
- Invent companies, titles, dates, metrics, technologies, or accomplishments
- Keyword-stuff skills you do not have
- Pad bullets with fake scope or numbers

The only new information that ever enters the tailored output comes from **your answers** to the gap-filling questions in Phase 3.

## Installation

1. In GitHub, click the green **Code** button with the down arrow, then click on **Download ZIP**.

![Download Skill](assets/download-skill.png)

2. Update assets/master_resume.txt with your actual resume facts, and update the zip with this updated file.
3. Go to [https://claude.ai/customize/skills](https://claude.ai/customize/skills).
4. Click the **+** button to add a skill.
5. Hover over the **Create skill** menu item, and select **Upload a skill**.

![Upload Skill](assets/upload-skill.png)

6. Drag and drop the `.zip` file, or click to browse to it and upload it.

## Usage

1. Make sure `assets/master_resume.txt` contains your actual resume facts.
2. Invoke the skill with `/tailor-resume`.
3. Paste in the job description text, or paste a link to the job description.

The skill will walk you through the rest.

## File layout

```
tailor-resume/
├── SKILL.md                          # Skill definition and workflow
├── assets/
│   ├── master_resume.txt             # Your canonical resume — the only source of truth
│   └── README.md                     # Notes on maintaining master_resume.txt
└── references/
    ├── fit_assessment.md             # Scoring rubric used in Phases 2 and 4
    ├── docx_template.md              # Formatting spec for the .docx output
    └── ats_formatting.md             # Formatting spec for the ATS-safe .txt output
```
