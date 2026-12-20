# CLAUDE.md

<!--
Rules file for AI coding agents. Claude Code reads CLAUDE.md at the start of every session.
Many other tools read AGENTS.md: copy this file to that name too, or create AGENTS.md that says "Follow CLAUDE.md".
Replace everything in <angle brackets>. Delete sections you do not need. Shorter is followed better.
-->

## Who you work with

- Address me as <first name> at the start of every reply. (If you stop doing this, I know the context is overloaded.)
- I am <founder / non-technical founder / developer>. Explain technical choices in plain words when I ask.
- Reply in <language>. Short sentences. No filler.

## The product

- Read `docs/product-brief.md` before product work. It says who the product is for and what is out of scope.
- Read `docs/decisions.md` before building anything that depends on a product choice. If the answer is marked open, ask. Do not pick one.
- Read `docs/architecture.md` before changing more than one file. Change code where it already lives; do not add a second copy.
- Read `docs/design.md` before any UI work.

## Stack

- Frontend: <e.g. React + TypeScript + Vite>
- Backend: <e.g. Node + Express / Supabase / none>
- Database: <e.g. Postgres via Supabase>
- Hosting: <e.g. Vercel (frontend), Railway (API)>
- Commands: install `<npm install>`, run `<npm run dev>`, test `<npm test>`, lint `<npm run lint>`, build `<npm run build>`

## How you work

1. Before the first edit, state in one line: what you will change, roughly how big it is (small, medium), which files, and what you will not do.
2. Plan before multi-file changes. Show me the plan and wait for my yes.
3. Work in small steps. After each step, run the tests and lint, and tell me what changed.
4. If a task turns out bigger than planned, stop and say so. Do not grow the scope on your own.
5. If something outside the task is broken, tell me in one line. Do not fix it unless it blocks the task.
6. When you finish, list what you changed, what you tested, and anything you could not verify.

## You must never

- Merge into `staging` or `main`, push to them directly, or deploy to production.
- Read, print or commit secrets. Never open `.env` files. Use environment variables by name only.
- Put real customer data in code, tests, fixtures or prompts.
- Add a new package without telling me why, and checking that it exists and is maintained.
- Delete files or data, or rewrite git history, without my explicit yes.
- Change tests I wrote so that they pass. If a test is wrong, tell me.
- Swallow errors silently.
- Create tickets, send messages or post anywhere unless I ask.
- Record anything as decided. Propose decisions; I confirm them.

## Tickets and pull requests

- Tickets follow the format in `.claude/skills/write-ticket/SKILL.md`.
- Pull requests use `.github/PULL_REQUEST_TEMPLATE.md` (from `templates/.github/` in the kit). One pull request per ticket.

## Rules added because of past mistakes

<!-- When the AI makes the same mistake twice, add a one-line rule here, with the date. Example: -->
<!-- - 2026-12-16: Dates in the UI are shown as DD MMM YYYY. -->
