# Hooks

Claude Code hooks let you run shell commands automatically in response to Claude's actions.
This directory contains ready-to-use snippets to paste into your project's `.claude/settings.json`.

## How to install

1. Open (or create) `.claude/settings.json` in your project repo
2. Paste the relevant snippet from `settings_snippets.json`
3. Adjust paths or commands to match your project

## Hook types

| Hook | Fires when |
|------|-----------|
| `PreToolUse` | Before Claude calls a tool (e.g. to block or log) |
| `PostToolUse` | After Claude calls a tool |
| `Notification` | When Claude sends a notification |
| `Stop` | When Claude finishes a response |

## Useful patterns for data engineering

- **Pre-run linter**: run `sqlfluff lint` before Claude edits a SQL file
- **Auto-format**: run `black` or `ruff` after Claude edits a Python file
- **dbt compile check**: run `dbt compile -s <model>` after Claude writes a model
- **Git safety**: block `git push --force` from running automatically

## Reference

Full hooks documentation: https://docs.anthropic.com/en/docs/claude-code/hooks
