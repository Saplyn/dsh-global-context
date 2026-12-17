# Control flow, Option/Result, and iterators

> Last verified: 2026-12-17 · Applies to: Rust 1.100.1 (2024 edition) · Status: verified
> Sources: [The Book: pattern matching](https://doc.rust-lang.org/book/ch06-00-enums.html), [The Book: iterators and closures](https://doc.rust-lang.org/book/ch13-00-functional-features.html), [std::iter](https://doc.rust-lang.org/std/iter/), [Rust by Example](https://doc.rust-lang.org/rust-by-example/)

## Control-flow toolbox

### `if let` and `while let`

```rust
if let Some(value) = maybe_value {
    use_value(value);
}

while let Some(item) = iter.next() {
    handle(item);
}
```

### `let ... else` (1.65+)

The `else` branch must diverge: `return`, `break`, `continue`, `panic!`, or
`unreachable!`.

```rust
fn parse_flag(s: &str) -> Result<bool, &'static str> {
    let Some(c) = s.chars().next() else {
        return Err("empty string");
    };
    Ok(c == '1')
}
```

Use it for a guard-like unwrap: if the pattern matches, continue; otherwise exit
the function or loop. When both branches are meaningful, `match` is clearer.

### `match`, guards, and bindings

```rust
match message {
    Message::Ping(id) => reply_pong(id),
    Message::Data(bytes) if bytes.is_empty() => skip(),
    Message::Data(bytes) => handle(bytes),
}
```

- Use `match` when you need to handle every case and destructure the data. Use
  `if let` when only one case matters.
- `matches!(value, Pattern)` evaluates to a bool.
- `@` binds the whole value while also destructuring it:
  `Some(n @ 1..=10)`.
- A `match` on a bool is usually just an `if`.
- For an external `#[non_exhaustive]` enum, include a `_` arm.
- Modern match-ergonomics rules are edition-sensitive; avoid unnecessary
  `ref`/`ref mut` patterns.

Newer syntax: let chains (`if let ... && ...`) are stable in the 2024 edition
since 1.88, and `if let` guards in match arms are stable since 1.95. See
[modern-rust.md](modern-rust.md).

## Flowing through `Option` and `Result`

Use `?` and combinators instead of nested `match`:

```rust
fn parse_port(input: Option<&str>) -> Result<u16, &'static str> {
    let raw = input.ok_or("missing port")?;
    let port: u16 = raw.parse().map_err(|_| "port is not a number")?;
    if port == 0 {
        return Err("port cannot be 0");
    }
    Ok(port)
}
```

- Keep the success path in the main body and return early on failure.
- `and_then` chains fallible transformations; `or_else` replaces a failure;
  `map_or` supplies a default; `filter` narrows an `Option`.
- `inspect` / `inspect_err` observe a value without changing it.
- `?` on an `Option` requires an `Option` return type; `?` on a `Result`
  requires a `Result` return type. Convert with `.ok()?` or `.ok_or(...)?` when
  crossing the two.
- Do not reach for `Result<_, Box<dyn Error + Send + Sync>>` merely to avoid
  defining an error type. It is acceptable at a coarse boundary; see
  [errors.md](errors.md).

The full `Option`/`Result` decision table is in
[cheatsheet.md](cheatsheet.md).

## Iterators

```rust
let total: u32 = readings.iter().map(|r| r.value).sum();
let online: Vec<_> = devices.iter().filter(|d| d.is_online()).collect();
let names: Vec<&str> = devices.iter().map(|d| d.name.as_str()).collect();
```

### Traversal

| Intent | Write | Avoid |
|---|---|---|
| Read-only traversal | `for x in &v` | Indexing `for i in 0..v.len()` |
| Mutate elements | `for x in &mut v` | Index assignment |
| Consume | `for x in v` | Unnecessary `into_iter()` |
| Index plus value | `.iter().enumerate()` | A manual counter |
| Adjacent items | `.windows(2)` | Manual `i - 1` indexing |
| Groups of N | `.chunks(n)` / `.chunks_exact(n)` | Manual modulo and slicing |
| Two sequences in parallel | `.zip(other)` | A manual double index |
| Find and transform | `.find_map(f)` | Finding and then `unwrap` |
| Borrowed to owned | `.copied()` / `.cloned()` | A manual dereference closure |

### Common adapters

| Task | Adapter |
|---|---|
| Transform | `.map(f)` |
| Filter | `.filter(f)` / `.filter_map(f)` |
| Flatten | `.flatten()` / `.flat_map(f)` |
| Accumulate | `.fold(init, f)` / `.reduce(f)` |
| Fallible accumulation | `.try_fold(init, f)` / `.try_for_each(f)` |
| Take / skip | `.take(n)` / `.skip(n)` |
| Take/skip while | `.take_while(pred)` / `.skip_while(pred)` |
| Look ahead | `.peekable()` |
| Reverse | `.rev()` |
| Concatenate | `.chain(other)` |
| Remove adjacent duplicates | `.dedup()` (sort first) |
| All / any | `.all(pred)` / `.any(pred)` |
| Count / sum / min / max | `.count()` / `.sum()` / `.min()` / `.max()` |
| Collect | `.collect::<Vec<_>>()`, `.collect::<String>()`, `.collect::<HashMap<_, _>>()` |
| Split | `.partition(pred)` / `.unzip()` |

### Collecting fallible values

```rust
// Stops at the first error and yields the vector on success.
let numbers: Vec<u32> = strings
    .iter()
    .map(|s| s.parse())
    .collect::<Result<_, _>>()?;

// Any parse failure becomes None.
let numbers: Option<Vec<u32>> = strings.iter().map(|s| s.parse().ok()).collect();
```

- The target of `collect` usually needs a type annotation somewhere; put it on
  the binding or on `collect`.
- A common string join is
  `items.iter().map(...).collect::<Vec<_>>().join(", ")`; `itertools` provides
  `.join(", ")` directly if the crate is already present.
- Parse lines in a pipeline:

```rust
fn parse_nonempty(lines: &[&str]) -> Result<Vec<u32>, std::num::ParseIntError> {
    lines
        .iter()
        .map(|s| s.trim())
        .filter(|s| !s.is_empty())
        .map(str::parse)
        .collect()
}
```

### When a loop is clearer

Iterator chains fit straight-line transforms, filters, and collection. If the
logic needs nested transformations, early `break`, or mutation of several
collections, write a `for` or `while` loop. Readability beats a longer chain.

## Collections in practice

### Entry API

```rust
use std::collections::HashMap;

let mut counts: HashMap<&str, usize> = HashMap::new();
for word in words {
    *counts.entry(word).or_insert(0) += 1;
}
```

- `entry(key).or_insert(value)` / `.or_insert_with(...)` / `.or_default()` /
  `.and_modify(...)` avoid a separate lookup.
- Do not write `if !map.contains_key(&key) { map.insert(key, value) }`; it
  performs an extra lookup.

### Sorting

```rust
items.sort_unstable_by_key(|item| item.addr);
floats.sort_by(|a, b| a.total_cmp(b));
items.sort_by_key(|item| item.name.clone());
items.binary_search_by_key(&addr, |item| item.addr);
```

- Use `sort_*` when equal elements must keep their relative order;
  `sort_unstable_*` is often faster.
- Comparison closures receive references; do not allocate inside them.
- `binary_search*` requires the collection to be sorted by the same key.
- `dedup_by_key` removes only adjacent duplicates; sort by that key first.

### Mutating collections

- `retain` / `retain_mut` remove in place.
- `drain(..)` removes a range and yields the elements.
- `Vec::with_capacity(n)` avoids reallocation when the final size is known.
- `extend` appends an iterator; prefer it to a loop of `push`.
- Do not `push` to a collection while a `for` loop holds a borrow of it.

### Generating without a generator

```rust
let mut n = 0;
let evens = std::iter::from_fn(move || {
    let value = n;
    n += 2;
    (value < 10).then_some(value)
});
```

## Closures in passing

```rust
items.retain(|x| x.active);
values.sort_by_key(|v| v.rank);
let found = map.get(&key).copied().unwrap_or_default();
```

- Accept `impl Fn(...)` for a generic callback, `impl FnMut(...)` when it mutates
  captured state, and `impl FnOnce(...)` when it consumes them.
- Closures borrow by default; use `move` when passing them to threads or async
  tasks.
- A closure that returns a captured value must own that value. Returning a
  closure that borrows a local will not compile.
- `?` inside a closure only propagates if the closure itself returns
  `Result`/`Option`.

## Iterator pitfalls

- Iterators are lazy. A chain without `collect`, a loop, or some other consumer
  does nothing; side effects inside `map` may never run.
- `iter()` yields `&T`; `iter_mut()` yields `&mut T`; `into_iter()` yields `T`
  (and on a reference, it yields references).
- An `.unwrap()` inside an iterator over untrusted data turns bad input into a
  panic. Use `collect::<Result<...>>()` or explicitly collect failures.
- `enumerate()` produces `usize`; convert with `u16::try_from(i)` when a fixed
  width is required.
- `chunks_exact(n)` guarantees each chunk's length. Converting a chunk to an
  array with `try_into().unwrap()` is reasonable only when the input length is
  controlled and the invariant is documented.
- `Option` and `Result` are iterable: they yield zero or one item. This can
  simplify concatenation with `.into_iter().flatten()`.

## Sources

- [The Rust Programming Language: enums and pattern matching](https://doc.rust-lang.org/book/ch06-00-enums.html)
- [The Rust Programming Language: iterators and closures](https://doc.rust-lang.org/book/ch13-00-functional-features.html)
- [std::iter](https://doc.rust-lang.org/std/iter/) and [Iterator methods](https://doc.rust-lang.org/std/iter/trait.Iterator.html)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [itertools](https://docs.rs/itertools/)
