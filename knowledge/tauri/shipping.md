# Tauri permissions, testing and releases

> Last verified: 2026-12-17 · Applies to: Tauri 2.13 · Status: verified
> Sources: [Capabilities](https://v2.tauri.app/security/capabilities/), [Permissions](https://v2.tauri.app/security/permissions/), [Tests](https://v2.tauri.app/develop/tests/), [Distribution](https://v2.tauri.app/distribute/), [Updater](https://v2.tauri.app/plugin/updater/)

## Review the native boundary

1. For an official plugin, check target support and its install guide. Use
   the CLI where supported (e.g. `npx tauri add dialog`), then inspect the
   Rust plugin initialization, JS dependency and capability changes. A JS
   import alone doesn't register a native plugin.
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
