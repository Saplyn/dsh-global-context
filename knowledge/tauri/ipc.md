# Connecting Tauri's Rust core and frontend

> Last verified: 2026-12-18 · Applies to: Tauri 2.13 · Status: verified
> Sources: [Calling Rust](https://tauri.app/develop/calling-rust/), [Calling the frontend](https://tauri.app/develop/calling-frontend/), [State management](https://tauri.app/develop/state-management/)

## Choose the communication pattern

| Need | Mechanism | Watch for |
|---|---|---|
| One request, one answer or error | Rust command + JS `invoke` | Validate inputs in Rust; return serializable data |
| Notify several views that state changed | Event + `listen` | Events are always async, JSON payloads, have no return value and no capability-level fine-grained control; target the right audience and unregister listeners |
| Ordered streaming or progress for one operation | `Channel<T>` passed to a command | Set `onmessage` before invoking; channels are faster and ordered, unlike the event system; avoid flooding the render loop |

Events are not designed for low-latency or high-throughput traffic; use
channels for downloads, child-process output, WebSocket messages and similar
streams. Tauri's mock runtime can exercise commands without a native webview.

## Minimal command contract

In the crate's `lib.rs`, define a command and add it to the existing handler:

```rust
#[tauri::command]
fn greet(display_name: String) -> Result<String, String> {
    let name = display_name.trim();
    if name.is_empty() { return Err("Name is required".into()); }
    Ok(format!("Hello, {name}!"))
}
```

Use `.invoke_handler(tauri::generate_handler![greet])` on the builder. List
all commands in one handler; repeated handler calls replace the previous one.
Command names must be unique across modules. Commands defined in `lib.rs`
cannot be `pub` because of a glue-code limitation; commands in a separate
module must be `pub`. Register a module command by its path:

```rust
mod commands;
tauri::Builder::default()
    .invoke_handler(tauri::generate_handler![commands::greet])
```

The JavaScript call is still `invoke('greet', ...)`; the module path is not part
of the command name.

```ts
import { invoke } from '@tauri-apps/api/core'

export async function greet(displayName: string) {
  return invoke<string>('greet', { displayName })
}
```

- Argument keys default to camelCase (`displayName` → `display_name`). Use
  `#[tauri::command(rename_all = "snake_case")]` for snake_case arguments;
  nested Serde fields follow Serde rules.
- `Ok` resolves and `Err` rejects the promise. Errors must implement
  `serde::Serialize`; prefer a typed error with stable codes and safe messages.
  TypeScript generics do not check runtime values.
- Synchronous commands run on the main thread unless declared
  `#[tauri::command(async)]`. Use `async fn` for async I/O and move blocking or
  CPU-heavy work off async workers. Async commands cannot take borrowed
  arguments such as `&str` or `State<'_, T>` without wrapping the return in
  `Result`; owned inputs are the simpler fix.
- Register shared services once with `.manage(value)` and inject the exact
  managed type as `tauri::State<'_, T>`. A mismatch such as requesting
  `State<'_, AppState>` instead of `State<'_, Mutex<AppState>>` compiles but
  fails at runtime. Release a standard mutex guard before `.await`; use a Tokio
  async mutex when a guard must cross an await point.
- Commands can inject `AppHandle` and `WebviewWindow`. For large binary returns,
  use `tauri::ipc::Response` instead of JSON serialization; for raw bodies and
  headers, use `tauri::ipc::Request`.

## Events, channels and listeners

- `listen` returns a promise of an unlisten function. Clean it up when the view
  goes away, including if registration finishes after unmount.
- `emit` delivers globally. A webview-specific `emitTo`/emitter event is not
  delivered to regular global listeners; use a catch-all target or
  `listen_any` when needed. In JavaScript the catch-all option is
  `{ target: { kind: 'Any' } }`.
- For a command that streams progress, create `new Channel<T>()`, set
  `onmessage` before invoking, and pass it in the command arguments. Set a
  timeout, proxy or headers on update requests if needed; see the updater
  plugin for that pattern.

If an invocation fails, check the runtime (browser tab vs Tauri webview),
handler registration, argument names, serialization, permissions
(`shipping.md`) and the exact managed state type before changing the UI.
