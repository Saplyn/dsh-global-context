# Rust patterns

> Last verified: 2026-12-17 · Applies to: Rust 1.100.1 (2024 edition) · Status: verified
> Sources: [Rust Design Patterns](https://rust-unofficial.github.io/patterns/), [The Book](https://doc.rust-lang.org/book/), [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/), [Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/), [The Case for the Type State Pattern](https://web.archive.org/web/20210325065112/https://www.novatec-gmbh.de/en/blog/the-case-for-the-typestate-pattern-the-typestate-pattern-itself/)

Patterns are tools, not goals. Rust removes the need for several object-oriented
patterns; other patterns are expressed with enums, traits, ownership, and
closures. Apply YAGNI: choose the least machinery that removes the actual bug or
ambiguity. The full catalog is in [Rust Design Patterns](https://rust-unofficial.github.io/patterns/).

## Data modelling

### Newtype

Wrap a primitive to give it meaning, units, or an invariant. The wrapper is
zero-cost and can implement foreign traits for a foreign payload.

```rust
#[repr(transparent)]
pub struct DurationMs(u64);

impl DurationMs {
    pub const fn from_millis(value: u64) -> Self {
        Self(value)
    }

    pub const fn as_millis(self) -> u64 {
        self.0
    }
}
```

See [types-and-values.md](types-and-values.md) for newtype, `NonZero`, and
secret-redaction guidance. Do not `Deref` to the inner type unless exposing all
of its methods is intended.

### Parse, don't validate

Turn untrusted input into a refined type at the boundary, then let internal code
accept that type. Private fields plus a fallible constructor (`TryFrom`, `FromStr`,
or `new -> Result<Self, E>`) make invalid values hard to create. Do not repeat
the same validation at every function call.

### Make illegal states unrepresentable

Use an enum when fields are only valid in combination:

```rust
enum AppConfig {
    Container { ports: Vec<Port> },
    Static,
}
```

An enum with data typically needs a matching serde or database representation
(`#[serde(tag = ...)]`, etc.). Validate or migrate persisted rows when the enum
changes.

### Enum dispatch for closed sets

When the set of variants is known and exhaustive logic is required, an enum plus
`match` is usually simpler than a trait object. Adding a variant then forces the
compiler to point at every match that must handle it.

## Construction

### Builder

Use a builder when a type has many optional arguments, staged construction, or a
fallible `build()`.

- Consuming style (`fn host(mut self, ...) -> Self`) for fluent chains; `&mut
  self` when construction happens conditionally or in a loop.
- Validate invariants in `build() -> Result<T, E>`, not in each setter.
- Implement `Default` when all fields are optional.
- Mark the builder or `build()` `#[must_use]`.
- Do not hide expensive I/O or validation in a setter.
- For a handful of fields, a struct literal or `Default` update syntax is
  clearer.

### Typestate

Use zero-sized state types to make an API misusable only at runtime impossible:

```rust
use std::marker::PhantomData;

struct NoAuth;
struct WithAuth;

struct Request<S> {
    url: String,
    token: Option<String>,
    _state: PhantomData<S>,
}

impl Request<NoAuth> {
    fn auth(self, token: impl Into<String>) -> Request<WithAuth> {
        Request {
            url: self.url,
            token: Some(token.into()),
            _state: PhantomData,
        }
    }
}

impl Request<WithAuth> {
    fn send(self) -> String {
        let token = self.token.expect("WithAuth guarantees a token");
        format!("{} {token}", self.url)
    }
}
```

Typestate fits protocols with required steps (`connect -> auth -> ready`) or a
builder with mandatory fields. It does not fit runtime data-driven states: use a
runtime enum there. Typestate adds public type parameters and documentation
burden; keep the state types private or well documented.

### `Default` and struct update syntax

Use `Default` plus `..Default::default()` when most fields have useful defaults
and construction cannot fail. Use a builder when construction can fail or has
meaningful stages.

## Resource management

### RAII and drop guards

Use `Drop` for cleanup that must happen on every exit path: releasing locks,
removing temporary directories, ending a tracing span, rolling back a
transaction, or stopping a timer.

```rust
struct FlagGuard<'a>(&'a std::cell::Cell<bool>);

impl Drop for FlagGuard<'_> {
    fn drop(&mut self) {
        self.0.set(true);
    }
}
```

- Cleanup order is the reverse of declaration order within a scope.
- `std::mem::forget`, `process::exit`, and leaking a value skip `Drop`.
- `Drop` cannot be `async`; perform async cleanup explicitly before returning.
- A panic in `Drop` during unwinding aborts the process. Keep drop code simple
  and non-panicking.
- Rust 1.100 adds `std::mem::DropGuard` for ad-hoc scope-exit cleanup:

```rust
use std::mem::DropGuard;

let value = String::from("text");
let guard = DropGuard::new(value, |value| println!("{value}"));
// On scope exit, the closure runs.
let value = DropGuard::dismiss(guard); // do not run the closure; get the value
```

## Behaviour and dispatch

### Strategy: enum, generics, or trait object

| Dispatch | Use when | Cost |
|---|---|---|
| Enum + `match` | Closed set of variants | Adding a variant touches all matches |
| Generic `T: Trait` / `impl Trait` | One implementation at a time; hot path | Monomorphization and code size |
| `&dyn Trait` / `Box<dyn Trait>` | Runtime-selected implementation, plugins, test doubles | Indirection, often allocation; trait must be dyn-compatible |

Default to an enum when the set is closed in this crate. Use a trait when the
implementation may vary at runtime or when a test seam is the point. A closure is
often the simplest strategy:
`fn apply(f: impl Fn(&Input) -> Output, input: &Input)`.

### Command and actor

Represent commands as data, then dispatch in one place:

```rust
enum Command {
    Start,
    Stop { reason: String },
}
```

For mutable state owned by one component, send commands over a channel to a task
that owns the state and replies through a `oneshot` channel. This avoids
`Arc<Mutex<...>>` and serializes access. Bound the queue for backpressure and
handle channel closure, task panic, timeouts, and shutdown. See
[async-and-concurrency.md](async-and-concurrency.md).

### Visitor

For a closed syntax tree or data model, an enum plus `match` is usually simpler
than a visitor. A visitor (or trait-object dispatch) can help when the set of
operations is open while the data model is stable. Do not introduce double
dispatch without a concrete need.

### Extension and sealed traits

Extension traits add methods to foreign types locally; sealed traits expose a
contract without allowing external implementations. Both are API design tools;
see [api-and-traits.md](api-and-traits.md).

## Borrowing-friendly shapes

- Split a large struct into smaller structs when fields must be borrowed
  independently. This is often better than wrapping everything in `RefCell`.
- Use `std::mem::take` or `std::mem::replace` to move a value out and leave a
  valid replacement, instead of cloning.
- Use `Option::take` / `Option::replace` for the same pattern on optional values.
- Prefer message passing over shared mutable state when ownership can move.
- If the borrow checker blocks a design, consider whether the API should own its
  data or return an owned value before adding interior mutability.

## Anti-patterns

- **Cloning to satisfy the borrow checker.** A cheap clone is sometimes right,
  but first check ownership, lifetimes, and API shape. Interior mutability is
  not a substitute for a clear ownership model.
- **`Deref` polymorphism.** Implementing `Deref` to emulate inheritance hides
  the real type and violates the smart-pointer contract. Use enums, traits, or
  composition.
- **`#![deny(warnings)]`.** New compiler or dependency warnings can break builds
  unrelated to your change. Treat warnings with CI flags or precise
  `#[expect]`/`#[allow]` attributes, and review lint policy separately.
- **Over-abstracting for one implementation.** A trait or generic parameter with
  no current second implementation, test seam, or performance reason adds
  complexity without buying flexibility.

## Pattern selection

| Problem | First choice | Add complexity when |
|---|---|---|
| A primitive has meaning, units, or an invariant | Newtype | The invariant needs validation at the boundary: parse-don't-validate |
| Several fields are valid only together | Enum with data | Persistence needs a tagged representation |
| Many optional constructor arguments | `Default` + struct update | Stages or validation: builder |
| Required sequence of operations | Typestate | State comes from runtime data: runtime enum |
| Cleanup on every exit | RAII guard | Async cleanup needs explicit handling |
| Closed set of implementations | Enum + match | Runtime selection: `dyn Trait` |
| One component owns mutable state | Actor with a channel | Shared reads dominate: `RwLock` or snapshot |

## More in the patterns book

The catalog also covers command, interpreter, visitor, fold, struct decomposition,
small crates, containing unsafety in small modules, trait-for-bounds, FFI patterns,
and anti-patterns. Use it when a design decision needs a catalog rather than a
default.

## Sources

- [Rust Design Patterns](https://rust-unofficial.github.io/patterns/)
- [The Rust Programming Language](https://doc.rust-lang.org/book/)
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/)
- [Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/)
- [The Case for the Type State Pattern](https://web.archive.org/web/20210325065112/https://www.novatec-gmbh.de/en/blog/the-case-for-the-typestate-pattern-the-typestate-pattern-itself/)
