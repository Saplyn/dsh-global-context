# Tauri permissions, testing and releases

> Last verified: 2026-12-18 · Applies to: Tauri 2.13 · Status: verified
> Sources: [Capabilities](https://v2.tauri.app/security/capabilities/), [Permissions](https://v2.tauri.app/security/permissions/), [Tests](https://v2.tauri.app/develop/tests/), [Distribution](https://v2.tauri.app/distribute/), [Updater](https://v2.tauri.app/plugin/updater/), [Tauri CLI reference](https://v2.tauri.app/reference/cli/)

## Review the native boundary

1. For a plugin, check target support and review the Rust registration, JS
   dependency and capability changes. See [plugin setup](plugins.md).
2. A **permission** allows or denies commands and can limit their scope. A
   **capability** assigns permissions to matching windows/webviews. Grant
   only the operations and paths each view needs. Keep remote content out
   of privileged views and avoid granting remote origins native access.
3. Review all matching files in `src-tauri/capabilities/`: by default all are
   enabled, and overlapping grants combine. An explicit capability list under
   `app.security.capabilities` selects which are included. Adding a narrow
   capability doesn't cancel a broad grant elsewhere.
4. **Custom app commands differ from plugin commands.** By default, registered
   app commands are available to all app windows/webviews. To narrow access,
   see [AppManifest::commands](https://v2.tauri.app/security/capabilities/)
   and grant the resulting permissions deliberately. Validate arguments and
   enforce business rules in Rust even when the UI hides an action.

## Build through the Tauri CLI

- **Always build a Tauri app with its CLI** (`npm run tauri build`,
  `bun run tauri build`, `cargo tauri build`, or the project's script that
  wraps one of these). Never replace it with a hand-written
  `cargo build --release`, `cargo build --profile ...`, or `cargo zigbuild`
  command.
- The CLI passes the production frontend feature that raw Cargo builds omit.
  Observed command: `cargo build --profile=tauri --bins --features
  tauri/custom-protocol`. Without `tauri/custom-protocol`, `dev` stays true,
  `tauri::generate_context!` embeds no `frontendDist` assets, and the app
  tries to load `build.devUrl` even when built with a release-like profile.
  Symptom in the packaged app: a blank window saying
  `Could not connect to localhost: Connection refused` while the dev server
  is not running.
- Cargo-only options go after `--`, e.g.
  `tauri build --no-bundle -- --profile=tauri`. The CLI still supplies the
  required feature. Verify a packaged build with the dev server stopped and
  confirm the frontend assets are embedded (the binary grows by roughly the
  frontend bundle size; dev-only builds are noticeably smaller).
- Cross-compilation still needs the target and native linker/toolchain setup,
  but do not bypass the CLI. For Windows GNU targets, `embed-resource` needs a
  resource compiler; set `RC=/usr/bin/llvm-windres` when
  `x86_64-w64-mingw32-windres` is absent, and include `WebView2Loader.dll`
  next to a GNU-target `.exe` (GNU targets link it dynamically; MSVC links the
  static loader).

## Test what ships

- Test Rust business logic independently and frontend behavior against a
  mocked bridge. Tauri's mock runtime does not execute a native webview.
- Test the packaged application on each target with the dev server stopped.
  Check cold launch, assets and routing, allowed and denied operations,
  storage persistence, and shutdown. A browser-only test misses native IPC.
- `npx tauri build` runs the frontend build hook and normally creates native
  bundles. Use `npx tauri android build` or `npx tauri ios build` for mobile.
  Check platform-specific packaging, signing and store requirements before
  promising a release. Keep the application identifier stable across upgrades.
- Desktop self-updates via the updater plugin require signed update artifacts.
  This signature is distinct from platform code signing. Ship the public key,
  keep the private key in protected release infrastructure with secure backup,
  and test upgrading a previously installed build, not just a fresh install.
