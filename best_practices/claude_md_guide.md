# How to Write a Good CLAUDE.md

CLAUDE.md is auto-loaded by Claude at the start of every session in that repo.
A good CLAUDE.md eliminates the need to re-explain your project every session.

---

## What to include

### 1. Project type and warehouse (first paragraph)
State upfront: what is this project, and what warehouse/platform does it target?
This sets the SQL dialect for the entire session.

Example:
> dbt project targeting Snowflake. Always write SQL optimised for Snowflake.
> Use native Snowflake functions over generic SQL.

### 2. Directory layout
List key directories with a one-line description each.
Claude uses this to know where to look and where to write files.

### 3. How to run and test
The exact commands. Claude will use these when asked to run or verify things.

### 4. Naming conventions
Any project-specific rules. For dbt: the stg_ / int_ / fct_ / dim_ pattern.
Claude will follow these when generating new models or files.

### 5. Key constraints or gotchas
Anything non-obvious: "this table has no primary key", "staging models must not join",
"always use the PROD warehouse for incremental models in dev".

### 6. What to ignore
List dirs/files Claude should not read or modify. Keeps context clean.

---

## What NOT to include

- Long explanations of how dbt works — Claude already knows
- Background on the business domain unless it's essential to the code
- Your personal preferences that belong in global settings, not this repo
- Anything that changes frequently (use comments in code instead)

---

## Length and format

- Aim for under 100 lines
- Use headers so Claude can scan it
- Bullet points over prose
- No nested lists more than two levels deep

---

## Testing your CLAUDE.md

Open a fresh session in the repo and ask:
- "What warehouse are we targeting?"
- "Where do staging models live?"
- "Write a query to count rows in the orders model"

If Claude answers correctly without asking clarifying questions, the CLAUDE.md is working.
If Claude asks things it should know, add the missing context.

---

## Keeping it up to date

Update CLAUDE.md when:
- The directory layout changes significantly
- You add a new layer (e.g. intermediate models)
- Naming conventions change
- The warehouse or orchestration tool changes

Treat it like a README that's specifically for Claude, not humans.
