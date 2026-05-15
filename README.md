# Interview Prep Skill

An interview-preparation skill for Codex / Claude Code.

This skill turns a candidate's resume, job description, company context, interview stage, and remaining prep time into a focused interview prep pack instead of generic advice.

`SKILL.md` is the runtime entrypoint for the skill. This `README.md` is for humans browsing the repository on GitHub.

## What It Does

The skill helps prepare for upcoming interviews by generating:

- a targeted prep plan
- a concise "Tell me about yourself" pitch
- likely interview questions
- behavioral story mapping
- interviewer questions
- a final pre-interview checklist
- mock interview flows when needed

## Best-Fit Scenarios

Use this skill when the user has one or more of the following:

- a resume or experience summary
- a job description
- a company name
- an interview stage or format
- limited remaining prep time
- interviewer information

Typical interview types:

- Behavioral
- Coding
- System Design
- Product
- Analytics / Case
- Domain Expertise
- Leadership
- Mixed Loop

## How It Works

The skill follows this workflow:

1. Gather the minimum useful context.
2. Classify the interview surface and likely rubric.
3. Map the job requirements to the candidate's background.
4. Choose the right time-boxed prep plan.
5. Produce the prep assets.
6. Run mock interview rounds if useful.
7. Keep all claims grounded and avoid inventing missing details.

## Expected Outputs

Unless the user asks for something narrower, the skill should usually produce:

- interview summary
- top priorities
- candidate narrative themes
- high-probability questions
- story bank / story mapping
- questions to ask the interviewer
- final checklist

## Repository Layout

```text
interview-prep-skill/
├── SKILL.md
├── README.md
├── .gitignore
├── agents/
│   └── openai.yaml
└── references/
    ├── answer-frameworks.md
    ├── company-research.md
    ├── output-templates.md
    └── timeboxed-plans.md
```

## File Guide

- `SKILL.md`
  Main skill definition with trigger description, workflow, and output requirements.

- `agents/openai.yaml`
  UI-facing metadata such as display name, short description, and default prompt.

- `references/answer-frameworks.md`
  Structures for self-intro, behavioral answers, failure stories, conflict stories, technical explanations, and follow-ups.

- `references/timeboxed-plans.md`
  Prep plans for one week, three days, twenty-four hours, and the final hour.

- `references/company-research.md`
  A compact company research checklist that turns company context into talking points and interviewer questions.

- `references/output-templates.md`
  Reusable output formats for prep packs, mock interviews, and final reviews.

## Example Usage

```text
Use $interview-prep to prepare for a backend engineer interview tomorrow.
I will share my resume, the JD, and the interview format.
```

```text
Use $interview-prep to help me prepare for a product manager behavioral interview in 3 days.
Please generate likely questions, story mapping, and questions to ask the interviewer.
```

```text
Use $interview-prep to run a mock interview for a system design round.
Ask one question at a time and critique my answers.
```

## Installation

To use this as a local skill, place the folder under your Codex skills directory, for example:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R interview-prep-skill "${CODEX_HOME:-$HOME/.codex}/skills/interview-prep"
```

After that, invoke it with:

```text
Use $interview-prep ...
```

## Design Principles

- Stay specific to the target role and the candidate's background.
- Prioritize aggressively when prep time is limited.
- Prefer evidence, actions, and outcomes over vague advice.
- Mark assumptions clearly when company or interviewer data is incomplete.
- Tighten answers during mock interviews instead of rewriting everything by default.

## 中文说明

这是一个给 Codex / Claude Code 使用的面试准备 skill。

它的核心目标不是输出泛化建议，而是把候选人的简历、JD、公司背景、面试轮次和剩余准备时间整理成一份可执行的 prep pack。真正生效的技能入口是 [SKILL.md](./SKILL.md)，本文件主要用于 GitHub 展示和维护说明。
