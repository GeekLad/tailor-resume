# ATS-Safe .txt Resume Formatting

The .txt resume is for upload into applicant tracking systems (Workday, Greenhouse, Lever, iCIMS, Taleo, SuccessFactors, Bullhorn, etc.). Different ATS parsers have different quirks; this format aims for the lowest common denominator that parses cleanly in all of them.

## Hard rules

- **Plain ASCII only.** No smart quotes, em-dashes, en-dashes, curly apostrophes, bullets (•), arrows, or unicode symbols. Use straight quotes ("), regular hyphens (-), and hyphen-bullets (-) only.
- **No tables. No columns. No text boxes.** Single linear flow, top to bottom.
- **No headers, footers, or page numbers.** This is a flat text file.
- **One blank line** between sections. **No blank line** between a section heading and its first item.
- **UTF-8 encoding**, but stick to ASCII characters within.
- **LF line endings** are fine; don't worry about CRLF.
- **No tabs.** Use spaces if alignment is ever needed (rarely needed in this format).

## Section ordering

Use these exact section headers in this exact order. Standard headers help ATS parsers categorize content:

```
[NAME]
[CONTACT BLOCK]

PROFESSIONAL SUMMARY

CORE COMPETENCIES

PROFESSIONAL EXPERIENCE

EDUCATION
```

Optional sections (only if relevant to the JD): `CERTIFICATIONS`, `LANGUAGES`, `PUBLICATIONS`. Place after EDUCATION.

Section headers are ALL CAPS, on their own line, no decoration, no underline characters.

## Header block (name + contact)

```
[YOUR FULL NAME]
[City, ST] | [Phone Number] | [Email Address] | [LinkedIn URL or Portfolio URL]
[Credential 1] | [Credential 2] | [Credential 3]
```

- Name on its own line, ALL CAPS.
- Contact info on one line, separated by ` | ` (space-pipe-space). Pipes parse better than commas across ATS systems.
- Credentials line is optional but useful for keyword matching. Use pipes, not bullets.
- **No hyperlinks** — write `linkedin.com/in/username`, not `[LinkedIn](https://...)`. The .txt format strips this anyway, but write it as plain text.

## Professional Summary

A single paragraph, 3–5 sentences. No bullets. Rewritten for the specific JD.

## Core Competencies

Use simple `Category: skill, skill, skill` lines. **No bullets**. Categories in title case, followed by colon, followed by comma-separated skills. Example:

```
Analytics and BI: Power BI, DAX, Power Query, Executive Dashboards, KPI Frameworks
Data and Engineering: SQL, Python, Snowflake, Microsoft Fabric, Data Warehousing
```

Replace `&` with `and` in category labels — some ATS parsers choke on `&`.

## Professional Experience

For each role:

```
Company Name
City, State
Job Title
Start Month YYYY - End Month YYYY    (or "Present")
- Bullet using a single hyphen and space, no Unicode bullet
- Each bullet on its own line
- Keep bullets to 1-2 lines each
- Lead with action verbs; quantify when possible
```

Rules for the experience section:

- **Company first, then location, then title, then dates** — this order helps most ATS parsers identify each field.
- **Dates as `Mon YYYY - Mon YYYY`** with a regular hyphen surrounded by spaces. Use `Present` for current roles, no quotation marks.
- **Repeat the company name** for each role at the same company. This prevents parsers from merging or losing roles.
- **Hyphen-bullets only**: `- Bullet text here.` Not `• `, not `* `, not `–`.
- Bullets end with periods.
- Don't bold anything — bold is invisible in .txt.

## Education

Plain format, one degree per line:

```
University Name -- Degree Name (Sep 2020 - Apr 2023)
```

Or simpler:

```
Master of Applied Data Science, University of Michigan, 2023
MBA, New York Institute of Technology, 2004
B.S. Computer Engineering, University of Florida, 1998
```

Either works; pick one style and stay consistent within the file.

## Things to AVOID in the .txt

- `&` in section headers or category labels — replace with `and`
- Em-dashes (`—`) and en-dashes (`–`) — use hyphen-hyphen (`--`) or just hyphen (`-`)
- Smart quotes (`"` `"` `'` `'`) — use straight quotes (`"` `'`)
- Bullet characters (`•` `●` `▪` `◦` `▸`) — use `-`
- Multi-column layouts — never
- Tables (even ASCII-art ones) — never
- Decorative dividers (`===`, `---`, `***`) — section headers in caps are enough
- Hyperlinks in markdown syntax
- Emoji of any kind
- Tabs for alignment
- Headers/footers (which aren't really a .txt concept anyway, but don't simulate them)

## Final check before saving

Run through this checklist mentally:

1. Open the .txt file and verify nothing renders as a `?` or weird box (no non-ASCII)
2. Sections appear in standard order with standard headers
3. Each role has company / location / title / dates / bullets in that order
4. Hyphen-bullets only
5. Two pages worth of content, but length isn't constrained the way it is in the .docx (ATS doesn't care about pages)
6. Contact line uses pipes, not bullets or middots
