# Security and privacy checklist

Before you go live, and again every quarter.

## Data in AI tools

- [ ] We use sample data in AI tools while building. Real customer data is not pasted into chats or prompts.
- [ ] We have read the data settings of every AI tool we use: training, retention, storage location.
- [ ] For health, finance or children's data, we use a plan or API terms that exclude training, with a data processing agreement.
- [ ] We know which data is too sensitive for any third-party model, and how we handle it (self-hosted model, or not in AI tools at all).

## Keys and secrets

- [ ] No keys in code, prompts, tickets, chats or screenshots.
- [ ] Keys are stored in a secrets manager or the hosting provider's settings, per environment.
- [ ] Each environment (development, staging, production) has its own keys.
- [ ] We know how to rotate every key, and we rotated any key that was ever exposed.

## The application

- [ ] Every page and API route that needs sign-in checks it on the server, not only in the interface.
- [ ] Users can only see and change their own data (or their organization's). We tested this with two accounts.
- [ ] Database access rules (for example row-level security) are on for every table with user data.
- [ ] User input is validated on the server.
- [ ] Error messages do not show stack traces or internal details to users.
- [ ] Personal data is not written to logs.
- [ ] There is a privacy notice that says what data we collect, why, and who processes it (including AI providers).

## Dependencies

- [ ] Dependabot (or similar) is on, and updates are reviewed.
- [ ] We check that a package exists and is maintained before adding it.
- [ ] We have no packages we do not use.

## People and process

- [ ] Two-factor authentication everywhere: GitHub, hosting, email, AI tools, domain registrar.
- [ ] Production is released by a person.
- [ ] We know who to call and what to do first if data leaks (rotate keys, inform users, inform the regulator within the legal deadline if personal data is involved).
