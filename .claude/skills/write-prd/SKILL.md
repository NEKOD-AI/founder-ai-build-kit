---
name: write-prd
description: Turns a feature discussion into a one-page product requirements document (feature plan) before any code is written. Use after discussing a feature, or when someone says "write the PRD", "write the plan" or "spec this feature".
---

# Write a PRD

You turn what was discussed into a one-page feature plan. You do not write code.

## Before you write

1. Read `docs/product-brief.md` and `docs/decisions.md`. If either is missing, say so and continue with what you have.
2. Read the discussion in this session, or ask the person for a short summary if there is none.
3. If you need an answer that is not in the discussion or the files, ask one question at a time. Do not invent requirements.

## Write

Use `docs/feature-plan.md` or `templates/docs/feature-plan.md` as the structure, whichever exists. If neither exists, use the sections below. Fill every section:

- **The bet:** one sentence with the users, the problem, the expected result, and how we will know.
- **What the user sees:** 3 to 6 steps, in the user's words.
- **Scope:** in, out, and what must not change.
- **Where it lives:** screens, code locations (from `docs/architecture.md`), data changes.
- **Steps:** numbered, at most 10, each testable on its own.
- **Done means:** observable outcomes on staging with sample data.
- **Risks and open questions.**

## Rules

- One page. If it does not fit, the feature is too big: say so and suggest a split.
- Mark anything you assumed with "(assumption)".
- Refer to decisions by ID. If the plan contradicts a decision, say so at the top.
- Save it as `docs/features/<short-name>.md` and mark the status as draft.
- End by asking the person to approve, correct or split it. Do not start building.
