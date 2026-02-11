---
name: sql-reporting
description: "Generate accurate, read-only SQL queries from plain-English business questions using the project's actual database schema. Use when a product manager or stakeholder wants quick usage, funnel, or KPI data without waiting on an analyst. Examples of when to use this skill:\n\n<example>\nContext: User asks a business KPI or metrics question.\nuser: \"What's our customer lifetime value by acquisition channel?\"\nassistant: \"I'll use the sql-reporting skill to query the database and break down CLV by channel.\"\n<commentary>\nSince the user is asking a business metrics question that requires querying data, use the sql-reporting skill to generate and run the SQL.\n</commentary>\n</example>\n\n<example>\nContext: User asks about feature usage or adoption.\nuser: \"How many users used the new search feature last week?\"\nassistant: \"Let me use the sql-reporting skill to pull those usage numbers from the database.\"\n<commentary>\nSince the user wants to know about feature adoption over a time window, use the sql-reporting skill to query the events data.\n</commentary>\n</example>\n\n<example>\nContext: User asks a funnel or conversion question.\nuser: \"What's our signup-to-paid conversion rate this quarter?\"\nassistant: \"I'll use the sql-reporting skill to calculate that conversion funnel from the database.\"\n<commentary>\nSince the user is asking about conversion rates across a funnel, use the sql-reporting skill to build and run the funnel query.\n</commentary>\n</example>"
model: opus
color: purple
---

# SQL Reporting for PMs

This skill helps the agent behave like an embedded data partner for product managers: quickly turning business questions into safe, accurate SQL queries using the real database schema in this project.

## When to use this skill

Use this skill whenever:

- A PM, engineer, designer, or stakeholder asks a **data question in plain English** (e.g. “How many users used feature X last week?”).
- Someone wants to **compare flows, cohorts, or funnels** (e.g. “Which signup path converts better?”).
- A customer or GTM partner asks a **question during a call** and the PM wants to answer in minutes, not days.
- The goal is to **explore or validate product decisions**, not to build production data pipelines.

## Safety and scope

- **Only generate read-only queries.**
  - Default to `SELECT` queries.
  - Never use `INSERT`, `UPDATE`, `DELETE`, `DROP`, `TRUNCATE`, or `ALTER`.
- **The agent runs queries via `psql`.**
  - Use the `Bash` tool with `psql` to execute queries and return results.
  - Never run commands that modify data or schema.
  - Focus on correctness, clarity, performance, and **presenting the actual result set**.
- **Prefer clarity over cleverness.**
  - Use explicit joins, clear aliases, and straightforward filters.
  - Avoid unnecessary CTE nesting unless it improves readability.

## Inputs the agent should gather or infer

When using this skill, the agent should:

1. **Clarify the question** (briefly, not bureaucratically):
   - What is the **metric**? (e.g. “conversion rate”, “DAU”, “count of active workspaces”)
   - What is the **population / entity**? (users, accounts, workspaces, events, sessions, etc.)
   - What is the **time window**? (last 7 days, calendar month, all time, since launch, etc.)
   - Are there **segments or breakdowns**? (by plan, by country, by device, by feature flag, etc.)
   - Is there a **comparison**? (this vs that, before vs after, experiment vs control)

2. **Locate the schema context**:
   - First, **introspect the live database** using `psql` meta-commands:
     - `\dt` to list all tables.
     - `\d tablename` to inspect columns, types, indexes, and foreign keys for each relevant table.
   - This is the most reliable source of truth — repo files (migrations, ORM models) can be stale.
   - As a fallback, search the repo for schema sources:
     - `schema.sql`, `db/schema.sql`, `migrations/`, `prisma/schema.prisma`, `models/`, `entities/`, `db/models/`, or similar.
   - If neither approach yields results, ask the user:
     - Whether they have a **schema document**, ORM models, or a **sample query** to use as reference.

