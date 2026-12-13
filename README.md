# ai-team-blueprint

An agent skill that plans your first team of AI agents. Tell it your goal, skills and weekly hours. It recommends one use case (content, leads, support, research or ops), then writes a 3-5 agent team with paste-ready prompts, handoffs, a lean tool stack, a QA plan and a 7-day launch plan, with human approval before anything is sent, published or paid for.

```bash
npx skills add arm-pz/ai-team-blueprint
```

Also on ClawHub: https://clawhub.ai/arm-pz/skills/ai-team-blueprint

Ask it things like:
- "I want to set up a small team of AI agents for my business. Where do I start?"
- "Design me a 3-agent setup for content research and writing."
- "Which AI agents should I have working for me?"

This project is not related to `bengrauergit/ai-team-blueprint`. To build the agents in code, pair it with the `claude-api` skill.

## What's inside

- `SKILL.md`: the workflow (five questions, a scored use-case pick, the blueprint, then START HERE FIRST) and its rules.
- `references/use-cases.md`: a scoring table and the usual team shapes for common starter use cases.
- `references/blueprint-template.md`: the fixed output structure and the per-agent prompt format with approval gates.
- `evals/`: 11 trigger test cases (clear, implicit and near-miss).

## Credit

Adapted from the "first AI team" one-shot setup prompt by @eng_khairallah1, and packaged as a skill with [prompts-to-skill](https://github.com/arm-pz/prompts-to-skill).
