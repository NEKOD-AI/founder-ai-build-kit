# Agent scorecard

Fill in every Friday from the Slack threads and the pull request list. Counts only, no judgement of people.

A class of action moves up one autonomy level only when it meets the promotion rule in `roster.yaml`: at least 10 approved runs, 0 reverts, 0 failed gates.

## How to count

- **Asked:** top-level `[eng-lead] F-` and `[product] Q-` messages in the week.
- **Approved:** threads where an approver replied `continue` or `y`.
- **Dismissed / Snoozed:** `[executor] dismissed` / `[executor] snoozed` replies.
- **PRs opened:** `[executor] PR opened` replies. **Merged / Reverted:** from the pull request list for the executor's branch prefix.
- **Failed gates:** `[executor] failed` replies.
- **Useful:** your own count of findings you were glad to get. If this stays low for two weeks, tighten the role file.

## Weekly table

| Week | Role | Asked | Approved | Dismissed | Snoozed | PRs opened | Merged | Reverted | Failed gates | Useful |
|---|---|---|---|---|---|---|---|---|---|---|
| <YYYY-MM-DD> | eng-lead | | | | | | | | | |
| <YYYY-MM-DD> | product-drift | | | | | | | | | |
| <YYYY-MM-DD> | executor | | | | | | | | | |

## Autonomy levels

- **L0** reads and reports.
- **L1** reports and drafts text; files nothing.
- **L2** asks a yes/no question and acts only after an approved reply.
- **L3** acts on its own within a narrow class, and reports after. Earn this per class, never per role.

| Class | Approved runs | Reverts | Failed gates | Level |
|---|---|---|---|---|
| remove-dead-code | 0 | 0 | 0 | L2 |
| remove-unused-imports | 0 | 0 | 0 | L2 |
| consolidate-duplicate-helper | 0 | 0 | 0 | L2 |

## Decision log

One line per change: date, what changed, the evidence.

- <date>: roster added, all roles disabled and in dry_run.
