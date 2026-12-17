# Modern Rust and edition 2024

> Last verified: 2026-12-17 · Applies to: Rust 1.100.1 (2024 edition) · Status: verified
> Sources: [The Rust Edition Guide](https://doc.rust-lang.org/edition-guide/), [Rust Release Notes](https://doc.rust-lang.org/stable/releases.html), [The Book: editions](https://doc.rust-lang.org/book/appendix-05-editions.html), [Rust Blog](https://blog.rust-lang.org/), [releases.rs](https://releases.rs/)

Verified on `rustc 1.100.1` and `cargo 1.100.1`. Examples assume the 2024
edition. Using a newer feature raises the minimum supported Rust version
(MSRV); declare it with `rust-version` when publishing a library.

## Stable features worth knowing

| Feature | Since | Use |
|---|---|---|
| `let ... else` | 1.65 | Early return while destructuring |
| `std::sync::OnceLock` | 1.70 | One-time initialization with explicit `get_or_init` |
| C string literal `c"..."` | 1.77 | FFI strings without manual NUL handling |
| `std::mem::offset_of!` | 1.77 | Field-offset assertions and FFI layout |
| `std::sync::LazyLock` | 1.80 | Lazily initialized static values |
| `#[expect(lint, reason = "...")]` | 1.81 | Suppress a lint and warn if it stops triggering |
| `Option::is_none_or` | 1.82 | `None` or a predicate over the value |
| `impl Trait + use<...>` | 1.82 | Precise lifetime capture for opaque return types |
| Edition 2024 | 1.85 | See the next section |
| Async closures, `AsyncFn*` | 1.85 | Callbacks that return futures borrowing their captures |
| Let chains | 1.88 (2024 only) | Chain `let` patterns in `if`/`while` with `&&` |
| `if let` guards on match arms | 1.95 | Pattern test in a match guard |
| `cfg_select!` | 1.95 | Compile-time selection between cfg predicates |
| Named never type `!` | 1.100 | Infallible results and diverging functions; `Infallible` is now an alias for `!` |
| `std::mem::DropGuard` | 1.100 | Ad-hoc cleanup or rollback on scope exit |
| `trim_prefix` / `trim_suffix` | 1.100 | Remove optional prefixes/suffixes on `str`, slices, and `Path` |
| Custom allocators | 1.100 | Advanced allocation control; not needed by ordinary code |
| Cargo lints and unused-dependency check | 1.100 | See [cargo-and-tooling.md](cargo-and-tooling.md) |

Some syntax carries an edition requirement independent of the compiler version:
let chains are stable only in the 2024 edition.

## Edition 2024 changes to account for

### Language and safety

- `unsafe extern` blocks are required, and attributes such as `#[no_mangle]`,
  `#[export_name]`, and `#[link_section]` must be written as `#[unsafe(...)]`.
- References to `static mut` are denied. Use an atomic, `Mutex`/`RwLock`, or
  `OnceLock` instead.
- `unsafe_op_in_unsafe_fn` warns by default, so unsafe operations inside an
  `unsafe fn` still need explicit unsafe blocks. See
  [unsafe-and-ffi.md](unsafe-and-ffi.md).
- Return-position `impl Trait` captures all in-scope lifetimes by default. Use
  explicit `+ use<...>` bounds when the old precise behavior is required.
- `if let` temporary scopes and tail-expression temporary scopes changed. Review
  code whose destructor timing depends on the old temporary lifetime rules.
- The never type fallback changed to `!` on all editions. Most code is unaffected;
  a dependency that relied on the old fallback may need attention.
- `gen` is reserved as a keyword. Check the edition guide if you have identifiers
  or macros that use it.

### Standard library

- The prelude adds `std::future::Future` and `std::future::IntoFuture`.
- `Box<[T]>` implements `IntoIterator`. In edition 2024,
  `boxed_slice.into_iter()` yields values; code relying on the old
  deref-to-slice reference behavior must be adjusted.
- `std::env::set_var` and `remove_var` are `unsafe` in edition 2024 because
  changing the environment while other threads run is unsound. Prefer explicit
  configuration passing, or serialize access carefully.

### Cargo and tooling

- Resolver 3 is the default for edition 2024 and considers `rust-version`.
- Inherited `default-features` behavior and some table/key names changed; see the
  edition guide before migrating a workspace.
- rustfmt has a style edition. Adopt it deliberately; `cargo fmt` behavior can
  change with it.

`cargo fix --edition` is a conservative migration aid, not a recommendation of
the newest style. Review its changes and test the result.

## Examples

### Let chains

```rust
fn active(opt: Option<u32>) -> bool {
    if let Some(value) = opt && value > 1 {
        true
    } else {
        false
    }
}
```

Use let chains to flatten nested `if let` blocks. `let` patterns cannot be
joined with `||`; keep the condition readable.

### `if let` guards

```rust
fn same_number(value: Option<(u32, &str)>) -> bool {
    match value {
        Some((number, text)) if let Ok(parsed) = text.parse::<u32>() => number == parsed,
        _ => false,
    }
}
```

A guard does not count toward exhaustiveness; keep a fallback arm.

### `cfg_select!`

```rust
fn platform() -> &'static str {
    cfg_select! {
        unix => "unix",
        windows => "windows",
        _ => "other",
    }
}
```

Compared with repeated `#[cfg]` functions, this is a compact way to select one
of several code branches at compile time. The unselected branches are not
compiled.

### Never type

```rust
fn unwrap_infallible(result: Result<u32, !>) -> u32 {
    match result {
        Ok(value) => value,
        Err(never) => match never {},
    }
}

fn always_exits() -> ! {
    std::process::exit(1)
}
```

Use `!` only where the value truly cannot occur or the function never returns.
Do not add it to public APIs just to be clever.

### `DropGuard`

```rust
use std::mem::DropGuard;

fn parse_all(nums: &mut Vec<u32>, strings: &[&str]) -> Result<(), std::num::ParseIntError> {
    let len = nums.len();
    let mut nums = DropGuard::new(nums, move |nums| {
        nums.truncate(len); // Roll back on error, early return, or panic.
    });
    for string in strings {
        nums.push(string.parse()?);
    }
    DropGuard::dismiss(nums); // Success: do not run the closure.
    Ok(())
}
```

The closure runs if the guard is dropped normally. `dismiss` returns the wrapped
value without running it. Do not place blocking or panicking work in the closure.

## Tracking new features

- The [Rust Blog](https://blog.rust-lang.org/) publishes release announcements
  and posts summarizing newly stabilized features. Start there for a new
  release.
- [releases.rs](https://releases.rs/) gives a detailed changelog per version,
  current stable/beta/nightly versions, and ongoing stabilization PRs. Items
  under ongoing stabilization are not yet stable; wait for a release.
- The [official release notes](https://doc.rust-lang.org/stable/releases.html)
  are the canonical per-version list. Use them to verify a feature and its
  stabilization version.
- The table above was built from the edition guide and official release notes.
  When you learn about something newer, verify it on stable and then update the
  table.

## Guidance

- New syntax is optional. Prefer the clearer form, not the newest form.
- Check the MSRV before using recent features in a library.
- Do not ship nightly-only features in code that must build on stable.
- When upgrading a toolchain, read the release notes for behavior changes and
  run the test suite with the new toolchain before updating `rust-version`.
- Check `cargo tree` and dependency documentation when a new compiler warning
  appears in a dependency.

## Sources

- [The Rust Edition Guide](https://doc.rust-lang.org/edition-guide/)
- [Rust Release Notes](https://doc.rust-lang.org/stable/releases.html)
- [Rust Blog](https://blog.rust-lang.org/)
- [releases.rs](https://releases.rs/)
- [Rust 1.85 and Rust 2024 announcement](https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/)
- [Rust 1.88 release notes: let chains](https://blog.rust-lang.org/2025/06/26/Rust-1.88.0/)
- [Rust 1.100 release notes](https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/)
- [The Rust Programming Language: editions](https://doc.rust-lang.org/book/appendix-05-editions.html)
