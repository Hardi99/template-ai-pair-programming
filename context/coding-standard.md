# Coding Standards

## General Rules
<!-- List your non-negotiables here -->
- No comments that explain WHAT — only explain WHY when it's non-obvious
- No dead code left in the codebase
- Every public function must have at least one test

## Naming Conventions
<!-- Variables, functions, files, folders -->
- Variables / functions:
- Files / folders:
- Constants:
- Types / interfaces:

## File & Folder Structure
<!-- Where does what go? -->

## Error Handling
<!-- How should errors be caught, logged, and surfaced? -->

## Git Conventions
- Branch naming: `feature/<kebab-case-feature-name>`
- Commit format: `<type>: <short description>` (feat, fix, chore, docs, test)

---

## JS / TS Tooling (fill in if this is a JS/TS project)

### Recommended Stack
| Role | Tool | Why |
|------|------|-----|
| Linting | **oxlint** | 50-100x faster than ESLint, Rust-based |
| Unit / Integration tests | **vitest** | Jest-compatible API, native ESM, fast HMR |
| E2E tests | **playwright** | Best cross-browser E2E, reliable, great DX |
| Error monitoring + AI triage | **Sentry + Seer** | Seer auto-groups errors and suggests fixes with AI |

### oxlint
```bash
npx oxlint .                  # run lint
# oxlint.json for config
```
Use alongside ESLint only if you need plugins not yet in oxlint. Otherwise replace it.

### vitest
```bash
npx vitest                    # watch mode
npx vitest run                # CI mode
npx vitest --coverage         # with coverage
```
Config in `vitest.config.ts`. Co-locate test files with source (`*.test.ts`).

### playwright
```bash
npx playwright test           # run all E2E
npx playwright test --ui      # interactive UI mode
npx playwright codegen        # record a test
```
Config in `playwright.config.ts`. Tests in `/e2e` or `/tests/e2e`.

### Sentry Seer
- Install Sentry SDK for your framework (e.g. `@sentry/nextjs`, `@sentry/node`)
- Enable **Seer** in Sentry project settings → Seer → AI Autofix
- Seer reads your stack traces, groups duplicates, and opens fix suggestions directly in Sentry
- No extra code needed — works from the Sentry dashboard once the SDK is wired up
