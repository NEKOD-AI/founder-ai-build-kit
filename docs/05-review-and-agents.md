# 5. Review and agents

## Review with a fresh agent

An agent that took part in the build tends to defend its earlier choices. A useful review comes from an agent that:

- starts in a **new session**, with only the code, the rules file and the ticket,
- is told exactly what to look for (security, the plan, the rules),
- ideally runs on a **different model** from the one that wrote the code.

A good loop: the building agent reviews its own work first, then a fresh agent reviews it, and the findings go back to the building agent to fix. See the [`independent-review`](../.claude/skills/independent-review/SKILL.md) skill and the [AI review workflow](../templates/.github/workflows/claude-review.yml).

## Scheduled agents

Once your product changes every day, a few agents on a schedule give you oversight without more meetings. The [`agents/`](../agents/) folder has four:

| Agent | What it does | What it may change |
|---|---|---|
| Digest | Each morning: what changed, what moved, what needs a person | Nothing. It reports. |
| Engineering lead | Reviews the latest changes for messy code, dead code, technical debt and risky patterns | Nothing. It posts findings with a yes or no question. |
| Product drift | Compares what the code does with the product brief and the decision log | Nothing. It reports and drafts text. |
| Executor | Applies a fix only after you reply "continue" to a finding | A branch and a pull request. Never merges. |

## The rules that make them safe

- **Every agent starts in dry-run mode.** It shows what it would post or change and does nothing else. Switch it to live only after it has run cleanly for a couple of weeks.
- **One switch per agent.** A roster file (`agents/roster.yaml`) turns each agent on or off and sets its mode. You change it through a pull request.
- **The behaviour lives in the repository.** The scheduled task holds only a short pointer to the role file, so a change to an agent is a reviewed change, not an edit in a settings screen.
- **One-word answers.** Agents ask yes or no questions. You reply `continue`, `later`, `never` or `why`. Anything else is ignored.
- **Small limits.** At most three questions a day per agent, a runtime limit and a daily budget. An agent that posts too much gets muted, and then the whole system stops being useful.
- **Hard limits outside the prompt.** The agent cannot merge, cannot push to `main`, and cannot touch sensitive paths (authentication, billing, secrets, its own rules). Enforce this with permissions, not only text.
- **Say what you do not know.** "Not verified" or "couldn't confirm" is better than a confident guess.

## Different models for different work

Use the model that fits the task. A common split: one model for focused engineering work, another for review, and a third for founder tasks such as email triage and follow-ups. What matters most is that the reviewer is not the same session as the builder.
