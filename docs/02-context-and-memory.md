# 2. Context and memory

The AI starts every session knowing nothing about your product. Your job is to keep a small set of files that give it, and your team, the same picture every time.

## The files that matter

| File | What it holds | Template |
|---|---|---|
| `CLAUDE.md` (or `AGENTS.md`) | Rules: what the AI must always do, must never do, and the steps it follows | [templates/CLAUDE.md](../templates/CLAUDE.md) |
| `docs/product-brief.md` | Who the product is for, the problem, what is in and out of scope, current plans | [templates/docs/product-brief.md](../templates/docs/product-brief.md) |
| `docs/decisions.md` | Product and technical decisions, each with a date, who decided and why | [templates/docs/decisions.md](../templates/docs/decisions.md) |
| `docs/architecture.md` | The parts of the product, where each lives in the code, how data moves | [templates/docs/architecture-map.md](../templates/docs/architecture-map.md) |
| `docs/design.md` | Colours, type, spacing, components and tone | [templates/docs/design.md](../templates/docs/design.md) |

Keep them in the repository, next to the code. Then they are versioned, every change has a history, and every agent and every team member reads the same thing.

## Decisions over time

A decision log is the product's memory. Rules for it:

- Every entry has a date, a name and a source (a meeting, a customer call, a test).
- A newer decision does not silently overwrite an older one. It says which one it replaces.
- A decision taken "for now" says when to revisit it.
- When a meeting note, a mock-up and the log disagree, the log wins until someone updates it.

Without written decisions, every new session decides again, and the AI drifts: it adds variants, rules and layers instead of improving what already exists.

## Where the context comes from

Most context starts outside the repository: customer calls, team meetings, chats. A simple loop:

1. Record or note your meetings (a notetaker such as Granola helps).
2. After the meeting, ask the AI to list the decisions it heard, as proposals.
3. You confirm or correct them, and only then do they go into `decisions.md`.

The AI proposes; a person confirms. Never record something as decided because an AI-written page says so.

## Keep it short

A long rules file is followed less reliably than a short one. When a section of `CLAUDE.md` grows into a procedure, move it into a skill (see [04-rules-and-skills.md](04-rules-and-skills.md)).
