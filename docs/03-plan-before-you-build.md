# 3. Plan before you build

On a real feature, expect to spend roughly 60% of the time deciding and planning, 20% building and 20% reviewing.

## Five steps before a feature is released

1. **Context in.** Gather what customers asked for, what the team said and what is already decided. Put it in one place.
2. **Research and design.** Ask the AI for two or three versions of the screen or flow, and for a map of which parts of the system the feature touches. Try them with realistic sample data and choose one before the plan is written.
3. **Size it.** A feature should be buildable within about three days with AI. If the plan has more than ten steps, split it. Check whether the steps depend on each other and whether it fits the current sprint. Use the [`size-feature`](../.claude/skills/size-feature/SKILL.md) skill.
4. **Write the tickets.** Every ticket follows the same format: the title states the outcome in words a user understands, then the goal, the context and the scope. Number them (1/6, 2/6) so agents work in the right order. Use the [`write-ticket`](../.claude/skills/write-ticket/SKILL.md) skill.
5. **Build, review and release.** One agent builds, a fresh agent reviews, staging deploys automatically, and a person releases to production.

## The workflow inside a feature

| Step | Who | Skill or template |
|---|---|---|
| Discuss the feature | You and the AI as a thinking partner | `/plan-first:discuss-feature` from Zimo's [plan-first](https://github.com/Zimoholdijk/plan-first-development) plugin for Claude Code (install steps in [`from-zimo/`](../from-zimo/)) |
| Write the PRD | AI drafts, you correct | [`write-prd`](../.claude/skills/write-prd/SKILL.md), [feature plan template](../templates/docs/feature-plan.md) |
| Review the plan | Three agents: one asks questions, one answers from the codebase, one tries to break it | [`plan-review`](../.claude/skills/plan-review/SKILL.md) |
| Build in small steps | One agent, one step at a time | Your rules file |
| Review the code | A new agent with no memory of the build | [`independent-review`](../.claude/skills/independent-review/SKILL.md) |
| Record what was decided | AI proposes, you confirm | [`record-decision`](../.claude/skills/record-decision/SKILL.md) |

## Why passing tests are not enough

Automated tests confirm that the code runs. They do not confirm that the feature works for a user. A plan built on a design nobody tried can pass every test and still be wrong. Before you release:

- Try the design with real (sample) data before planning the build.
- Have a person use the feature end to end, without explaining it first.
- Ask: does it do what the plan said, for the user the plan named?
