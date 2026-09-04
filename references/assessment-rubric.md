# Assessment Rubric

Read this reference after normalizing the JD and candidate evidence.

## Candidate evidence

Classify candidate claims as:

- **Explicit:** directly stated in the resume or by the user.
- **Linked and verified:** confirmed in a user-supplied or resume-linked artifact.
- **Reasonable inference:** supported by a described project or outcome but not directly stated.
- **Unknown:** missing or too ambiguous to assess.

Reasonable inference may improve a soft-fit range but cannot satisfy a hard gate. When user statements and resume text conflict materially, ask if it is one of the three highest-impact questions; otherwise show the conflict as unknown.

## Hard gates

Evaluate each explicit gate as **met**, **unmet**, **unknown**, or **possibly waivable**. Typical gates include work authorization, location or onsite schedule, clearance, degree or graduation window, required experience, language, and start-date availability.

Treat a condition as a hard gate only when the JD, applicable hiring program, or reliable official source makes it mandatory. Do not turn a preference into a gate.

An explicit, non-waivable unmet candidate gate makes the final recommendation **hard gate blocked**, unless the posting is already closed as handled by the decision rule. Still report capability and resume-signal fit. Use **possibly waivable** only when there is evidence of an alternative path; optimism alone is not evidence. A closed posting describes role availability, not candidate eligibility.

## Two fit layers

Score capability fit and resume-signal fit separately. Never average them into a single number.

### Capability fit

Use these dimensions and choose weights that sum to 100:

- Core technical, research, or functional capability: 25–35
- Project, research, delivery, and outcome evidence: 15–25
- Domain or product alignment: 10–20
- Seniority, scope, ownership, and decision quality: 10–20
- Education, publications, and credentials: 0–20
- Collaboration, communication, and required language: 5–15
- Motivation and career-trajectory coherence: 5–10

Adapt within those ranges:

- Research roles emphasize research depth, publications, novelty, and education when the JD does.
- ML or research-engineering roles emphasize model or system depth plus reproducible delivery.
- Software, data, and infrastructure roles emphasize engineering fundamentals, reliability, scale, and ownership.
- Technical-product roles emphasize domain judgment, impact, cross-functional execution, and sufficient technical depth.

Show the selected weights so the assessment remains auditable.

### Resume-signal fit

Use fixed weights:

- Visibility of mandatory and preferred requirements: 30
- Specificity and credibility of evidence: 25
- Outcomes, scale, and metrics: 20
- Positioning for the target role: 15
- Parsing and keyword clarity: 10

This layer estimates what a recruiter or typical parsing system can observe from the supplied document. It is not a claim about any particular ATS vendor.

If the user supplies only a paraphrased resume summary or extracted text, do not score visual hierarchy, layout, or actual parser behavior. Mark the affected parsing evidence unknown, lower confidence, and say that the original document is required for that judgment.

## Dimension scale and aggregate

Use a 0–5 scale:

- 0: direct contrary evidence or demonstrated absence of the required capability
- 1: minimal relevance
- 2: partial evidence with material gaps
- 3: credible evidence at the expected level
- 4: strong evidence above the basic bar
- 5: exceptional, unusually direct evidence for this role

Missing evidence is **unknown**, not 0.

For each scored dimension, give a lower and upper bound when evidence quality warrants a range. Keep explicit, direct evidence narrow. A bound relying on inference must be visibly wider and name the inference.

Calculate each fit layer separately using its full set of weights, which must sum to 100. Do not renormalize the known dimensions. Let `K` be the scored dimensions, `w_i` their weights, and `[l_i, u_i]` their 0–5 score bounds; a point score uses the same lower and upper bound. Let `W_unknown` be the sum of unscored weights.

```text
evidence_coverage = 100 - W_unknown
raw_lower = sum(w_i * l_i / 5 for i in K)
raw_upper = sum(w_i * u_i / 5 for i in K) + W_unknown
display_lower = 5 * floor(raw_lower / 5)
display_upper = 5 * ceil(raw_upper / 5)
```

An unknown dimension contributes the full possible interval `[0, w_i]`, not a zero score. Round outward as above to preserve the raw interval. Always show evidence coverage for each fit layer. If `W_unknown > 25`, withhold that layer's aggregate and report **insufficient evidence** plus the missing inputs; exactly 25 is still eligible for an interval.

For example, known weight 80 with every known dimension at 4/5 yields raw bounds `[64, 84]`, displayed as `[60, 85]`, with 80% evidence coverage. These are heuristic fit bounds, not statistical confidence intervals, hiring probabilities, or a calibrated measure of ability. The 25% cutoff is a reporting convention.

Every score must point to a resume fact, user-supplied evidence, or a clearly marked inference.

## Application funnel

Assess these stages separately:

1. Resume screening: likelihood that the application reaches a substantive recruiter or hiring-team conversation.
2. Core interview: likelihood, measured from initial application, that the candidate reaches the main technical or role-specific loop.
3. Offer: likelihood, measured from initial application, that the process ends in an offer.

For each stage, compare **standard application** and **effective referral** scenarios. Use only these qualitative bands, translated into the user's language:

- Very low
- Low
- Medium
- Medium-high
- High

When the evidence cannot support a meaningful band, report **insufficient evidence** instead of assigning a middle band. This is an unassessed state outside the ordered scale. Report confidence separately; uncertainty about the evidence is not a level of opportunity.

These are cumulative milestone outlooks from application, not conditional pass rates after entering a stage. Within each channel, assessable bands must respect `resume screening >= core interview >= offer`, including comparisons across an unassessed stage. If judgments conflict, revisit their evidence rather than inventing a band to complete the sequence. Explain conditional interview risks in prose rather than adding a second score.

Explain the leading positive factors, blockers, and unknown variables. Do not attach numerical probabilities. Treat **high** offer likelihood as rare because interview performance and applicant-pool strength are normally unknown. A referral may improve access or screening visibility; do not presume that it lowers interview or offer standards, and do not claim a benefit magnitude without evidence.

## Hiring bar

Separate:

- **Published floor:** what the JD explicitly requires.
- **Competitive profile:** the evidence a plausible strong candidate is likely to show.
- **Interview proof:** the depth or performance the process is likely to test.

Base the competitive profile and interview proof on cited company, team, role-family, or repeated interview evidence. Mark them as inference with confidence; never present them as internal hiring policy.

## Decision rule

Use an expected-value matrix with:

- capability fit and resume-signal fit;
- funnel outlook;
- hard gates;
- career upside and transferable skill value;
- team, company, and role risk;
- application and preparation cost.

For a confirmed closed posting, return **Closed — historical analysis only** as the disposition instead of a current application recommendation. Assess candidate gates and historical fit separately; closure alone must not produce **hard gate blocked**. The next action may be preparation or finding live roles, without inventing open alternatives.

Otherwise return exactly one decision label, translated as needed:

- **Priority apply:** strong expected value, no known hard gate, and time-sensitive action is justified.
- **Worth applying:** positive expected value with manageable gaps.
- **Conditional stretch:** meaningful upside justifies applying despite material gaps or uncertainty.
- **Low priority:** expected value is weak relative to the required effort or plausible alternatives.
- **Hard gate blocked:** a confirmed non-waivable gate prevents a credible application path.

The label is a decision aid, not a guarantee.

## Action boundaries

Resume advice should map evidence: what to foreground, substantiate, compress, or verify. Do not write a replacement resume in this workflow and never add an unverified claim.

Referral advice should describe target employee profiles and credible shared-context angles. Do not search private contact details, assemble personal dossiers, contact people, or send messages.

Protected traits never enter fit, funnel, or expected-value judgments.
