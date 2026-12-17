# Connecting Tauri's Rust core and frontend

> Last verified: 2026-12-17 · Applies to: Tauri 2.13 · Status: verified
> Sources: [Calling Rust](https://v2.tauri.app/develop/calling-rust/), [Calling the frontend](https://v2.tauri.app/develop/calling-frontend/), [State management](https://v2.tauri.app/develop/state-management/)

## Choose the communication pattern

| Need | Mechanism | Watch for |
|---|---|---|
| One request, one answer or error | Rust command + JS `invoke` | Validate inputs in Rust; return serializable data |
| Notify several views that state changed | Event + `listen` | No built-in reply; target the right audience and unregister listeners |
| Ordered progress for one running operation | `Channel<T>` passed to a command | Set `onmessage` before invoking; avoid flooding the render loop |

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
For commands in a separate module expose the function and register its path.

```ts
import { invoke } from '@tauri-apps/api/core'

export async function greet(displayName: string) {
  return invoke<string>('greet', { displayName })
}
```

- Command names match Rust function names. Argument keys default to camelCase
  (`displayName` → `display_name`). Nested struct fields follow Serde rules;
  use `#[serde(rename_all = "camelCase")]` where needed.
- `Ok` resolves and `Err` rejects the promise. Catch failures at the UI
  boundary. For production use typed, serializable errors with stable codes
  and safe messages. TypeScript generics alone do not check runtime values.
- Keep sync commands short: by default they run on the main thread. Use
  `async fn` for async I/O; move blocking or CPU-heavy tasks off async workers.
  Prefer owned inputs in async commands. See [Rust concurrency](../rust/async-and-concurrency.md).
- Register shared services once with `.manage(value)` and inject the exact
  managed type as `tauri::State<'_, T>`. If you managed `Mutex<AppState>`,
  request that full type. Release a standard mutex guard before `.await`.
- `listen` returns a promise of an unlisten function. Clean it up when the
  view goes away, including if registration finishes after unmount. For
  missed events, reload authoritative state through a command.

If an invocation fails, check the runtime (browser tab vs Tauri webview),
handler registration, argument names, serialization and [permissions](shipping.md)
before changing the UI.
