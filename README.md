# AI Pair Programming Template

A universal template for AI pair programming with Claude Code. Works with any language or framework.

## What's inside

```
CLAUDE.md                  ← loaded automatically by Claude Code every session
context/
  project-overview.md      ← stack, architecture, key directories
  coding-standard.md       ← conventions + recommended JS/TS tooling
  ai-interaction.md        ← how Claude should behave with you
  current-feature.md       ← the feature currently in progress (your shared ticket)
  lessons-learned.md       ← post-feature retrospectives
.claude/
  skills/
    feature/               ← /feature skill: full development lifecycle
    project/               ← /project skill: onboarding and MCP setup
    cleanup/               ← /cleanup skill: housekeeping
.mcp.example.json          ← MCP server config template (copy → .mcp.json, fill keys)
```

## Quick start

### New project

1. Click **Use this template** on GitHub
2. Clone your new repo and add your project code
3. Fill in the `context/` files with your project details
4. Open Claude Code and start with `/feature load`

### Existing project

1. Copy `CLAUDE.md`, `context/`, `.claude/`, `.mcp.example.json` into your project root
2. Open Claude Code and run `/project onboard`
3. Claude will auto-fill the context files from your codebase and update `.gitignore`

## Skills (slash commands)

| Command | What it does |
|---------|-------------|
| `/project onboard` | Scans the codebase, auto-generates context files, updates `.gitignore` |
| `/project mcp` | Guides you through connecting MCP servers (Neon, GitHub, etc.) |
| `/feature load` | Describe a feature → Claude writes `current-feature.md` |
| `/feature start` | Creates the git branch and starts implementing |
| `/feature explain` | Claude explains what was built and why |
| `/feature review` | Code review against goals and coding standards |
| `/feature test` | Writes and runs tests |
| `/feature complete` | Commits, opens PR, logs lessons learned, resets the ticket |
| `/cleanup context` | Resets `current-feature.md` |
| `/cleanup branches` | Removes merged local git branches |

## MCP servers

`.mcp.json` is gitignored — your API keys are never committed.

```bash
cp .mcp.example.json .mcp.json
# fill in your keys, then restart Claude Code
```

Run `/project mcp` for guided setup.

## Recommended JS/TS tooling

| Role | Tool |
|------|------|
| Linting | oxlint |
| Unit / integration tests | vitest |
| E2E tests | playwright |
| Error monitoring + AI triage | Sentry + Seer |

## Context engineering

The `context/` folder is the core of this template. The more accurately these files describe your project, the better Claude performs. After each feature, `/feature complete` automatically appends a lesson to `lessons-learned.md` so quality improves over time.
