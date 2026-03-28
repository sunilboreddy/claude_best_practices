# claude_best_practices

A personal reference repo for using Claude Code on data engineering projects (Snowflake, dbt, Databricks).

## Two purposes

1. **Template library** — copy files from here into new projects, then customise
2. **Living reference** — browse while working in other repos

## How to use

### Starting a new project
1. Copy the relevant template from `claude_md_templates/` into your new repo as `CLAUDE.md`
2. Run the prompt in `prompts/generate_claude_md.md` to let Claude fill in project-specific details
3. Review and commit the resulting `CLAUDE.md`

### Day-to-day
Browse `prompts/` and `best_practices/` for reference.

## Important

`CLAUDE.md` must live **inside each project repo** to be auto-loaded by Claude.
This repo holds the templates and source of truth — copy, then customise.

## Structure

```
claude_md_templates/   CLAUDE.md templates by project type
prompts/               Reusable prompts for data engineering tasks
hooks/                 Claude Code settings and hook snippets
best_practices/        Reference docs on working efficiently with Claude Code
```
