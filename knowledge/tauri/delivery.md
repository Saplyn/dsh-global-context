# Tauri packaging and delivery

> Last verified: 2026-12-18 · Applies to: Tauri 2.13 · Status: verified
> Sources: [Distribution](https://tauri.app/distribute/), [Windows Installer](https://tauri.app/distribute/windows-installer/), [macOS Application Bundle](https://tauri.app/distribute/macos-application-bundle/), [DMG](https://tauri.app/distribute/dmg/), [AppImage](https://tauri.app/distribute/appimage/), [Debian](https://tauri.app/distribute/debian/), [RPM](https://tauri.app/distribute/rpm/), [macOS Code Signing](https://tauri.app/distribute/sign/macos/), [Windows Code Signing](https://tauri.app/distribute/sign/windows/), [Linux Code Signing](https://tauri.app/distribute/sign/linux/), [Android Code Signing](https://tauri.app/distribute/sign/android/), [iOS Code Signing](https://tauri.app/distribute/sign/ios/), [App Store](https://tauri.app/distribute/app-store/), [Google Play](https://tauri.app/distribute/google-play/), [GitHub pipeline](https://tauri.app/distribute/pipelines/github/), [Updater](https://tauri.app/plugin/updater/)

`tauri build` compiles the app and, by default, bundles it in the formats
configured for the current target. Use `--no-bundle` to build without bundling,
then `tauri bundle --bundles app,dmg` to produce selected formats. `--config`
accepts a JSON file or string merged as a JSON Merge Patch for build variants.
Mobile builds use `tauri android build` and `tauri ios build`; `--aab` produces
an Android App Bundle, and `--open` opens the generated Xcode project. The app
version comes from `tauri.conf.json > version` when set, otherwise the package
version in `src-tauri/Cargo.toml`. Keep the application identifier stable across
updates. See [test what ships](shipping.md#test-what-ships) for checking the
packaged app with the dev server stopped.

## Icons and platform bundles

- Replace the default Tauri icon before shipping. `tauri icon [input]` accepts
  a square PNG or SVG with transparency and writes desktop icons to
  `src-tauri/icons` (and the mobile projects when present); configure the icon
  list under `bundle.icon`.
- Windows: `.msi` uses WiX v3 and can only be built on Windows; NSIS produces a
  setup `.exe`. Building an MSI requires the optional Windows VBSCRIPT feature.
  Tauri officially supports the MSVC Windows target. Cross-compiling NSIS from
  Linux or macOS is possible with NSIS, LLVM/LLD, `cargo-xwin` and the
  `x86_64-pc-windows-msvc` target; MSI must be built on Windows, and cross-built
  Windows installers require a custom signing command. Installer WebView2
  modes are `downloadBootstrapper` (default), `embedBootstrapper`,
  `offlineInstaller`, `fixedRuntime` and `skip`; `minimumWebview2Version` can
  gate installation. The default downloads the bootstrapper when WebView2 is
  missing.
- macOS: `.app` is the application bundle; `.dmg` is the common direct-download
  installer. Both direct distribution and App Store distribution require code
  signing; direct distribution outside the App Store also requires notarization.
  `tauri build -- --bundles app` and `tauri build -- --bundles dmg` select
  formats. Custom `Info.plist` keys can be merged from `src-tauri/Info.plist`.
- Linux: supported distribution formats include AppImage, Debian, RPM, Snap,
  Flatpak and AUR. Build on the oldest base system you intend to support
  (official examples: Ubuntu 22.04 and Debian 12) because glibc and WebKitGTK
  4.1 compatibility constrain runtimes on older distributions. AppImage
  multimedia support needs `bundle.linux.appimage.bundleMediaFramework`;
  AppImage on ARM must be built on ARM or emulation because linuxdeploy does
  not cross-compile ARM AppImages.
- macOS and Linux GUI apps do not inherit shell `$PATH` from dotfiles; use the
  official `fix-path-env-rs` crate if finding tools at runtime is required.

## Code signing and stores

- Windows: code signing is required for the Microsoft Store and avoids
  SmartScreen warnings; Windows 11 Smart App Control blocks unknown unsigned
  apps even when they were not downloaded. The official thumbprint workflow
  (`bundle.windows.certificateThumbprint`, `digestAlgorithm`, `timestampUrl`)
  is documented only for OV certificates acquired before June 1, 2023; for
  newer OV/EV certificates consult the issuer's tooling or use a custom
  `bundle.windows.signCommand` (for example Azure Key Vault or Azure Artifact
  Signing). EV certificates no longer provide immediate SmartScreen reputation;
  reputation accumulates with signed releases. Use `signCommand` for
  external/cloud signing and for cross-built installers.
- macOS: an Apple Developer account and Mac signing identity are required.
  Find the identity with `security find-identity -v -p codesigning` and set
  `bundle.macOS.signingIdentity` or `APPLE_SIGNING_IDENTITY`. App Store
  distribution uses an Apple Distribution certificate; direct distribution uses
  a Developer ID Application certificate and notarization. Notarization can use
  an App Store Connect API key (`APPLE_API_ISSUER`, `APPLE_API_KEY`,
  `APPLE_API_KEY_PATH`) or Apple ID (`APPLE_ID`, `APPLE_PASSWORD`,
  `APPLE_TEAM_ID`). Ad-hoc signing (`signingIdentity: "-"`) is not notarized
  and users must approve it in Privacy & Security. CI can import a base64
  `.p12` with `APPLE_CERTIFICATE` and `APPLE_CERTIFICATE_PASSWORD`.
- Linux: code signing is not required for deployment. The official signing
  guide documents AppImage GPG signing with `SIGN=1` and the AppImage tool
  variables; AppImage does not verify the embedded signature automatically, so
  publish the key and validation instructions separately.
- Android: register the app in Play Console and sign AABs/APKs. Create an upload
  keystore with `keytool`, keep it private, put `keystore.properties` in
  `src-tauri/gen/android/`, and configure release signing in the app's
  `build.gradle.kts`. `tauri android build -- --aab` creates the Play bundle.
  The official signing guide also covers Play App Signing.
- iOS: requires macOS, Xcode and Apple Developer enrollment. Register the
  bundle identifier in App Store Connect, then use
  `tauri ios build -- --open` to open the Xcode project for archive/App Store
  distribution. Signing is automatic with a configured Xcode account or an
  App Store Connect API key, or manual via `IOS_CERTIFICATE`,
  `IOS_CERTIFICATE_PASSWORD` and `IOS_MOBILE_PROVISION`. Xcode can manage
  automatic signing and provisioning.

## Updates and CI delivery

- The updater plugin is desktop-only. Install it with `tauri add updater` or
  manually add `tauri-plugin-updater`; set `bundle.createUpdaterArtifacts: true`
  to emit updater artifacts and `.sig` files. Generate keys with
  `tauri signer generate -w ~/.tauri/myapp.key`; set
  `TAURI_SIGNING_PRIVATE_KEY` (key content or a path; `.env` files do not work)
  and optionally `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` while building. The
  public key goes inline in `plugins.updater.pubkey`; protect the private key,
  because losing it prevents future updates to installed users. Update
  signatures are separate from OS code signing.
- `plugins.updater.endpoints` must use HTTPS in production (TLS is enforced),
  may contain `{{current_version}}`, `{{target}}` and `{{arch}}`, and may use a
  static JSON file or a dynamic server. A dynamic server returns `204 No
  Content` when no update is available and `200 OK` with
  `version`, `url` and `signature` when one is available. Versions are SemVer.
  Windows `installMode` defaults to `passive`; `quiet` cannot request elevation.
  On Windows the app exits when installation starts.
- The official GitHub Actions guide uses `tauri-action` in a matrix for Windows,
  macOS x64/ARM and Ubuntu x64/ARM. It installs each platform's build
  dependencies, Node.js LTS and Rust, then builds and creates releases; it can
  also generate the static updater JSON on GitHub Releases. Any CI runner can
  work if the platform build libraries are installed.
