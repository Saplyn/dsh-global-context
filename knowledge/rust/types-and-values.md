# Types and values: let the type carry the constraint

> Last verified: 2026-12-17 · Applies to: Rust 1.100.1 (2024 edition) · Status: verified
> Sources: [The Book: enums and matching](https://doc.rust-lang.org/book/ch06-00-enums.html), [The Book: generics, traits, lifetimes](https://doc.rust-lang.org/book/ch10-00-generics.html), [Rust Design Patterns](https://rust-unofficial.github.io/patterns/), [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/), [Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/)

## Three principles

1. **Put constraints in types.** Prefer a type that cannot hold an invalid value
   over a comment or a runtime check that everyone must remember.
2. **Parse, don't validate.** At boundaries (files, network, CLI, serde), turn
   raw data into a checked type once. Internal functions then accept the checked
   type.
3. **Public fields are a lasting commitment.** A type with an invariant should
   use private fields and a constructor that establishes the invariant.

## Enums instead of booleans, strings, and parallel optional fields

Use an enum when a value is one of several alternatives. Exhaustive `match`
forces every new variant to be handled.

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum Connection {
    Serial(SerialLink),
    Tcp(TcpLink),
}

#[non_exhaustive]
pub enum Protocol {
    Version1,
    Version2,
    Other(u16),
}
```

- A boolean parameter such as `set(true)` is hard to read. Prefer a named enum
  or two methods (`enable` / `disable`); a private bool can remain inside.
- A state machine with associated data belongs in an enum:
  `enum State { Idle, Connecting { since: Instant }, Ready(Connection) }`.
  It prevents invalid `connected: bool` + `current: Option<_>` combinations.
- Add `#[non_exhaustive]` to public enums and structs that may gain variants or
  fields, so downstream `match` arms must include `_`.
- Do not add an enum for a genuinely private one-bit flag. Use the type system
  where it pays for itself.

## Newtypes

```rust
use std::num::NonZeroU8;

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct DeviceAddr(NonZeroU8);

impl DeviceAddr {
    /// The raw value must be non-zero.
    pub fn new(raw: u8) -> Option<Self> {
        NonZeroU8::new(raw).map(Self)
    }

    pub fn get(self) -> u8 {
        self.0.get()
    }
}
```

- **Prevent argument mix-ups:** `DeviceAddr` and `DeviceId` cannot be swapped by
  accident.
- **Units:** `Millis(u64)` and `Bytes(usize)` prevent millisecond/second or
  byte/bit confusion.
- **Zero cost:** a newtype has the same representation as its field; add
  `#[repr(transparent)]` when the ABI must guarantee it.
- **Orphan rule:** a local wrapper can implement foreign traits such as
  `FromStr` for a foreign payload.
- **Niche optimization:** `NonZero*` lets `Option<NonZeroU8>` stay one byte.
- **Secrets:** a newtype can implement a redacted `Debug` or `Display`.
- Do not wrap every primitive. Use a newtype when values can be confused, have
  units, need validation, or gain semantic methods.

## Parse, don't validate

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct TcpPort(u16);

impl TryFrom<u16> for TcpPort {
    type Error = &'static str;

    fn try_from(raw: u16) -> Result<Self, Self::Error> {
        if raw == 0 {
            Err("TCP port cannot be 0")
        } else {
            Ok(Self(raw))
        }
    }
}
```

Boundary functions (`from_bytes`, `from_str`, CLI parsing, serde) return a
`Result<RefinedType, E>`. Internal functions then take `RefinedType` and do not
re-check the same condition.

- Parsing errors should carry position, field, or actual value, not just
  `false`/`None`.
- Check an invariant once at the boundary; internal code may use
  `debug_assert!` for a sanity check.
- For binary formats, `TryFrom<&[u8]>` is a natural boundary constructor.

## `Option` and `Result` are values

`Option<T>` means "maybe absent"; `Result<T, E>` means "may fail, with a
reason". Do not use `Result<T, ()>` in a public API; that is `Option<T>`.

```rust
let count = bytes
    .get(2..4)
    .and_then(|s| s.try_into().ok())
    .map(u16::from_le_bytes)
    .ok_or(Error::Truncated)?;

let config = maybe_config.ok_or_else(|| Error::MissingConfig {
    path: path.clone(),
})?;
```

| Operation | Use |
|---|---|
| `.map(f)` / `.and_then(f)` | Transform success / fallible transform |
| `.or_else(f)` / `.or(other)` | Replace a failure |
| `.ok_or_else(f)` | `Option` to `Result`, error built lazily |
| `.unwrap_or_default()` / `.unwrap_or_else(f)` | Default on failure |
| `.as_deref()` / `.as_ref()` | Borrow the inner value |
| `.take()` / `.replace(x)` | Take and leave `None` / replace while getting the old value |
| `.filter(pred)` | Turn a non-matching value into `None` |
| `.zip(other)` | Pair two `Some`s |
| `.inspect(f)` / `.inspect_err(f)` | Observe without changing the value |
| `.is_some_and(pred)` / `.is_none_or(pred)` | Boolean tests |

- Nested `Option<Option<T>>` usually signals a confused model. `flatten()` can
  hide it; an enum is often better.
- Prefer `Option<&T>` over `&Option<T>` in parameters.
- `?` on an `Option` works in a function returning `Option`; `?` on a `Result`
  works in a function returning `Result`. `.ok()?` converts a `Result` to an
  `Option` but discards the reason.

## Which traits to derive

| Trait | When | Caveat |
|---|---|---|
| `Debug` | Public types should implement it | Do not print secrets |
| `Clone` | Explicit duplication is useful | Deep clones can be expensive; `Arc`/`Rc` clones only copy the handle |
| `Copy` | Cheap, resource-free values | Adding `Copy` changes move semantics; never add it to resource handles |
| `PartialEq` / `Eq` | Equality is meaningful | Floating-point fields cannot implement `Eq` naively |
| `PartialOrd` / `Ord` | Ordering is meaningful | Floating-point ordering needs a deliberate rule such as `total_cmp` |
| `Hash` | The value is a map/set key | Must agree with `Eq`; floating-point keys are problematic |
| `Default` | There is a natural default | Do not derive it for types that require validation |
| `Serialize` / `Deserialize` | Boundary DTOs | The type is then part of a wire format; changing it can be breaking |
| `Display` | User-facing output | Implement explicitly; `Debug` is not an external format |

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Default)]
pub enum Format {
    #[default]
    Dense,
    Json,
}
```

## Defaults, builders, and `#[must_use]`

For a struct with many optional fields, prefer `Default` plus struct update
syntax:

```rust
#[derive(Debug, Clone, Default)]
pub struct ConnectOptions {
    pub host: String,
    pub port: u16,
    pub timeout: std::time::Duration,
}

let opts = ConnectOptions {
    host: "localhost".into(),
    port: 4000,
    ..Default::default()
};
```

Use a builder when construction is staged, validated, or has many optional
parts. See [patterns.md](patterns.md) for the builder and typestate shapes.

- Add `#[must_use]` to values whose being ignored is a bug: pure results,
  builders, and conversions. `Result` and `Option` are already `#[must_use]`.
- Add `#[non_exhaustive]` to public types that will grow.
- Typestate (states as types) can make misuse impossible at compile time, but
  adds type complexity. Prefer a runtime enum when the state is data-driven.

## Fixed-size data and const generics

- Protocol fields of fixed width use `[u8; N]`; dynamic collections use `Vec<T>`.
- A fixed-capacity collection can be generic:
  `struct FixedVec<T, const N: usize> { ... }`.
- Convert a slice to a fixed array with `try_into()`:

```rust
fn two(bytes: &[u8]) -> Option<[u8; 2]> {
    let raw: [u8; 2] = bytes.get(0..2)?.try_into().ok()?;
    Some(raw)
}
```

- Arrays iterate by value in `for x in arr`; use `&arr` for references.
- Const generics are clearer than macros that generate N overloads, but do not
  trade readability for a hypothetical allocation saving.

## Common modelling improvements

| Instead of | Prefer |
|---|---|
| `fn set(flag: bool)` | A named enum or two methods |
| `(String, u16)` passed everywhere | `struct Endpoint { host: String, port: u16 }` |
| `u8` used for two different kinds of ID | Two newtypes |
| `state: String` | `enum State` |
| Two orthogonal `Option` fields | An enum of the legal combinations |
| `Result<T, String>` | A structured error enum |
| `HashMap<String, String>` for config | A typed deserializable struct |
| A long tuple of related values | A struct (short tuples are fine internally) |

Serialization DTOs are a boundary layer. Keep wire types separate from domain
types so protocol field names, optionality, and defaults do not leak into the
model.

## Sources

- [The Rust Programming Language: enums and pattern matching](https://doc.rust-lang.org/book/ch06-00-enums.html)
- [The Rust Programming Language: generics, traits, and lifetimes](https://doc.rust-lang.org/book/ch10-00-generics.html)
- [Rust by Example: custom types](https://doc.rust-lang.org/rust-by-example/custom_types.html)
- [Rust Design Patterns](https://rust-unofficial.github.io/patterns/)
- [Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/)
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/)
