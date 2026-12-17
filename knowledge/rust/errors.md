# Errors: Result, panics, and error types

> Last verified: 2026-12-17 · Applies to: Rust 1.100.1 (2024 edition) · Status: verified
> Sources: [The Book: error handling](https://doc.rust-lang.org/book/ch09-00-error-handling.html), [std::error::Error](https://doc.rust-lang.org/std/error/trait.Error.html), [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/), [thiserror](https://docs.rs/thiserror/), [anyhow](https://docs.rs/anyhow/)

## Panic or `Result`?

| Situation | Choice |
|---|---|
| User input, file, network, or protocol parsing fails | `Result` (recoverable and reportable) |
| A parameter or internal invariant is broken | `panic!` / `assert!` / `expect("reason")` / `unreachable!` |
| Test, example, prototype | `unwrap()` / `expect()` freely |
| A required resource at startup (hard-coded schema, etc.) | `expect("...")`, with `# Panics` documented |
| Public library API validating a caller contract | Prefer `Result`; if the contract violation makes recovery meaningless, panic and document `# Panics` |

- Rust has no exceptions for normal control flow. `?` is ordinary value
  propagation.
- Do not panic on untrusted input. An `unwrap()` on a file, network, or parse
  path is usually a bug and can become denial of service.
- A panic message should explain why the situation is impossible or include the
  failing value.
- Do not panic in `Drop`, especially while another panic is unwinding.
  `debug_assert!` checks internal consistency; it is not input validation.

```rust
// Library boundary: return an error.
pub fn load(path: &Path) -> Result<ChannelConfig, ConfigError> {
    let bytes = std::fs::read(path).map_err(|source| ConfigError::Read {
        path: path.to_path_buf(),
        source,
    })?;
    ChannelConfig::from_bytes(&bytes)
}

// Internal invariant after the boundary checked it.
let header = bytes
    .get(..HEADER_LEN)
    .expect("caller checked that the slice has at least HEADER_LEN bytes");
```

## Library errors: a structured enum

```rust
#[derive(Debug, thiserror::Error)]
#[non_exhaustive]
pub enum ConfigError {
    #[error("wrong config size: expected 660 bytes, got {got}")]
    WrongSize { got: usize },

    #[error("unsupported device count: {got}")]
    DeviceCountOutOfRange { got: u8 },

    #[error("failed to read config from {path}")]
    Read {
        path: std::path::PathBuf,
        #[source]
        source: std::io::Error,
    },
}
```

- `#[from]` generates the `From` conversion and marks the source; `#[source]`
  marks a source manually; `#[error(transparent)]` delegates `Display`.
- Structured variants let callers match, retry, and classify errors.
  `Result<T, String>` throws that information away.
- Add `#[non_exhaustive]` to public error enums that may gain variants.
- Public error types need `Debug` and `Display`, and should implement
  `std::error::Error`. `thiserror` generates these.
- Errors crossing a thread or `.await` boundary should be
  `Send + Sync + 'static`. Most owned field types satisfy this automatically.
- `Display` describes what happened at this layer and includes useful context
  (path, size, field). Keep lower-level details in the `source()` chain instead
  of concatenating the whole chain at every layer.
- Implementing `Display` and `Error` by hand is fine for a small crate with one
  or two error types. Reach for a derive crate when the repetition is real.

## Application errors: `anyhow` and context

```rust
use anyhow::{Context, Result};

fn read_config(path: &std::path::Path) -> Result<String> {
    let bytes = std::fs::read(path)
        .with_context(|| format!("reading config {}", path.display()))?;
    String::from_utf8(bytes).context("config is not UTF-8")
}

fn main() -> Result<()> {
    let text = read_config(std::path::Path::new("config.toml"))?;
    println!("{text}");
    Ok(())
}
```

- `anyhow::Result<T>` fits program boundaries: print, report, and choose an exit
  code. `.context()` / `.with_context()` add human-readable layers.
- Do not put `anyhow::Error` in a library's public API; callers lose the ability
  to match on causes.
- For custom exit codes or output, use `fn main() -> ExitCode` with an internal
  `run() -> anyhow::Result<()>`; report the error once.
- `anyhow!`, `bail!`, and `ensure!` construct errors directly.

## Erasing the error type

- `Box<dyn std::error::Error + Send + Sync>` can simplify a coarse library
  boundary, but callers lose typed matching. Prefer a concrete enum when callers
  need to react to specific failures.
- `Box<dyn std::error::Error>` is **not** `Send`; spawned tasks and async
  boundaries will reject it. Add `+ Send + Sync` or keep a concrete error type.
- Do not wrap every layer with `.map_err(|e| anyhow!(e))` or `.to_string()`.
  That destroys the source chain.

## `?` and conversions

- `?` uses `From` to convert the error. When extra context is needed, use
  `.map_err(|source| Error::Variant { ..., source })` or `anyhow::Context`.
- Separate modules may have smaller error types; combine them at a boundary
  with `#[from]`.
- Do not convert a structured error to a string just to store it. Format it
  where it is reported.
- `Option` to `Result` uses `.ok_or_else(...)`; `.ok_or(...)` is fine when the
  error value is cheap.
- Error enums generally should not derive `Clone` or `PartialEq` unless every
  source type allows it (`std::io::Error` does not). Tests should use
  `matches!` to assert on variants.

## `unwrap`, `expect`, and friends

| Form | When |
|---|---|
| `.unwrap()` | Tests, examples, prototypes; avoid on real failure paths |
| `.expect("reason")` | Failure would be a bug, or the condition was checked; explain why |
| `.unwrap_or(default)` / `.unwrap_or_else(f)` / `.unwrap_or_default()` | A sensible default exists |
| `if let` / `let else` / `?` | Branch on absence or propagate failure |
| `unreachable!("...")` | Logically impossible but not known to the compiler |
| `todo!()` / `unimplemented!()` | Unfinished code; must not ship in a live path |

- In `expect`, state why the failure is impossible ("already checked chunk
  length"), not just "should not fail".
- Do not replace a match arm with `unwrap()` to save a line.
- Validate once at the external boundary; internal code can then rely on the
  invariant, but the parsing function itself must not panic.

## Error chains and reporting

```rust
use std::error::Error;

fn print_chain(error: &dyn Error) {
    eprintln!("error: {error}");
    let mut source = error.source();
    while let Some(cause) = source {
        eprintln!("  caused by: {cause}");
        source = cause.source();
    }
}
```

- A root cause plus context at each layer (which file, field, or stage) is the
  most useful combination.
- With `tracing` or `log`, record the error as structured data rather than only
  formatting it into a message.
- std-style messages often start lowercase and omit a trailing period; follow
  the surrounding codebase if it has its own convention.

## Common anti-patterns

- `Result<T, String>` or `Result<T, Box<dyn Error>>` as a library's public error.
- One giant error enum with unrelated variants from everywhere.
- `unwrap()` on file, network, or parse results.
- Letting panics escape through FFI boundaries or background tasks.
- Using `catch_unwind` as ordinary error handling.
- Repeating the source error in every `Display` implementation, so the report
  prints the chain twice.
- Losing the source with `map_err(|e| Error::Other(e.to_string()))`.
- Storing formatted `String` fields instead of typed values like `PathBuf`.

## Ecosystem notes

- `thiserror` for library error enums; `anyhow` for application boundaries.
- Alternatives such as `eyre`/`color-eyre` (application reporting) and `miette`
  (diagnostics) exist. Pick one per project rather than mixing error frameworks.
- `Result` and `Option` are `#[must_use]`. Ignoring one requires an explicit
  decision and usually an `let _ = ...`.

## Sources

- [The Rust Programming Language: error handling](https://doc.rust-lang.org/book/ch09-00-error-handling.html)
- [std::error::Error](https://doc.rust-lang.org/std/error/trait.Error.html)
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/)
- [thiserror](https://docs.rs/thiserror/) and [anyhow](https://docs.rs/anyhow/)
- [Effective Rust: error types](https://www.lurklurk.org/effective-rust/errors.html)
