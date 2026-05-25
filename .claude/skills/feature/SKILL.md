# Feature Skill

Manages the full feature development lifecycle for AI pair programming.

## Usage

Run an action by typing `/feature <action>`

## Actions

- `load`     - Describe a feature → Claude populates context/current-feature.md
- `start`    - Start coding the current feature (creates git branch)
- `explain`  - Claude explains the current feature and implementation
- `review`   - Code review against goals and coding standards
- `test`     - Write and run tests for the current feature
- `complete` - Wrap up, open PR, reset current-feature.md
