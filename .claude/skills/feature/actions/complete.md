# Complete Action

1. Read context/current-feature.md - verify Status is "In Progress"
2. Run /feature review - stop if blocking issues exist
3. Run /feature test - stop if tests fail
4. Set Status to "Done" in context/current-feature.md
5. Commit all changes with a message derived from the feature name
6. Open a pull request targeting main
7. Append a lessons-learned entry to context/lessons-learned.md — what surprised us, what failed, what to do differently
8. Reset context/current-feature.md to empty for the next feature
