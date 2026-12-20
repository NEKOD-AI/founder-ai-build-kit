# 1. How AI behaves

## Brilliant and average at the same time

A language model predicts the most likely next word. It writes code faster than any team, but its judgement is average: it builds the most common version of a thing unless you tell it otherwise. Think of it as a very capable junior developer with a PhD who is eager to please and has no judgement about your product.

That changes where the bottleneck is. Writing code is no longer the slow part. Knowing what to build, for whom, and how the parts fit together is.

## Why planning comes first

Prompting straight away often ends with hours of work in the wrong shape, which you only discover once it is built. An hour of planning first is cheaper. See [03-plan-before-you-build.md](03-plan-before-you-build.md).

## Context fills up, and quality drops

Every session has a context window. When it gets long, the model gets slower, more expensive, and starts to lose the details you gave it early on ("context rot").

Practical habits:

- **Start a new session per task**, and give it the context it needs (the product brief, the plan, the relevant decisions) instead of one endless conversation.
- **Compact or restart** when the session has drifted. In Claude Code, `/compact` summarises the session; a new session with a short written handoff is often better.
- **Use a canary.** Add a rule that the AI addresses you by your first name at the start of every reply. When it stops doing that, the context is overloaded and your rules are being forgotten. Compact or restart.
- **One coordinator, several focused helpers.** Keep one session that holds the whole plan, and give each feature or review to a sub-agent with only the context it needs.

## What it means for you

- The AI does what you describe, not what you meant. Describe the user, the outcome and what must not change.
- Treat AI output as a proposal until a person has checked it.
- When it surprises you, ask what context it was missing before you blame the model.