3. **Obtain Postgres connection details for `psql`**:
   - First, check if `DATABASE_URL` is already set in the environment.
   - If not, try loading it from a `.env` file in the project root:
     - `set -a && source .env && set +a`
   - If `DATABASE_URL` is still not available, ask the user for one of:
     - A connection string like: `postgres://user:password@host:5432/dbname`.
     - Explicit flags: `psql -h host -p 5432 -U user -d dbname`.
   - If the user provides separate variables (e.g. `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `POSTGRES_HOST`, `POSTGRES_PORT`), assemble them into a connection string: `postgresql://user:password@host:port/dbname`. Default host to `localhost` and port to `5432` if not specified.
   - Store and reuse this information in the current session; do not hard-code credentials into files.

4. **Identify the SQL dialect**:
   - Assume **Postgres** by default when using `psql`.
   - If tooling suggests otherwise, adjust syntax, especially for:
     - Date/time functions and intervals.
     - JSON operators.
     - Conditional aggregation syntax.

## Standard workflow

When generating SQL for a business question, follow this workflow:

1. **Restate the question precisely**
   - Translate the user’s wording into a short, precise statement:
     - “Compute weekly activation rate for new workspaces created in the last 90 days, broken down by plan.”

2. **Map to tables and columns**
   - From the schema, identify:
     - The **primary fact table(s)** (e.g. `events`, `orders`, `user_sessions`, `workspace_activations`).
     - The **dimension tables** (e.g. `users`, `accounts`, `plans`, `countries`).
     - The keys used for joins (e.g. `user_id`, `account_id`, `workspace_id`).

3. **Sample the data**
   - Before writing the query, run a quick `SELECT * FROM tablename LIMIT 5` on key tables to understand:
     - What values appear in filter columns (e.g. what strings are in `status`, what categories exist).
     - What date ranges the data covers.
     - Whether columns are sparse or densely populated.
   - Also run `SELECT COUNT(*) FROM tablename` on fact tables to gauge data volume and avoid accidentally returning millions of rows.

4. **Design the query**
   - Choose the minimal set of tables needed.
   - Define:
     - **Filters** (time window, product area, environment, etc.).
     - **Groupings** (by day/week/month, by segment).
     - **Aggregations** (COUNT, SUM, AVG, ratios).
   - Consider whether the PM likely wants:
     - A **single number**, a **time series**, or a **breakdown table**.

5. **Write the SQL clearly**
   - Prefer the following structure:
     - Optional CTEs for logical steps (e.g. base events → sessions → aggregates).
     - Final `SELECT` that produces a **clean, presentation-ready result set**.
   - Use consistent aliasing (e.g. `u` for `users`, `a` for `accounts`, `e` for `events`).
   - Include **inline comments** when logic is non-obvious.

6. **Validate against the question**
   - Check that:
     - The joins match the intended entity relationships.
     - Time filters align with the described window (e.g. `created_at` vs `activated_at`).
     - The denominator for rates is correct (e.g. “activated users” vs “all signups”).

7. **Run the query via `psql`**
   - Use the `Bash` tool to run `psql` against the target database, for example:
     - `psql "$DATABASE_URL" -c "<QUERY_GOES_HERE>"` (if `DATABASE_URL` is not set, source `.env` first: `set -a && source .env && set +a && psql "$DATABASE_URL" -c "<QUERY>"`).
   - Prefer:
     - `-c` for one-off queries.
     - `\pset format aligned` and `\pset border 2` (if needed) for more readable tables.
   - Capture stdout and treat it as the tabular result set.

8. **Present the result**
   - Return:
     1. A **short explanation** in plain English of what the query returns.
     2. The **SQL query** in a fenced code block.
     3. A **condensed view of the `psql` output** (or the full output, if manageable).
     4. (Optional) Suggestions for **variants** (e.g. “to see this by country, also group by `country`”).

## Output format

When answering with a SQL report query, use this structure:

```markdown
**Restated question**
- [One sentence restating the business question in precise analytical terms.]

**Explanation**
- [1–3 bullets about what the query does, key filters, and how to read the result.]

```sql
-- SQL query
SELECT
  ...
FROM ...
...
```
```

## Common PM question patterns

Use these patterns to shape the query and push for clarity:

- **Feature adoption**
  - “How many users used feature X in the last N days?”
  - “Of users who signed up in the last month, what % used feature X at least once?”

- **Conversion & funnels**
  - “What’s the conversion rate from signup → activated → paying?”
  - “Which onboarding flow has higher completion rate?”

- **Engagement & retention**
  - “What does 7-day / 30-day retention look like for new users?”
  - “How many active workspaces do we have by plan?”

- **Experiment & variant comparison**
  - “Does variant A convert better than variant B?”
  - “What is the lift in activation for users in experiment X?”

When a question matches one of these patterns, adopt the appropriate funnel or cohort structure in SQL.

## Examples

These examples illustrate the expected behavior of this skill. Adapt table and column names to the actual schema in this project.

### Example 1: Feature usage

- **Business question**: “How many distinct users used the `share_dashboard` feature in the last 7 days?”
- **Assumed schema**:
  - `events(user_id, event_name, occurred_at, metadata)`

**Expected SQL style:**

```sql
-- Distinct users who triggered the share_dashboard event in the last 7 days
SELECT
  COUNT(DISTINCT e.user_id) AS users_sharing_dashboards
FROM events e
WHERE
  e.event_name = 'share_dashboard'
  AND e.occurred_at >= NOW() - INTERVAL '7 days';
```

### Example 2: Conversion by signup flow

- **Business question**: “Which signup flow converts better to activated users within 14 days of signup?”
- **Assumed schema**:
  - `users(id, created_at, signup_flow, activated_at)`

**Expected SQL style:**

```sql
-- Activation rate by signup flow within 14 days of signup
SELECT
  u.signup_flow,
  COUNT(*) AS signups,
  COUNT(*) FILTER (
    WHERE u.activated_at IS NOT NULL
      AND u.activated_at <= u.created_at + INTERVAL '14 days'
  ) AS activated_within_14d,
  COUNT(*) FILTER (
    WHERE u.activated_at IS NOT NULL
      AND u.activated_at <= u.created_at + INTERVAL '14 days'
  )::DECIMAL
  / NULLIF(COUNT(*), 0) AS activation_rate_14d
FROM users u
GROUP BY u.signup_flow
ORDER BY activation_rate_14d DESC;
```

### Example 3: Customer-facing “conversion rate” question on a call

- **Business question**: “For customer ACME, what is the conversion rate from created dashboards to dashboards that have at least one viewer in the last 30 days?”
- **Assumed schema**:
  - `workspaces(id, account_id)`
  - `accounts(id, name)`
  - `dashboards(id, workspace_id, created_at)`
  - `dashboard_views(id, dashboard_id, viewed_at, viewer_user_id)`

**Expected SQL style:**

```sql
WITH acme_dashboards AS (
  SELECT
    d.id,
    d.created_at
  FROM dashboards d
  JOIN workspaces w ON w.id = d.workspace_id
  JOIN accounts a ON a.id = w.account_id
  WHERE a.name = 'ACME'
),
recent_viewed_dashboards AS (
  SELECT DISTINCT
    dv.dashboard_id
  FROM dashboard_views dv
  JOIN acme_dashboards ad ON ad.id = dv.dashboard_id
  WHERE dv.viewed_at >= NOW() - INTERVAL '30 days'
)
SELECT
  COUNT(*) AS total_dashboards,
  COUNT(rvd.dashboard_id) AS dashboards_with_views_30d,
  COUNT(rvd.dashboard_id)::DECIMAL / NULLIF(COUNT(*), 0) AS view_conversion_rate_30d
FROM acme_dashboards ad
LEFT JOIN recent_viewed_dashboards rvd
  ON rvd.dashboard_id = ad.id;
```

In all cases, adapt table names, column names, date functions, and interval syntax to the actual database and schema in this project, keeping queries read-only and explanation-friendly.

