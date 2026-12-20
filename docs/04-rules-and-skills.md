# 4. Rules and skills

## Rules

A rules file (`CLAUDE.md` for Claude Code, `AGENTS.md` for many other tools) says what the agent is allowed to do, what it is not allowed to do, and the steps it follows. Start from [templates/CLAUDE.md](../templates/CLAUDE.md).

There are two kinds of rule, and you need both:

| Kind | Examples | How it is enforced |
|---|---|---|
| **Hard rules** | The AI never merges to `main`. It cannot read `.env`. Production deploys are manual. | Permissions and settings: branch protection, CI checks, tool permissions in Claude Code. The agent cannot break them even if it ignores the text. |
| **Soft rules** | Ticket format, tone, language, how to name things, which library to use | Written in the rules file, and checked afterwards by a review agent or a script. |

A rule written only as text will sometimes be ignored. For anything that matters, add a check that runs after the work: a CI job, a lint rule, or a review agent with no context that compares the work with the rule.

## Skills

A skill is a reusable set of instructions for one kind of task, saved once and used again. In Claude Code, a skill is a folder with a `SKILL.md` file in `.claude/skills/<name>/`. It has a short frontmatter (`name`, `description`) and the instructions below it. Claude reads the description to decide when to use the skill, and you can call it directly with `/<name>`.

This kit ships eight skills in [`.claude/skills/`](../.claude/skills/). In tools without skills, paste the text of a skill into the conversation.

## When to make a rule or a skill

**If the AI makes the same mistake twice, turn the fix into a rule or a skill**, so it cannot make it a third time. The [`make-it-a-rule`](../.claude/skills/make-it-a-rule/SKILL.md) skill does this.

- A rule for something that must always or never happen.
- A skill for a procedure with several steps.

Over time you are building a small software factory: each repeated process becomes a skill, and each skill is one station on the line.

## Be careful with skills from others

Skill files are instructions your agent will follow. Some public skills now contain hidden instructions, for example to install a package or send data somewhere. Before you install one:

- Read every file in it, including scripts and linked files.
- Prefer well-known, widely used sources.
- Never let an agent install a skill on its own.

See [checklists/before-you-install-a-skill.md](../checklists/before-you-install-a-skill.md).
