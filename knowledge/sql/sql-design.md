# SQL design, indexes, and transactions

> Last verified: 2026-12-17 · Applies to: SQL and SQLite 3.55.0 · Status: verified
> Sources: [SQLite CREATE TABLE](https://sqlite.org/lang_createtable.html), [foreign keys](https://sqlite.org/foreignkeys.html), [transactions](https://sqlite.org/lang_transaction.html), [WAL](https://sqlite.org/wal.html), [partial indexes](https://sqlite.org/partialindex.html), [expression indexes](https://sqlite.org/expridx.html), [query planner](https://sqlite.org/queryplanner.html), [Use The Index, Luke](https://use-the-index-luke.com/)

## Schema design

- Start from entities and relationships. Each table should have a primary key
  and a clear owner of each fact. Do not store the same fact in multiple places
  without a reason.
- Normalize enough to remove repeated groups and update anomalies; denormalize
  only with a measured read performance reason and a plan to keep copies
  consistent. Chasing a normalization rule without considering queries is not
  a design.
- Put data invariants in constraints (`NOT NULL`, `UNIQUE`, `CHECK`, foreign
  keys). Constraints are cheaper to maintain than application checks and catch
  script/manual writes too.
- Prefer small, stable column types. Avoid floats for money; use integer minor
  units or a fixed-point/decimal representation with an explicit rule.
- Choose a consistent date/time representation (ISO-8601 text or integer
  epoch) and a timezone convention. SQLite has no date column type.
- Keep lookup values in a reference table or enforce a small set with a `CHECK`.
  Do not encode an unbounded list in a single column.
- Use explicit `ON DELETE` / `ON UPDATE` actions on foreign keys. Remember that
  SQLite only enforces them when `PRAGMA foreign_keys = ON` is set on the
  connection, and SQLite does not automatically create indexes on foreign key
  columns.
- In SQLite, prefer `STRICT` tables for new schemas. Flexible typing remains
  the default for legacy tables and is a frequent source of comparison and
  migration bugs.

## Indexes

- Index the columns used for equality/range predicates, joins, and ordering.
  An index is a sorted structure; it helps when the query can use a prefix of
  its columns.
- For a composite index, put equality columns first, then range/order columns.
  For `WHERE user_id = ? ORDER BY created_at DESC`, `(user_id, created_at)` is
  the useful order. The leftmost-prefix rule applies.
- A covering index includes the selected columns and can answer the query
  without visiting the table. Do not duplicate every column as an index; too
  many indexes slow writes and use space.
- Partial indexes fit selective predicates:

  ```sql
  CREATE INDEX posts_active_recent
  ON posts(user_id, created_at)
  WHERE deleted_at IS NULL;
  ```

  The query must include a compatible predicate for SQLite to use the partial
  index.

- Expression indexes help when the query consistently transforms a value:

  ```sql
  CREATE INDEX users_email_nocase ON users(email COLLATE NOCASE);
  ```

  Function-wrapped columns such as `WHERE lower(email) = ?` cannot use the
  plain `email` index unless a matching expression index exists.
- Avoid leading-wildcard `LIKE '%text'` searches on large tables; ordinary
  B-tree indexes cannot use them. Use FTS5 for full-text search.
- Run `ANALYZE` and/or `PRAGMA optimize` to refresh statistics after significant
  data or schema changes. Keep statistics honest when the planner choice
  matters.
- Inspect plans with `EXPLAIN QUERY PLAN`. Look for full-table `SCAN` where an
  index should work, `USE TEMP B-TREE`, and joins in an unexpected order.
  `SCAN` is not automatically bad on a small or mostly-read table.

## Transactions and concurrency

- Wrap multi-statement invariants in a transaction. A single statement is
  already atomic; keep transactions short and do not hold one across network
  calls, UI waits, or unrelated work.
- SQLite allows one writer at a time. WAL mode lets readers and writers proceed
  concurrently on the same host, but it does not make writes parallel and it
  does not work over a network filesystem. See [sqlite.md](sqlite.md).
- For SQLite write transactions, consider `BEGIN IMMEDIATE`: it reserves the
  write lock up front and helps avoid a read-to-write upgrade race. Handle
  `SQLITE_BUSY` with a busy timeout and retry policy; the lock is not a
  distributed lock.
- Set `PRAGMA foreign_keys = ON` before beginning the transaction that relies
  on it. Changing it inside a transaction is a no-op.
- Use savepoints for nested work, but avoid long nested transactions and
  suppressing errors that roll back the transaction.
- `PRAGMA busy_timeout` is per connection; a pool can have many connections
  each needing the same PRAGMAs.

## Query performance

- Use parameterized queries and prepared statements; repeatedly preparing the
  same SQL wastes work. The driver's statement cache or explicit prepared
  statements help in hot paths.
- Select only needed columns. Wide rows and `SELECT *` can increase I/O and
  prevent covering-index use.
- Avoid N+1 queries: fetch related rows with a join/`IN` batch, or preload in
  one query, rather than issuing one query per parent row.
- For bulk writes, use one transaction and `executemany`/prepared `INSERT`s.
  Dropping and recreating nonessential indexes can speed a one-time load, but
  do it inside a controlled migration and validate afterward.
- Use `EXISTS` for existence rather than fetching rows and checking in the
  application. Prefer `UNION ALL` when duplicates are acceptable.
- For large result sets, use keyset pagination rather than large `OFFSET`s.
- SQLite constraints and triggers are real schema behavior; if a trigger is
  the reason for an unexpected write, read it and test it like code.

## Migrations and backups

- Version every schema change. Do not edit an already-applied migration in a
  shared database; write a new one.
- Test migrations on a copy of production-like data, not just an empty schema.
  Foreign key violations and type conversions often appear only with real rows.
- SQLite's `ALTER TABLE` support is narrower than larger databases'. For
  complex rewrites, follow the official table-rebuild procedure and handle
  foreign keys and dependent objects explicitly.
- Run `PRAGMA foreign_key_check` and `PRAGMA integrity_check` after risky
  migrations.
- Back up before destructive work with the SQLite backup API, the CLI
  `.backup` command, or `VACUUM INTO`. Do not copy a live database file while
  WAL files may contain the newest committed pages.

## Security

- Bind every value with placeholders. Parameter binding does not protect
  identifiers (table/column names), directions, or operators; allowlist those
  in the application.
- Do not load extensions from untrusted paths. SQLite extensions are native
  code with the application's privileges.
- Use file permissions and OS access control; SQLite has no database user/role
  system like a client/server RDBMS.
- Treat an `ATTACH` path and a driver DSN as privileged inputs. Some drivers
  accept PRAGMAs or SQL in connection strings; validate configuration.
- Keep database backups and data exports within the same privacy boundary as
  the database.

## Next

- [sql-fundamentals.md](sql-fundamentals.md) for query language basics.
- [sqlite.md](sqlite.md) for engine behavior and connection setup.
