# mock-interview-skill

A **Claude Skill** that runs a realistic mock interview with sharp, continuous follow-up
questioning — the way a real big-tech interviewer drills into your answers, instead of the
usual "ask 3 questions, accept anything, move on" chatbot behavior.

It makes the model: ask one question at a time, **diagnose the single weakest claim and
drill it**, catch contradictions across answers, walk the attribution tree on analytical
questions, sound like a person (not an AI), and finish with a 6-dimension debrief
(表达 / 逻辑 / 项目 / 数据 / 改进建议 / 下一步计划).

## Install

```bash
npx skills add <your-github-username>/mock-interview-skill
```

## Use it

Just say things like:
- "Act like a Bytedance PM interviewer and grill me on this project: …"
- "Mock interview me for an AI PM role, business round."
- "Quiz me on my resume and then tell me how I did."

## What's inside

- `SKILL.md` — the probe engine: how to run a session, probe priority, attribution mode
  for case questions, the "sound human" voice rules, and the post-interview debrief rubric.

---
Part of the *AI Interview Copilot* project — open-sourcing the **method**, not the data.
