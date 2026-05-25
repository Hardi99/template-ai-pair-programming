# Test Action

1. Read context/current-feature.md - understand what needs to be tested
2. Read context/coding-standard.md - use the project's test tooling
3. Identify existing test files related to the feature
4. Write tests covering:
   - Happy path for each goal in current-feature.md
   - Edge cases and error states
   - At least one E2E test if the feature has a UI surface
5. Run the test suite using the project's test command:
   - JS/TS with vitest: `npx vitest run`
   - JS/TS E2E with playwright: `npx playwright test`
   - Python: check pyproject.toml / Makefile
   - Other: check README or ask the user
6. Report: tests passing / failing, uncovered acceptance criteria
