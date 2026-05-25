# MCP Action

Goal: help the user connect the project to external MCP servers (database, GitHub, browser, etc.)

---

## Step 1 — Understand the project's needs

Read context/project-overview.md and ask:
> "Which external services does this project use? (database, GitHub, CMS, monitoring, etc.)"

Map needs to available MCP servers:

| Need | MCP server |
|------|-----------|
| PostgreSQL / Neon | `@neondatabase/mcp-server-neon` |
| GitHub (issues, PRs, repos) | `@modelcontextprotocol/server-github` |
| File system access | `@modelcontextprotocol/server-filesystem` |
| Browser / E2E automation | `@executeautomation/playwright-mcp-server` |
| Slack | `@modelcontextprotocol/server-slack` |
| Linear | `@modelcontextprotocol/server-linear` |

---

## Step 2 — Check what already exists

Read `.mcp.json` — list what is already configured and what is empty.

---

## Step 3 — Guide the user through each server to add

For each MCP server to add:

1. Show the user the exact block to add (from `.mcp.example.json`)
2. Tell them which value to replace (API key, path, token)
3. Tell them where to get the value:
   - **Neon**: neon.tech → Project settings → API keys
   - **GitHub**: github.com → Settings → Developer settings → Personal access tokens
   - **Filesystem**: absolute path to the project on this machine
4. Wait for the user to confirm the value is ready before writing

---

## Step 4 — Write to `.mcp.json`

Add the confirmed server(s) to `.mcp.json`.

Remind the user:
> "`.mcp.json` is in `.gitignore` — your API keys will never be committed."
> "`.mcp.example.json` is committed and shows the structure for teammates."

---

## Step 5 — Verify

Tell the user to restart Claude Code so the MCP servers are loaded.
Then confirm:
> "Run a quick test — try using the connected service (e.g. list your Neon databases)."

---

## Security rules (always enforce)

- Never write a real API key inside `.mcp.example.json`
- Never commit `.mcp.json` — verify it is in `.gitignore` before writing keys
- If the user pastes a real key in the chat, do not repeat it back — just use it silently
