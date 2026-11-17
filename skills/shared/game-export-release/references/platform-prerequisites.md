# Platform prerequisites, signing and notarization

Requirements below come from the Godot 4.7 documentation unless marked verified. None of the mobile toolchains were
installed or tested when this was written; confirm against the pinned version's export docs before relying on them.

## Summary

| Target | Build machine needs | Output | Signing | Status |
| --- | --- | --- | --- | --- |
| Web | Templates only | `index.html`, `.js`, `.wasm`, `.pck`, icons, audio worklets | None (HTTPS hosting) | Export verified on macOS, 4.7.2 |
| macOS | Templates; Xcode `codesign`, `rcodesign`, or ad-hoc | `.zip` / `.app` / `.dmg` | Developer ID + notarization for distribution | Universal export zip verified (59 MB, trivial project); signing unverified |
| Windows | Templates; SignTool (Windows) or osslsigncode (other OS) | `.exe` + `.pck` (or embedded) | Authenticode certificate | Unverified; rcedit is no longer used in 4.7 |
| Linux | Templates | `.x86_64` / `.arm64` + `.pck` | Usually none; packaging format is a project choice | Unverified |
| Android | JDK 17, Android SDK platform 35, build-tools 35.0.1, NDK r28b; Gradle build for AAB | `.apk` or `.aab` | Debug keystore for testing; release keystore for stores | Unverified |
| iOS | macOS, Xcode, Apple team ID (10 characters) | An Xcode project; build and archive in Xcode | Apple certificates and provisioning | Unverified |

Android defaults in 4.7: min SDK 24, target SDK 36 (store requirements change yearly; check before a store release).

## macOS

- Export produces a `.app` (zipped, or `.dmg` when exporting from macOS). A universal (x86_64 + arm64) binary is the
  default worth keeping unless size forces otherwise.
- Signing options: Xcode `codesign` (macOS only), `rcodesign` (cross-platform), or ad-hoc. Ad-hoc signed apps run on
  the build machine; on other Macs Gatekeeper blocks downloaded ad-hoc apps unless the user overrides it. Never present
  an ad-hoc build as ready for players.
- Notarization requires a Developer ID certificate and an Apple developer account; it is configured in the preset or
  done afterwards with `xcrun notarytool`, then `xcrun stapler staple`.
- Verify: `codesign --verify --deep --strict --verbose=2 Game.app`, `spctl --assess --type execute -vv Game.app`.
- Hardened runtime entitlements: request only what the game uses (network client, microphone, etc.).

## Windows

- Export from any OS. Signing uses SignTool on Windows or osslsigncode elsewhere, with an Authenticode certificate.
  4.7 no longer uses rcedit for icons and version resources.
- Unsigned builds trigger SmartScreen warnings; that is expected for test builds and must be stated.
- Set `application/file_version`, `product_version`, company and product names in the preset.
- Embedding the PCK in the executable is optional; keep one choice per project.

## Linux

- Export `x86_64` (and `arm64` if supported). Mark executable (`chmod +x`).
- Packaging (tarball, AppImage, Flatpak, Steam runtime) is a project decision.
- Older glibc versions may not run the official templates (unverified); record the oldest distribution tested.

## Android

- Install JDK 17, SDK platform 35, build-tools 35.0.1 and NDK r28b, and set their paths in Editor Settings (or the
  environment for CI). A Gradle build (`gradle_build/use_gradle_build=true`) installs the Android build template into
  `/android/` (git-ignored by default) and is needed for AAB output.
- Keystores: the debug keystore signs test builds. The release keystore and its passwords stay out of the repository.
  Godot can read release keystore settings from environment variables (`GODOT_ANDROID_KEYSTORE_RELEASE_PATH`, `_USER`,
  `_PASSWORD`; check names against the pinned version).
- Losing the release keystore (or the store's upload key) can block updates; the owner decides where it is backed up.
- `version/code` is an integer that must increase on every upload; `version/name` is the human version.
- Orientation, permissions and immersive mode are preset options; request only permissions the game uses.
- Verify: `apksigner verify --print-certs game.apk`; install with `adb install -r` and launch on a real device.

## iOS

- Requires macOS and Xcode. The export produces an Xcode project; building, signing and archiving happen in Xcode (or
  `xcodebuild`).
- Needs the 10-character Apple team ID, a bundle identifier and provisioning profiles. Never commit certificates or
  profiles.
- Simulator runs are recorded as simulator runs; device verification needs a registered device.
- Store distribution goes through App Store Connect (TestFlight first); that is future work until authorised.

## Web

- No platform SDK. Hosting and headers matter instead: see `web-serving.md`.

## CI notes

- Cache the pinned editor and templates; verify their checksums on restore.
- Inject signing material from the CI secret store at job time; delete it at the end of the job.
- Run `--import` before export on a clean checkout.
- Fail the job if any expected output file is missing or empty.
