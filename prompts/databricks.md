# Prompts: Databricks

Reusable prompts for Databricks SQL and Delta Lake tasks.

---

## Review a Databricks SQL query

```
Review this Databricks SQL query for performance and correctness.
Check for: missing partition filters, full table scans, opportunities to use
Delta-native operations (MERGE INTO, OPTIMIZE, ZORDER), and Spark SQL functions
that are more efficient than generic SQL.

[paste query]
```

---

## Write a Delta MERGE

```
Write a Databricks MERGE INTO statement to upsert [target table] from [source].
Unique key: [column(s)]
When matched: update [columns or all]
When not matched: insert all columns

Use Delta Lake MERGE syntax. Handle deletes if needed: [yes/no — soft delete / hard delete]
```

---

## OPTIMIZE and ZORDER recommendation

```
I have a Delta table with this schema and query pattern. Recommend an OPTIMIZE + ZORDER
strategy. Explain why you chose those columns.

Table schema:
[paste DDL]

Common query patterns (filter/join columns):
[describe]
```

---

## Debug a Databricks job failure

```
This Databricks job failed. Diagnose the root cause from the error and suggest a fix.

Error:
[paste error / stack trace]

Relevant code or notebook:
[paste]
```

---

## Unity Catalog migration

```
I need to migrate this query / table reference from legacy Hive metastore to Unity Catalog.
Update all table references to use three-part names: catalog.schema.table.

Current catalog: [name]
Current schema: [name]

Query:
[paste]
```
