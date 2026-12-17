# SQLite

> Last verified: 2026-12-17 · Applies to: SQLite 3.55.0 (local CLI 3.54.1) · Status: verified
> Sources: [SQLite](https://sqlite.org/index.html), [Features](https://sqlite.org/features.html), [When To Use](https://sqlite.org/whentouse.html), [Datatypes](https://sqlite.org/datatype3.html), [STRICT tables](https://sqlite.org/stricttables.html), [Foreign keys](https://sqlite.org/foreignkeys.html), [WAL](https://sqlite.org/wal.html), [Transactions](https://sqlite.org/lang_transaction.html), [PRAGMAs](https://sqlite.org/pragma.html), [CLI](https://sqlite.org/cli.html), [Quirks](https://sqlite.org/quirks.html)

SQLite is a small, embedded, serverless SQL database engine implemented as a
C library. The entire database is normally one cross-platform file; there is
no server process and no configuration. It is in the public domain. SQLite is
an appropriate storage engine for local application data, caches, tests,
low-to-medium-traffic sites, analysis, file formats, and other embedded uses.
It is not a drop-in replacement for a client/server RDBMS: write transactions
are serialized per database file, WAL requires processes on the same host, and
there is no database-level user/role system.

SQLite can still back a server-side application when the application shape or
access pattern serializes writes and the database is not shared across
machines. The official [When To Use](https://sqlite.org/whentouse.html) page
explains the tradeoffs.

## Version and runtime checks

The latest official release at verification is **3.55.0** (2026-12-07); the
local `sqlite3` command-line shell is 3.54.1. Embedded copies often lag: local
Node.js 26.13.1 and Python 3.14.10 use 3.54.1, while local Bun 1.4.4 uses
3.53.4.

Always check the database library actually in use:

```sql
SELECT sqlite_version();
SELECT sqlite_compileoption_used('ENABLE_FTS5');
SELECT sqlite_compileoption_used('ENABLE_RTREE');
PRAGMA compile_options;
```

Compile options decide whether FTS5, R*Tree, ICU, math functions, extension
loading, and other features are available. The JSON functions are built into
modern SQLite by default; absence of an `ENABLE_JSON1` compile option does not
mean JSON is unavailable.

## CLI

The `sqlite3` shell is an interactive and scriptable client. Useful commands:

```text
.help
.read script.sql
.import data.csv table_name
.tables
.schema users --indent
.indexes users
.mode box
.headers on
.eqp on
.backup backup.db
.dump
.recover
.load ./extension
.exit
```

- `.dump` emits SQL that can recreate the database; `.backup` uses the backup
  API rather than copying the file.
- `.eqp on` shows `EXPLAIN QUERY PLAN` for subsequent statements.
- `.load` enables runtime extension loading from the shell. The shell enables
  extension loading during setup; applications must enable it explicitly.
- `sqlite3 file.db < script.sql` is useful for CI and scripted setup. Set `.bail
  on` if a script should stop at the first error.

## Types

SQLite has five storage classes: `NULL`, `INTEGER`, `REAL`, `TEXT`, and `BLOB`.
An ordinary table uses **type affinity** based on the declared type name;
values are not rigidly limited to the declared type. For example, a `TEXT`
column can store an integer, and an `INTEGER` column may store text that cannot
be losslessly converted. This flexibility is intentional but surprises people
coming from rigid systems.

- Use `STRICT` tables for new schemas when strict typing is desired:

  ```sql
  CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    email TEXT NOT NULL UNIQUE,
    active INTEGER NOT NULL CHECK (active IN (0, 1)),
    created_at TEXT NOT NULL
  ) STRICT;
  ```

  SQLite 3.37.0 added `STRICT`. Allowed declared types are `INT`, `INTEGER`,
  `REAL`, `TEXT`, `BLOB`, and `ANY`. `ANY` intentionally preserves the
  inserted storage class.

- There is no native boolean: store 0/1 with a `CHECK` or a convention.
- There is no native `DATE`/`DATETIME`: store ISO-8601 text or integer
  epoch/time values and apply a consistent timezone convention.
- Integers are signed 64-bit; `REAL` is IEEE floating point. Avoid floating
  point for exact money values.
- `INTEGER PRIMARY KEY` (not `INT PRIMARY KEY`) is an alias for the internal
  rowid. `AUTOINCREMENT` adds a `sqlite_sequence` table and prevents rowid reuse;
  use it only when that guarantee is required.
- `WITHOUT ROWID` stores rows in the primary-key B-tree. It can suit some
  primary-key-heavy tables, but test the workload and follow the documentation.

## Foreign keys

SQLite supports foreign keys and is compiled with support by default, but
**enforcement is disabled by default** for backwards compatibility. Enable it
per connection, before starting a transaction:

```sql
PRAGMA foreign_keys = ON;
```

- The setting is per connection. A connection pool needs the pragma applied to
  each new connection.
- Changing `PRAGMA foreign_keys` inside a transaction is a no-op.
- SQLite does not automatically index child-side foreign key columns. Create an
  index if you join or delete by them and performance matters.
- `PRAGMA foreign_key_check` can verify existing data.
- `ON DELETE CASCADE` and `ON DELETE RESTRICT` work only when enforcement is on.

## Transactions, WAL, and concurrency

SQLite provides ACID transactions with `BEGIN`, `COMMIT`, and `ROLLBACK`, plus
savepoints. Each write transaction takes a write lock; only one write
transaction can be active per database file, even with WAL.

WAL (write-ahead logging) mode:

```sql
PRAGMA journal_mode = WAL;
```

- Readers and writers can proceed concurrently on the same host; one writer
  still serializes writes.
- WAL requires shared memory and therefore does **not** work across network
  filesystems or machines. All processes using the database must be on the same
  host.
- WAL adds `-wal` and `-shm` files beside the database.
- The WAL journal mode is persistent for a file-backed database; setting it is
  not an every-connection requirement. Do not set it on a per-connection basis
  without understanding the lock implications.
- A connection's `busy_timeout` controls how long SQLite waits for a lock. The
  library default is 0; clients often have their own default. Set it deliberately.

For a write transaction, `BEGIN IMMEDIATE` reserves the write lock up front and
avoids a read-to-write upgrade race. Combine it with a busy timeout and retry
logic where another process can hold the lock. Keep transactions short; do not
hold one across user interaction or network calls.

## Connection setup checklist

```sql
SELECT sqlite_version();
PRAGMA foreign_keys = ON;       -- per connection; before transactions
PRAGMA busy_timeout = 5000;     -- per connection; 5 seconds example
PRAGMA journal_mode = WAL;      -- file-backed databases; persistent
PRAGMA synchronous = NORMAL;    -- optional WAL durability tradeoff
```

- The exact setup differs by driver; see the language notes. SQLx, for example,
  enables foreign keys by default and sets a 5-second busy timeout, while raw
  SQLite defaults foreign keys off and busy timeout to 0.
- `PRAGMA synchronous = NORMAL` with WAL is a common throughput choice, but it
  can lose the most recent committed transaction after a power/OS failure. Use
  the durability setting appropriate to the application.
- Avoid `PRAGMA journal_mode = WAL` for in-memory databases; WAL is relevant to
  file-backed databases.
- After large writes or schema changes, `ANALYZE` refreshes statistics. When
  closing long-lived connections, `PRAGMA optimize` is a convenient way to run
  planner maintenance. Neither replaces reading the query plan for a hot query.

## Useful features

- CTEs and recursive CTEs, window functions, aggregate `FILTER`, and `ORDER BY`
  inside aggregates.
- `UPSERT` (`INSERT ... ON CONFLICT ... DO UPDATE`), `RETURNING` (3.35.0+), and
  `UPDATE ... FROM` (3.33.0+). Some of these are SQLite extensions rather than
  standard SQL.
- Generated columns, partial indexes, expression indexes, and `WITHOUT ROWID`
  tables.
- JSON functions and JSONB, date/time functions, and mathematical functions
  where compiled in.
- FTS5 full-text search and R*Tree spatial indexing as official SQLite
  extensions. See [sqlite-extensions.md](sqlite-extensions.md).
- `ATTACH DATABASE` for multiple database files, and in-memory or temporary
  databases.
- `VACUUM`, `VACUUM INTO`, `PRAGMA integrity_check`, and the online backup API.

## Backups

For a consistent backup use the SQLite online backup API, the CLI `.backup`
command, or `VACUUM INTO`. Do not rely on copying the main database file while
another connection may be writing or while WAL files contain the newest
committed pages. A simple copy is safe only when the database is closed or
quiescent.

`VACUUM` also rebuilds and defragments the file, but it cannot run inside a
transaction and can require substantial free disk space. Keep a verified backup
before destructive maintenance.

## Gotchas

- **Flexible typing**: use `STRICT` tables for new work; explicitly cast or
  validate at boundaries.
- **Foreign keys off by default**: enable once per connection, before
  transactions. SQLx/Node differ from raw SQLite; check driver defaults.
- **`LIKE` case sensitivity**: the default `LIKE` is case-insensitive for ASCII,
  not full Unicode. Use explicit collations, `NOCASE`, or the ICU extension when
  Unicode behavior matters.
- **Aggregate bare columns**: SQLite permits selecting non-grouped columns in
  some aggregate queries. That is non-portable and can produce arbitrary rows;
  do not rely on it.
- **`NULL` and uniqueness**: multiple `NULL`s are allowed in a `UNIQUE` column.
  Use `NOT NULL` if the value is required.
- **`NOT IN` with NULL**: see [sql-fundamentals.md](sql-fundamentals.md).
- **`AUTOINCREMENT`**: not a synonym for "auto-increment"; it prevents rowid
  reuse and has overhead. Plain `INTEGER PRIMARY KEY` already generates keys.
- **`VACUUM` / `PRAGMA foreign_keys`**: both have transaction restrictions.
- **Date handling**: use a consistent stored format and timezone convention;
  SQLite does not enforce one for you.

## Related

- [sql-fundamentals.md](sql-fundamentals.md)
- [sql-design.md](sql-design.md)
- [sqlite-extensions.md](sqlite-extensions.md)
- [SQLite from Rust](sqlite-rust.md), [Python](sqlite-python.md),
  [JavaScript/TypeScript](sqlite-javascript.md), [Go](sqlite-go.md)
