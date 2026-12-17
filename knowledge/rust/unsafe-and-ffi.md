# Unsafe code and FFI

> Last verified: 2026-12-17 · Applies to: Rust 1.100.1 (2024 edition) · Status: verified
> Sources: [The Rustonomicon](https://doc.rust-lang.org/nomicon/), [The Rust Reference](https://doc.rust-lang.org/reference/), [std::mem](https://doc.rust-lang.org/std/mem/), [Rust Edition Guide: Rust 2024](https://doc.rust-lang.org/edition-guide/rust-2024/index.html), [Miri](https://github.com/rust-lang/miri)

## When is `unsafe` needed?

| Situation | Prefer first | If unsafe is still required |
|---|---|---|
| Interpret bytes as a struct | Explicit parsing, serde, `bytemuck`, `zerocopy` | Verify layout, alignment, endianness, and valid bit patterns |
| Write a collection or buffer | `Vec`, `SmallVec`, `arrayvec` | Maintain invariants with `MaybeUninit` and careful drop logic |
| FFI / C ABI | A vetted binding crate | `extern`, `repr(C)`, pointer rules, panic containment |
| Performance hotspot | Measure; change algorithm or data structure | Put unsafe in the smallest possible region and benchmark |
| Global mutable state | `OnceLock`, `LazyLock`, `Mutex`, atomics | Avoid `static mut` |
| Lifetime extension | Redesign ownership or return owned data | Never transmute lifetimes |

Principle: a **safe public API** may wrap a small unsafe core, but the unsafe
code must be justified and its invariants documented. A safe function that allows
UB through its API is unsound even if it has no unchecked arithmetic.

## Rules for sound unsafe code

- Put `// SAFETY:` immediately before every `unsafe` block, explaining why the
  operation's preconditions hold. "This is unsafe" is not a safety argument.
- An `unsafe fn` needs a `# Safety` documentation section describing what the
  caller must guarantee. Unsafe operations inside it still need explicit unsafe
  blocks; edition 2024 warns about `unsafe_op_in_unsafe_fn`.
- Maintain type invariants everywhere, not only on the happy path. For a buffer,
  for example, "the first `len` slots are initialized and `len <= N`".
- Never create a reference to uninitialized or dangling data. `&T` requires an
  initialized, live `T`; `&mut` additionally requires exclusivity.
- Do not create overlapping mutable references, or a shared and mutable reference
  to the same object. Aliasing rules apply even when the code does not read
  through both references.
- Do not use `transmute` to bypass borrow checking or attach a longer lifetime.
  Numeric `as` casts can truncate; use `try_into()` when the value may not fit.
- `repr(Rust)` does not promise field order, size, or layout. Use `repr(C)`,
  `repr(transparent)`, or a field-less `repr(u8)` for FFI and wire formats, and
  account for padding.
- Preserve panic safety: make state valid before an operation that could panic.
  For a vector-like type, update the length before dropping removed elements so
  they cannot be dropped twice.
- Do not panic in `Drop`, and avoid blocking there. `Drop` is synchronous; async
  cleanup must be explicit.
- `unsafe impl Send` / `Sync` needs a written argument about what is safe to
  move or share. Use `PhantomData` to model ownership and lifetime relationships.
- Do not let a panic cross an `extern "C"` boundary; it is undefined behavior.
  Catch at the boundary or return an error code. Use `"C-unwind"` only when every
  side of the boundary supports unwinding.

## Edition 2024 changes

- `unsafe extern { ... }` is required; plain `extern` blocks are rejected.
- Attributes that affect linking or symbols use `#[unsafe(...)]`, such as
  `#[unsafe(no_mangle)]`, `#[unsafe(export_name = "...")]`, and
  `#[unsafe(link_section = "...")]`.
- References to `static mut` are denied. Use `OnceLock`, atomics, or a lock.
- `unsafe_op_in_unsafe_fn` warns by default; require them explicitly, preferably
  with `#![deny(unsafe_op_in_unsafe_fn)]` in crates that use unsafe.
- Some standard-library functions became `unsafe` in edition 2024, including
  `std::env::set_var` and `remove_var`, because mutating the environment is
  unsound while other threads may be reading it.

```rust
unsafe extern "C" {
    fn device_open(path: *const u8) -> i32;
}

#[unsafe(no_mangle)]
pub extern "C" fn library_version() -> u32 {
    1
}
```

## `MaybeUninit`, `ManuallyDrop`, and raw pointers

```rust
use std::mem::MaybeUninit;

let mut slot: MaybeUninit<u32> = MaybeUninit::uninit();
slot.write(42);
// SAFETY: the previous line initialized the slot.
let value = unsafe { slot.assume_init() };
assert_eq!(value, 42);
```

- Call `assume_init()` only after initialization. `assume_init_read()` moves the
  value out and leaves the old slot logically uninitialized; `assume_init_drop()`
  drops an initialized value.
- `MaybeUninit<T>` has the same size and alignment as `T`. For arrays, a const
  block avoids requiring `T: Copy`:
  `[const { MaybeUninit::uninit() }; N]`.
- A container using `MaybeUninit` needs a `Drop` implementation that drops only
  initialized elements and is safe if an element's `Drop` panics.
- Use `ptr::write`, `ptr::read`, and `ptr::drop_in_place`.
  `ManuallyDrop<T>` suppresses automatic dropping.
- `slice::from_raw_parts(ptr, len)` requires a non-null, aligned pointer to
  `len` initialized values, a valid total size, and a lifetime that does not
  exceed the source allocation. The mutable variant also requires exclusivity.
- Avoid manual self-referential structs. If `Pin` is required, understand
  `Unpin` and projection, or use a library that encapsulates the unsafe part.

## FFI

- Use `#[repr(C)]` for C-compatible structs and enums with a defined ABI.
  `bool` is usually a bad field type at a foreign boundary; use an integer.
- Use `CString` / `CStr` or the `c"..."` literal (1.77+) for C strings. Do not
  pass a Rust `&str` where a NUL-terminated pointer is expected.
- Keep foreign pointers valid for the documented lifetime. Do not store pointers
  in Rust types without a clear ownership story.
- Catch or prevent panics at every FFI boundary. Returning an error code and
  reporting diagnostics on the Rust side is usually safer than unwinding across
  languages.
- Keep FFI surface minimal. Wrap it in one module with a safe Rust API and test
  the boundary separately.
- Implement `Send`/`Sync` for FFI handles only if the foreign API's threading
  contract guarantees it.

## Tools and validation

- `cargo +nightly miri test` detects many aliasing, uninitialized-memory,
  alignment, and leak issues. It is a useful check, not a proof.
- Nightly sanitizers (AddressSanitizer, ThreadSanitizer, UndefinedBehaviorSanitizer)
  help with FFI and concurrency; `loom` explores concurrency interleavings.
- `cargo-fuzz` for parsers and byte-oriented APIs.
- Write tests for boundary cases, panic paths, drop counts, zero capacity,
  truncated input, overlapping ranges, and partial consumption.
- Review unsafe code by asking: who owns this memory; what are the invariants;
  who maintains them; could a panic, `Clone`, or concurrent caller violate them?
- Add `#![forbid(unsafe_code)]` to crates that do not need unsafe; it prevents
  accidental expansion later.

## Sources

- [The Rustonomicon](https://doc.rust-lang.org/nomicon/)
- [The Rust Reference](https://doc.rust-lang.org/reference/)
- [std::mem](https://doc.rust-lang.org/std/mem/) and [std::ptr](https://doc.rust-lang.org/std/ptr/)
- [Rust Edition Guide: unsafe changes in 2024](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-extern.html)
- [Miri](https://github.com/rust-lang/miri)
- [Effective Rust: unsafe](https://www.lurklurk.org/effective-rust/unsafe.html)
