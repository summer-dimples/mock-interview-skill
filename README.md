# Mock Interview Skill · 真实面试追问引擎

A bilingual Claude-style skill that runs realistic mock interviews for AI PM / product / strategy roles.

中英文版模拟面试 Skill，适合 AI 产品经理、产品经理、策略、运营、数据分析等岗位。

## What it does / 核心能力

- One question at a time / 一次只问一个问题
- Drill the weakest claim / 咬住最薄弱主张
- Catch contradictions / 抓前后矛盾
- Apply attribution reasoning to analytical answers / 指标与 Case 题进入归因模式
- Adapt to company persona / 适配大厂风格
- End with a 6-dimension debrief / 输出 6 维复盘

## Install / 安装

```bash
npx skills add <your-github-username>/mock-interview-skill
```

## Example prompts / 使用示例

```text
Mock interview me for a Bytedance AI PM business round.
```

```text
像字节 AI 产品经理面试官一样深挖我的项目。
```

```text
Grill me on this AI Interview Copilot project and then give me a debrief.
```

```text
围绕我的行为故事连续追问 3 轮，然后复盘。
```

## Files / 文件

- `SKILL.md` — main bilingual probe engine.
- `references/probe-rubric.zh-en.md` — probe priority and scoring rubric.

## Part of / 项目归属

Part of the AI Interview Copilot project — open-sourcing the interview methodology, not private user data.
