# Writing a Tauri v2 plugin

> Last verified: 2026-12-17 · Applies to: Tauri v2 (2.13 core/CLI family) · Status: verified
> Sources: [Plugin development](https://v2.tauri.app/develop/plugins/), [Mobile plugin development](https://v2.tauri.app/develop/plugins/develop-mobile/), [Writing plugin permissions](https://v2.tauri.app/learn/security/writing-plugin-permissions/), [Official plugin examples](https://github.com/tauri-apps/plugins-workspace)

Use a plugin when functionality needs reuse across apps, plugin lifecycle hooks,
or native mobile bindings. For a single app's business logic, start with an
[app command](ipc.md). A plugin is a Rust crate; the JS wrapper and native
Android/iOS implementations are optional.

## Keep names and registration in sync

1. Scaffold with the v2 CLI: `npx @tauri-apps/cli@2 plugin new example`.
   Use `--no-api` for Rust-only use, and `--android` / `--ios` if the plugin
   needs native implementations on those platforms. Use lowercase names with
   hyphens rather than underscores in plugin identifiers.
2. Expose `init<R: Runtime>() -> TauriPlugin<R>` from the crate using
   `tauri::plugin::Builder::new("example")`. Use `setup` for shared state or
   platform initialization, then register the plugin on the app builder.
   For Rust consumers, an extension trait can expose a service without IPC.
3. For a webview command such as `ping`, register it with
   `tauri::generate_handler![commands::ping]` and include `"ping"` in the list
   passed to `tauri_plugin::Builder::new(COMMANDS)` in the plugin's `build.rs`.
   The runtime handler and build-time permission list serve different purposes.
4. In the JS wrapper under `guest-js/`, call
   `invoke<Reply>('plugin:example|ping', args)` via `@tauri-apps/api/core`.
   Keep argument, result and error shapes synchronized with the Rust API.
   Make breaking changes to that contract explicit when releasing the pair.

## Permissions are part of the plugin API

- Build-time command declarations generate individual `allow-*` / `deny-*`
  permissions. Put intentionally chosen grants in `permissions/default.toml`
  and custom permission definitions under `permissions/`; consuming apps
  choose which permissions to grant in [capabilities](shipping.md).
- Avoid broad defaults for filesystem, process or network operations. If you
  define a command or global scope, document its schema and enforce the scope
  in the implementation; declaring scope data does not validate your inputs.
- Test the command through a sample Tauri app with and without its grant.
  Add coverage for invalid arguments, disallowed scope entries, and each
  supported target. Mock the JS boundary for fast UI tests, but also exercise
  real IPC in a native build.

For mobile-specific APIs, keep the JS contract stable and branch behind the Rust
interface. The official [mobile guide](https://v2.tauri.app/develop/plugins/develop-mobile/)
shows how Android/Kotlin and iOS/Swift commands connect to Rust via a plugin
handle. OS permission declarations, user prompts, and Tauri capability grants
are separate requirements. Test permission denial and cancellation on devices.
