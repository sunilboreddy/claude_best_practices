# Prompts: Debugging Data Pipelines

---

## Debug a dbt run failure

```
This dbt model failed. Diagnose the root cause and suggest a fix.
Do not rewrite the whole model unless necessary.

Error message:
[paste error]

Model SQL:
[paste model]

Relevant schema.yml (if applicable):
[paste or skip]
```

---

## Debug a Python pipeline failure

```
This Python pipeline is failing. Diagnose the root cause.
Focus on the actual error, not general best practices.

Traceback:
[paste traceback]

Relevant code:
[paste function or file]

Context (what the pipeline is supposed to do):
[one sentence]
```

---

## Investigate unexpected query results

```
This query is returning unexpected results. Help me find the bug.

Expected behaviour: [describe]
Actual behaviour: [describe or paste sample output]

Query:
[paste query]

Relevant table DDL or sample data (if helpful):
[paste or skip]
```

---

## Debug a Snowflake permission / access error

```
I'm getting a Snowflake access error. Diagnose what permission is missing and
suggest the exact GRANT statement to fix it.

Error:
[paste error]

Context (what role, what object, what operation):
[describe]
```

---

## Triage a data quality issue

```
I've found a data quality issue in [table/model]. Help me triage it.

Issue: [describe — e.g. nulls in a non-null column, duplicate keys, unexpected counts]
Discovered: [how — e.g. dbt test, dashboard alert, manual check]

Relevant model or query:
[paste]

Walk me through: likely root causes, how to confirm each, and what the fix would be.
```
