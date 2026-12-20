---
name: write-ticket
description: Writes tickets in one consistent format (outcome title, goal, context, scope, numbered order) for Linear, GitHub Issues, Jira or similar. Use before creating or editing any ticket, when splitting a feature into tickets, or when asked to "ticket this" or "file it".
---

# Write a ticket

In a team, every ticket used to look different. One format means anyone, person or agent, can pick it up.

## Before anything

- Create a ticket only when a person asked for it ("file it", "ticket this"). Never on your own initiative.
- Never move, close or tidy a ticket you were not asked to touch.
- Count first: if two tickets cannot be tested apart, they are one. If one ticket has two goals, it is two.
- Check the size with the `size-feature` skill.

## The format

**Title:** the outcome, in words a user would understand. For a step of a larger feature, prefix `N/M`.
Good: `2/5 A manager answers the company questions once and every app inherits them`.
Bad: `Refactor org settings handler`.

**Body** (fits on one screen):

```
Step N of M · Blocked by: <ticket or "none">

## Goal
<One or two sentences: what is true when this is done, observable on staging.>

## Context
<Why now, what problem it solves, links to the feature plan and decision IDs.>

## Scope
- [ ] <file or area to change>
- [ ] <...>
Out of scope: <what this ticket does not do>

## Done means
- <observable check>
```

**Labels:** exactly one type (Feature, Improvement, Bug, Chore).

## Bugs

```
## Broken
<What happens.>
## Expected
<What should happen.>
## Reproduce
1. <...>
```

## Comments

Start with `Decision:`, `Finding:` or `Handoff:`. At most five lines. No progress diaries.

## Done

Show the ticket text to the person before creating it, unless they already approved it in this session.
