# 6. Environments and GitHub

## Three environments, at least

| Environment | What it is for | Rules |
|---|---|---|
| Development | Where you and the AI build. Unstable by design. | Work on branches. Sample data only. |
| Staging | A stable copy of production: same configuration, no live customer data. Where you test as a user. | Deploys automatically when a pull request is merged. |
| Production | Live users only. | Released by a person, on purpose. A script can do the work, but a person starts it. |

## GitHub is version control, not a server

GitHub stores your code and its history and runs checks (GitHub Actions). Your app runs elsewhere: Vercel, Railway, Render, Fly.io, DigitalOcean, AWS or similar.

## A safe GitHub setup

Follow [checklists/github-setup.md](../checklists/github-setup.md). The essentials:

- Private repository. Two-factor authentication for everyone.
- Protect `main` (and `staging`): changes only through a pull request, checks must pass, no force pushes.
- The AI never merges to `staging` or `main`. Enforce this with branch protection, so it holds even if the AI ignores your rules file.
- Do not hand personal access tokens to an AI chat. Connect AI tools through the official GitHub app or an MCP connection with the smallest permissions that work, and limit it to the repositories it needs.
- Secrets live in your hosting provider or a secrets manager (Doppler, 1Password, your cloud's secret store), never in the code or a prompt.

## Checks that run on every pull request

The [CI workflow](../templates/.github/workflows/ci.yml) in this kit runs your tests and build, and scans for leaked secrets. Add more as you grow:

| Tool | What it catches | Cost |
|---|---|---|
| Gitleaks | Keys and passwords committed by mistake | Free (the kit uses a community action that needs no licence key) |
| Dependabot | Outdated packages with known vulnerabilities | Free on GitHub |
| Semgrep or SonarQube (SonarCloud) | Insecure code patterns, code quality | Free tiers available |
| AI review | Logic errors, gaps against your rules | Model usage (see [claude-review.yml](../templates/.github/workflows/claude-review.yml)) |
