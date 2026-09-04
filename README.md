<div align="center">

# Job Fit

### Stop guessing whether a role is worth your time.

Turn **one job description + one resume** into an evidence-backed application decision.

**Deep role research · Dual-layer fit scoring · Honest funnel outlook · Actionable strategy**

[![Codex Skill](https://img.shields.io/badge/Codex-Skill-111827?logo=openai&logoColor=white)](SKILL.md)
![Evidence First](https://img.shields.io/badge/Research-Evidence--first-2563EB)
![No Fake Probabilities](https://img.shields.io/badge/Offer%20odds-No%20fake%20probabilities-16A34A)
![Public Sources](https://img.shields.io/badge/Sources-Public%20web-7C3AED)

[English](#why-job-fit) · [中文简介](#中文简介)

</div>

---

## Why Job Fit

Keyword overlap is not a hiring decision. An unexplained “87% match” is not one either.

**Job Fit** is a Codex skill for people who want to understand a role before spending hours tailoring a resume, chasing a referral, or preparing for interviews. It researches the job, company, likely team, hiring bar, day-to-day work, risks, and career upside—then maps that evidence against the candidate's actual resume.

The result is not just “you match.” It answers:

- What does this role really appear to be hiring for?
- Which requirements are hard gates, preferences, or hidden success signals?
- Is the candidate capable of the work—and does the current resume make that visible?
- How competitive is the application at each funnel milestone?
- What is the likely bar in screening and interviews?
- What might the first 90 days and first six months look like?
- Is the team a strong place to learn, own work, and build career capital?
- Is this role worth applying to, and what should happen next?

## What makes it different

| Feature | What Job Fit does |
|---|---|
| **Evidence before confidence** | Separates JD-stated facts, externally verified facts, reasoned inference, and unknowns. |
| **Two fit layers** | Scores **candidate capability** and **resume signal strength** separately, exposing when a strong candidate is undersold by the document. |
| **Hard gates stay hard** | Work authorization, location, graduation window, clearance, and other mandatory constraints cannot be averaged away by a high technical score. |
| **No fake offer math** | Uses qualitative funnel bands instead of pretending an LLM can know that an applicant has a precise 37% offer probability. |
| **Role reality, not JD paraphrase** | Reconstructs likely workstreams, collaborators, success measures, and organizational context; offers team scenarios only when evidence supports multiple placements. |
| **Decision-grade research** | Verifies whether the role is still open, handles dead links, resolves source conflicts, and cites current claims. |
| **Action without overreach** | Recommends evidence ordering, preparation priorities, referral target profiles, and reverse-interview questions—without fabricating experience or auto-applying. |
| **Privacy-aware by design** | Does not search candidates by name, harvest private contacts, or use protected traits in opportunity judgments. |

## What the report includes

The default is a deep report. Ask for a brief application decision to receive the recommendation, hard gates, decisive evidence and gaps, material unknowns, and one next action. Both formats use the same evidence standards; brief mode focuses research on facts that could change the decision.

1. **Decision snapshot** — priority apply, worth applying, conditional stretch, low priority, or hard-gate blocked; confirmed closed roles receive a historical-analysis disposition, separate from candidate eligibility.
2. **Organized role profile** — responsibilities, mandatory and preferred requirements, hidden success signals, ambiguity, and contradictions.
3. **Hard-gate audit** — met, unmet, unknown, or possibly waivable.
4. **Capability fit** — role-adaptive 0–5 dimensions with an evidence-backed 0–100 interval.
5. **Resume-signal fit** — what recruiters and parsing systems can actually observe in the supplied document.
6. **Application funnel** — screening, core-interview, and offer outlook for standard application and effective-referral scenarios.
7. **Hiring bar** — published floor, likely competitive profile, and interview proof.
8. **Work projection** — likely workstreams, first 90 days, six-month deliverables, and success measures.
9. **Team and outlook** — opportunity, risk, mobility, stability, and 1–3 year career value.
10. **Compensation and work conditions** — only when traceable, location- and level-relevant evidence exists.
11. **Interview capability map** — likely stages, preparation priorities, and failure modes.
12. **Application strategy** — resume evidence order, referral approach, better-fit alternatives, and reverse-diligence questions.

## Example decision snapshot

> Illustrative format only—the values below are not a real candidate assessment.

```text
Recommendation: Conditional stretch

Capability fit:    65–75 / 100
Resume-signal fit: 50–60 / 100

Resume screening: Standard application — Low
                  Effective referral  — Insufficient evidence

Main upside:  Direct domain alignment and unusually relevant project evidence
Main risk:    A mandatory location constraint remains unresolved
Next action:  Verify the gate before investing in application preparation
```

Every consequential judgment carries evidence and confidence. Unknown information stays unknown; it is not silently converted into a zero.

## Install

Clone the repository into your personal Codex skills directory.

### macOS / Linux

```bash
git clone https://github.com/kianbqh/job-fit-skill.git "$HOME/.codex/skills/job-fit"
```

### Windows PowerShell

```powershell
$codexRoot = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME ".codex" }
git clone https://github.com/kianbqh/job-fit-skill.git (Join-Path $codexRoot "skills\job-fit")
```

If your Codex installation uses a custom `CODEX_HOME`, install the repository under its `skills/job-fit` directory.

## Use

Attach a resume and provide either a public job URL or pasted JD:

```text
Use $job-fit to research this role and assess it against my attached resume:
https://company.example/careers/role
```

Or ask naturally:

```text
Please deeply research this technical role, compare it with my resume,
estimate the hiring bar and application outlook, and tell me whether it is worth applying.
```

Required inputs:

- exactly one job description or public posting URL;
- one current resume in PDF, DOCX, Markdown, or plain text.

Optional context such as work authorization, location constraints, graduation date, availability, and career goals improves the decision. Job Fit asks at most three high-impact clarification questions before proceeding.

For a brief answer:

```text
Use $job-fit to briefly assess whether this role is worth applying to.
Focus on hard gates, the strongest evidence and gaps, and what I should do next.
[Job description + resume]
```

## Research and scoring principles

Job Fit prefers sources in this order:

1. official job and company sources;
2. official team, product, engineering, research, repository, publication, regulatory, and investor sources;
3. credible reporting and specialist industry sources;
4. relevant public professional profiles;
5. compensation databases, employee reviews, forums, and interview anecdotes as lower-confidence evidence.

Current facts are cited at the point of use. Anonymous anecdotes never become proof of culture, workload, interview process, or hiring bar on their own.

Fit dimensions use a 0–5 evidence scale with separate weights for each fit layer. The [rubric](references/assessment-rubric.md#dimension-scale-and-aggregate) defines a reproducible aggregate using all weights, with unknown dimensions contributing their full possible range. Bounds round outward to multiples of five. For example, 80% known weight scored at 4/5 produces raw bounds of 64–84, displayed as 60–85. Each layer reports its own evidence coverage and withholds the aggregate when more than 25% of its weight is unknown. These are heuristic fit bounds, not statistical confidence intervals.

Application outlook uses five qualitative bands:

- Very low
- Low
- Medium
- Medium-high
- High

Unsupported stages are marked **insufficient evidence**, outside the ordered bands; evidence confidence is reported separately. These are cumulative milestones from the initial application—not statistical probabilities or guarantees. Within either channel, the assessed outlook cannot increase from screening to core interview to offer.

## Safety and boundaries

Job Fit:

- uses public sources and does not bypass access controls;
- limits candidate research to user-supplied materials and links contained in them;
- does not reproduce irrelevant contact details or sensitive identifiers;
- does not use protected traits in fit or opportunity judgments;
- does not fabricate internal headcount, reporting lines, conversion rates, compensation, or interview outcomes;
- does not rewrite the full resume, contact employees, or submit applications unless the user starts a separate explicit task.

If live research is unavailable, the skill clearly labels the result as a limited JD-and-resume analysis.

## Repository structure

```text
job-fit/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── evals/
│   └── cases.json
└── references/
    ├── research-method.md
    ├── assessment-rubric.md
    └── report-template.md
```

- [`SKILL.md`](SKILL.md) defines activation, inputs, workflow, safety boundaries, and failure handling.
- [`research-method.md`](references/research-method.md) defines source quality, freshness, reconstruction, and citation rules.
- [`assessment-rubric.md`](references/assessment-rubric.md) defines gates, dual-layer fit, funnel bands, hiring bar, and decision labels.
- [`report-template.md`](references/report-template.md) defines the decision snapshot and deep-report structure.
- [`cases.json`](evals/cases.json) contains fictional offline cases for checking scoring boundaries, missing evidence, hard gates, closed roles, and brief output.

## Behavioral evaluation

For each case in `evals/cases.json`, give an independent evaluator the skill and only the case's `input`. Keep `expected` hidden until reviewing the response, then check its semantic invariants rather than exact wording or headings. Use no real candidate data, live applications, or external messages. These cases test offline reasoning; they do not validate live retrieval or real hiring outcomes.

## 中文简介

**Job Fit** 是一个面向技术与研究岗位的 Codex Skill。输入一份 JD 或公开岗位链接，再附上一份简历，它会完成岗位尽调、候选人匹配、招聘门槛、投递机会、入职工作、团队机会、职业前景、薪酬条件和面试准备分析。

它最核心的特点是：

- 把**候选人真实能力**与**当前简历呈现效果**分开评分；
- 把硬门槛单列，不允许技术高分掩盖工签、地点或毕业时间问题；
- 严格区分岗位原文、外部核验事实、合理推断和未知信息；
- 不输出看似精确、实际无统计依据的 offer 概率；
- 用明确公式计算匹配区间，未知权重超过 25% 时暂不汇总；投递机会与证据置信度分开表达；
- 不只复述 JD，而是推演真实工作流、前 90 天、半年交付和团队风险；
- 最终给出明确的投递结论、简历证据排序、面试优先级和反向尽调问题。

调用示例：

```text
请用 $job-fit 深度分析这个岗位，并结合我上传的简历，
评估匹配度、岗位 bar、投递机会、入职后工作和团队前景：
[岗位链接]
```

只想快速判断是否值得投递时，可要求“简短评估，重点看硬门槛、关键匹配证据、缺口和下一步”。简版保留相同的证据标准，不展开全部深度章节。

## Contributing

Issues and pull requests are welcome—especially real-world examples where evidence handling, uncertainty, or role-specific scoring can be improved without adding fake precision.

---

<div align="center">

**One role. One resume. A decision you can audit.**

</div>
