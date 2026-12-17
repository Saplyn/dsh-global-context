# SQLite from Rust

> Last verified: 2026-12-17 · Applies to: SQLx 0.9.1, rusqlite 0.44.0, SQLite 3.55.0 · Status: verified
> Sources: [SQLx SQLite driver](https://docs.rs/sqlx/latest/sqlx/sqlite/index.html), [SqliteConnectOptions](https://docs.rs/sqlx/latest/sqlx/sqlite/struct.SqliteConnectOptions.html), [SQLx query! offline mode](https://docs.rs/sqlx/latest/sqlx/macro.query.html), [rusqlite](https://docs.rs/rusqlite/latest/rusqlite/), [SQLx crate](https://crates.io/crates/sqlx), [rusqlite crate](https://crates.io/crates/rusqlite)
>
> Current versions at verification: `sqlx 0.9.1`, `sqlx-cli 0.9.1`, `rusqlite 0.44.0`.

SQLite has two common Rust paths: **SQLx** for async applications, pooled
connections, migrations, and compile-time checked query macros; **rusqlite**
for a synchronous, direct embedding of the SQLite C API.

SQLx is an async SQL toolkit, not an ORM. rusqlite is a synchronous wrapper and
API. Both ultimately use `libsqlite3-sys`; only one version of that crate may be
present in the dependency tree.

## SQLx

### Cargo setup

```toml
[dependencies]
sqlx = { version = "0.9", features = ["runtime-tokio", "sqlite"] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

- The `sqlite` feature selects SQLite support and bundled SQLite through
  `libsqlite3-sys`; building it needs a C toolchain. Use `sqlite-unbundled` to
  link a system SQLite instead.
- `runtime-tokio` selects Tokio. `macros` and `migrate` are default features in
  0.9.1; add them explicitly if you disable default features.
- SQLx 0.9.1 accepts a range of `libsqlite3-sys` versions so it can coexist with
  another crate such as rusqlite. If Cargo cannot select a compatible version,
  pin `libsqlite3-sys` deliberately rather than relying on a duplicate.
- The bundled SQLite may be newer than the system library and can move with a
  `cargo update`. Check the version and compile options at runtime if extension
  availability matters.

### Connection

SQLx accepts these SQLite URL forms:

```text
sqlite::memory:                 in-memory database
sqlite:app.db                   file relative to the current directory
sqlite://app.db                 file relative to the current directory
sqlite:///abs/path/app.db       absolute path
sqlite://app.db?mode=ro         read-only file
```

Use `SqliteConnectOptions` when you need a database URL and explicit
configuration:

```rust
use std::{str::FromStr, time::Duration};
use sqlx::sqlite::{SqliteConnectOptions, SqliteJournalMode, SqlitePool};

let options = SqliteConnectOptions::from_str("sqlite://app.db")?
    .create_if_missing(true)
    .foreign_keys(true)
    .busy_timeout(Duration::from_secs(5))
    .journal_mode(SqliteJournalMode::Wal);

let pool = SqlitePool::connect_with(options).await?;
```

Important SQLx defaults at verification:

- `foreign_keys` is **enabled by default** for SQLx's SQLite driver, unlike raw
  SQLite.
- `busy_timeout` defaults to 5 seconds.
- `journal_mode` is not set by default; set WAL explicitly for file databases.
- `create_if_missing` is `false` by default. Pass `mode=rwc` or use
  `.create_if_missing(true)` if the application may create the file.
- Statement cache capacity defaults to 100.

Because pragmas are connection-level, use `SqliteConnectOptions` for settings
that must apply to every pooled connection.

### Queries

Runtime SQL:

```rust
let row = sqlx::query_as::<_, (i64, String)>(
    "SELECT id, email FROM users WHERE id = ?"
)
.bind(id)
.fetch_one(&pool)
.await?;
```

Compile-time checked SQL:

```rust
#[derive(sqlx::FromRow)]
struct User { id: i64, email: String }

let row = sqlx::query_as!(User, "SELECT id, email FROM users WHERE id = ?", id)
    .fetch_one(&pool)
    .await?;
```

- `sqlx::query!`/`query_as!` check the query against a real schema at compile
  time. The SQL must be a string literal (or a concatenation of literals), and
  the build needs a `DATABASE_URL` or committed offline metadata.
- Use runtime `query`/`query_as` for dynamic SQL, generated SQL, and cases where
  build-time database access is undesirable.
- `query_scalar!` is useful for one-column, one-value results. `query_file!`
  reads a query from a file. See the current macro docs for the complete set.
- SQLite type affinity is flexible; `STRICT` tables and explicit casts reduce
  runtime type surprises. `last_insert_rowid()` is connection-local.

### Migrations

```rust
sqlx::migrate!("./migrations").run(&pool).await?;
```

SQLx's migration directory is resolved relative to `Cargo.toml` (the workspace
root in a workspace). The `sqlx`/`sqlx-cli` 0.9.1 tooling can create and run
migrations; the macro embeds them in the binary. Do not edit migrations that
have already been applied in shared data.

### Offline compile-time checks

From the SQLx documentation:

1. Install `sqlx-cli` (0.9.1 here).
2. With `DATABASE_URL` set (or in `.env`) and the database available, run
   `cargo sqlx prepare`.
3. Commit the generated `.sqlx` directory at the workspace root.
4. Build without `DATABASE_URL` set so SQLx uses the offline data.
5. In CI, run `cargo sqlx prepare --check`.

### Transactions and extension loading

- Use `pool.begin().await?` for a transaction and commit explicitly. SQLite
  permits only one writer at a time; a larger pool does not make writes parallel.
- Set `busy_timeout` and WAL to handle lock waits and read concurrency. See
  [sqlite.md](sqlite.md).
- SQLx's `sqlite` feature includes extension-loading support and
  `SqliteConnectOptions` exposes `.extension()` and
  `.extension_with_entrypoint()`. The extension must be trusted and compatible
  with the bundled SQLite. See [sqlite-extensions.md](sqlite-extensions.md).

## rusqlite

### Cargo setup

```toml
[dependencies]
rusqlite = { version = "0.44", features = ["bundled"] }
```

- `bundled` compiles SQLite from source and statically links it. Remove it to
  use the system library. `bundled-full` enables a wider bundled feature set.
- Add the `load_extension` feature when runtime extension loading is required.
- rusqlite 0.44.0's new connections default to a 5-second busy timeout. Verify
  library/pragma settings in code rather than assuming every version has the
  same default.

### Connection and queries

```rust
use rusqlite::{params, Connection};
use std::time::Duration;

let mut conn = Connection::open("app.db")?;
conn.busy_timeout(Duration::from_secs(5))?;
conn.pragma_update(None, "foreign_keys", "ON")?;
conn.pragma_update(None, "journal_mode", "WAL")?;

let tx = conn.transaction()?;
tx.execute(
    "INSERT INTO users (email) VALUES (?1)",
    params!["user@example.com"],
)?;
tx.commit()?;
```

- `Connection::open` opens (and creates, if needed) a file; use
  `Connection::open_in_memory()` for an in-memory database.
- `pragma_update` changes connection settings. Use `PRAGMA foreign_key_check`
  and other pragmas as needed; foreign keys are **off by default** in SQLite,
  so set them explicitly.
- Use `prepare` and `query_map`/`query_row` for repeated queries. Parameter
  placeholders avoid SQL injection.
- For extension loading, enable the `load_extension` feature and use the
  `LoadExtensionGuard` / `load_extension` APIs. Clearly avoid loading untrusted
  libraries.

### Blocking and concurrency

- rusqlite is synchronous. Do not run long queries or synchronous transactions
  directly on an async runtime worker; use a dedicated blocking thread
  (`tokio::task::spawn_blocking`) or a blocking-friendly wrapper.
- A `rusqlite::Connection` is not `Sync`. Use one connection per worker/thread
  or a connection pool, and keep SQLite's single-writer limitation in mind.
- WAL improves read/write concurrency on one host, but not concurrent writes.

## Choosing between them

| Need | Better fit |
|---|---|
| Async application (Tokio), pooled connections, compile-time checked queries, migrations | SQLx |
| Synchronous CLI, embedded tool, minimal dependency surface, direct control over the C API | rusqlite |
| ORM-style models and schema generation | Diesel or SeaORM, not SQLx |

For ORMs, check which SQLite driver they use and how they handle pragmas and
migrations. Diesel is synchronous; SeaORM is async. Both are separate from the
drivers above and should be evaluated against the project rather than assumed.
