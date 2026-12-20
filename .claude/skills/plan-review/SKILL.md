---
name: plan-review
description: Reviews a feature or architecture plan with three independent agents (one asks questions, one answers from the codebase and decisions, one tries to break the plan) before any code is written. Use when a plan is drafted, or when asked to "review the plan", "pressure test this" or "find the holes".
---

# Review a plan with three agents

A plan reviewed by the agent that wrote it tends to look fine. Use three separate sub-agents, each starting fresh, each with only the plan and the files named below.

## Inputs

- The plan (for example `docs/features/<name>.md`).
- `docs/product-brief.md`, `docs/decisions.md`, `docs/architecture.md`, `CLAUDE.md`.
- Read access to the code.

## The three agents

Run them as separate sub-agents. Give none of them this conversation's history.

1. **Questioner.** Reads the plan and lists up to 10 questions a careful engineer and a careful product person would ask: unclear behaviour, missing states (empty, error, loading, no permission), data changes, edge cases, what happens to existing users.
2. **Answerer.** Takes the questions and answers each one from the code, the decision log and the brief only. For each: the answer with its source (file and line, decision ID), or "not answered by the plan or the code".
3. **Breaker.** Tries to make the plan fail. Looks for: a step that cannot work with the current code, a security or privacy hole, a contradiction with a recorded decision, a step that will break existing behaviour, scope that is bigger than it looks. Each finding names the trigger, the wrong result and the expected result. No concrete failure means no finding.

## Merge and report

Combine the results into one report:

```
Plan review: <plan>
Must fix before building (<n>)
- <finding>: <why, with source>
Questions the plan does not answer (<n>)
- <question>
Fine as it is
- <one line>
```

## Rules

- Do not rewrite the plan yourself. Propose changes; the person decides.
- Drop any finding that a recorded decision already rules out.
- Stop after two rounds. If the second round finds nothing new that must be fixed, the plan is ready.
