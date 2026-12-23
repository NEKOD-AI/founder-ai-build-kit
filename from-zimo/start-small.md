# Start small and let it grow

By Zimo Holdijk, from his Context Is King slides.

None of what I use today was designed up front. I started with prompts, and every file and skill in my setup was added because something kept going wrong, or because I was tired of typing the same thing again. This page shows how that went, so you can start with one file and add the next when you run into the problem it solves.

## How my context docs grew

| Step | What I added | Why |
|---|---|---|
| 1 | **One plan** | I started with a single plan file. Halfway through a build, the agent changed the plan and lost my intent. |
| 2 | **What and how** | I split it in two: a PRD that I can read as a product manager, and a plan that holds the engineering. |
| 3 | **Freeze it** | The PRD and the plan never change once they are agreed, and progress is tracked in a file of its own. |
| 4 | **One overview** | I was copy-pasting the same context into every new chat, so I wrote one overview that any new agent opens to know what's going on. |

Step three is where things opened up for me: the intent stays fixed, and what actually happened is written down separately.

## Writing it twice? Make it a skill

If you catch yourself writing the same instructions over and over, save them once as a skill. Each of mine came from a frustration.

| What I kept typing | The skill it became | Where it came from |
|---|---|---|
| "Talk me through the architecture before you write the plan." | `discuss-plan` | An engineer friend's advice to agree the architecture before the plan. |
| "Check the official docs first." | `research` | I kept saying "check the docs". |
| "Explain it simply. One idea at a time." | `discuss-simply` | A yes/no question got me 500 words and an "open decision" that it then made without me. |

`discuss-simply` is the one I use most. All three are part of [plan-first](README.md#plan-first-workflow), and the kit's guide on [rules and skills](../docs/04-rules-and-skills.md) shows what a skill file looks like.

## Same mistake twice? Fix the workflow

When results stop being consistent, don't just retry. Find the error that keeps coming up and change the workflow so it can't happen again. Two examples from my plan reviews:

| What kept happening | What I changed |
|---|---|
| Every review said "critical". | I had the AI research how to grade issues, and it now grades them by how hard they are to undo: one-way, significant, medium or minor. The criticals dropped. |
| It suggested fixes for code it had never read. | Every finding has to quote the exact line of code, or it is dropped. |

I still never take its review as gospel. The kit has a skill for this step, [`make-it-a-rule`](../.claude/skills/make-it-a-rule/SKILL.md), which turns a repeated mistake into a rule, a skill or a check.
