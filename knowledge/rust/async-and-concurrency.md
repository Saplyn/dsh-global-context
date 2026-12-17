# Async and concurrency

> Last verified: 2026-12-17 · Applies to: Rust 1.100.1 (2024 edition) · Status: verified
> Sources: [The Book: concurrency](https://doc.rust-lang.org/book/ch16-00-concurrency.html), [The Book: async](https://doc.rust-lang.org/book/ch17-00-async-await.html), [Tokio tutorial](https://tokio.rs/tokio/tutorial), [rayon](https://docs.rs/rayon/), [std::sync](https://doc.rust-lang.org/std/sync/)

## Choose the model

| Need | Choice |
|---|---|
| A few long-lived tasks; simple concurrency | `std::thread` plus `Arc<Mutex<T>>` or a channel |
| Threads that borrow local data | `std::thread::scope` (1.63+) |
| Many network, timer, or async I/O operations | `tokio` (or another runtime; pick one) |
| CPU-bound data parallelism | `rayon` or a dedicated thread pool |
| UI thread | Keep rendering and the event loop there; move I/O and computation off it |
| One-time global initialization | `OnceLock` / `LazyLock` |
| Global counters and flags | Atomic types |
| Shared mutable state across threads | `Arc<Mutex<T>>` / `Arc<RwLock<T>>`; consider message passing first |

The compiler prevents data races, not logical races, deadlocks, or starvation.
Prefer moving ownership through channels to sharing mutable state.

## `Send` and `Sync`

- `Send`: a value can be moved to another thread.
- `Sync`: `&T` can be shared across threads (equivalently, `&T: Send`).
- Common traits: `String`, `Vec<T>` (when `T: Send`), `Arc<T>` (when
  `T: Send + Sync`), and `Mutex<T>` (when `T: Send`).
- `Rc<T>`, `RefCell<T>`, and `Cell<T>` are `!Send` / `!Sync`; use them only on a
  single thread.
- `std::sync::MutexGuard<'_, T>` is `!Send`; do not hold it across `.await`.
- Raw pointers are `!Send + !Sync`. An `unsafe impl Send/Sync` requires a written
  safety argument; see [unsafe-and-ffi.md](unsafe-and-ffi.md).
- Spawned closures and futures usually need `Send + 'static`. Use `move` and
  owned data, often wrapped in `Arc`.

## Threads and channels

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0u64));
let mut handles = Vec::new();
for _ in 0..4 {
    let counter = Arc::clone(&counter);
    handles.push(thread::spawn(move || {
        for _ in 0..1000 {
            *counter.lock().unwrap() += 1;
        }
    }));
}
for handle in handles {
    handle.join().unwrap();
}
assert_eq!(*counter.lock().unwrap(), 4000);
```

```rust
use std::sync::mpsc;
use std::thread;

let (tx, rx) = mpsc::channel();
for value in 0..4 {
    let tx = tx.clone();
    thread::spawn(move || {
        // In production, handle a closed receiver instead of unwrapping.
        tx.send(value).unwrap();
    });
}
drop(tx); // Otherwise rx.iter() waits for senders forever.
let sum: i32 = rx.iter().sum();
assert_eq!(sum, 6);
```

- `std::thread::scope` can borrow local data and joins its threads at the end of
  the scope:

```rust
let data = vec![1, 2, 3];
std::thread::scope(|scope| {
    scope.spawn(|| println!("{data:?}"));
});
```

- `std::sync::mpsc` is multi-producer, single-consumer, and unbounded. For
  multiple consumers, `select`, or a bounded queue, use `crossbeam-channel` or a
  tokio channel.
- A closed channel is normal lifecycle. Handle `send`/`recv` errors; do not
  blindly unwrap. `rx.iter()` ends when every sender is dropped.
- A panicking spawned thread is reported by `join()` as an error. It does not
  automatically stop the process, but state may be inconsistent; handle or
  report it at the boundary.
- Add bounded queues or semaphores for backpressure. Unbounded queues grow until
  memory runs out.

## Atomics and locks

- Atomics (`AtomicBool`, `AtomicU64`, `AtomicUsize`, ...) fit counters, flags,
  and simple publication. Start with `SeqCst`; relax ordering only after proving
  correctness. `Relaxed` does not establish synchronization relationships.
- `Mutex<T>` protects data, not an abstract block of code. Keep the critical
  section small and do not perform network/file I/O or long computation inside.
- Always acquire multiple locks in one consistent order to avoid deadlock. Do
  not call unknown callbacks while holding a lock.
- `std::sync::Mutex` poisons after a panic in the critical section. Decide
  whether to report the poison error or recover the value. `parking_lot::Mutex`
  is faster and does not poison, but its semantics differ.
- `RwLock` pays off when reads dominate and writes are infrequent. Check its
  fairness and poisoning behavior.
- For high-contention maps, profile before reaching for sharding or `DashMap`.
  Those add different consistency and iteration semantics.
- `OnceLock` / `LazyLock`:

```rust
use std::sync::LazyLock;

