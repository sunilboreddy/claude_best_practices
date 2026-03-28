# Prompts: Snowflake SQL

Reusable prompts for common Snowflake SQL tasks.

---

## Review a query for performance

```
Review this Snowflake SQL query for performance issues.
Check for: missing filters on large tables, inefficient joins, unnecessary SELECT *,
missing QUALIFY instead of subquery for window function filtering, opportunities to
use Snowflake-native functions (FLATTEN, OBJECT_CONSTRUCT, etc.).
Suggest specific rewrites, not general advice.

[paste query]
```

---

## Write a query from a description

```
Write a Snowflake SQL query that [description].
Use Snowflake-native syntax. Prefer QUALIFY over subqueries for row filtering on window functions.
Use CTEs for readability. Add a brief comment above each CTE explaining its purpose.

Tables available:
[paste DDL or describe tables]
```

---

## Explain a query

```
Explain what this Snowflake SQL query does, step by step.
Focus on the business logic, not just the SQL mechanics.
Note any potential performance concerns.

[paste query]
```

---

## Write an incremental load

```
Write a Snowflake MERGE statement to incrementally load [target table] from [source table].
Unique key: [column(s)]
Match on: [join condition]
When matched: update [columns]
When not matched: insert all columns

Use Snowflake MERGE syntax. Add a comment explaining the dedup strategy.
```

---

## Debug a failing query

```
This Snowflake query is failing with the error below. Diagnose the root cause and
suggest a fix. Do not rewrite the whole query unless necessary.

Error:
[paste error]

Query:
[paste query]
```
