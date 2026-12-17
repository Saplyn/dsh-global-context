# Tauri project setup

> Last verified: 2026-12-17 · Applies to: Tauri 2.13 · Status: verified
> Sources: [Prerequisites](https://v2.tauri.app/start/prerequisites/), [Create a project](https://v2.tauri.app/start/create-project/), [Vite](https://v2.tauri.app/start/frontend/vite/), [Nuxt](https://v2.tauri.app/start/frontend/nuxt/)

Install stable Rust and the host's native build dependencies first. Use the
official OS-specific list: Windows needs MSVC C++ build tools and WebView2;
Linux needs WebKitGTK 4.1 development packages and distro-specific libraries;
macOS needs Apple developer tools. Android needs the Android SDK/NDK and
matching Rust targets; iOS development requires macOS and Xcode.

## New app vs existing frontend

```sh
npm create tauri-app@latest
# Choose e.g. Vue + TypeScript and npm, then enter the generated directory.
npm install
npm run tauri dev
```

For an existing frontend without `src-tauri`, install the local CLI with
`npm install -D @tauri-apps/cli@^2`, add `@tauri-apps/api@^2` for JS IPC,
then run `npx tauri init` at the frontend root. Use `npx tauri dev` if no
`tauri` npm script exists. Preserve the project's package manager.

## Connect the two builds

Example `src-tauri/tauri.conf.json` fragment for a [Vite](../web/vite.md)
app whose npm scripts are `dev` and `build`:

```json
{
  "build": {
    "beforeDevCommand": "npm run dev",
    "devUrl": "http://localhost:5173",
    "beforeBuildCommand": "npm run build",
    "frontendDist": "../dist"
  }
}
```

- Set Vite `server.port: 5173` and `server.strictPort: true` so an occupied
  port fails visibly instead of leaving Tauri waiting on a different port.
  Ignore `**/src-tauri/**` in Vite's watcher to avoid Rust build churn.
- Development loads `devUrl`; release builds embed files from `frontendDist`,
  relative to the config file. Check for `index.html` there after the build.
  The dev server and its proxy do not ship with the app.
- For [Nuxt](../web/nuxt.md), the Tauri guide uses `ssr: false` and
  `npm run generate`. Point `frontendDist` at the actual generated static
  directory. Don't assume Nitro routes or SSR will run inside the packaged
  webview. Move local logic to commands or deploy a separate service.
- For mobile, initialize the target with `npx tauri android init` or
  `npx tauri ios init`, then use the corresponding `dev` command. A physical
  device's localhost is not the development machine; follow the Vite guide's
  `TAURI_DEV_HOST` and HMR setup rather than hard-coding a machine address.

In the shared desktop/mobile template, put builder setup and command
registration in `src-tauri/src/lib.rs` rather than only the desktop `main.rs`.
Keep the generated mobile entry attribute. See [IPC](ipc.md).
