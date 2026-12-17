# SQLite extensions

> Last verified: 2026-12-17 · Applies to: SQLite 3.55.0 (official Vec1 0.8) · Status: verified
> Sources: [Loadable Extensions](https://sqlite.org/loadext.html), [official ext directory](https://sqlite.org/src/dir?ci=trunk&name=ext), [ext README](https://sqlite.org/src/doc/trunk/ext/README.md), [FTS5](https://sqlite.org/fts5.html), [FTS3](https://sqlite.org/fts3.html), [R*Tree](https://sqlite.org/rtree.html), [JSON functions](https://sqlite.org/json1.html), [ICU](https://sqlite.org/src/dir?ci=trunk&name=ext/icu), [Session](https://sqlite.org/sessionintro.html), [RBU](https://sqlite.org/rbu.html), [Recovery](https://sqlite.org/recovery.html), [Vec1](https://sqlite.org/vec1), [Percentile](https://sqlite.org/percentile.html), [Decimal/IEEE754](https://sqlite.org/floatingpoint.html)
>
> Verified: SQLite has extensions. The [official ext directory](https://sqlite.org/src/dir?ci=trunk&name=ext) contains FTS3, FTS5, ICU, R*Tree, session, RBU, recover, expert, Vec1, misc, and platform bindings.

SQLite extensions add features that are not part of the minimal core. An
extension can add scalar, aggregate, or window functions; collations; virtual
tables; and VFSes (storage backends). Extensions can be compiled statically
into the library/application or loaded at runtime.

The main forms are:

- **Built-in core features**: JSON/JSONB functions, CTEs, window functions,
  UPSERT, RETURNING, partial/expression indexes, and so on. These are not
  separate extensions to enable in a modern build.
- **Compile-time optional extensions**: FTS3/FTS5, R*Tree, ICU, and others whose
  code is in the SQLite source but is selected by compile flags such as
  `SQLITE_ENABLE_FTS5` and `SQLITE_ENABLE_RTREE`.
- **Run-time loadable extensions**: shared libraries (`.so`, `.dylib`, `.dll`)
  loaded with the C API, the SQL `load_extension()` function, or the CLI
  `.load` command. Loadable extensions are not automatically trusted or enabled.
- **Standalone tools**: for example `sqldiff`, `sqlite3_analyzer`, and
  `sqlite3_rsync` ship with releases as separate tools rather than as a
  loadable SQL extension.

## The official extensions

The [source-tree ext directory](https://sqlite.org/src/dir?ci=trunk&name=ext)
is the authoritative catalog. Current subdirectories include `fts3`, `fts5`,
`icu`, `rtree`, `session`, `rbu`, `recover`, `expert`, `vec1`, `misc`, and
platform bindings such as `jni` and `wasm`. Most subdirectories are one
extension; `misc` contains a collection of smaller single-file extensions.

| Extension | What it provides | Default availability |
|---|---|---|
| JSON/JSONB functions | `json_*`, `jsonb_*`, `json_each`, operators; querying and generating JSON | Built into modern SQLite, no load needed |
| FTS5 / FTS3 | Full-text search virtual tables, ranking, tokenizers | FTS5 is in the amalgamation but compile-time optional; check build flags |
| R*Tree | Spatial index virtual tables for bounding boxes | Compile-time optional; check build flags |
| ICU | Unicode case mapping, LIKE, collations, and REGEXP support | Requires compiling with ICU; not in a plain build |
| Vec1 0.8 | Approximate nearest-neighbor (ANN) vector search with L2/cosine distances | Official loadable extension in the source tree; build it yourself; uses AVX2/NEON |
| Session | Changesets and patchsets for recording/applying row changes | Compile-time extension (`SQLITE_ENABLE_SESSION`); not a default loadable module |
| RBU | Resumable bulk update for large schema/content migrations | C API and CLI; not necessarily present in every build |
| Recovery | Salvage data from a corrupt database via `.recover` or the C API | Built into the SQLite source/tooling; CLI `.recover` |
| Expert | Proposes indexes based on a database and a set of queries | Official C API in `ext/expert`; not a loadable module in normal builds |
| `misc` | Small extensions such as `series`, `csv`, `fileio`, `spellfix`, `percentile`, `decimal`, `base64`, `sha1`/`shathree`, `regexp`, `compress`, `eval` | Build/load individually; not built into a standard library |

FTS5 and R*Tree are the most commonly used extensions. FTS5 performance is
usually much better than `LIKE '%term%'` for full-text search. R*Tree is for
low-dimensional spatial indexing; Vec1 is for high-dimensional ANN search.
Vec1 is not the same as the third-party `sqlite-vec` extension.

## Checking availability

```sql
SELECT sqlite_version();
SELECT sqlite_compileoption_used('ENABLE_FTS5');
SELECT sqlite_compileoption_used('ENABLE_RTREE');
PRAGMA compile_options;
```

- A compile option being absent does not always mean the feature is absent; use
  `PRAGMA compile_options` and try the feature.
- `JSON` is built into modern SQLite even though there is no meaningful
  `ENABLE_JSON1` compile-time check in current builds.
- Extension loading can be disabled at compile time with
  `SQLITE_OMIT_LOAD_EXTENSION`; check `PRAGMA compile_options`.
- Different language runtimes bundle different SQLite builds. Node/Python on
  this machine report FTS5 and R*Tree; that is not a guarantee for every Node,
  Python, Bun, Go, or Rust build.

## Loading an extension

From the CLI:

```text
sqlite3 app.db
.load ./my_extension
```

The CLI enables extension loading for its own connection, so `.load` works
without an extra switch. Applications must enable extension loading explicitly
before using the SQL function or C API. In C, the relevant APIs include
`sqlite3_enable_load_extension()` and
`sqlite3_db_config(db, SQLITE_DBCONFIG_ENABLE_LOAD_EXTENSION, 1, NULL)`;
the SQL function is `load_extension(X[, entry_point])`.

- A runtime extension must be compatible with the SQLite ABI, platform, and
  architecture of the process loading it. A mismatched `.so`/`.dylib`/`.dll` is
  not portable across SQLite builds.
- The extension loader guesses the entry point (`sqlite3_extension_init`, then
  `sqlite3_<name>_init`) unless an entry point is supplied.
- Static linking and loading at runtime have different deployment implications;
  static linking avoids shipping a separate shared library but requires building
  it into the application.
- **Security:** extensions are native code with the application's privileges.
  Load only trusted binaries. If the application does not need extensions,
  disable extension loading. Do not treat a database file as permission to load
  arbitrary code.

### Binding support

| Binding | Extension loading |
|---|---|
| Rust SQLx | SQLite driver's `sqlite`/`sqlite-load-extension` feature; `SqliteConnectOptions` exposes extension methods. Bundled SQLite and feature flags must line up. |
| Rust rusqlite | `load_extension` Cargo feature; enable/load through the connection API. |
| Python `sqlite3` | `Connection.enable_load_extension(True)` then `.load_extension(path)`; the Python build must be compiled with extension support (`--enable-loadable-sqlite-extensions` in CPython builds). |
| Node `node:sqlite` | Pass `{ allowExtension: true }` when constructing `Database`; then `database.loadExtension(path[, entryPoint])`. Default is false. |
| Bun `bun:sqlite` | `db.loadExtension(...)`; on macOS Bun uses Apple's SQLite by default, which may not support extensions; it can be pointed at a custom SQLite library. |
| better-sqlite3 | `database.loadExtension(path[, entryPoint])`. |
| Go drivers | Driver/build dependent; check the driver's documentation and build tags. |
| CLI | `.load` is enabled by the shell. |

## Examples

FTS5:

```sql
CREATE VIRTUAL TABLE notes USING fts5(title, body);
INSERT INTO notes(title, body) VALUES ('SQLite guide', 'full-text search with fts5');

SELECT title, bm25(notes) AS rank
FROM notes
WHERE notes MATCH 'fts5'
ORDER BY rank;
```

- FTS5 supports external-content tables, tokenizers (including trigram for
  substring-like search), and ranking functions. It is not a drop-in replacement
  for arbitrary SQL semantics; design the virtual table for the search use case.
- For simple substring searches on small data, `LIKE` may be enough. For large
  text search workloads, use FTS5.

JSON:

```sql
SELECT json_extract('{"a": 1, "b": [2, 3]}', '$.b[1]') AS value;
```

- JSON functions are built in. Use `json_each`/`json_tree` for table-valued
  decomposition, and JSONB for a binary representation.
- Consider generated columns plus indexes for frequently queried JSON fields.

R*Tree:

```sql
CREATE VIRTUAL TABLE boxes USING rtree(id, minX, maxX, minY, maxY);
```

- R*Tree indexes rectangles/boxes in low dimensions. It does not tokenize text
  or perform nearest-neighbor vector search. Vec1 is the official ANN vector
  extension, while third-party `sqlite-vec` is another option.

Vec1:

- Build from the official `ext/vec1` source or the full source tree; it is a
  loadable virtual-table extension, not part of a standard distribution.
- Supports L2 and cosine distance, uses IVFADC with OPQ, and uses SIMD on x86/ARM.
- Read the current [Vec1 page](https://sqlite.org/vec1) and its manual before
  choosing it; it is version 0.8 and is still evolving.

## Third-party extensions

These are separate projects, not SQLite official extensions. Examples:

- [SpatiaLite](https://www.gaia-gis.it/fossil/libspatialite/index) — geospatial
  functions and virtual tables.
- [sqlite-vec](https://github.com/asg017/sqlite-vec) — vector search extension.
- [SQLean](https://github.com/nalgeon/sqlean) — a collection of utility
  extensions.

Third-party extensions have their own build, ABI, license, and security
requirements. Confirm compatibility with the exact SQLite version linked into
the application, not only with the operating system.

## Related

- [sqlite.md](sqlite.md) — engine basics, compile options, and transaction rules.
- [sqlite-rust.md](sqlite-rust.md), [sqlite-python.md](sqlite-python.md),
  [sqlite-javascript.md](sqlite-javascript.md), [sqlite-go.md](sqlite-go.md) —
  driver-specific setup.
