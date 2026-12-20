# GitHub setup checklist

Do this once per repository. Most steps are in **Settings**.

## Account and access

- [ ] Two-factor authentication is on for every person with access (organization settings can require it).
- [ ] The repository is **private** unless you mean it to be open source.
- [ ] Each person has the lowest role that works (Read, Triage, Write). Only founders are Admin.
- [ ] Former team members and freelancers are removed.

## Protect your main branches

Settings > Rules > Rulesets (or Branches > Branch protection), for `main` and `staging`:

- [ ] Require a pull request before merging.
- [ ] Require status checks to pass (select the CI jobs once they have run once).
- [ ] Block force pushes and branch deletion.
- [ ] Do not add AI tools or bots to the bypass list.

This is the hard rule behind "the AI never merges to main": it holds even if an agent ignores the rules file.

## AI tools and GitHub

- [ ] Connect AI tools through the official GitHub app or an MCP connection, not by pasting a personal access token into a chat.
- [ ] Limit the app to the repositories it needs.
- [ ] If you must create a token, use a fine-grained token scoped to one repository, with the fewest permissions and an expiry date.

## Secrets

- [ ] `.env` and similar files are in `.gitignore`.
- [ ] Keys live in GitHub secrets (for CI) and in your hosting provider or secrets manager (for the app), never in code.
- [ ] Secret scanning is on (Settings > Code security) where available, and the Gitleaks job in `ci.yml` runs on every pull request.
- [ ] If a key was ever committed: rotate it first, then remove it from history.

## Automation

- [ ] `ci.yml` runs and passes on a test pull request.
- [ ] `dependabot.yml` is in place and Dependabot alerts are on.
- [ ] `claude-review.yml` has its secret set and comments on a test pull request.
- [ ] Production deploys are started by a person.
