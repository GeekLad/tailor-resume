# DOCX Template Spec

The .docx version is for **human review** — recruiters and hiring managers reading the document directly. It should be clean, modern, single-column, and still ATS-friendly enough that a recruiter who pastes it into their ATS doesn't get a garbled result.

## Use the docx skill

Generate this file using the docx skill at `/mnt/skills/public/docx/SKILL.md`. The `docx-js` approach (creating a new document from scratch) is the right path — the user doesn't want the old visual format preserved.

## Layout principles

- **Single column.** No sidebars, no two-column layouts. ATS parsers fail on multi-column.
- **Standard fonts only.** Calibri 11pt body, Calibri 14pt name, Calibri 11pt bold for section headers and role titles. Calibri is universal across Windows/Mac/Office365/Google Docs.
- **Margins**: 0.6" – 0.75" on all sides. Tight enough to fit content, generous enough to not look cramped.
- **Line spacing**: 1.0 (single) for body, with 4–6pt space after bullet items and 8–10pt space after section headers.
- **Color**: black text only, with optionally one accent color for the name (dark gray or navy is safe). No colored bullets, no colored section headers — keep it print-friendly.
- **No tables, no text boxes, no images, no icons, no graphics.** These break ATS parsing even when the document is otherwise clean.
- **No headers or footers.** No page numbers — recruiters know what page they're on.

## Document structure

### 1. Name block (top of page 1)

- **Name** in 14pt bold, centered or left-aligned (left preferred for ATS).
- **Contact line** in 11pt regular: `[City, ST]  |  [Phone]  |  [Email]  |  [LinkedIn / Portfolio]`
- **Credentials line** in 11pt italic: `[Credential 1]  •  [Credential 2]  •  [Credential 3]`
  - Note: In the .docx, middle-dot separators (`•`) are fine for the credentials line because the .docx is human-rendered. The .txt version will use pipes instead.

### 2. Professional Summary

- Section heading `PROFESSIONAL SUMMARY` in 11pt bold, all caps.
- A horizontal rule beneath the heading is OK (a bottom border on the heading paragraph — NOT a drawn line shape, NOT a table cell border). If unsure how to do this safely in docx-js, skip the rule — visual separation from whitespace is fine.
- One paragraph, 3–5 sentences, tailored to the JD.

### 3. Core Competencies

- Section heading as above.
- Categories listed as bold inline labels followed by the skill list. Example structure (one line per category):
  - **Analytics & BI:** Power BI, DAX, Power Query, Executive Dashboards, KPI Frameworks…
  - **Data & Engineering:** SQL, Python, Snowflake, Microsoft Fabric…
- Reorder categories to lead with whatever matches the JD most strongly.

### 4. Professional Experience

For each role, this structure:

- **Line 1**: Company name (bold) — left aligned. Location (regular) — right aligned via tab. If right-aligning is awkward, put location on a separate small line — never use a table to align.
- **Line 2**: Job title (italic) — left. Dates (italic) — right.
- **Bullets**: standard round bullets, 11pt body text, 4–6pt space after. Lead each bullet with a strong action verb. Keep to 1–3 lines per bullet.

For multiple roles at the same company, use this pattern:

- Company header line appears **once** at the top of the company block.
- Then each role: Title + dates line + bullets, indented or simply listed in sequence. Most readable: company once, then each role gets its title/date line and bullets, no need to repeat the company.

### 5. Education

- Section heading.
- One line per degree: University — Degree (Dates), with university bold and dates right-aligned via tab.

## Length

- Target **two pages**. If the content runs over, tighten bullets before cutting roles. If it runs under, expand top-relevant bullets rather than padding old ones.
- Older roles can be condensed to title + dates + 1 line if the JD is firmly about recent skills.

## What NOT to do

- No tables of any kind (including for layout).
- No text boxes.
- No images, logos, headshots, QR codes.
- No multi-column layouts.
- No fancy fonts (Garamond, Cambria are OK alternatives if Calibri unavailable; never Comic Sans, never display fonts).
- No background colors or shading.
- No drop caps.
- No watermarks.
- No tracked changes or comments in the output.

## Sanity check before finalizing

1. Open the document mentally: single column? ✓
2. Section headers all caps bold? ✓
3. Standard bullets? ✓
4. Calibri throughout? ✓
5. Two pages? ✓
6. Contact info on one line? ✓
7. No tables or text boxes? ✓
8. The most JD-relevant content lives near the top of each section? ✓
