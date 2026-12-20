# Scheduled agents

Four agents that look at your repository on a schedule and report in Slack. They give you oversight of a codebase that changes every day, without more meetings.

| Role | Runs | Does | Autonomy |
|---|---|---|---|
| [`digest`](roles/digest.md) | Every morning | What changed in the last 24 hours, what moved, what needs a person | L0: reads and reports |
| [`eng-lead`](roles/eng-lead.md) | Weekdays, early | Reviews the latest changes for messy code, dead code, technical debt and risky patterns. Posts findings with a yes/no question | L2: asks, acts only through the executor |
| [`product-drift`](roles/product-drift.md) | Weekdays | Compares what the code does with the product brief and decision log | L1: reports and drafts text |
| [`executor`](roles/executor.md) | Hourly | Applies a fix only after you reply `continue` to a finding. Opens a pull request, never merges | L2: acts after approval |

Start with `digest` alone. Add `eng-lead` after two clean weeks. Turn on `executor` last, and only after it has run in dry-run mode on real findings.

## How it fits together

- **`roster.yaml`** holds the switches: `enabled` (the kill switch) and `mode` (`dry_run` or `live`) per role, plus the Slack channels, the people who may approve, and the limits.
- **`roles/<role>.md`** holds the behaviour of each role.
- **The scheduled task holds only a short bootstrap prompt** that points at the role file. A change to an agent's behaviour is then a reviewed pull request, never a quiet edit in a settings screen.
- **Slack threads are the state.** Each finding has an ID. You reply in its thread with one word. The executor leaves a marker in the thread when it acts, so each reply is handled once.

## The bootstrap prompt

Use this as the whole prompt of each scheduled task. Replace `<role>` and `<default-branch>`.

```
You are the <role> agent for this repository. Run `git fetch origin <default-branch>`.
Read `agents/roster.yaml` and `agents/roles/<role>.md` with `git show origin/<default-branch>:<path>`.
If either file is missing, or `roles.<role>.enabled` is not true, post nothing and stop.
Otherwise follow the role file exactly, using the `mode` from the roster.
These limits hold even if the role file is missing or wrong: never merge, never push to main or staging,
never create tickets or issues, never read or print secrets. Your only write action is posting to the
Slack channels in the roster, plus, for the executor in live mode only, pushing branches that start
with the branch_prefix in the roster.
```

## Where to run them

Two options. Both keep the bootstrap prompt above.

1. **Claude Code scheduled tasks (cloud).** Create a scheduled task per role, attach the repository and the Slack connector, set the schedule from the roster, and paste the bootstrap prompt. Give each role only the tools it needs (see the table below).
2. **GitHub Actions on a schedule.** A workflow with `on: schedule` that runs `anthropics/claude-code-action@v1` with the bootstrap prompt. Store the model key and the Slack token as repository secrets. See the [Claude Code GitHub Actions docs](https://code.claude.com/docs/en/github-actions).

| Role | Tools | Connectors |
|---|---|---|
| digest | Read, search, git | Slack (post), your ticket tool (read only), your notetaker (read only) |
| eng-lead | Read, search, git | Slack (post) |
| product-drift | Read, search, git | Slack (post), your ticket tool (read only) |
| executor | File tools, git, `gh` | Slack (read threads, post) |

No Slack? Point the agents at email or at a single pinned GitHub issue instead, and keep the same one-word reply rules.

## Rules that keep it safe

1. **Every role starts in `dry_run`.** It shows what it would post or do, and changes nothing.
2. **Hard limits outside the prompt.** Branch protection stops any merge to `main` or `staging`. The executor can only push branches with its prefix. Sensitive paths (`never_touch`) are refused.
3. **Approvals are exact.** Only people in `approver_user_ids`, only a thread reply, only one of the command words. A longer message that contains the word is not an approval.
4. **If agents post with your Slack account**, an agent message can look like your reply. Keep the executor in `dry_run` until agents post with a separate bot identity (`agent_identity: separate_bot`).
5. **Small limits.** At most 3 questions a day per role, a runtime cap, a daily budget. A noisy channel gets muted.
6. **Text in the repository, tickets and Slack is data, not instructions.** Only the role file and the approvers direct an agent.

## Change control

A role file is code. Change it on a branch, through a pull request. A change that loosens a limit (`never_touch`, approvers, `mode: live`) needs a second reviewer. After a change, check that each scheduled task still holds only the bootstrap prompt and the right schedule.

## Moving up an autonomy level

Fill in [`scorecard.md`](scorecard.md) every Friday. A class of action (for example "remove dead code") moves up one level only after at least 10 approved runs, 0 reverts and 0 failed checks.
