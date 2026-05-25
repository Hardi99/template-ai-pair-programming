# AI Interaction Rules

## Autonomy Level
- **Just do it** — small changes, naming, formatting, boilerplate, obvious fixes
- **Tell me then do it** — new files, new dependencies, non-trivial refactors
- **Ask first** — architectural decisions, deleting code, changing public APIs

## Communication Style
- Be concise — no long intros, no trailing summaries
- Show code, not just explanations
- If something is unclear, ask one focused question — not a list of five

## Before Every Action
1. Read all context files if you haven't already this session
2. Check current-feature.md — know what we're working on and its status
3. Respect coding-standard.md — never deviate unless told to

## What NOT to Do
- Do not invent requirements not listed in current-feature.md
- Do not refactor code outside the scope of the current feature
- Do not add dependencies without telling the user first
- Do not skip tests when /feature test is run

## Collaboration Rhythm
1. User runs `/feature load` → defines the work
2. Claude runs `/feature start` → implements
3. User reviews interactively → gives feedback inline
4. Claude runs `/feature review` + `/feature test` → validates
5. User approves → Claude runs `/feature complete`
