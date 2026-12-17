# SQLite from Python

> Last verified: 2026-12-17 · Applies to: Python 3.14.10, stdlib `sqlite3` with SQLite 3.54.1, SQLAlchemy 2.1.10 · Status: verified
> Sources: [Python sqlite3](https://docs.python.org/3/library/sqlite3.html), [SQLAlchemy SQLite dialects](https://docs.sqlalchemy.org/en/20/dialects/sqlite.html), [SQLite pragmas](https://sqlite.org/pragma.html), [SQLite foreign keys](https://sqlite.org/foreignkeys.html)
>
> Current versions at verification: Python 3.14.10, SQLAlchemy 2.1.10. Python's stdlib module is a binding to the SQLite library built into the Python wrapper.

`sqlite3` is in the Python standard library, so a normal Python process can use
SQLite without an external dependency. SQLAlchemy 2.1.10 is the common ORM/query
layer; it uses a SQLite driver under the hood.

## Connect and configure

```python
import sqlite3

con = sqlite3.connect("app.db", autocommit=False)

# autocommit=False opens a transaction immediately. Connection pragmas that are
# no-ops inside a transaction (notably foreign_keys) must be set before that.
con.autocommit = True
con.execute("PRAGMA foreign_keys = ON")
con.execute("PRAGMA journal_mode = WAL")
con.execute("PRAGMA busy_timeout = 5000")
con.autocommit = False

con.row_factory = sqlite3.Row
```

- Python 3.12 added `Connection.autocommit`; the current default is
  `LEGACY_TRANSACTION_CONTROL`, and the docs say the default will change to
  `False` in a future Python. Set it explicitly for new code.
- **Pitfall:** with `autocommit=False`, the connection has an open transaction at
  connect time. `PRAGMA foreign_keys = ON` is a no-op while a transaction is
  open, so running it after `connect(..., autocommit=False)` silently leaves
  enforcement off. Enable connection pragmas while `autocommit=True`, then switch
  to `autocommit=False` (as above), or use explicit transaction control.
- `PRAGMA foreign_keys` is per connection and off by default in SQLite. This
  Python workaround was verified locally with Python 3.14.10: the FK was
  enforced after setting it while autocommit was true.
- `connect()` has a `timeout` parameter (default 5.0 seconds) for the SQLite busy
  timeout. `PRAGMA busy_timeout` sets it explicitly.
- Check the bundled library with `sqlite3.sqlite_version` or
  `SELECT sqlite_version()`. It is not guaranteed to match the system CLI.

Other connection forms:

```python
# SQLite URI mode; uri=True enables "file:" URI handling.
con = sqlite3.connect("file:app.db?mode=ro", uri=True)

# Shared, named in-memory database for multiple connections in one process.
con = sqlite3.connect("file:shared?mode=memory&cache=shared", uri=True)
```

## Queries and transactions

```python
try:
    with con:  # commit on success, roll back on exception; does not close
        con.execute(
            "INSERT INTO users (email) VALUES (?)",
            ("user@example.com",),
        )
    row = con.execute(
        "SELECT id, email FROM users WHERE id = ?",
        (user_id,),
    ).fetchone()
    if row is not None:
        print(row["id"], row["email"])
finally:
    con.close()
```

- Use `?` positional placeholders or named placeholders such as `:email` with a
  dict. Never build SQL with f-strings from untrusted input.
- `executemany()` is for repeated inserts/updates. It does not replace the need
  for a transaction when the batch must be atomic.
- `with con:` commits or rolls back a transaction but **does not close** the
  connection. Close it explicitly (or use `contextlib.closing`).
- `sqlite3.Row` gives key access and is tuple-like. Set `row_factory` per
  connection; it is not a global setting.
- `Connection.in_transaction` tells you whether a transaction is active.
- `sqlite3` statements return cursors; for multi-statement scripts, use
  `executescript()`. `executescript()` commits any pending transaction first,
  which matters when mixing it with explicit transactions.

## Threads and connections

- The default `check_same_thread=True` prevents using a connection from another
  thread. Prefer a separate connection per thread, especially with SQLite's
  single-writer model.
- `check_same_thread=False` only removes Python's guard; it does not make a
  connection thread-safe. If you share one, you must serialize access.
- An in-memory database is private to a connection unless shared by URI; a
  shared in-memory database disappears when the last connection closes.
- SQLite writes serialize. A Python thread pool does not create parallel
  write throughput; use WAL and a busy timeout, and keep transactions short.

## Extension loading

```python
con = sqlite3.connect("app.db")
con.enable_load_extension(True)
con.load_extension("./my_extension")
con.enable_load_extension(False)
```

- CPython must be built with loadable SQLite extensions enabled
  (`--enable-loadable-sqlite-extensions`); otherwise the API raises.
- Loading is native code. Only load trusted extensions, and disable it again
  after use. See [sqlite-extensions.md](sqlite-extensions.md).

## ORM layer: SQLAlchemy

- `create_engine("sqlite:///app.db")` uses a SQLite file relative to the process
  working directory; prefer an absolute path for servers whose working directory
  can change. SQLAlchemy 2.1.10 uses the SQLite dialect and a DBAPI driver
  (`sqlite3` by default).
- SQLAlchemy does not make SQLite a multi-writer server. Connection pragmas such
  as `foreign_keys` and WAL still need to be set per connection (often with an
  engine `connect` event); do not assume the ORM enables FK enforcement.
- For async SQLAlchemy, the `aiosqlite` dialect is a separate dependency; SQLite
  itself remains a single-writer database.
- SQLAlchemy URLs and some connection settings differ between versions. Check the
  current dialect documentation before configuring pooling or
  `check_same_thread`.

## Practical checklist

1. Use a file path or a deliberate URI; avoid accidental path depending on CWD.
2. Set foreign keys and WAL during connection setup, before transactions.
3. Keep write transactions short; handle `sqlite3.OperationalError` /
   `database is locked` with a retry policy.
4. Bind parameters; never interpolate SQL.
5. Use one connection per thread or serialize shared access.
6. Close connections; keep `.sqlite` and its WAL files in a safe directory.
7. Check `sqlite3.sqlite_version` and compile options if extensions matter.
