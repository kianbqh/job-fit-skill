# Job Fit

**Decide whether a technical or research role is worth applying to—with the evidence behind the decision.**

Job Fit is a Codex skill that researches one job posting and compares it with one resume. It separates what you can do from what your resume demonstrates, checks mandatory constraints, and turns the findings into an application and preparation plan.

[中文使用说明](#中文使用说明) · [Skill definition](SKILL.md) · [Assessment rubric](references/assessment-rubric.md)

![Fictional 2027 internship. The role requires January 1 through June 30. The candidate can start on July 1, after the entire required period.](docs/showcase/internship-window.png)

Would you spend a weekend tailoring this application? The candidate has a year of PyTorch experiments and has reproduced two papers. The role requires the full six months shown above. July 1 is the earliest the candidate can start.

<details>
<summary><strong>Read the decision</strong></summary>

**From an offline run of the skill with fictional inputs**

> Skip this opening. The employer requires full-time availability from January 1 through June 30, 2027, and has confirmed those dates are fixed. For research roles starting July 1 or later, highlight your year of PyTorch research and the two papers you reproduced.

This fictional example uses the repository's `confirmed_nonwaivable_gate` case. You can try the [original case and its expected behavior](evals/cases.json), or use the prompt below with your own materials.

</details>

## Start with a real decision

Use Job Fit before tailoring a resume, asking for a referral, or spending a weekend on interview preparation. It is especially useful when the title sounds relevant but the actual team, hiring bar, or scope is unclear.

Provide **one public job URL or pasted JD**, plus **one current resume** in PDF, DOCX, Markdown, or plain text. Location constraints, work authorization, graduation timing, availability, and career goals are useful optional context. The skill asks up to three questions when missing information could change the decision.

For a short answer, attach your resume and send:

```text
Use $job-fit to briefly assess whether this role is worth applying to:
[paste job URL or JD]

Use my attached resume. Give me the recommendation, decisive evidence,
hard gates, material unknowns, and one next action.
```

For the full report:

```text
Use $job-fit to research this role against my attached resume:
[paste job URL or JD]

Assess capability fit and resume-signal fit separately. Explain the hiring
bar, likely work, team opportunities and risks, application outlook,
and preparation priorities. My main career goal is [your goal].
```

The default is a deep report. A brief request focuses research on facts that could change the application decision.

## What comes back

The report opens with a recommendation: **Priority apply**, **Worth applying**, **Conditional stretch**, **Low priority**, or **Hard gate blocked**. A confirmed closed posting is labeled **Closed — historical analysis only**.

| Question | Report output |
|---|---|
| Can I realistically apply? | Posting status and a gate-by-gate check of mandatory constraints. |
| Can I do the work? | Capability assessment tied to projects, results, experience, and role requirements. |
| Does my resume show it? | A separate resume-signal assessment and advice on which evidence to foreground or substantiate. |
| What is the hiring bar? | Published requirements, an inferred competitive profile, and likely interview proof. |
| What would I join? | Evidence-supported workstreams, first-90-day expectations, team risks, and longer-term career value. |
| What should I do next? | Application priority, preparation focus, referral approach, and questions for the recruiter or team. |

A short decision might look like this:

> **Illustrative example; fictional input, not a hiring assessment.** The supplied JD requires Python, Git, and a relevant degree. The resume shows all three through a degree and a tested CLI project; project scale and posting status are unknown.

```text
Recommendation: Worth applying, subject to confirming the role is open.
Strongest evidence: A Python CLI project with tests directly supports the work.
Main gap: The resume does not establish production scale or team delivery.
Hard gates: The stated degree requirement is met; additional gates are unknown.
Next action: Check the official posting before tailoring the application.
```

The deep report adds weights and evidence coverage for both fit layers, standard-application and effective-referral funnel scenarios, and sources beside consequential claims. Unsupported team, compensation, or interview details remain explicit unknowns.

## Install once, use with your own materials

You need Codex with local skill support. Live role research also needs an available web-search tool; without it, Job Fit produces a labeled JD-and-resume analysis. This repository contains instructions and evaluation cases, with no application server or package installation step.

Ask Codex to install the complete repository:

```text
$skill-installer Install the skill from https://github.com/kianbqh/job-fit-skill
```

Or, with Git installed, run this from the project where you want the skill available:

```sh
git clone https://github.com/kianbqh/job-fit-skill .agents/skills/job-fit
```

Keep `references/` alongside `SKILL.md`. If you use a custom personal skills directory, clone the complete repository there instead. After installation, select **Job Fit** in the skills picker or invoke `$job-fit`; restart Codex if it has not discovered the skill yet. See the [Codex skills guide](https://learn.chatgpt.com/docs/build-skills) for discovery and installation details.

## How the judgment is built

**Research before scoring.** The skill checks the official posting first, then relevant company, team, product, engineering, and research sources. It distinguishes JD statements, verified facts, inferences, and unknowns. Reviews and interview anecdotes are supporting leads with lower confidence.

**Two independent fit layers.** Capability fit uses role-adaptive weights; resume-signal fit uses a fixed document-evidence rubric. They are reported separately. Mandatory constraints also stay separate, so technical strengths do not cancel an unmet hard gate.

**Missing evidence widens the range.** Each layer uses the full set of weights, summing to 100. Known dimensions have 0–5 bounds; an unknown dimension contributes its full possible range rather than a zero score. Displayed bounds round outward to multiples of five. For example, 80% known weight scored at 4/5 gives raw bounds of 64–84 and displayed bounds of 60–85. If **more than 25%** of a layer's weight is unknown, its aggregate is withheld; exactly 25% remains eligible. These are heuristic fit bounds, not statistical confidence intervals. See the [formula and worked example](references/assessment-rubric.md#dimension-scale-and-aggregate).

**Application outlook is qualitative.** The ordered bands are Very low, Low, Medium, Medium-high, and High. **Insufficient evidence** is a separate unassessed state; confidence is reported separately. Screening, core interview, and offer are cumulative milestones from the initial application, so assessable outlooks must follow `screening ≥ core interview ≥ offer` within each channel. They are not numerical hiring probabilities.

Candidate evidence comes from the materials you supply and their links. The workflow gives analysis and preparation advice; contacting people, submitting applications, or writing a replacement resume are separate tasks. Reports are returned in the conversation, with local files created only when requested.

## Inspect or improve the skill

| File | Responsibility |
|---|---|
| [SKILL.md](SKILL.md) | Inputs, workflow, output depth, and handling missing or conflicting evidence. |
| [research-method.md](references/research-method.md) | Source quality, posting reconstruction, freshness, and citation rules. |
| [assessment-rubric.md](references/assessment-rubric.md) | Hard gates, the two fit layers, score bounds, funnel stages, and decision labels. |
| [report-template.md](references/report-template.md) | Brief and deep report formats. |
| [cases.json](evals/cases.json) | Eight fictional offline cases for scoring, evidence gaps, gates, funnel consistency, closed roles, and brief output. |

To evaluate a change, give a fresh evaluator the skill and a case's `input`, withholding `expected` until review. Check the response against the semantic requirements rather than exact wording. The cases exercise offline reasoning; they do not measure live retrieval quality or real hiring outcomes.

Issues and pull requests are welcome for reproducible evidence-handling or role-assessment problems. Use fictional or anonymized materials when sharing a case.

## 中文使用说明

**Job Fit 帮你决定一个技术或研究岗位值不值得投，以及下一步应把时间花在哪里。** 输入一个公开岗位链接或 JD，再附上一份简历，就能获得岗位研究、匹配判断与准备建议。适合投递前尽调、判断跨方向机会，以及检查「自己有相关能力，但简历是否表达清楚」。

安装时，在 Codex 中发送：

```text
$skill-installer 请从 https://github.com/kianbqh/job-fit-skill 安装这个 skill
```

也可以在希望启用它的项目根目录运行上方的 `git clone` 命令，完整保留 `SKILL.md` 与 `references/`。安装后显式调用 `$job-fit`，并附上材料：

```text
请用 $job-fit 简短判断这个岗位是否值得投递，结合我附上的简历，
给出结论、硬门槛、关键匹配证据、最大未知和一个下一步：
[粘贴岗位链接或 JD]
```

```text
请用 $job-fit 深度研究这个岗位，并结合我附上的简历，
分别评估真实能力匹配与简历呈现效果，分析岗位 bar、实际工作、
团队机会与风险、投递前景，并按优先级列出准备建议。
我的职业目标是：[填写目标]
岗位：[粘贴链接或 JD]
```

简版直接给出投递判断；默认深版还会展开需求与证据对应表、两层匹配区间、标准投递与有效内推情景、前 90 天工作推演和反向尽调问题。报告使用你的语言。

两层匹配分别报告证据覆盖率，未知权重**超过 25%** 时暂不汇总；投递机会采用定性档位，证据不足就保留未知，不换算成 offer 概率。已关闭岗位只做历史分析。可联网时核实当前事实并给出来源；不能联网时明确限定为 JD 与简历分析。
