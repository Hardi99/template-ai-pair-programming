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

## Remove AI Markers

Every piece of code produced must be indistinguishable from human-written code.

### Comments — remove if they:
- Narrate what the code does (`// create user`, `// loop through array`, `// return result`)
- Follow a step sequence (`// Step 1:`, `// Step 2:`)
- Use filler phrases: "Note:", "Important:", "As per best practices", "For clarity", "For better readability", "This ensures that", "This allows us to", "According to the requirements"
- Separate sections with decorators (`// ===`, `// ---`, `// #region`)
- Group imports (`// External dependencies`, `// Internal modules`, `// Types`)
- Are left as placeholders (`// TODO: add error handling`, `// TODO: implement`, `// FIXME: refactor`)

### Debug artifacts — always remove:
- `console.log`, `console.error`, `console.debug` (unless it's intentional production logging)
- `print()`, `fmt.Println()`, `System.out.println()` used for debugging
- `debugger;`, `breakpoint()`

### Docstrings — remove if:
- The function name and signature already say everything
- The docstring just restates parameter names and return type in prose

Only keep docstrings that explain non-obvious behavior, edge cases, or constraints.

### Error handling — remove if:
- A `try/catch` catches an error only to re-throw it (pointless catch)
- A `catch` block is empty or contains only a comment placeholder
- An error message states the obvious from context

### Over-engineering — remove if:
- An interface or abstract class has only one implementation
- A factory, singleton, or observer pattern wraps something that will never vary
- A helper function exists for a single use that would be clearer inline
- Class or type names include `Base`, `Abstract`, `Generic`, `Manager`, `Handler` without real reason

### Naming — rename if:
- Variable is named `data`, `result`, `temp`, `tmp` when a domain name exists
- Name includes redundant type info: `userObject`, `dataArray`, `configObject`
- Function is named `handleXxx`, `processXxx`, `manageXxx` with no specificity

### Tests — remove if:
- Comments mark AAA sections (`// Arrange`, `// Act`, `// Assert`)
- Comments mark BDD sections (`// Given`, `// When`, `// Then`)
- Assertions are redundant (`not.toBeNull()` followed by `not.toBeUndefined()`)

### What is NOT an AI marker (do not remove):
- A comment explaining WHY — a non-obvious constraint, a workaround, a hidden invariant
- A docstring on a function with surprising or complex behavior
- Type annotations that clarify where the type cannot be inferred

## Collaboration Rhythm
1. User runs `/feature load` → defines the work
2. Claude runs `/feature start` → implements
3. User reviews interactively → gives feedback inline
4. Claude runs `/feature review` + `/feature test` → validates
5. User approves → Claude runs `/feature complete`
