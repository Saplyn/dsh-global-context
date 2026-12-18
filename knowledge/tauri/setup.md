# Tauri project setup

> Last verified: 2026-12-18 · Applies to: Tauri 2.13 · Status: verified
> Sources: [Prerequisites](https://tauri.app/start/prerequisites/), [Create a project](https://tauri.app/start/create-project/), [Project structure](https://tauri.app/start/project-structure/), [Vite](https://tauri.app/start/frontend/vite/), [Nuxt](https://tauri.app/start/frontend/nuxt/), [Updating dependencies](https://tauri.app/develop/updating-dependencies/)

## Install prerequisites

Install Rust with rustup and restart the terminal. On Windows select the MSVC
toolchain as the default (`rustup default stable-msvc` if needed). The official
prerequisites list is OS-specific:

- **Windows:** Microsoft C++ Build Tools with "Desktop development with C++"
  and WebView2. Windows 10 version 1803+ and Windows 11 normally include
  WebView2; Windows 7 requires installing it. Building MSI installers requires
  the optional Windows VBSCRIPT feature.
- **macOS Catalina 10.15+:** Xcode, or only Xcode Command Line Tools for
  desktop-only development.
- **Linux:** WebKitGTK 4.1 development packages and the distribution's build
  dependencies. For Debian/Ubuntu the official command is:
  ```sh
  sudo apt update
  sudo apt install libwebkit2gtk-4.1-dev \
    build-essential curl wget file libxdo-dev libssl-dev \
    libayatana-appindicator3-dev librsvg2-dev
  ```
- **JavaScript frontend:** Node.js LTS. npm is the default; `corepack enable`
  enables pnpm or yarn.
- **Android:** Android Studio, `JAVA_HOME`, Android SDK Platform,
  Platform-Tools, NDK (side by side), Build-Tools, Command-line Tools,
  `ANDROID_HOME`, `NDK_HOME`, and Rust targets
  `aarch64-linux-android`, `armv7-linux-androideabi`,
  `i686-linux-android`, `x86_64-linux-android`.
- **iOS:** macOS and full Xcode (not only Command Line Tools), Rust targets
  `aarch64-apple-ios`, `x86_64-apple-ios`, `aarch64-apple-ios-sim`,
  Homebrew, and CocoaPods.

## New app or existing frontend

```sh
npm create tauri-app@latest
# Choose a project name, bundle identifier, frontend and package manager.
npm install
npm run tauri dev
```

The official guide also offers pnpm, yarn, bun, Deno, Bash/PowerShell and Cargo
invocations. It recommends starting with the vanilla TypeScript template if
unsure; a framework can be integrated later.

For an existing frontend without `src-tauri`, install the local CLI and
initialize in the frontend root:

```sh
npm install -D @tauri-apps/cli@latest
# Add this only if the frontend invokes Tauri APIs:
npm install @tauri-apps/api@latest
npx tauri init
npx tauri dev
```

`tauri init` asks for the app name, window title, web asset directory, dev
server URL and frontend dev/build commands. Preserve the project's package
manager and use the local CLI.

## Project structure

```text
tauri-app/
├── package.json
├── index.html
├── src/
└── src-tauri/
    ├── Cargo.toml
    ├── Cargo.lock
    ├── build.rs
    ├── tauri.conf.json
    ├── src/
    │   ├── main.rs
    │   └── lib.rs
    ├── icons/
    ├── capabilities/
    └── gen/schemas/
```

`tauri.conf.json` is the main config and the marker the Tauri CLI uses to find
the Rust project. `build.rs` calls `tauri_build::build()`. `src/lib.rs` holds
the Rust code and the mobile entry point marked
`#[cfg_attr(mobile, tauri::mobile_entry_point)]`; `src/main.rs` is the desktop
entry point and calls `app_lib::run()`. Modify `lib.rs`, not `main.rs`.
`capabilities/` contains capability files, `gen/schemas/` is generated, and
`tauri android init`/`tauri ios init` generate `gen/android` and `gen/apple`.
Desktop icons default to `src-tauri/icons/`.

Tauri compiles the JavaScript project to static files and then compiles the
Rust project, which bundles those files. A Rust-only app can use `src-tauri`
as its top-level project or as a member of a Rust workspace.

## Connect the frontend build

Example `src-tauri/tauri.conf.json` for a Vite app with npm scripts `dev` and
`build`:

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

- **Vite:** set `server.port: 5173` and `server.strictPort: true` so an
  occupied port fails visibly; set `clearScreen: false`; ignore
  `**/src-tauri/**` in `server.watch.ignored`; set
  `envPrefix: ['VITE_', 'TAURI_ENV_']`. For physical mobile devices, use
  `process.env.TAURI_DEV_HOST` for the host and HMR settings instead of a
  hard-coded machine address. The guide's build target is `chrome105` on
  Windows and `safari13` on macOS/Linux. Vite only emits assets it can see at
  build time; a URL assembled at runtime can work in development but be
  missing from `dist`, so import or copy such files deliberately.
- **Nuxt:** the official guide (accurate as of Nuxt 4.2) sets `ssr: false`,
  `frontendDist: "../dist"`, `beforeBuildCommand: "npm run generate"`,
  `devUrl: "http://localhost:3000"` and `devServer.host: '0'` for device
  discovery. Set `strictPort: true`, `envPrefix: ['VITE_', 'TAURI_']`, and
  ignore `src-tauri` in the watcher. Do not assume Nitro routes or SSR will
  run in the packaged webview.
- **Development vs release:** development loads `devUrl`; `tauri build` embeds
  files from `frontendDist`, relative to `tauri.conf.json`. Check for
  `index.html` there after a build. The dev server and its proxy do not ship
  with the app.
- **Mobile:** after installing the platform prerequisites, run
  `npx tauri android init` or `npx tauri ios init`, then use the corresponding
  `dev`/`build` commands. Use `TAURI_DEV_HOST` for physical-device HMR. Run
  `npx tauri info` to inspect detected toolchains and versions.

Keep `tauri` and `@tauri-apps/api` on the same minor version. Paired plugin
crates and JavaScript packages must use the same exact version, for example
`tauri-plugin-dialog` and `@tauri-apps/plugin-dialog` both `2.2.1`. Update with
the project's package manager and `cargo update` in `src-tauri`.
