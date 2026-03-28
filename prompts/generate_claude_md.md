# Prompt: Generate CLAUDE.md for a new repo

Use this prompt when starting work in a new project repo that doesn't have a CLAUDE.md yet.

---

## How to use

1. Copy the relevant template from `claude_md_templates/` into the repo as `CLAUDE.md`
2. Open a Claude session in that repo
3. Paste the prompt below (with the template already present as CLAUDE.md)

---

## Prompt

```
I've added a CLAUDE.md template to this repo. Please read it, then read the actual project
structure and fill in the blanks so it accurately describes this specific project.

Specifically:
- Replace [Project Name] with the actual project name
- Fill in the stack versions from pyproject.toml / dbt_project.yml / requirements.txt
- Update the directory layout to reflect what's actually in this repo
- Add any naming conventions you observe in the existing code
- Add any key constraints or gotchas you notice (e.g. known quirks, non-obvious dependencies)
- Keep the SQL dialect instruction unchanged

Do not add sections that aren't in the template. Do not remove sections. Just fill in the
placeholders and adjust the directory layout to match reality.

When done, show me the updated CLAUDE.md and wait for my review before writing it.
```

---

## After running

- Review Claude's output carefully — it may misread project structure
- Pay attention to the naming conventions section; Claude may hallucinate patterns
- Commit the final CLAUDE.md as the first commit on a new branch or directly to main
