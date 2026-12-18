# Choosing and using Tauri plugins

> Last verified: 2026-12-18 · Applies to: Tauri v2 (2.13 core/CLI family); plugins version independently · Status: verified
> Sources: [Official plugin catalog and support table](https://tauri.app/plugin/), [Official plugin workspace](https://github.com/tauri-apps/plugins-workspace), [Using plugin permissions](https://tauri.app/learn/security/using-plugin-permissions/), [Updating dependencies](https://tauri.app/develop/updating-dependencies/), [Plugin development](https://tauri.app/develop/plugins/)

Start with the [official support table](https://tauri.app/plugin/#support-table),
then read the plugin's guide for the particular API and target. Plugins declare
platform support as `full`, `partial` or `none` (with optional notes) in their
package metadata, so a plugin can support a platform without supporting every
operation there. For community plugins, also check the v2 release,
maintenance, license, and native code you will ship. Prefer a small
[app command](ipc.md) over a broad plugin API when the UI only needs one
application-specific operation.

Keep versions aligned: `tauri` and `@tauri-apps/api` must share the same minor
version, while paired plugin crates and JavaScript packages must use the same
exact version (for example `tauri-plugin-dialog` and
`@tauri-apps/plugin-dialog` both `2.2.1`). The Tauri CLI adds a plugin's default
permission when adding it, but review the generated capability rather than
assuming the default is the narrowest suitable grant.

## Useful choices

| Need | Start with | Decision to make |
|---|---|---|
| Pick a file or folder | [Dialog](https://tauri.app/plugin/dialog/) | A picker is not a general file API; handle cancellation and check platform-specific return values. |
| Read or write application files | [File System](https://tauri.app/plugin/file-system/) | Grant the specific operation and path scope, or keep I/O in Rust when the UI does not need raw files. |
| Open a link or reveal a file | [Opener](https://tauri.app/plugin/opener/) | Scope allowed URLs/paths; don't grant process execution for this. |
| Preferences, relational data, secrets | [Store](https://tauri.app/plugin/store/), [SQL](https://tauri.app/plugin/sql/), [Stronghold](https://tauri.app/plugin/stronghold/) | Store is persistent key/value data, not a vault; SQL requires an engine Cargo feature. Prefer narrow Rust commands for sensitive or application-specific queries. |
| Native HTTP | [HTTP Client](https://tauri.app/plugin/http-client/) | Use browser fetch when sufficient; grant only the service URLs the native client needs. |
| System-wide shortcuts and native alerts | [Global Shortcut](https://tauri.app/plugin/global-shortcut/), [Notification](https://tauri.app/plugin/notification/) | Use ordinary page shortcuts when focus is sufficient. Check OS restrictions and notification permission prompts. |
| Bundle and launch a helper process | [Shell](https://tauri.app/plugin/shell/), [Sidecars](https://tauri.app/develop/sidecar/) | Expose a fixed executable and bounded arguments, not an arbitrary command line from the UI. |
| Desktop application updates | [Updater](https://tauri.app/plugin/updater/) | Desktop only; signed update artifacts and configured endpoints. See [delivery](delivery.md#updates-and-ci-delivery). |

## Install, wire, grant

For example, run `npm run tauri add dialog` in an npm scaffold, then review the
diff. It adds dependencies and can register the plugin and default permission;
verify all three. Use the project's actual package manager and CLI. Manual setup
uses the same pieces:

1. Add `tauri-plugin-dialog` to the Rust app and
   `@tauri-apps/plugin-dialog` to the frontend if it calls the plugin. Paired
   Rust/JS releases must resolve the same version.
2. Register `.plugin(tauri_plugin_dialog::init())` on the app builder.
   Other plugins may use their own builder/configuration or need target guards.
   Restart the native app after modifying Rust or capability configuration.
3. Grant the invocation to the intended window/webview in
   `src-tauri/capabilities/`. For an open-only picker, add
   `"dialog:allow-open"` to that capability's `permissions` instead of granting
   an entire default set. Inspect the plugin's permission table;
   `plugin:default` is a named set, not a synonym for every command. The
   default API is only available to bundled code unless a capability grants
   remote URLs explicitly; remote grants are especially sensitive on Linux and
   Android because embedded iframes cannot be distinguished from the window.
4. Import `open` from `@tauri-apps/plugin-dialog` and call it inside a Tauri
   webview, not a standalone browser tab. `null` means cancellation. Writing
   the selected path is a separate operation from opening a picker.

## Troubleshoot by layer

- **Import works, command unavailable:** check the Tauri runtime, plugin
  registration on this target, and the resolved Rust/JS versions.
- **Command not allowed:** check the exact permission identifier, window or
  webview label, platform and active capability files. Matching capabilities
  combine; a narrow addition does not remove other grants.
- **Forbidden path/URL/argument:** the command can be enabled without allowing
  the requested resource. Check the plugin's scope schema and allow/deny
  entries. Capability grants do not replace OS permission prompts.
- Test both an allowed action and a denied action in the packaged app. See
  [release checks](shipping.md) and [delivery](delivery.md).

To build your own reusable integration, see [plugin development](plugin-development.md).
