# SQLite from Go

> Last verified: 2026-12-17 · Applies to: Go 1.27.4, modernc.org/sqlite 1.64.0, mattn/go-sqlite3 1.14.55 · Status: verified
> Sources: [database/sql](https://pkg.go.dev/database/sql), [modernc.org/sqlite](https://pkg.go.dev/modernc.org/sqlite), [mattn/go-sqlite3](https://pkg.go.dev/github.com/mattn/go-sqlite3), [SQLite pragmas](https://sqlite.org/pragma.html), [SQLite WAL](https://sqlite.org/wal.html)
>
> Current module versions at verification: `modernc.org/sqlite v1.64.0`, `github.com/mattn/go-sqlite3 v1.14.55`, `zombiezen.com/go/sqlite v1.4.2`.

Go normally accesses SQLite through `database/sql` and a driver. The two common
drivers are:

| Driver | Import / driver name | Tradeoff |
|---|---|---|
| `modernc.org/sqlite` | blank import; `sql.Open("sqlite", dsn)` | Pure Go, no CGO; easy cross-compilation; good default for portable builds |
| `github.com/mattn/go-sqlite3` | blank import; `sql.Open("sqlite3", dsn)` | Mature CGO driver; needs a C compiler; extension features use build tags |
| `zombiezen.com/go/sqlite` | separate low-level API | Alternative wrapper with its own connection pool; evaluate per project |

## modernc.org/sqlite

```go
package main

import (
    "database/sql"
    "fmt"

    _ "modernc.org/sqlite"
)

func main() {
    dsn := "file:app.db?mode=rwc" +
        "&_pragma=busy_timeout(5000)" +
        "&_pragma=foreign_keys(1)" +
        "&_pragma=journal_mode(WAL)"

    db, err := sql.Open("sqlite", dsn)
    if err != nil {
        panic(err)
    }
    defer db.Close()

    // sql.Open is lazy; Ping forces a connection and validates the DSN.
    if err := db.Ping(); err != nil {
        panic(err)
    }

    var version string
    if err := db.QueryRow("SELECT sqlite_version()").Scan(&version); err != nil {
        panic(err)
    }
    fmt.Println(version)
}
```

- `_pragma` values are executed as SQL text with `PRAGMA` prepended, so each
  setting applies to every new connection made from the DSN. Use a trusted DSN;
  do not build one from untrusted input.
- Modernc 1.64 also accepts mattn-compatible shorthand keys such as
  `_busy_timeout=5000`, `_foreign_keys=on`, and `_journal_mode=WAL`. The explicit
  `_pragma=...` form is clearer about what runs.
- Use a `file:` URI when you need SQLite's own URI options (`mode`, `cache`,
  `immutable`, and so on). A plain file path with a query has driver-specific
  handling; modernc treats query parameters on plain paths differently from
  `file:` URIs.
- `sql.Open` does not establish a connection. `Ping`, a query, or a transaction
  does. DSN errors may not surface until that first connection.

## mattn/go-sqlite3

```go
import (
    "database/sql"
    _ "github.com/mattn/go-sqlite3"
)

db, err := sql.Open(
    "sqlite3",
    "file:app.db?_foreign_keys=on&_busy_timeout=5000&_journal_mode=WAL&_txlock=immediate",
)
```

- The driver name is `sqlite3`.
- It uses CGO; a C compiler and libc/headers must be available at build time.
- `_txlock=immediate` makes driver-managed transactions take a write lock up
  front; choose it deliberately for write-heavy applications.
- Build tags enable optional SQLite features. For example, the README documents
  `-tags "sqlite_fts5"` for FTS5 and other tags for ICU, JSON1, and secure
  delete. Check the driver's current feature list rather than assuming a tag.
- The driver supports connection options such as `_foreign_keys`, `_fk`,
  `_busy_timeout`, `_journal_mode`, `_synchronous`, and `_txlock`.

## Connection pool and transactions

- Use one `*sql.DB` for the application. It is a pool, not a single connection.
- SQLite permits one writer at a time. Adding more open connections does not
  create parallel write capacity; it can increase lock waits. Use WAL,
  `busy_timeout`, and short transactions. In some workloads a single writer
  connection or an application-level serialization queue is appropriate.
- `db.SetMaxOpenConns(...)` controls the pool. A limit of 1 avoids some lock
  contention but also serializes reads; measure before choosing it.
- PRAGMAs are per connection. Put settings needed by every connection in the
  DSN rather than issuing `PRAGMA foreign_keys = ON` once through `db.Exec`.
- Use `database/sql` transactions and `context` for cancellation:

  ```go
  tx, err := db.BeginTx(ctx, nil)
  if err != nil {
      return err
  }
  defer tx.Rollback() // safe no-op after a successful Commit

  if _, err := tx.ExecContext(ctx, "INSERT INTO users (email) VALUES (?)", email); err != nil {
      return err
  }
  return tx.Commit()
  ```

- For read-only work, use `QueryContext`/`QueryRowContext` and close rows
  promptly.
- Check `SELECT sqlite_version()` and `PRAGMA compile_options` if an extension
  or feature is required. Driver builds differ.

## Extensions in Go drivers

- `mattn/go-sqlite3` exposes optional SQLite features through build tags; see
  its feature list for FTS5, ICU, JSON1, and others.
- `modernc.org/sqlite` documents SQLite compile-time options and a pure-Go
  virtual-table API. Loading C extensions is driver/build dependent; verify the
  current API and plan for cross-compilation.
- General extension loading and security guidance is in
  [sqlite-extensions.md](sqlite-extensions.md).

## Practical checklist

1. Prefer `modernc.org/sqlite` when CGO is undesirable; choose mattn when its C
   feature set or ecosystem fit is needed.
2. Configure pragmas via per-connection DSN options, not a one-time `db.Exec`.
3. Use `Ping` at startup to validate the DSN and driver.
4. Keep transactions short and handle SQLite lock contention with WAL plus a
   busy timeout.
5. Check driver build tags when an extension feature is required.
