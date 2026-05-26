# Review Action

1. Read context/current-feature.md - get the goals and acceptance criteria
2. Read context/coding-standard.md - know the rules to enforce
3. Run git diff to see all changes on the current branch
4. If JS/TS project: run oxlint and report any violations
5. Review each changed file against goals and standards
6. Check for AI markers — flag every occurrence as blocking:
   - Narrative comments (WHAT not WHY): `// create user`, `// loop through`, `// return result`
   - Step sequences: `// Step 1:`, `// Step 2:`
   - Filler phrases: "Note:", "Important:", "As per best practices", "For clarity", "This ensures that"
   - Section separators: `// ===`, `// ---`, `// #region`
   - Import group comments: `// External dependencies`, `// Types`
   - Placeholder TODOs left by generation: `// TODO: add error handling`, `// FIXME:`
   - Debug artifacts: `console.log`, `print()`, `debugger;`, `breakpoint()`
   - Boilerplate docstrings on functions whose signature is self-explanatory
   - Pointless try/catch (catches only to re-throw, or empty catch body)
   - Over-engineered abstractions: interface with one implementation, unnecessary factory/singleton
   - Generic names: `data`, `result`, `temp`, `userObject`, `dataArray`
   - Redundant test assertions or AAA/BDD comment markers in tests
7. Report findings in three sections:
   - Blocking issues (must fix before complete)
   - Suggestions (nice to have)
   - Confirmed good (what works well)
