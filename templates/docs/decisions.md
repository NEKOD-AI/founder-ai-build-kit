# Decisions

> This is the one place that says what is decided about the product and what is not.
> When a meeting note, a mock-up or a chat disagrees with this file, this file wins until it is updated.
> AI tools may propose entries. A person confirms them before they move to "Decided".

## How to add a decision

- One row per decision. Write the decision itself, not the discussion.
- Give it an ID (`D-001`, `D-002`) so tickets and code can refer to it.
- Add the date, who decided, and the source (meeting, customer call, test, ticket).
- To change a decision, add a new row and say which one it replaces. Do not edit the old row.
- A decision taken "for now" says what should come later and when to revisit it.

## Needs a decision

| ID | Question | Options on the table | Who decides | Raised |
|---|---|---|---|---|
| D-004 | <Do we support sign-in with Google at launch?> | <Yes / email code only> | <name> | <date> |

## Decided

| ID | Decision | Why | When | Who | Source | Replaces |
|---|---|---|---|---|---|---|
| D-001 | <Only organizations can sign up; no individual accounts.> | <Individuals did not pay in our tests.> | <date> | <name> | <customer calls, Nov> | |
| D-002 | <Sign-in is a code by email. For now. Revisit when the first customer asks for single sign-on.> | <Faster to build> | <date> | <name> | <team meeting> | |
| D-003 | <Features are split when they take more than 3 days or 10 steps.> | <Keeps work predictable> | <date> | <name> | <retro> | |

## Open questions

| ID | Question | Who brings a proposal | Raised |
|---|---|---|---|
| D-005 | <...> | <name> | <date> |