static TABLE: LazyLock<Vec<u32>> = LazyLock::new(|| vec![1, 2, 3]);

fn table() -> &'static [u32] {
    &TABLE
}
```

## Async basics

- `async fn` returns a future. Nothing runs until the future is awaited or
  polled by an executor.
- `#[tokio::main]` starts a runtime. The default is multi-threaded; small CLIs
  can use `#[tokio::main(flavor = "current_thread")]`. Do not call `block_on`
  from inside an asynchronous context using the same runtime.
- `.await` yields the current task; it does not block the thread. Calling a
  blocking API from async code blocks the runtime worker. Common offenders:
  `std::thread::sleep`, synchronous file/network I/O, long CPU work, and holding
  a lock too long.
- Move blocking work to `tokio::task::spawn_blocking` or a dedicated thread. Use
  `rayon` for CPU-bound data parallelism.
- `tokio::spawn` requires `Send + 'static`. Capture owned data (or `Arc`). If a
  future is not `Send`, use `spawn_local` with a `LocalSet` or restructure.
- `tokio::join!` waits for several futures; `try_join!` returns early on failure;
  `select!` waits for the first to finish and drops the others. Dropping a
  future cancels it at its current await point.
- Timeouts: `tokio::time::timeout(duration, future).await??`. Avoid real sleeps
  in tests; use `tokio::time::pause()` and `advance()` with the `test-util`
  feature.
- Streams use `futures::StreamExt` or `tokio_stream`; watch backpressure.
- Network primitives: `tokio::net::{TcpListener, TcpStream}` and
  `AsyncReadExt`/`AsyncWriteExt` (`read_exact`, `write_all`).

```rust
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let handle = tokio::spawn(async {
        tokio::time::sleep(std::time::Duration::from_millis(10)).await;
        42
    });
    let value = handle.await?;
    println!("{value}");
    Ok(())
}
```

```rust
let bytes = tokio::task::spawn_blocking(|| std::fs::read("config.toml")).await??;
```

## Locks and `.await`

```rust
use std::sync::Mutex;

async fn update(state: &Mutex<u64>) {
    let value = { *state.lock().unwrap() }; // Lock scope ends here.
    let next = compute(value).await;        // No lock held across .await.
    *state.lock().unwrap() = next;
}
```

- Do not hold a `std::sync::MutexGuard` across `.await`; either it fails the
  `Send` bound or it can deadlock.
- If a lock genuinely must cross an await point, use a tokio async lock such as
  `tokio::sync::Mutex` / `RwLock`. Often the better fix is to shrink the lock
  scope, clone the data out, or move to an actor/channel design.
- An actor owns its state in one task and receives commands over a channel. No
  `Arc<Mutex<...>>` is needed, and state changes are serialized by the task.

## Cancellation, task management, and shutdown

- Dropping a future cancels it at the last `.await`; synchronous sections between
  await points are not interrupted. A `select!` branch must be cancel-safe if it
  has side effects. Check the operation's documentation for cancellation
  semantics.
- `JoinHandle::abort()` requests cancellation. Await `join()` to observe the
  result or panic (`JoinError`). Do not spawn tasks and forget them; at least
  log failures, and use a `JoinSet` for dynamic tasks that must be tracked.
- For graceful shutdown, propagate a stop signal with a `CancellationToken`
  (`tokio-util`) or a `watch` channel, stop accepting new work, wait for
  in-flight work with a timeout, then abort what remains.
- `spawn_blocking` tasks cannot be cancelled; they run to completion. Design
  them to be idempotent or to abandon their result.
- Do not add async to a simple blocking CLI without a concurrency requirement.
  A blocking client with timeouts can be simpler and easier to reason about.

## Async traits and closures

- Rust 1.75 supports `async fn` in traits and return-position `impl Future` in
  traits, but such methods are not dyn-compatible by default. For `dyn Trait`,
  use `async-trait` (boxed futures) or return a boxed future manually.
- Rust 1.85 adds async closures and `AsyncFn` / `AsyncFnMut` / `AsyncFnOnce`.
  These model callbacks that return futures borrowing their captures. An ordinary
  closure returning `async { ... }` cannot express that borrow.
- For libraries exposing async traits, think about `Send` requirements on the
  returned future; `tokio::spawn` requires `Send`.
- Generic async code can produce large state machines and long compile times.
  Box futures when the heterogeneous/standalone boundary needs it.

## Sources

- [The Rust Programming Language: concurrency](https://doc.rust-lang.org/book/ch16-00-concurrency.html)
- [The Rust Programming Language: async](https://doc.rust-lang.org/book/ch17-00-async-await.html)
- [Tokio tutorial](https://tokio.rs/tokio/tutorial) and [Tokio docs](https://docs.rs/tokio/)
- [rayon](https://docs.rs/rayon/)
- [Rust 1.85 release notes: async closures](https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/)
- [Effective Rust: shared-state concurrency](https://www.lurklurk.org/effective-rust/deadlock.html)
