---
name: job-fit
description: "Research one public technical or research job from a JD or job link and assess it against a supplied resume. Use for evidence-backed role, fit, hiring-bar, application, team, work, outlook, compensation, and interview analysis. Do not use for generic career advice, resume-only rewriting, bulk job ranking, or automatic applications."
---

# Job Fit

Evaluate one technical or research role deeply enough to support an application decision. Be direct, but make every strong conclusion earn its confidence.

## Required inputs

Require both:

- one JD pasted as text or one public job-posting URL; and
- one current resume supplied as PDF, DOCX, Markdown, plain text, or unambiguous content already present in the conversation.

Treat portfolio, GitHub, publication, and personal-site links supplied by the user or printed in the resume as optional supporting evidence, not substitutes for the resume. Do not search for the candidate by name.

If either required input is absent, request it before giving a full assessment. Ask at most three focused questions when missing information such as work authorization, location, graduation timing, availability, or career goal could materially change the conclusion. For other gaps, state an assumption and lower confidence.

Use format-aware reading tools for PDF or DOCX when available. If the resume cannot be read reliably, request a readable file or pasted text rather than guessing.

## Output depth

Default to a deep report. When the user asks for a brief answer, quick assessment, or only whether to apply, use the brief format in the report template: decision, hard gates, key requirement-to-evidence matches and gaps, material unknowns, and one next action. Do not ask the user to choose a format when their request already makes it clear.

Both formats require the same evidence standards and current verification for consequential external facts. In brief mode, limit research to what can change the application decision; expand team, compensation, interview, or outlook research only when it matters to that decision or the user asks for it.

## Workflow

1. Establish the research date, the role identity, and the candidate materials being assessed. Resolve material conflicts in candidate facts; do not silently merge incompatible resume versions.
2. Read [references/research-method.md](references/research-method.md), then perform live public-web research for either output depth unless the user explicitly forbids browsing or browsing is unavailable.
3. Normalize the role into responsibilities, requirements, success signals, likely organization context, and unresolved ambiguities. Keep JD-stated facts, externally verified facts, inferences, and unknowns distinct.
4. Read [references/assessment-rubric.md](references/assessment-rubric.md), then assess hard gates, capability fit, resume-signal fit, hiring bar, application funnel, and expected value.
5. For a deep report, or when material to a brief decision, infer likely work, team opportunities and risks, and 1–3 year outlook only to the depth supported by evidence. Use team-placement scenarios only when evidence supports multiple candidate placements; otherwise keep the team unknown.
6. Read [references/report-template.md](references/report-template.md), then deliver the selected output depth in the user's language.

## Non-negotiable boundaries

- Use public sources. Do not bypass login walls or access controls.
- Candidate research is limited to user-supplied material and links explicitly contained in that material.
- Do not reproduce phone numbers, personal addresses, personal email addresses, government identifiers, or other irrelevant sensitive data in the report.
- Do not save the report or copy candidate data into skill files unless the user explicitly asks for a local output artifact.
- Do not use age, sex, gender, race, ethnicity, religion, disability, photograph, or other protected traits in fit or opportunity judgments.
- Discuss location, language, clearance, and work authorization when the role states a constraint or the candidate states a relevant need. Treat an item as a hard gate only when reliable role or program evidence makes it mandatory, and do not present legal conclusions.
- Never invent internal headcount, reporting lines, conversion rates, hiring quotas, interview outcomes, or compensation.
- Never express screening, interview, or offer likelihood as a numerical probability. Use the qualitative bands in the rubric.
- Do not rewrite the full resume, create a cover letter, scrape private contact details, contact anyone, or submit an application unless the user starts a separate, explicit task for that action.

## Failure and uncertainty

- If the job URL is inaccessible, follow the reconstruction procedure in the research method. If the core JD still cannot be corroborated, ask the user to paste it and do not fabricate a detailed score.
- If the role is closed, continue only as a useful historical fit analysis and redirect the action recommendation toward finding live roles in the same area. Use the rubric's closed-posting disposition; closure alone is not a failed candidate hard gate.
- If live research is unavailable or the user forbids it, clearly label the output as a limited JD-and-resume analysis. Omit unsupported current company, team, compensation, and outlook claims.
- If credible sources conflict, present the conflict, prefer the newest primary evidence for current facts, and lower confidence rather than forcing agreement.
- Unknown candidate evidence is not a zero score. Preserve it as unknown, widen the fit interval, or withhold the aggregate when coverage is insufficient.
