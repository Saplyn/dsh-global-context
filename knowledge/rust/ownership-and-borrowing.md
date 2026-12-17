# Ownership, borrowing, and sharing

> Last verified: 2026-12-17 · Applies to: Rust 1.100.1 (2024 edition) · Status: verified
> Sources: [The Book: ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html), [The Book: lifetimes](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html), [std::borrow::Cow](https://doc.rust-lang.org/std/borrow/enum.Cow.html), [Rust API Guidelines: flexibility](https://rust-lang.github.io/api-guidelines/flexibility.html)

## Decision order (cheap to expensive)

1. **Shared borrow** `&T` / `&str` / `&[T]` — the default for read-only use.
2. **Mutable borrow** `&mut T` — when mutation is needed but ownership stays.
3. **Own it** `String` / `Vec<T>` / `T` — when storing it, returning new data,
   crossing scopes or threads, or needing `'static`.
4. **`Cow<'a, T>`** — when the result is sometimes borrowed and sometimes
   allocated.
5. **Shared ownership** `Rc` / `Arc` plus `RefCell` / `Mutex` / atomics — only
   when shared ownership or interior mutability is genuinely required.
6. **`unsafe`** — last resort; see [unsafe-and-ffi.md](unsafe-and-ffi.md).

Borrowing is the default, but cloning a cheap value for clarity is fine. Do not
turn an API into a lifetime puzzle just to save an allocation.

## Parameters and fields

```rust
use std::path::Path;

// Read-only text: &str is enough; do not take &String.
fn label(name: &str) -> String {
    format!("item:{name}")
}

// Read-only bytes: &[T], not &Vec<T>.
fn checksum(bytes: &[u8]) -> u32 {
    bytes.iter().map(|&b| u32::from(b)).sum()
}

// Paths: accept anything that behaves like a path.
fn load(path: impl AsRef<Path>) -> std::io::Result<Vec<u8>> {
    std::fs::read(path)
}

// Store the value: then the field owns it.
struct Item {
    name: String,
    id: u32,
}
```

| Need | Parameter | Field |
|---|---|---|
| Read-only text | `&str` | `String` |
| Owned text | `String` | `String` |
| Read-only sequence | `&[T]` | `Vec<T>` |
| Path | `impl AsRef<Path>` or `&Path` | `PathBuf` |
| Iterate any collection | `impl IntoIterator<Item = T>` | — |
| Callback | `impl Fn(...)` or `F: Fn(...)` | `Box<dyn Fn(...)>` if stored |

- `impl From<&str> for X` style conversions are usually better than a pile of
  overloaded constructors.
- Accept `&T` when you only read it. Accept `T` when you must keep it, return
  it, or move it across threads; do not clone silently inside the function.
- `impl Into<String>` parameters are convenient but can make inference harder
  and signatures noisier. Internal helpers are often clearer with `&str` or
  `String`; public APIs can choose flexibility deliberately.

## Lifetimes

- Let the compiler elide lifetimes when it can. Add `'a` only when the compiler
  needs the relationship spelled out.
- A returned reference must borrow from an argument or from `self`:

```rust
fn file_name(path: &Path) -> Option<&str> {
    path.file_name().and_then(|s| s.to_str())
}
```

- Returning a reference to a local is rejected (E0515); return the owned value
  or an owned iterator/closure instead.
- A struct holding a borrow needs a lifetime parameter:

```rust
struct View<'a> {
    name: &'a str,
}
```

- `'static` means the value cannot borrow local data. It is common for spawned
  threads, `tokio::spawn`, and boxed trait objects. Fix it with `move` closures
  and owned data (often `Arc`) rather than sprinkling `'static` everywhere.
- Lifetimes describe relationships, not simply "how long a value lives". If a
  lifetime is hard to name, first ask whether the value should own its data.
- Edition 2024 changed return-position `impl Trait` capture rules so that
  hidden types capture all in-scope lifetimes by default. Use explicit
  `+ use<...>` bounds (1.82+) when precise control is needed; see
  [modern-rust.md](modern-rust.md).

## Borrow-checker techniques

| Symptom or need | Usual fix |
|---|---|
| Mutate two disjoint parts of a slice | `split_at_mut`, field decomposition, `iter_mut()` |
| Need to use a value while it is borrowed | End the earlier borrow's scope first; copy out the value; restructure |
| Modify a collection while iterating | Collect indices/values first; `retain_mut`, `drain`, or `split_at_mut` |
| Take a value and leave a default | `std::mem::take`, `Option::take`, `Option::replace` |
| Borrow `self` while reading another field | Destructure/borrow fields separately; take out the needed field first |
| Genuine shared mutation | `Rc<RefCell<T>>` / `Arc<Mutex<T>>`, or redesign ownership |
| A borrow lives too long | Return owned data; use `Cow`; shorten the borrow |

```rust
fn split_in_half(buf: &mut [u8]) -> (&mut [u8], &mut [u8]) {
    let mid = buf.len() / 2;
    buf.split_at_mut(mid)
}

struct Job;

struct Worker {
    pending: Vec<Job>,
}

impl Worker {
    fn take_pending(&mut self) -> Vec<Job> {
        std::mem::take(&mut self.pending)
    }
}
```

- For a `HashMap` lookup-then-insert, use the entry API
  (`entry(key).or_insert_with(...)`), not `contains_key` followed by `insert`.
- Do not mutate a collection while a `for` loop holds a borrow of it. Collect
  the work first or use `retain` / `drain`.
- When the borrow checker refuses a clean design, check whether ownership
  should transfer. Reach for `RefCell` or `Mutex` only after that.

## `Cow`: borrow or own

```rust
use std::borrow::Cow;

fn normalize(name: &str) -> Cow<'_, str> {
    if name.bytes().all(|b| b.is_ascii_lowercase()) {
        Cow::Borrowed(name)
    } else {
        Cow::Owned(name.to_ascii_lowercase())
    }
}
```

- Useful for parsing, cleaning, and defaults where most inputs need no
  allocation. It is common in deserialization as `Cow<'de, str>`.
- The caller can use `&*cow` or `&cow`; call `into_owned()` when an owned
  `'static` value is required.
- Storing `Cow` in a struct adds a lifetime parameter; most structs are simpler
  with `String`.

## Smart pointers and interior mutability

| Type | Threads | Use | Cost and caveat |
|---|---|---|---|
| `Box<T>` | Follows `T` | Single-owner heap allocation; recursive types; trait objects | Allocation and indirection |
| `Rc<T>` | Single-thread | Shared read-only ownership | `!Send + !Sync`; cycles leak unless broken with `Weak` |
| `Arc<T>` | Multi-thread | Shared read-only ownership | Atomic counters; `T` must be `Send + Sync` to share across threads |
| `RefCell<T>` | Single-thread | Runtime-checked interior mutability | Panics on conflicting borrows; guards cannot overlap |
| `Cell<T>` | Single-thread | Interior mutability without handing out references | `get` requires `Copy`; `set`/`replace` work for any `T` |
| `Mutex<T>` | Multi-thread | Mutual exclusion | Poisoning; keep the critical section short; never hold across `.await` |
| `RwLock<T>` | Multi-thread | Many readers, occasional writer | Writer fairness and poisoning depend on implementation; std also poisons |
| `OnceLock<T>` / `LazyLock<T>` | Multi-thread | One-time global initialization | Standard-library replacements for many lazy/once cells |
| `Cow<T>` | — | Borrowed or owned | See above |
| `Pin<P>` | — | Self-referential values and futures | Avoid manual use unless writing low-level or unsafe code |

- `Rc<RefCell<T>>` is the single-threaded "shared mutable state" pair;
  `Arc<Mutex<T>>` is the cross-thread version. Prefer message passing when you
  can move ownership instead of sharing it.
- `Arc<str>`, `Arc<[u8]>`, and `Arc<Vec<T>>` are useful for shared read-only
  data. `Arc<T>` still allows interior mutation if `T` does.
- `Arc::clone(&x)` makes it explicit that only the handle is copied. Either
  style is idiomatic; be consistent within a module.
- `Deref` makes `Arc<T>` look like `&T`; do not leak `Arc` into a public API
  unless shared ownership is part of the contract.
- For global mutable state prefer `OnceLock`/`LazyLock` for immutable
  initialization, atomics for counters, or `Mutex`/`RwLock`. Do not use
  `static mut`; edition 2024 denies references to it.

```rust
use std::sync::{Arc, Mutex};

let state = Arc::new(Mutex::new(0u64));
let state2 = Arc::clone(&state);
let handle = std::thread::spawn(move || {
    *state2.lock().unwrap() += 1;
});
handle.join().unwrap();
```

`lock().unwrap()` is fine in an example. Library code should decide whether a
poisoned lock is an error to propagate or a value to recover, and should not
panic while holding a lock.

## Closures: `Fn`, `FnMut`, `FnOnce`

- `Fn`: callable repeatedly, captures by shared reference.
- `FnMut`: callable repeatedly, may mutate captured state.
- `FnOnce`: callable once, may consume captured state.
- Closures capture by reference by default; `move` captures by value. Use
  `move` for threads, async tasks, and returned closures.
- Accept `impl Fn(...)` to monomorphize per closure, or `&dyn Fn(...)` to share
  one type and reduce monomorphization. Store closures as
  `Box<dyn Fn(...) + ...>`.
- A closure that borrows a local cannot outlive that local:

```rust
fn make_adder(n: i32) -> impl Fn(i32) -> i32 {
    move |x| x + n
}

fn apply(f: impl Fn(i32) -> i32, x: i32) -> i32 {
    f(x)
}
```

- In a thread or async task, clone the `Arc` first and move the clone into the
  closure; do not move the only handle you still need.

## Common borrow errors

| Error | Usual cause | Fix |
|---|---|---|
| cannot borrow as mutable because it is also borrowed as immutable | Overlapping shared and mutable borrows | End the earlier borrow; copy out; restructure |
| cannot borrow as mutable more than once | Two overlapping mutable borrows | Sequence the operations; use `split_at_mut` |
| did not live long enough | A borrow outlives its data | Return owned data; shorten the borrow; move owned data into closures |
| use of moved value | Ownership already transferred | Borrow, clone if cheap/correct, or return ownership |
| lifetime may not live long enough | Declared lifetime relationship is wrong | Check whether the value should be owned |
| cannot be sent between threads safely | Capture of `Rc`/`RefCell` or non-`'static` data | Use `Arc`/`Mutex`; move owned data; see [async-and-concurrency.md](async-and-concurrency.md) |

## Sources

- [The Rust Programming Language: understanding ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)
- [The Rust Programming Language: lifetimes](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html)
- [The Rust Programming Language: smart pointers](https://doc.rust-lang.org/book/ch15-00-smart-pointers.html)
- [std::borrow::Cow](https://doc.rust-lang.org/std/borrow/enum.Cow.html)
- [Rust API Guidelines: flexibility](https://rust-lang.github.io/api-guidelines/flexibility.html)
- [Effective Rust: references and lifetimes](https://www.lurklurk.org/effective-rust/references.html)
