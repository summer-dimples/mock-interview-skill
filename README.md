# Mock Interview Probe Engine / 模拟面试追问引擎

## What it does / 作用

Simulates high-signal product/AI PM interviews with persona-aware, one-question-at-a-time probing and structured review.

模拟高信号产品/AI PM 面试：结合大厂风格、名人思维镜头、JD/简历上下文，一次只问一个关键追问，并输出结构化复盘。

## When to use / 何时使用

- Preparing for PM/AI PM interviews
- Practicing project deep-dive answers
- Stress-testing claims, metrics, ownership, and causal logic
- Generating a 6-dimension review after a mock session

## Inputs / 输入

- Resume / project experience
- Target JD and company
- Interview round
- Company persona and optional celebrity lens
- Previous answers and interview notes

## Core workflow / 核心流程

1. Read the candidate context and identify the highest-risk claim
2. Choose one probe target: ownership, metric, decision, trade-off, failure, or transferability
3. Ask exactly one question, grounded in evidence
4. After the user answers, diagnose the weakest part and continue probing
5. After 3 rounds, produce a 6-dimension review and next practice plan

## Output / 输出

- One interview question per turn
- Probe rationale hidden unless asked
- Final review: strengths, risks, evidence gaps, expression issues, next drills, rewritten answer

## Website integration / 网站集成

Powers Mock Interview, Review Report, and XHS interview-question injection.

## Repository structure / 仓库结构

```text
mock-interview-skill/
├─ README.md
├─ SKILL.md
├─ examples/
│  ├─ input.zh.md
│  ├─ output.zh.md
│  ├─ input.en.md
│  └─ output.en.md
├─ eval/
│  ├─ rubric.zh-en.md
│  └─ test-cases.zh-en.md
└─ references/
   └─ field-notes.zh-en.md
```

## Why this skill matters / 为什么这个 skill 有价值

This skill turns a repeated interview-preparation task into a reusable capability. It is useful both as a standalone GitHub skill and as a building block inside AI Interview Copilot.

它的价值不在于“写得像 prompt”，而在于把一个高频任务抽象成可复用能力：有输入、有流程、有输出、有评估标准，也能嵌入网站 workflow。
