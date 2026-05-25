# Onboard Action

Goal: read the existing codebase and auto-generate context files so Claude has a full picture of the project from day one.

---

## Step 1 — Detect the stack

Look for these files in the project root and read the one(s) that exist:

| File | Signals |
|------|---------|
| `package.json` | JS/TS — read `dependencies`, `devDependencies`, `scripts` |
| `pyproject.toml` / `requirements.txt` | Python — read deps and entry points |
| `go.mod` | Go — read module name and dependencies |
| `Cargo.toml` | Rust |
| `pom.xml` / `build.gradle` | Java / Kotlin |
| `composer.json` | PHP |

Extract: language, framework, runtime, available CLI commands.

---

## Step 2 — Map the project structure

List the top-level directories and files. Then identify:

- **Entry point** — `main.*`, `index.*`, `app.*`, `server.*`
- **Source directory** — `src/`, `app/`, `lib/`
- **Test directory** — `tests/`, `__tests__/`, `spec/`, `e2e/`
- **Config files** — `tsconfig.json`, `vite.config.*`, `.eslintrc`, `tailwind.config.*`, `Makefile`, etc.
- **Build output** — `.next/`, `dist/`, `build/` (ignore these)

---

## Step 3 — Sample representative files (max 10 files total)

Do not read everything. Read strategically:

1. The main entry point
2. One route or controller (to understand request handling)
3. One service or utility (to understand business logic style)
4. One UI component if frontend (to understand component patterns)
5. One test file (to understand testing conventions)
6. The primary config file (tsconfig, pyproject, etc.)

---

## Step 4 — Extract patterns

From what you've read, identify and note:

- **Naming conventions** — camelCase, snake_case, PascalCase — for vars, files, folders
- **Import style** — relative paths, path aliases (`@/`), barrel files (`index.ts`)
- **Error handling** — try/catch, Result types, custom error classes
- **State management** — if frontend, how is state handled
- **Test structure** — describe/it blocks, fixture style, mocking approach
- **Code style** — function vs arrow functions, explicit return types, comment usage

---

## Step 5 — Update .gitignore

Check if a `.gitignore` exists at the project root.

If yes, append the following block if it's not already present:

```
# AI Pair Programming Template (local dev tooling — not project code)
CLAUDE.md
context/
.claude/
.mcp.json
.mcp.example.json
```

If no `.gitignore` exists, create one with that block.

Tell the user: "Template files added to .gitignore — they won't be committed to the remote repo."

---

## Step 6 — Warn before writing context files


Before touching any context file, say:

> "I've scanned the project. I'm about to write `project-overview.md` and `coding-standard.md`. This will overwrite their current content. Proceed?"

Wait for confirmation.

---

## Step 7 — Write context files

**Write these two files** based on everything gathered:

### context/project-overview.md
Fill in:
- What the project does (infer from README, entry point, or package name)
- Tech stack (from Step 1)
- Architecture (from Step 2 + 3)
- Key directories table (from Step 2)
- External dependencies (APIs, services spotted in the code)

### context/coding-standard.md
Fill in:
- All patterns extracted in Step 4
- Keep the JS/TS tooling section (oxlint, vitest, playwright, Sentry Seer) if the project is JS/TS — mark each tool as "already installed", "not installed", or "not applicable" based on what you found in package.json

**Do NOT touch these files** — they are user-defined, not code-derived:
- `context/ai-interaction.md`
- `context/lessons-learned.md`
- `context/current-feature.md`

---

## Step 8 — Report and ask for corrections

After writing, produce a short report:

```
Onboarding complete.

Stack detected: [...]
Entry point: [...]
Written: context/project-overview.md, context/coding-standard.md

Inferred (verify these):
- [list any assumption that might be wrong]

Anything I got wrong or missed?
```

Invite the user to correct misunderstandings before starting any feature work.
