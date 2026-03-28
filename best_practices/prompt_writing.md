# Prompt Writing for Data Engineering

How to write prompts that get good results from Claude on data work.

---

## The core principle: specificity over length

A short, specific prompt beats a long, vague one.

Bad:
> Can you help me with my dbt model?

Good:
> Review `models/marts/fct_orders.sql` for performance. It's an incremental model
> targeting Snowflake. Focus on the merge strategy and whether the unique key is correct.

---

## Always provide the relevant code

Claude cannot read your mind or your database. Paste:
- The SQL query or model you're working on
- The error message (exact text, not a paraphrase)
- Relevant table DDL if the query involves tables Claude hasn't seen

---

## State what you want, not just what's wrong

Less useful:
> This query is slow.

More useful:
> This query is slow on the orders table (500M rows). Rewrite it to reduce the scan.
> Do not change the output columns.

---

## Scope your request

Claude will do exactly what you ask. If you ask for a review, you'll get a review.
If you want a rewrite, say so. If you want only a specific section touched, say that.

> Review only the CTE at line 12. Don't touch the rest.

---

## For SQL tasks: name the warehouse

Even with a good CLAUDE.md, reinforcing the dialect in your prompt helps on complex queries:

> Write this as Snowflake SQL. Use QUALIFY instead of a subquery for the row number filter.

---

## For dbt tasks: name the materialization

> This is an incremental model with `unique_key = order_id`. Suggest a fix that
> doesn't change the materialization strategy.

---

## Iterating on output

If Claude's first response isn't quite right:
- Be specific about what's wrong: "the join produces duplicates — add a dedup step"
- Don't just say "try again" — that rarely helps
- If Claude is going in the wrong direction, correct it directly: "no, don't use a subquery here"

---

## Useful framing patterns

| Goal | Framing |
|------|---------|
| Get a fix without a rewrite | "Fix only X. Don't change anything else." |
| Get options before committing | "Show me two approaches before writing any code." |
| Understand before acting | "Explain what this does before suggesting changes." |
| Constrain scope | "Only look at models/staging. Ignore marts/." |
| Validate your own thinking | "Does this approach make sense for Snowflake, or is there a better way?" |
