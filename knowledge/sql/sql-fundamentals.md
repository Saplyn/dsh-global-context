# SQL fundamentals

> Last verified: 2026-12-17 · Applies to: SQL (engine-neutral basics) and SQLite 3.55.0 · Status: verified
> Sources: [SQLite SQL syntax](https://sqlite.org/lang.html), [SELECT](https://sqlite.org/lang_select.html), [WITH](https://sqlite.org/lang_with.html), [window functions](https://sqlite.org/windowfunctions.html), [expressions](https://sqlite.org/lang_expr.html), [PostgreSQL SQL reference](https://www.postgresql.org/docs/current/sql.html)

SQL is declarative: a statement describes the result you want, not the loops
the engine should run. The engine chooses join order, indexes, and the rest of
the execution plan. When performance matters, inspect the plan as described in
[sql-design.md](sql-design.md).

## Logical order of a SELECT

A useful conceptual order is:

```text
FROM / JOIN -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT
-> ORDER BY -> LIMIT / OFFSET
```

This describes dependencies, not a promise about physical execution. Notable
consequences:

- `WHERE` filters individual rows before grouping; `HAVING` filters groups.
- A select-list alias is usable in `ORDER BY` in common engines, but not in
  `WHERE`. Use a subquery or CTE when you need the computed value earlier.
- Window functions do not collapse rows. They are evaluated after grouping and
  before the final ordering; filter them in an outer query.

## Tables and constraints

```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  email TEXT NOT NULL UNIQUE,
  created_at TEXT NOT NULL
);

CREATE TABLE posts (
  id INTEGER PRIMARY KEY,
  user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  created_at TEXT NOT NULL
);
```

- A primary key uniquely identifies a row. Choose stable keys; avoid reusing
  meaningful external identifiers as primary keys.
- Put invariants in the database: `NOT NULL`, `UNIQUE`, `CHECK`, and foreign
  keys. Application validation alone can be bypassed by scripts, migrations,
  and other clients.
- Name relationships explicitly and choose `ON DELETE` / `ON UPDATE` actions
  deliberately.
- `UNIQUE` normally allows multiple `NULL` values; add `NOT NULL` if the
  column is required. SQLite behaves this way.
- SQLite enforces foreign keys only when enabled on each connection
  (`PRAGMA foreign_keys = ON`); see [sqlite.md](sqlite.md).
- Do not store comma-separated lists in a column. Use a child table and a join;
  store dates in a consistent ISO-8601 text or integer format.

## Reading data

```sql
SELECT id, email
FROM users
WHERE created_at >= ?
ORDER BY created_at DESC
LIMIT 20;
```

- Prefer an explicit column list in application queries. `SELECT *` makes
  result shapes unstable and can defeat covering indexes.
- Always bind values with placeholders. Do not concatenate untrusted input into
  SQL.
- `SELECT DISTINCT` removes duplicate result rows; `GROUP BY` is for
  aggregation. Do not use `DISTINCT` to hide a join that multiplies rows;
  fix the join or aggregate instead.
- For pagination, `LIMIT/OFFSET` is simple. Large offsets still scan and skip
  rows; keyset pagination (`WHERE sort_key > ?`) scales better.

## Joins

```sql
SELECT u.email, p.title
FROM users AS u
JOIN posts AS p ON p.user_id = u.id
WHERE u.created_at >= ?;
```

- `INNER JOIN` keeps rows with a match; `LEFT JOIN` keeps all left rows and
  fills the right side with `NULL` when there is no match.
- In a `LEFT JOIN`, a predicate on the right table in `WHERE` turns the join
  into an inner join for rows without a match. Put that condition in the `ON`
  clause when you need to preserve left rows.
- `COUNT(*)` counts rows; `COUNT(p.id)` counts non-NULL right-side IDs. This
  distinction is essential with outer joins.
- Use explicit `ON` conditions. `CROSS JOIN` should be intentional, not an
  accidental result of missing join conditions.
- Joins can multiply rows. Check cardinality before adding an aggregate.

## GROUP BY and HAVING

```sql
SELECT u.id, u.email, COUNT(p.id) AS post_count
FROM users AS u
LEFT JOIN posts AS p ON p.user_id = u.id
GROUP BY u.id, u.email
HAVING COUNT(p.id) > 1
ORDER BY post_count DESC;
```

- Aggregate functions ignore `NULL` inputs, with `COUNT(*)` as the row-count
  exception. `AVG` of no non-NULL values returns `NULL`.
- List every non-aggregated selected column in `GROUP BY`. SQLite permits some
  bare columns for compatibility, but that is not portable and is easy to
  misread.
- Use `FILTER (WHERE ...)` for conditional aggregates where supported.

## NULL is not false

`NULL` means unknown, not zero or empty. Most comparisons with it produce
`NULL`.

```sql
SELECT *
FROM users
WHERE deleted_at IS NULL;
```

- Use `IS NULL` / `IS NOT NULL`, not `= NULL` / `<> NULL`.
- `x <> 1` excludes rows where `x IS NULL`; add explicit `OR x IS NULL` when
  those rows are needed.
- `x NOT IN (1, NULL)` can be unknown even when `x` is 2. Prefer `NOT EXISTS`
  or remove `NULL` values before `NOT IN`.
- `COALESCE(a, b)` supplies a fallback; `NULLIF(a, b)` turns a sentinel value
  into `NULL`; `CASE` handles other conditional logic.
- Use `COUNT(*)` when you need row counts, not a non-NULL check.

## Subqueries and CTEs

- A scalar subquery returns one value per row; a correlated subquery references
  the outer query.
- `EXISTS` / `NOT EXISTS` express existence checks cleanly and usually stop at
  the first match.
- Common table expressions make a query readable without creating a view:

  ```sql
  WITH recent_posts AS (
    SELECT user_id, COUNT(*) AS post_count
    FROM posts
    WHERE created_at >= ?
    GROUP BY user_id
  )
  SELECT u.email, r.post_count
  FROM users AS u
  JOIN recent_posts AS r ON r.user_id = u.id;
  ```

- Recursive CTEs are useful for trees, graphs, and generated sequences:

  ```sql
  WITH RECURSIVE nums(n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM nums WHERE n < 5
  )
  SELECT n FROM nums;
  ```

## Window functions

Window functions compute a value across related rows without removing those
rows.

```sql
SELECT id, user_id, title,
       ROW_NUMBER() OVER (
         PARTITION BY user_id
         ORDER BY created_at DESC, id DESC
       ) AS rn
FROM posts;
```

To keep the latest post per user, wrap the query and filter `rn = 1`. Filtering
the window alias directly in `WHERE` is not valid; the `WHERE` clause runs
before the window value exists.

- `ROW_NUMBER()` assigns 1, 2, 3...; `RANK()` leaves gaps after ties;
  `DENSE_RANK()` does not.
- `LAG()` / `LEAD()` read neighboring rows.
- `SUM(...) OVER (PARTITION BY ... ORDER BY ...)` computes running totals.
- A window may have its own `PARTITION BY`, `ORDER BY`, and frame. Do not add an
  `ORDER BY` to an aggregate window unless you intend cumulative behavior.

## Set operations

- `UNION` removes duplicates; `UNION ALL` keeps them and is usually cheaper.
  Use `UNION ALL` unless deduplication is intentional.
- `INTERSECT` and `EXCEPT` compare result sets. Columns must line up in count
  and compatible types.
- Apply `ORDER BY` and `LIMIT` to the combined result, not to an individual
  branch.

## Writes

```sql
INSERT INTO users (email, created_at) VALUES (?, ?);

UPDATE users SET email = ? WHERE id = ?;

DELETE FROM posts WHERE id = ?;
```

- Every application `UPDATE` and `DELETE` should have an intentional `WHERE`.
- Group related writes in a transaction so either all or none are visible.
  A single SQL statement is atomic on its own.
- `INSERT ... RETURNING` returns inserted rows/keys and is supported by SQLite
  3.35+ and PostgreSQL; it is not standard SQL everywhere. SQLite's docs call
  it an extension.
- UPSERT is written `INSERT ... ON CONFLICT (key) DO UPDATE SET ...` in SQLite
  and PostgreSQL. `excluded` refers to the proposed row. Check the target
  engine's syntax before relying on it.
- Use the driver's `last_insert_rowid()` / returning facility with care:
  `last_insert_rowid()` is per connection and is not safe to read from a
  different pooled connection.

## SQLite dialect differences

- Storage classes are `NULL`, `INTEGER`, `REAL`, `TEXT`, and `BLOB`; normal
  SQLite tables have flexible typing via type affinity. Use `STRICT` tables for
  enforced types. See [sqlite.md](sqlite.md).
- SQLite has no native `DATE`, `DATETIME`, or `BOOLEAN` storage classes. Store
  dates as ISO-8601 text or integers and booleans as 0/1 with conventions.
- `INTEGER PRIMARY KEY` is an alias for the rowid; `AUTOINCREMENT` has extra
  overhead and is not the same as a generic auto-increment column.
- `LIKE` is case-insensitive for ASCII by default; it is not full Unicode case
  folding. The ICU extension adds Unicode-aware behavior.
- SQLite permits bare columns in aggregate queries under some conditions.
  Do not depend on that behavior in portable SQL.
- `RETURNING` is a SQLite extension; UPSERT syntax follows PostgreSQL. Validate
  portability before moving the query to another engine.
- SQLite's default: foreign key enforcement is off and `PRAGMA foreign_keys`
  must be enabled per connection.

## Next

- [sql-design.md](sql-design.md) for schema, index, transaction, migration, and
  security decisions.
- [sqlite.md](sqlite.md) for engine-specific setup and gotchas.
