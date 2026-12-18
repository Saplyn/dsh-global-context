# Writing a Tauri v2 plugin

> Last verified: 2026-12-18 · Applies to: Tauri v2 (2.13 core/CLI family) · Status: verified
> Sources: [Plugin development](https://tauri.app/develop/plugins/), [Mobile plugin development](https://tauri.app/develop/plugins/develop-mobile/), [Command permissions](https://tauri.app/develop/plugins/#command-permissions), [Official plugin examples](https://github.com/tauri-apps/plugins-workspace)

Use a plugin when functionality needs reuse across apps, plugin lifecycle hooks,
or native mobile bindings. For a single app's business logic, start with an
[app command](ipc.md). A plugin is a Cargo crate plus an optional NPM package;
it can also include an Android library (Kotlin) and a Swift package for iOS.

## Keep names and registration in sync

1. Scaffold with the v2 CLI: `npx @tauri-apps/cli plugin new example`.
   Use `--no-api` for Rust-only use, and `--android` / `--ios` if the plugin
   needs native implementations on those platforms. Existing plugins can add
   mobile support with `plugin android add` and `plugin ios add`.
2. Plugin names and permission identifiers may contain only lowercase ASCII
   letters, digits and hyphens; a hyphen cannot be leading or trailing, and a
   single colon is allowed only when using a prefix such as
   `plugin-name:allow-read`. Underscores, uppercase letters and repeated
   colons fail validation. The base name is limited to 64 characters and the
   full identifier to 129.
3. Expose `init<R: Runtime>() -> TauriPlugin<R>` from the crate using
   `tauri::plugin::Builder::new("example")`. Use `setup` for shared state or
   platform initialization, then register the plugin on the app builder.
   For Rust consumers, an extension trait can expose a service without IPC.
4. For a webview command such as `ping`, register it with
   `tauri::generate_handler![commands::ping]` and include `"ping"` in the list
   passed to `tauri_plugin::Builder::new(COMMANDS)` in the plugin's `build.rs`.
   The runtime handler and build-time permission list serve different purposes.
5. In the JS wrapper under `guest-js/`, call
   `invoke<Reply>('plugin:example|ping', args)` via `@tauri-apps/api/core`.
   Keep argument, result and error shapes synchronized with the Rust API.
   Make breaking changes to that contract explicit when releasing the pair.

The plugin's `[package.metadata.platforms.support]` table in `Cargo.toml`
declares target support for `windows`, `linux`, `macos`, `android` and `ios`.
Each entry has a required `level` (`full`, `partial` or `none`) and optional
notes; Tauri's plugin support table and platform filter are generated from this
metadata. Keep the declared support accurate when adding native mobile code.

## Permissions are part of the plugin API

- Plugin commands are denied by default. Build-time command declarations
  generate individual `allow-*` / `deny-*` permissions. Put intentionally
  chosen grants in `permissions/default.toml` and custom permission definitions
  under `permissions/`; consuming apps choose which permissions to grant in
  [capabilities](shipping.md). The Tauri CLI adds a plugin's default permission
  when adding the plugin, so review the result rather than assuming it is the
  narrowest grant.
- Avoid broad defaults for filesystem, process or network operations. If you
  define a command or global scope, document its schema and enforce the scope
  in the implementation; declaring scope data does not validate your inputs.
- Test the command through a sample Tauri app with and without its grant.
  Add coverage for invalid arguments, disallowed scope entries, and each
  supported target. Mock the JS boundary for fast UI tests, but also exercise
  real IPC in a native build.

For mobile-specific APIs, keep the JS contract stable and branch behind the Rust
interface. The official [mobile guide](https://tauri.app/develop/plugins/develop-mobile/)
shows how Android/Kotlin (`@TauriPlugin`, `@Command`) and iOS/Swift (`@objc`
functions on a `Plugin` class) implementations connect to Rust. OS permission
declarations, user prompts, and Tauri capability grants are separate
requirements. Test permission denial and cancellation on devices.
