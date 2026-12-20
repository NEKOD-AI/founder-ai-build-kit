---
name: record-decision
description: Proposes entries for the decision log (docs/decisions.md) from a meeting, call notes or a conversation, for a person to confirm. Use after a meeting or customer call, when someone says "we decided", or when asked to "log this decision" or "update the decisions".
---

# Record a decision

The decision log is the product's memory. You propose entries; a person confirms them. You never record something as decided on your own.

## Do this

1. Read `docs/decisions.md` so you know the current IDs and what is already decided.
2. Read the source: meeting notes, a transcript, a chat, or this conversation.
3. List each decision you found as a proposal:

```
Proposed D-<next id>: <the decision, one sentence>
Why: <reason given, or "not stated">
Who decided: <name, or "not clear">
Source: <meeting name and date, or link>
Replaces: <D-xxx, or none>
For now? <yes, revisit when ... / no>
Confidence: <stated clearly / implied>
```

4. Also list questions that were raised but not answered, as candidates for "Needs a decision" or "Open questions".
5. Flag any proposal that contradicts an existing decision. Do not resolve it; ask.
6. Wait for the person to confirm, correct or reject each one. Only then edit `docs/decisions.md`:
   - Add confirmed rows to "Decided".
   - Never edit or delete an existing row. A change is a new row with "Replaces".

## Rules

- Use only what the source says. "Implied" is fine to propose, but say so.
- Never quote long passages from a transcript; summarise in one sentence.
- One decision per row.
