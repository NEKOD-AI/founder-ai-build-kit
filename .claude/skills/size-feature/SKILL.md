---
name: size-feature
description: Checks whether a feature or ticket is small enough to build in one go and proposes a split if not. Use before writing tickets, when a plan feels large, or when asked "is this too big", "how long will this take" or "split this".
---

# Size a feature

AI models overestimate how long work takes when it is built with AI. Size by these rules, not by a guess in weeks.

## The rules

A feature is the right size when all of these hold:

1. **Time:** it can be built, reviewed and on staging within about 3 working days with AI.
2. **Steps:** the plan has at most 10 steps.
3. **One goal:** it can be tested as one thing. If it has two goals, it is two features.
4. **Dependencies:** the steps depend on each other in a clear order, and nothing waits on another team or an open decision.
5. **Sprint:** it fits in the current sprint next to the work already planned.

## Do this

1. Read the plan or ticket. List its steps.
2. Check each rule. Write a one-line verdict per rule: pass or fail, and why.
3. If all pass: say "right size" and stop.
4. If any fail: propose a split.
   - Each part has its own goal and can be tested on its own.
   - Order the parts so the first one delivers something a user can try.
   - Number them (1/3, 2/3, 3/3) and say which part blocks which.
   - Name any open decision that blocks a part, with its decision ID if it has one.
5. Ask the person to choose. Do not create tickets until they confirm.

## Output

```
Size check: <feature>
- Time: pass / fail, <why>
- Steps: <n>, pass / fail
- One goal: pass / fail, <why>
- Dependencies: pass / fail, <why>
- Sprint: pass / fail / not known
Verdict: right size | split into <n>
Proposed split:
1/<n> <outcome title>: <goal>. Blocks: <...>
```
