---
name: map-architecture
description: Drafts or updates docs/architecture.md, a map of the product's parts, where each lives in the code, how data moves and which areas are sensitive. Use when setting up a repository, before a large change, or when asked to "map the architecture" or "how is this codebase structured".
---

# Map the architecture

An agent that knows where things live changes code in one place instead of adding another copy. This map is that knowledge, written down.

## Do this

1. Read the repository structure, the package files, the main entry points and any existing docs. Do not read secrets or `.env` files.
2. Identify the parts: frontend, backend or API, database and migrations, background jobs, integrations, shared helpers.
3. For each part, find where it lives and what it depends on.
4. Find the places that are done more than one way (two auth checks, two database clients, duplicated helpers). List them under "Inconsistencies".
5. Mark sensitive areas: authentication, sessions, billing, permissions, migrations, anything handling personal data.
6. Write `docs/architecture.md`. Use the structure of `templates/docs/architecture-map.md` if it is in the repository; otherwise use these sections: The parts, How data moves, External services, Rules for changing the structure, Sensitive areas. Include a Mermaid diagram of how data moves.

## Rules

- Describe what the code does today, not what it should do. Put recommendations in a separate "Suggestions" section at the end.
- Name files and folders exactly, so the map can be checked.
- Keep it to two pages. Link to deeper docs instead of copying them.
- Show the draft to the person. It becomes the map only after they confirm it.
