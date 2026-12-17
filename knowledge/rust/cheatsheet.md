# Rust cheatsheet

> Last verified: 2026-12-17 · Applies to: Rust 1.100.1 (2024 edition) · Status: verified
> Sources: [The Book](https://doc.rust-lang.org/book/), [Rust by Example](https://doc.rust-lang.org/rust-by-example/), [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/), [std](https://doc.rust-lang.org/std/)

Decision tables for common choices. The linked topic notes carry the caveats and
the full sources.

## Parameters, fields, returns

| Need | Function parameter | Field / return |
|---|---|---|
| Read-only text | `&str` | `String` when owning |
| Read-only bytes or sequence | `&[T]` | `Vec<T>` when owning |
| Traverse any iterable | `impl IntoIterator<Item = T>` | — |
| Filesystem path | `impl AsRef<Path>` or `&Path` | `PathBuf` when owning |
| Read-only struct | `&T` | `T` when owning |
| Mutate | `&mut T` | — |
| Consume or convert | `self` or `T` | — |
| Borrow or own | — | `Cow<'a, str>` |
| Callback | `impl Fn(...)` / `&dyn Fn(...)` | `Box<dyn Fn(...)>` when stored |
| Shared read across threads | `&T` or `Arc<T>` | `Arc<T>` (where `T: Send + Sync`) |

- Avoid `&String`, `&Vec<T>`, and `&PathBuf` in parameters; use the borrowed
  form. Do not over-genericize an API for a hypothetical caller.
- A returned reference must borrow from a parameter or `self`; otherwise return
  owned data.
- Take ownership when you store the value or need `'static`; do not silently
  clone inside the function.
- Constructors return `Self`; fallible constructors return `Result<Self, E>` or
  use `try_new` / `from_*`.

## Option and Result

| Goal | Write |
|---|---|
| Turn `None` into an error | `opt.ok_or_else(Error::missing)?` |
| Map `Some` | `.map(f)` |
| Fallible transform | `.and_then(f)` |
| Cheap default | `.unwrap_or(default)` |
| Computed default | `.unwrap_or_else(f)` / `.unwrap_or_default()` |
| Early return when missing | `let Some(x) = opt else { return ...; };` |
| Borrow the inner value | `.as_deref()` / `.as_ref()` |
| Take and leave `None` | `.take()` |
| Boolean check | `.is_some_and(f)` / `.is_none_or(f)` |
| Inspect without changing | `.inspect(f)` / `.inspect_err(f)` |
| Collect fallible items | `.collect::<Result<Vec<_>, _>>()?` |
| Chain several `Option`s | `let x = a? + b?;` in a function returning `Option` |

## Iterators

| Goal | Write |
|---|---|
| Iterate by reference | `for x in &v` |
| Iterate mutably | `for x in &mut v` |
| Consume | `for x in v` |
| Index and value | `.iter().enumerate()` |
| Adjacent items or groups | `.windows(n)` / `.chunks(n)` / `.chunks_exact(n)` |
| Filter and transform | `.filter_map(f)` |
| References to owned values | `.copied()` / `.cloned()` |
| Find or locate | `.find(f)` / `.find_map(f)` / `.position(f)` |
| All or any | `.all(f)` / `.any(f)` |
| Accumulate | `.fold(init, f)` / `.try_fold(init, f)` / `.reduce(f)` |
| Split | `.partition(f)` / `.unzip()` |
| Sort | `sort_unstable_by_key(f)`; `sort_by_key(f)` when stability matters |
| Remove adjacent duplicates | `.dedup()` / `.dedup_by_key(f)` after sorting |
| Remove or keep in place | `.retain(f)` / `.retain_mut(f)` |
| Drain a range | `.drain(range)` |

- Iterators are lazy; a chain does nothing until consumed.
- Use a `for` loop when there is complex `break`/`continue`/`return` logic or
  multiple output collections. Rust does not require every loop to be a chain.
- Do not index in a loop (`for i in 0..v.len()`) when an iterator expresses the
  intent.
- `iter()` yields `&T`, `iter_mut()` yields `&mut T`, and `into_iter()` yields
  `T` (depending on the receiver).

## Error handling

| Situation | Use |
|---|---|
| Library public error | A structured enum (`thiserror::Error` or a manual impl), often `#[non_exhaustive]` |
| Application or binary | `anyhow::Result<T>` plus `.context(...)` / `.with_context(...)` |
| Errors crossing threads or `.await` | Types that are `Send + Sync + 'static` |
| `Option` to error | `.ok_or_else(Error::missing)?` |
| Add field or path context | `.map_err` into a variant carrying `source`, or `anyhow::Context` |
| Broken parameter or internal invariant | `panic!`, `assert!`, `expect("reason")` |
| Tests and examples | `unwrap` / `expect` are acceptable |
| File, network, parsing, or user input failure | Return `Result`, do not unwrap |

- Keep the `source()` chain; do not flatten errors with `.to_string()` at each
  layer.
- `Box<dyn Error>` is not `Send`; async and threaded boundaries usually need
  `Box<dyn Error + Send + Sync>` or a concrete error.
- Do not use `Result<T, String>` as a library error type.

## Conversions and common traits

| Trait | Use |
|---|---|
| `From<T>` / `TryFrom<T>` | Infallible / fallible conversion; implement `From`, let the blanket impl provide `Into` |
| `FromStr` | Parse from a string; choose a concrete `Err` |
| `AsRef<T>` / `AsMut<T>` | Zero-cost borrowed view; useful for flexible parameters, easy to overuse |
| `Deref` / `DerefMut` | Smart pointers and collection wrappers only; not inheritance |
| `Default` | Natural default; `#[default]` on an enum variant |
| `FromIterator`, `Extend`, `IntoIterator` | Collection interoperability |
| `Display` / `Debug` | User-facing / developer-facing formatting; public types should implement `Debug` |
| `Copy` | Cheap, resource-free values only |
| `Eq`, `Hash`, `Ord` | Equality, hashing, ordering; floating-point types complicate `Eq`/`Hash` |

## Concurrency

| Situation | Tool |
|---|---|
| Single-thread shared mutability | `Rc<RefCell<T>>` |
| Cross-thread shared mutability | `Arc<Mutex<T>>` / `Arc<RwLock<T>>` |
| Counters and flags | `Arc<AtomicUsize>` / `AtomicBool` |
| Transfer ownership between threads | `std::sync::mpsc`, `crossbeam-channel`, or a tokio channel |
| One-time global initialization | `OnceLock` / `LazyLock` |
| CPU-bound parallelism | `rayon` or a thread pool |
| Large amounts of async I/O | `tokio` (pick one runtime) |
| Blocking work inside async | `tokio::task::spawn_blocking` |

- Spawned closures and futures usually need `move` and `'static`; clone the
  `Arc` before moving it in.
- A `std::sync::MutexGuard` is not `Send`; do not hold it across `.await`.
- Keep critical sections short; do not do I/O or long computation under a lock.
- Prefer message passing over shared mutable state when ownership can move.

## Naming

| Item | Convention | Example |
|---|---|---|
| Modules, functions, variables | `snake_case` | `read_u16` |
| Types and traits | `UpperCamelCase`, acronyms as words | `TcpLink`, `Ipv4Addr` |
| Constants and statics | `SCREAMING_SNAKE_CASE` | `MAX_DEVICES` |
| Borrowed conversion | `as_` | `as_slice`, `as_str` |
| Consuming conversion | `into_` | `into_inner`, `into_bytes` |
| Allocating or computing conversion | `to_` | `to_string`, `to_bytes` |
| Constructors | `new`, `with_*`, `from_*`, `try_from_*` | `Vec::with_capacity` |
| Boolean queries | `is_*` / `has_*` | `is_empty`, `has_parent` |
| Iteration | `iter`, `iter_mut`, `into_iter` | Collection methods |
| Getter | The field name without `get_` | `len()`, `id()` |

## Everyday commands

```bash
cargo check --workspace --all-targets
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --all -- --check
cargo test --workspace
cargo doc --workspace --no-deps
cargo tree -d
```

See [cargo-and-tooling.md](cargo-and-tooling.md) for the wider toolchain.

## High-cost mistakes

- `&String` / `&Vec<T>` / `&PathBuf` parameters where `&str` / `&[T]` / `&Path`
  would do.
- `Result<T, String>` or `Box<dyn Error>` in a library's public API.
- `unwrap()` on untrusted input or on file, network, or parse results.
- Cloning to silence the borrow checker without reconsidering ownership.
- Holding a std mutex guard across `.await`.
- Using `Deref` to imitate inheritance.
- Mixing async runtimes, or adding async to a straightforward blocking CLI.
