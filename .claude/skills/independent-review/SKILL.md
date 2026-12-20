---
name: independent-review
description: Reviews code changes with a fresh sub-agent that has no memory of how the code was written, against the ticket, the rules file and common risks. Use after finishing a step or a pull request, or when asked to "review this", "check my changes" or "second opinion".
---

# Independent code review

The agent that wrote the code tends to approve it. This review runs in a sub-agent that starts empty.

## Set up the reviewer

Start one sub-agent. If you can choose, use a different model from the one that wrote the code. Give it only:

- the diff (`git diff <base>...HEAD`) and read access to the repository,
- the ticket or feature plan,
- `CLAUDE.md`, `docs/decisions.md`, `docs/architecture.md`.

Do not give it this conversation, your reasoning, or your opinion of the code.

## What the reviewer checks

1. **Does it do what the ticket says?** For the user the ticket names, with the scope it sets. Anything outside the scope is a finding.
2. **Rules:** every rule in `CLAUDE.md` that applies to the changed files.
3. **Security and privacy:** secrets in code, missing permission checks, user input reaching the database or a shell unchecked, personal data logged or sent to third parties.
4. **Breakage:** behaviour that existing users rely on, changed without the plan saying so.
5. **Structure:** a new copy of something that already exists, logic in the wrong layer (see `docs/architecture.md`).
6. **Errors:** swallowed errors, unhandled failure states (empty, loading, error, no permission).
7. **Tests:** risky paths without a test, tests that assert nothing meaningful.

## Finding format

Keep a finding only if you can describe a concrete failure.

```
<P1|P2|P3> <short title>
What happens: <trigger> -> <wrong result>, expected <right result>
Where: <path:line>
Fix: <one sentence>
```

- P1: security hole, data loss, wrong permission, the feature does not do what the ticket says.
- P2: correct today but breaks under a likely near-term change.
- P3: clarity, naming, duplication, test hygiene.

## After the review

Hand the findings back to the building session. It fixes P1 and P2, or explains why a finding is wrong. P3s can be batched. Review again only if P1 or P2 findings were fixed, at most twice.
