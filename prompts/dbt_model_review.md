# Prompt: dbt Model Review

Use this to get a structured review of a dbt model before merging.

---

## Prompt

```
Review this dbt model for quality and performance. Evaluate:

1. **SQL correctness** — does the logic do what the model name implies?
2. **Naming** — does it follow stg_ / int_ / fct_ / dim_ conventions?
3. **Performance** — any full table scans, missing filters, or inefficient joins?
4. **Warehouse-native** — is it using [Snowflake/Databricks]-native functions where appropriate?
5. **Incremental strategy** — if incremental, is the unique key and merge strategy correct?
6. **Tests** — what tests should exist in schema.yml for this model?
7. **Documentation** — are column names self-explanatory? What descriptions are missing?

Give specific line-level feedback, not general advice. Suggest concrete rewrites where needed.

Model: [model name]
Materialization: [table / view / incremental]

[paste model SQL]
```

---

## For schema.yml review

```
Review this dbt schema.yml entry. Check:
- Are the column descriptions accurate and useful?
- Are the tests sufficient (not_null, unique, accepted_values, relationships)?
- Is anything missing that should be documented?

[paste schema.yml block]
```
