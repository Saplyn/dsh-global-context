# Tauri permissions, testing and release builds

> Last verified: 2026-12-18 · Applies to: Tauri 2.13 · Status: verified
> Sources: [Capabilities](https://tauri.app/security/capabilities/), [Permissions](https://tauri.app/security/permissions/), [Tests](https://tauri.app/develop/tests/), [Mock APIs](https://tauri.app/develop/tests/mocking/), [Distribution](https://tauri.app/distribute/), [Configuration Files](https://tauri.app/develop/configuration-files/), [Tauri CLI reference](https://tauri.app/reference/cli/)

## Review the native boundary

1. For a plugin, check target support and review the Rust registration, JS
   dependency and capability changes. See [plugin setup](plugins.md).
2. A **permission** allows or denies commands and can limit their scope. A
   **capability** assigns permissions to matching windows/webviews. Windows are
   matched by label, not title. Grant only the operations, paths and URLs each
   view needs; keep remote content out of privileged views.
3. All capability files in `src-tauri/capabilities/` are enabled by default.
   Once `app.security.capabilities` explicitly lists capabilities, only those
   are used. Capabilities can target `linux`, `macOS`, `windows`, `iOS` and
   `android` with a `platforms` array. A window or webview covered by several
   capabilities receives the merged permissions of all of them, so a narrow
   grant does not cancel a broader grant.
4. The default API is available only to code bundled with the app. Remote
   origins need an explicit capability `remote.urls` grant. On Linux and
   Android, Tauri cannot distinguish an embedded iframe from the window itself,
   so use remote grants cautiously.
5. **Custom app commands differ from plugin commands.** Commands registered with
   `tauri::Builder::invoke_handler` are available to every app window and webview
   by default. To restrict them at the command-manifest level, use
   `AppManifest::commands` in `build.rs`:
   ```rust
   fn main() {
       tauri_build::try_build(
           tauri_build::Attributes::new().app_manifest(
               tauri_build::AppManifest::new().commands(&["your_command"]),
           ),
       )
       .unwrap();
   }
   ```
   Plugin commands are denied by default until a permission grants them.
   Validate arguments and enforce business rules in Rust even when the UI hides
   an action.

## Build and bundle

- **Use the Tauri CLI for release builds** (`npm run tauri build`,
  `bun run tauri build`, `cargo tauri build`, or the project's equivalent).
  The configuration guide states that `tauri dev` and `tauri build` manage the
  required `tauri` Cargo features from the app configuration and run the
  before-build hook. A hand-written `cargo build` bypasses that CLI management.
- `tauri build` normally creates the configured bundles. To separate the
  steps, use `tauri build --no-bundle`, then
  `tauri bundle --bundles app,dmg`. `--config` merges a JSON configuration or
  file for build variants. Mobile builds use `tauri android build` and
  `tauri ios build`.
- Installer formats, code signing, notarization, app stores, CI and updater
  delivery are covered in [packaging and delivery](delivery.md). Windows MSI
  installers require Windows and the VBSCRIPT optional feature; Tauri officially
  supports the MSVC Windows target. For cross-built NSIS installers, follow the
  official `cargo-xwin`/NSIS route rather than an unsupported GNU target.
- Test the packaged app with the dev server stopped and confirm `frontendDist`
  assets were embedded. `tauri.conf.json` provides the app version when set;
  otherwise Tauri uses the `src-tauri/Cargo.toml` package version. Keep the
  application identifier stable across upgrades.

## Test what ships

- Tauri's mock runtime supports unit/integration tests without executing native
  webview libraries. Frontend tests can mock IPC with
  `@tauri-apps/api/mocks` (`mockIPC`, event mocks) and clear mocks after each
  test.
- End-to-end testing uses WebDriver. WebdriverIO Tauri testing supports Windows,
  Linux and macOS; the WebDriver protocol can be driven directly on Windows and
  Linux, while macOS has no desktop WebDriver client.
- Browser-only tests miss native IPC and the system webview. On each target,
  test the packaged app for cold launch, assets and routing, allowed and denied
  operations, storage persistence and shutdown. Add real native IPC coverage
  alongside mocked frontend tests.
- The official GitHub Actions guide uses `tauri-action` to run the Tauri CLI and
  create releases. Any CI runner works if that platform's build libraries are
  installed. See [delivery](delivery.md#updates-and-ci-delivery).
