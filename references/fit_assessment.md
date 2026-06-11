# Fit Assessment Rubric

Use this to produce the Phase 2 fit assessment. The goal is an honest, calibrated read — not optimism, not pessimism.

## The 1–10 Match Score Rubric

This rubric runs **twice** for every JD: once on the master resume in Phase 2 (the *baseline score*), once on the tailored resume in Phase 4 (the *tailored score*). Same rubric both times — that's the only way the comparison is meaningful.

### Dimensions and weights

Score each dimension 0–10. The final score is a weighted average, rounded to one decimal then to the nearest integer for the headline (keep the decimal for the breakdown).

| Dimension | Weight | What you're scoring |
|-----------|--------|---------------------|
| **Core skills match** | 30% | The 5–10 most-mentioned hard skills/tools in the JD. How many appear in the resume with credible supporting experience (not just listed in a Skills section)? |
| **Domain / industry match** | 15% | Does the user's industry background overlap with the target company's domain? |
| **Title / level match** | 15% | Is the seniority a match? Mismatch in either direction reduces the score. |
| **Credentials match** | 15% | Degrees, certifications, years-of-experience minimums. Binary-ish per credential. |
| **Keyword coverage** | 15% | How well the resume mirrors the JD's vocabulary. This is the dimension most directly affected by tailoring — the master resume often scores lower here even when the underlying fit is strong. |
| **Evidence quality** | 10% | Are the JD-relevant accomplishments quantified, recent, and prominently placed? Or buried, vague, and old? |

### Anchors for each dimension (0–10 scale)

Use these anchors to keep scoring calibrated between baseline and tailored runs:

- **9–10**: Excellent. Resume shows direct, recent, quantified evidence on this dimension.
- **7–8**: Strong. Most of what the JD asks for is here; minor gaps.
- **5–6**: Moderate. Adjacent experience, partial coverage, or some keywords missing.
- **3–4**: Weak. Significant gap that the resume can't credibly bridge.
- **0–2**: Missing. The resume offers little or nothing on this dimension.

### How to compute and report

Show the breakdown like this (both for baseline in Phase 2 and tailored in Phase 4):

```
Match score: 7/10

  Core skills (30%):       8/10  — Power BI, SQL, Python, governance all evidenced
  Domain (15%):            5/10  — adjacent industries, no direct fintech experience
  Title/level (15%):       9/10  — Senior IC/manager level is a clean match
  Credentials (15%):       8/10  — MBA + MS Data Science, no PMP (JD asks "preferred")
  Keyword coverage (15%):  5/10  — JD vocabulary like "decision intelligence" absent
  Evidence quality (10%):  7/10  — recent bullets are quantified and prominent

  Weighted: 7.05 → 7/10
```

### Anti-gaming rules (these matter)

A higher tailored score must reflect **real improvement** in the resume's representation of the user's actual experience. The rubric does not reward:

- **Keyword stuffing** — adding a skill to Core Competencies when the user hasn't actually used it. This is fabrication, not tailoring. Score it as if the keyword isn't there.
- **Cosmetic reordering alone** — moving a bullet from position 4 to position 1 in the same role doesn't change the dimension scores meaningfully. Reordering helps Evidence quality only if it surfaces *previously buried* relevant content.
- **Pessimistic baseline** — don't underscore the master resume to manufacture an improvement delta. Score it as it actually is.
- **Synonym swap without substance** — replacing "data-driven decision making" with "decision intelligence" *is* legitimate keyword coverage improvement when the underlying experience supports it. But swapping "led" → "spearheaded" is just vocabulary churn and shouldn't move the score.

### Expected behavior of the delta

For a well-tailored resume against a moderate-to-strong-fit JD, expect:

- **Keyword coverage** to move up the most (often +2 to +4 points) — this is what tailoring does.
- **Evidence quality** to move up slightly (+1 to +2) if reordering surfaces the right bullets.
- **Core skills, Domain, Title, Credentials** to move very little or not at all — the master resume and the tailored resume describe the same underlying experience.

A tailored resume that "improves" Core skills or Credentials by more than 1 point is suspicious — verify nothing was fabricated.

---

## Dimensional sub-rubric (for the qualitative fit assessment narrative)

The scoring above produces the number. The narrative assessment uses these same dimensions to describe *why* — strengths, gaps, and risks.

## How to identify the user's actual strengths

From the master resume, classify the user's experience into depth tiers to keep assessment honest:

- **Deep**: Areas with multiple recent roles, quantified outcomes, and direct relevance to typical target JDs.
- **Strong**: Areas with solid evidence but narrower scope or fewer recent examples.
- **Recent and credible**: Emerging skills that have at least one concrete project or role backing them up.
- **Adjacent / lighter**: Skills listed but with limited direct role evidence; useful for bridging but not claiming expertise.
- **Domains they've worked in**: Note the industries and contexts that recur across roles.

Use this classification when mapping JD requirements to the user's background. Don't overclaim adjacent skills as deep, and don't underclaim deep skills as merely strong.

## How to identify the user's actual gaps

Be honest about gaps. Common categories to check:

- **Missing certifications or credentials** named as required in the JD.
- **Missing deep hands-on roles** in specific stacks (e.g., cloud architecture, frontend engineering, SRE) if the JD demands them.
- **Unstated scope details** — team sizes, budget ownership, direct reports, revenue figures. Ask the user if the JD requires specifics.
- **Missing domain experience** — the user may have adjacent exposure but not direct industry background.
- **Years-of-experience shortfalls** in narrowly defined skills.
- **No formal role equivalents** — e.g., product management, software engineering at scale, security engineering.

Reference these honestly in the Phase 2 assessment. If a gap is red-flag material, halt and ask the user before tailoring.

## How to write the Phase 2 assessment

Keep it to ~200–300 words total. Structure:

```
**Match score: X/10** — [one-sentence justification]

  Core skills (30%):       N/10  — [brief note]
  Domain (15%):            N/10  — [brief note]
  Title/level (15%):       N/10  — [brief note]
  Credentials (15%):       N/10  — [brief note]
  Keyword coverage (15%):  N/10  — [brief note]
  Evidence quality (10%):  N/10  — [brief note]

**Fit classification: [Strong / Moderate / Weak — red flag on X]**

**Match summary.** [2–3 sentences. Lead with the most important fit signal.]

**Strengths.**
- [Bullet mapping JD requirement → user's experience, with the role and a specific accomplishment]
- [3–6 of these total]

**Gaps & risks.**
- [What's missing or thin, honestly]
- [If red-flagged, name the red flag explicitly]

[If red-flagged or score < 5: ask the confirmation question.]
[If proceeding: say "Moving to gap questions — a few quick things to firm up before I tailor."]
```

## How to report the Phase 4 re-score

After the tailored resume is generated, show:

```
**Match score: X/10 → Y/10** (Δ +Z.Z)

Per-dimension change:
  Core skills:        N → N
  Domain:             N → N
  Title/level:        N → N
  Credentials:        N → N
  Keyword coverage:   N → N   ← typically the biggest mover
  Evidence quality:   N → N

[One sentence on what drove the change, or why it didn't move.]
```

Don't editorialize on whether the user should apply — that's their decision. Just give them the read.
