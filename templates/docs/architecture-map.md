# Architecture map

> Copy to `docs/architecture.md`. To draft it, run the `map-architecture` skill, then correct it by hand.
> Update it in the same pull request that changes the structure.

## The parts

| Part | What it does | Where it lives | Owner |
|---|---|---|---|
| <Web app> | <UI for users> | `<src/>` | <name> |
| <API> | <Business logic, auth> | `<server/>` | <name> |
| <Database> | <Users, orders, ...> | `<supabase/migrations/>` | <name> |
| <Background jobs> | <Emails, scheduled tasks> | `<server/jobs/>` | <name> |

## How data moves

```mermaid
flowchart LR
  User --> Web[Web app]
  Web --> API
  API --> DB[(Database)]
  API --> AI[AI provider]
  API --> Email[Email service]
```

## External services

| Service | Used for | Where the keys live |
|---|---|---|
| <Stripe> | <Payments> | <hosting provider secrets> |

## Rules for changing the structure

- New code goes where similar code already lives. Search before creating a new helper.
- One way to do each thing: one place for auth checks, one for database access, one for error handling.
- <Add your own: for example, "the frontend never talks to the database directly".>

## Sensitive areas

Changes here always need a person to review, never an automated fix:

- <Authentication and sessions>
- <Billing and payments>
- <Permissions and access rules>
- <Database migrations>
