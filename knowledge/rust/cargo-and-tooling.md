# Cargo and tooling

> Last verified: 2026-12-17 · Applies to: Rust 1.100.1 (2024 edition) · Status: verified
> Sources: [The Cargo Book](https://doc.rust-lang.org/cargo/), [The Clippy Book](https://doc.rust-lang.org/clippy/), [The Book: Cargo](https://doc.rust-lang.org/book/ch14-00-more-about-cargo.html), [rustfmt](https://rust-lang.github.io/rustfmt/), [docs.rs](https://docs.rs/), [lib.rs](https://lib.rs/), [Awesome Rust](https://github.com/rust-unofficial/awesome-rust)

## Choosing dependencies

- Prefer the standard library when it covers the need. `OnceLock`/`LazyLock`
  often replace legacy lazy-initialization crates; `std::sync::mpsc` may be
  enough before adding a channel crate.
- Choose one library per role. Avoid two JSON libraries, two async runtimes, or
  competing logging stacks in the same graph.
- Check maintenance activity, license, `unsafe` usage, dependency-tree size,
  feature flags, and MSRV before adding a crate. Use [docs.rs](https://docs.rs/)
  for API documentation and [lib.rs](https://lib.rs/) for discovery and
  alternatives.
- For a broad starting point, [Awesome Rust](https://github.com/rust-unofficial/awesome-rust)
  is a large community-curated index of Rust applications, tools, libraries,
  and resources. Use its table of contents or search rather than reading it end
  to end, then verify a candidate's current API and activity.
- Prefer flexible version requirements such as `"1"` or `"1.2"` over pinning an
  exact patch. Applications should commit `Cargo.lock`; libraries should decide
  according to their release process, and CI can verify with `--locked`.
- Use `cargo tree -d` to find duplicate versions and
  `cargo tree -e features` to see which features are active.
- Supply chain: `cargo audit` or `cargo deny check` for advisories, licenses, and
  banned crates. Cargo 1.100+ supports dependency cooldowns via minimum publish
  age configuration and a Cargo lint system, including an unused-dependency
  lint. See the Cargo Book.

### Common roles (check docs.rs for current versions)

| Role | Crates |
|---|---|
| Serialization | `serde`, `serde_json`, `toml`, `postcard`, `bincode` |
| Errors | `thiserror` for libraries, `anyhow` for applications |
| CLI | `clap` (derive or builder) |
| Logging / tracing | `tracing` + `tracing-subscriber`; `log` facade for compatibility |
| Async runtime | `tokio`; `futures` for traits and combinators |
| Byte buffers | `bytes` |
| Zero-copy binary data | `bytemuck`, `zerocopy` |
| Iterator extensions | `itertools` |
| Ordered or concurrent maps | `indexmap`, `dashmap` |
| CPU parallelism | `rayon` |
| Channels and locks | `crossbeam-channel`, `parking_lot` |
| Small collections and bit flags | `smallvec`, `bitflags` |
| Date and time | `jiff`, `time`, `chrono`; `Instant`/`Duration` from std for elapsed time |
| Randomness, UUIDs, regex | `rand`, `uuid`, `regex` |
| Testing | built-in tests, `insta`, `proptest`, `cargo-nextest` |
| Benchmarking | `criterion` |

`serde` requires the `derive` feature for `#[derive(Serialize, Deserialize)]`.
Do not use non-self-describing binary formats on untrusted network input without
explicit length and version checks.

## Cargo and workspaces

- Edition 2024 uses Cargo resolver 3 by default. Set `rust-version` for the
  library's MSRV; the resolver considers it.
- Share dependencies in `[workspace.dependencies]` and inherit them with
  `foo.workspace = true`. Do the same for local workspace crates.
- Put shared lints in `[workspace.lints]`, and opt each crate in with
  `[lints] workspace = true`.
- `[profile.*]` settings belong in the workspace root; profiles in member
  manifests are ignored.
- Features are additive. Avoid mutually exclusive features, feature names that
  include placeholder words, and hidden optional dependencies. Use `dep:foo`
  when an optional dependency should not create an implicit feature.
- Do not force `forbid(unsafe_code)` at the workspace level if one crate needs
  unsafe. Apply it to crates that should be safe.
- `[patch.crates-io]` affects the whole workspace; document and review it.

## Lints and formatting

```toml
[workspace.lints.rust]
rust_2018_idioms = "warn"
missing_docs = "warn"

[workspace.lints.clippy]
all = { level = "warn", priority = -1 }
```

- Start with `clippy::all`; add pedantic or restriction lints selectively. A
  noisy lint that nobody acts on is worse than no lint.
- Use `#[expect(clippy::..., reason = "...")]` for a temporary, documented
  suppression. `#[expect]` warns when the lint no longer occurs, so it is
  self-cleaning.
- Keep `-D warnings` in CI unless the team has a better warning policy. Do not
  add `#![deny(warnings)]` blindly to libraries; new compiler lints can break
  builds.
- `cargo fmt` is the default formatter. For an existing codebase, adopt a style
  edition once rather than reformatting opportunistically.

## Everyday commands

```bash
cargo check --workspace --all-targets
cargo fmt --all
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo test --doc
cargo doc --workspace --no-deps
```

Useful extras:

```bash
cargo nextest run --workspace       # faster test runner
cargo tree -d                       # duplicate dependencies
cargo tree -e features              # enabled features
cargo +nightly miri test            # unsafe code checks
cargo bench                         # benchmarks
cargo add foo --features bar        # add a dependency
cargo update -p foo                 # update one dependency
```

- Install components with `rustup component add rustfmt clippy rust-analyzer
  rust-src`; `llvm-tools` and nightly are for coverage, Miri, and similar tools.
- Other useful tools: `cargo-nextest`, `cargo-llvm-cov`, `cargo-semver-checks`,
  `cargo-audit`, `cargo-deny`, `cargo-machete`, `cargo-expand`, `cargo-fuzz`.
- `rust-analyzer` is the standard language server. Keep dev tooling out of
  `[dependencies]`; use dev-dependencies or a separate install.

## Testing

- Unit tests live next to the code in `#[cfg(test)] mod tests { use super::*; }`
  and can test private items.
- Integration tests live in `tests/*.rs` and use only the public API.
- Documentation examples are tests; run `cargo test --doc`.
- Test names describe behavior (`rejects_wrong_size`, `roundtrip_config`). One
  test should have one clear assertion theme.
- Assert on error variants, not display strings:
  `assert!(matches!(err, ConfigError::WrongSize { got: 4 }))`.
- Test data can live in `tests/data/` and be embedded with
  `include_bytes!(concat!(env!("CARGO_MANIFEST_DIR"), "/tests/data/..."))`.
- Do not depend on real network, wall-clock timing, or uncontrolled randomness.
  Inject clocks and seeds; use a local listener or a mock; use `tempfile` for
  filesystem tests.
- For async tests use `#[tokio::test]`; use `tokio::time::pause()` for timers.
  Avoid long sleeps and unprotected waits; prefer channels, barriers, and
  timeouts.
- Property tests (`proptest`) and snapshots (`insta`) suit parsers, formatters,
  and serialization. Fuzzing (`cargo-fuzz`) suits untrusted-input parsers.
- `assert_eq!(actual, expected)` puts the actual value first. Use approximate
  comparison for floats.
- Use `#[should_panic(expected = "...")]` only to test a documented panic
  contract. Use `#[ignore = "reason"]` for slow tests and document why.
- Test unsafe code around boundaries, drop counts, panic paths, and overlapping
  ranges. `cargo +nightly miri test` is a strong first check, not a proof.

## Logging and diagnostics

- Libraries depend on the `tracing` or `log` facade and do not install a global
  subscriber. The application chooses output and filtering.
- Applications initialize a subscriber (for example `tracing-subscriber`) and
  emit structured spans and fields rather than concatenated strings.
- CLI data goes to stdout; diagnostics and errors go to stderr.
- Do not leave `dbg!` or `println!` in library code. Optional restriction lints
  can enforce this.
- Do not log secrets, tokens, or large raw payloads. Log a length and a digest
  when needed.

## Sources

- [The Cargo Book](https://doc.rust-lang.org/cargo/)
- [Cargo lints](https://doc.rust-lang.org/cargo/reference/lints.html) and [minimum publish age](https://doc.rust-lang.org/cargo/reference/resolver.html#publish-age)
- [The Clippy Book](https://doc.rust-lang.org/clippy/)
- [rustfmt](https://rust-lang.github.io/rustfmt/)
- [The Rust Programming Language: Cargo](https://doc.rust-lang.org/book/ch14-00-more-about-cargo.html)
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/)
- [docs.rs](https://docs.rs/) and [lib.rs](https://lib.rs/)
