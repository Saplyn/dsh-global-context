# SQLite from JavaScript and TypeScript

> Last verified: 2026-12-17 · Applies to: Node.js 26.13.1, Bun 1.4.4, Deno 2.9.8, better-sqlite3 13.2.0 · Status: verified
> Sources: [Node.js node:sqlite](https://nodejs.org/api/sqlite.html), [Bun SQLite](https://bun.sh/docs/runtime/sqlite), [better-sqlite3](https://github.com/WiseLibs/better-sqlite3), [SQLite transactions](https://sqlite.org/lang_transaction.html), [SQLite pragmas](https://sqlite.org/pragma.html)
>
> Local SQLite versions: Node.js 26.13.1 and Deno 2.9.8 use 3.54.1; Bun 1.4.4 uses 3.53.4. Local Node and Bun builds support FTS5 and R*Tree; check other runtimes.

## Runtime choices

| Runtime / package | Status | Notes |
|---|---|---|
| Node.js `node:sqlite` | Built in; release candidate in Node 26 | No dependency; synchronous API; `Database` class |
| Bun `bun:sqlite` | Built in | High-performance synchronous API; inspired by better-sqlite3 |
| better-sqlite3 13.2.0 | Third-party native addon | Mature synchronous API; v13 requires Node >=22 |
| Deno | Node compatibility | `node:sqlite` works through Deno's Node compatibility in 2.9.8; verify on the target Deno release |

Node.js 26 documents `node:sqlite` as **Stability 1.2 - Release candidate**.
It is available without an experimental flag, but the API can still change. Pin
the Node version in projects that depend on it. `DatabaseSync` is a deprecated
alias for `Database`; use `Database`.

All of these are synchronous APIs. They block the JavaScript thread while a
query or transaction runs. For large queries, bulk work, or long transactions,
use a worker thread or a separate process so the main event loop stays responsive.
SQLite's write lock is still serialized across workers/processes.

## Node.js `node:sqlite`

```js
import { Database } from "node:sqlite";

const db = new Database("app.db", {
  timeout: 5000,              // busy timeout in milliseconds; default 0
  enableForeignKeyConstraints: true, // default true in Node
  // allowExtension: true,     // default false; needed for loadExtension()
});

db.exec("PRAGMA journal_mode = WAL");
db.exec("PRAGMA busy_timeout = 5000");

const insert = db.prepare("INSERT INTO users (email) VALUES (?)");
const result = insert.run("user@example.com");
console.log(result); // { changes, lastInsertRowid }

const rows = db.prepare("SELECT id, email FROM users").all();
console.log(rows);

insert.close();
db.close();
```

- Node's wrapper enables foreign key constraints by default
  (`enableForeignKeyConstraints: true`), unlike raw SQLite. You can still set
  `PRAGMA foreign_keys = ON` explicitly.
- `timeout` defaults to 0; set it or execute `PRAGMA busy_timeout` for
  non-immediate lock handling.
- `{ allowExtension: true }` is required before `db.loadExtension(...)`. If the
  database was constructed with `allowExtension: false`, Node does not allow
  enabling loading later. Extension loading is disabled by default for security.
- Node's type conversion is not SQLite's SQL intuition:
  - JavaScript numbers are written as `REAL`, even when integral.
  - Use `BigInt` for 64-bit integer IDs, and enable `readBigInts` on the database
    or statement when reading them back.
  - Booleans are written as integers 0/1.
  - `undefined` binds as `NULL` (or is treated as an omitted named parameter).
- Use `statement.iterate()` for streaming rows when the result may be large.
  Statements created with `prepare()` should be closed when done.
- `node:sqlite` is a built-in compiled SQLite, not a driver for a separate
  server. Check `SELECT sqlite_version()` and `PRAGMA compile_options` if you need
  a specific feature.
- Keep one connection per thread/worker unless you deliberately serialize access.

## Bun `bun:sqlite`

```js
import { Database } from "bun:sqlite";

const db = new Database("app.db");
db.run("PRAGMA foreign_keys = ON");
db.run("PRAGMA busy_timeout = 5000");

const rows = db.query("SELECT id, email FROM users").all();
const insert = db.prepare("INSERT INTO users (email) VALUES (?)");
insert.run("user@example.com");

insert.finalize();
db.close();
```

- Bun's API is synchronous, modeled closely on better-sqlite3. `db.query()`
  returns a cached prepared statement; `db.prepare()` creates one.
- Bun supports named and positional parameters, transactions, JS-defined SQL
  functions/aggregates/window functions, and BLOBs as `Uint8Array`.
- `db.loadExtension()` loads an extension. On macOS, Bun uses Apple's system
  SQLite by default, which may not support extensions; Bun can be pointed at a
  custom SQLite library. Check the Bun docs for the current mechanism before
  relying on extension loading.
- Check the bundled SQLite version at runtime; Bun's bundled copy can differ
  from the OS or Node copy.

## better-sqlite3

```js
import Database from "better-sqlite3";

const db = new Database("app.db");
db.pragma("journal_mode = WAL");
db.pragma("foreign_keys = ON");

const insert = db.prepare("INSERT INTO users (email) VALUES (?)");
insert.run("user@example.com");

const user = db.prepare("SELECT id, email FROM users WHERE id = ?").get(1);
const tx = db.transaction((rows) => {
  for (const row of rows) insert.run(row.email);
});
tx([{ email: "a@example.com" }, { email: "b@example.com" }]);
```

- better-sqlite3 is a synchronous native addon with a mature ecosystem. It has
  `.prepare()`, `.transaction()`, `.pragma()`, and `.loadExtension()`.
- Transaction functions must be synchronous. Do not use an `async` function as a
  `.transaction()` callback.
- In a Node project that already has the runtime's built-in module, prefer
  `node:sqlite` for zero dependencies unless you need better-sqlite3 features or
  support for older Node. better-sqlite3 13 requires Node 22 or later.
- TypeScript users may need type declarations for better-sqlite3; check the
  package's current type story rather than assuming it ships types.

## Deno

Deno 2.9.8 supports `node:sqlite` through Node compatibility (locally verified):

```js
import { Database } from "node:sqlite";
const db = new Database(":memory:");
console.log(db.prepare("SELECT sqlite_version() AS v").get());
```

This is Node-compatibility support, not a Deno-native SQLite API. Check the Deno
version and compatibility docs before relying on it in production. Deno's
permission model applies to file access.

## Transactions and concurrency

- Wrap related writes in a transaction. In better-sqlite3/Bun, use the
  driver's transaction helper or explicit `BEGIN`/`COMMIT` statements. In
  Node's `node:sqlite`, use `db.exec("BEGIN IMMEDIATE")` plus explicit commit or
  rollback when you need manual transaction control, or use a transaction
  helper from your query layer.
- Do not use raw `COMMIT`/`ROLLBACK` inside better-sqlite3's `.transaction()`
  callback. Also avoid mixing the helper with manually managed transactions.
- SQLite allows one writer at a time. WAL permits concurrent reads and writes
  on one host, but not parallel writes. Long synchronous transactions can block
  the whole event loop in Node/Bun/Deno.
- Use `PRAGMA journal_mode = WAL` for file-backed databases, set
  `busy_timeout`, and keep write transactions short. See [sqlite.md](sqlite.md).

## ORMs and query builders

Drizzle ORM, Kysely, and Prisma are common layers above a SQLite driver. They add
a query builder, migrations, or schema tooling, but they still inherit the
driver's synchronous/locking behavior. Check which driver the ORM uses, where it
opens connections, and whether it applies connection pragmas.

## Practical checklist

1. Choose Node built-in SQLite for zero-dependency Node 26 projects; use
   better-sqlite3 for a mature API, older Node, or features you need.
2. Set `busy_timeout` and WAL deliberately; check driver defaults.
3. Use prepared statements and positional/named parameters; never interpolate
   untrusted input.
4. Use `BigInt` for 64-bit integers and avoid JS number precision errors.
5. Keep synchronous DB work off the event loop when it is long-running.
6. Use one connection per worker/thread or serialize access.
7. Only load trusted extensions and only enable extension loading when needed.
