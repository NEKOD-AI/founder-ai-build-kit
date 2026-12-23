# Founder AI build kit

A starter kit for founders who build their product with AI coding tools. It turns the practices from the AI4ALL Vibe Coding Sprint (16 December 2026, Amsterdam) into files you can copy into your own repository.

The idea behind it: the AI writes the code, the structure around it keeps the work reliable, and people make the decisions.

The templates are not tied to one company or one stack. Adapt every file to your product. The slides show how one startup applies them.

## Who it is for

- **Non-technical founders** who build with Claude, ChatGPT, Lovable or similar tools. Start with the rules file, the decision log and the security checklist. They work in any tool.
- **Technical founders and small teams** who work in a GitHub repository. Use everything, including the skills, the CI pipeline and the scheduled agents.

## What is inside

| Folder | What it holds | Use it when |
|---|---|---|
| [`docs/`](docs/) | Seven short guides, one per practice from the session | You want the reasoning behind a file |
| [`templates/`](templates/) | A rules file (`CLAUDE.md`), a product brief, a decision log, an architecture map, a design file and a feature plan | You set up a new repository or tidy an existing one |
| [`.claude/skills/`](.claude/skills/) | Eight skills: write a PRD, size a feature, review a plan with three agents, review code without context, write a ticket, record a decision, map the architecture, turn a repeated mistake into a rule | You repeat the same kind of task |
| [`agents/`](agents/) | Four scheduled agents (daily digest, engineering lead, product drift, executor) with a roster file that switches them on and off | Your product is live and changes every day |
| [`templates/.github/`](templates/.github/) | CI with secret scanning, an advisory AI review on every pull request, Dependabot, and pull request and ticket templates | Your code is on GitHub |
| [`checklists/`](checklists/) | GitHub setup, security and privacy, and what to check before you install someone else's skill | Before you go live, and every quarter |
| [`slides/`](slides/) | The workshop slides as a PDF ([Keeping AI-built products reliable](slides/keeping-ai-built-products-reliable.pdf), AI4ALL, 16 December 2026) | You want the overview the kit is built from |
| [`from-zimo/`](from-zimo/) | Zimo Holdijk's parts: the [plan-first](https://github.com/Zimoholdijk/plan-first-development) workflow for Claude Code with its install steps, his second brain starter, and a page on starting small | You start a new feature |

## Start in 30 minutes

1. Copy `templates/CLAUDE.md` to the root of your repository and fill in the sections marked `<...>`. If you do not use a repository, paste it into your project instructions in Claude or your AI tool.
2. Copy `templates/docs/decisions.md` to `docs/decisions.md` and write down the three most important decisions you have already made about your product.
3. Copy `templates/docs/product-brief.md` to `docs/product-brief.md` and fill it in. This is the context every AI session starts from.
4. Go through `checklists/github-setup.md` and `checklists/security-and-privacy.md`.
5. Copy the `.claude/skills/` folder into your repository, and `templates/.github/` into your repository as `.github/`. Claude Code picks the skills up automatically. In other tools, paste a skill's text into the chat when you need it.

## A suggested order for the weeks after

| Week | Add | Why |
|---|---|---|
| 1 | Rules file, product brief, decision log | Every session starts with the same context |
| 2 | Skills for planning and review, the feature plan template | Planning becomes most of the work, as it should |
| 3 | CI pipeline, branch protection, AI review on pull requests | Checks run whether or not you remember them |
| 4 | Architecture map and design file | The AI changes code in one place and follows your design |
| Later | Scheduled agents, starting with the daily digest in dry-run mode | Once the product changes daily and you want oversight without more meetings |

## The main habits

- **Plan before you prompt.** Most of the work is deciding what to build and for whom. Building is the shorter part.
- **Give the AI context on purpose.** It starts every session with zero memory of you, your users and your decisions.
- **Write decisions down, with a date.** A newer decision replaces an older one explicitly. The AI should never re-decide what you already settled.
- **Make a rule when the AI makes the same mistake twice.** Enforce the important rules with permissions and CI, not only with text.
- **Review with a fresh agent.** The agent that wrote the code tends to defend it. Use a new session, and if possible a different model.
- **Keep customer data and keys out of the AI.** Use sample data until the feature is decided.

## Maintaining the kit in your repository

Treat these files as code. Change a rule or a skill through a pull request, and note why. When a rule no longer helps, delete it: a short rules file is followed more reliably than a long one.

## Credits

Prepared by Antigoni Kourou and Zimo Holdijk for the founders of the AI4ALL MVP to Market programme. Questions and improvements are welcome as issues or pull requests.

## Licence

The templates, skills, guides and workflows are under the [MIT licence](LICENSE): copy and adapt them freely, and keep the copyright line. The slides in `slides/` and the NEKOD name and logo are not covered; see [slides/LICENSE](slides/LICENSE).
