# From Zimo

Zimo Holdijk's parts of the kit. Zimo builds AI products and coaches people who want to set up their own AI workflow.

## Plan-first workflow

The workflow Zimo uses on every feature, as a free, open-source plugin for Claude Code:

**[github.com/Zimoholdijk/plan-first-development](https://github.com/Zimoholdijk/plan-first-development)**

It covers the long version of what the session showed: decide what to build, plan it with the AI, build in small steps, test and review. The steps work in any tool; the plugin makes them repeatable in Claude Code.

To install it, type these two commands into Claude Code, one after the other:

```
/plugin marketplace add Zimoholdijk/plugins
/plugin install plan-first@zimoholdijk
```

Where to start once it is installed:

| Command | When you use it |
|---|---|
| `/plan-first:project-setup` | Once per repository. It creates the files the other skills read. |
| `/plan-first:discuss-feature` followed by your idea | Before anything is written down. It talks the feature through with you one short message at a time and collects the decisions you make. |
| `/plan-first:write-prd` | After the discussion, to turn those decisions into a PRD you can read and correct. |
| `/plan-first:discuss-plan` | After the PRD is approved, to agree the architecture in plain language before the plan is written. |

Plan-first needs Claude Code and a code repository. It has its own PRD and plan review skills, and they sit next to the ones in this kit without replacing them: the plugin's skills all start with `/plan-first:`.

## Second brain starter

The kit's guide on [context and memory](../docs/02-context-and-memory.md) is about your product. Zimo uses the same approach for his own work: a folder of plain notes that Claude reads and writes, so that decisions, clients and projects carry over from one conversation to the next. The starting files are public:

**[github.com/Zimoholdijk/second-brain-starter](https://github.com/Zimoholdijk/second-brain-starter)**

It is set up through Claude Code, so it suits people who are at home in a terminal. The starter has its own licence (CC BY-NC-SA 4.0), which is why it is linked here and is not part of this kit.

## Start small and let it grow

[start-small.md](start-small.md) is a short page on how Zimo's own setup grew one file and one skill at a time, with the examples behind each step.
