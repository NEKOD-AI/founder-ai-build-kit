---
name: make-it-a-rule
description: Turns a mistake the AI made twice into a rule in CLAUDE.md, a new skill, or an automated check, so it does not happen a third time. Use when the AI repeats a mistake, or when someone says "you did this again", "make this a rule" or "stop doing that".
---

# Make it a rule

If the AI made the same mistake twice, fix the cause, not only the output.

## Do this

1. Describe the mistake in one sentence: what was done, what should have been done.
2. Find out why it happened: missing context, a vague rule, a conflicting rule, or a task that needs a procedure.
3. Choose the right fix:

| Cause | Fix |
|---|---|
| Something must always or never happen | A one-line rule in `CLAUDE.md` under "Rules added because of past mistakes", with today's date |
| A task with several steps keeps going wrong | A new skill in `.claude/skills/<name>/SKILL.md` |
| The rule is important and text is not enough | An automated check: a lint rule, a test, a CI step, a branch protection setting or a tool permission |
| Missing knowledge about the product | An update to `docs/product-brief.md`, `docs/decisions.md` or `docs/architecture.md` |

4. Write the fix. A rule is one line, specific and testable. Not "be careful with dates" but "Show dates in the UI as DD MMM YYYY".
5. Check that it does not contradict an existing rule. If it does, propose which one to keep.
6. Show the change to the person before saving it.

## Keep the rules file short

If `CLAUDE.md` is getting long, propose moving a group of related rules into a skill, or deleting rules that no longer apply.
