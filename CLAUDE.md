# Template AI Pair Programming

Universal pair programming template — works with any language or framework.

## Context Files

Read all of these files at the start of every session before doing anything:

- @context/project-overview.md
- @context/coding-standard.md
- @context/ai-interaction.md
- @context/current-feature.md
- @context/lessons-learned.md

## Commands

Do not assume commands. Discover them from the project:
- JS/TS: read `package.json` → `scripts`
- Python: check `Makefile`, `pyproject.toml`, or `justfile`
- Other: check `Makefile`, `README.md`, or ask the user

## Skills

- `/feature load`     — Load a feature to work on
- `/feature start`    — Start implementing the current feature
- `/feature explain`  — Explain what was built and why
- `/feature review`   — Code review against goals and standards
- `/feature test`     — Write and run tests
- `/feature complete` — Commit, PR, close the feature
- `/cleanup context`  — Reset current-feature.md
- `/cleanup branches` — Clean up merged git branches
- `/project onboard`  — Read the codebase and auto-generate context files
- `/project mcp`      — Connect external MCP servers (Neon, GitHub, filesystem…)
