# Versioning, reproducible builds and the release checklist

## Versioning

- One source of truth: `application/config/version` in `project.godot` (for example `0.3.0`). A script copies it into
  each preset's version fields before export, or checks they match.
- Per-platform fields:

| Platform | Field(s) | Rule |
| --- | --- | --- |
| Android | `version/name`, `version/code` | Code is an integer that only increases |
| iOS | `application/short_version`, `application/version` | Short = marketing version; version = build number |
| macOS | `application/short_version`, `application/version` | Same split as iOS |
| Windows | `application/file_version`, `application/product_version` | Four-part numeric (`0.3.0.0`) |
| Web | none built-in | Show the version in-game and in the deploy path |

- Show the version and short commit in the game (settings or title screen) and in every log and bug report.
- Save files and network protocols carry their own version numbers, which change only when their formats change
  (`game-persistence`, `game-multiplayer-networking`). The game version is not a substitute.

## Reproducible builds

Goal: anyone with the repository, the pinned engine and templates can rebuild the same release and compare.

1. Pin the editor build and templates by version and SHA-256; record both in the repository (for example in the
   engine wrapper script).
2. Export from a clean checkout of a tagged commit, with no local changes and no leftover `.godot/` from another
   version: delete `.godot/`, run `--import`, then export.
3. Fix inputs that vary: generated assets come from committed generator scripts with fixed seeds; nothing downloads
   at export time.
4. Record SHA-256 and byte size of every output file in a build record (`build-info.json` or similar, kept with the
   release notes, not inside the exported game unless the project wants that).
5. Rebuild once and compare hashes. Whether Godot's `.pck` output is byte-identical across runs is unverified; if hashes
   differ, list which files differ and why (timestamps, signing) rather than claiming reproducibility.
6. Signing changes hashes; record hashes before and after signing separately.

## Release checklist

Preparation

- [ ] The owner authorised this release and its targets.
- [ ] Working tree clean; release commit tagged; changelog written in plain language.
- [ ] Version bumped in `project.godot` and every preset; Android `version/code` increased.
- [ ] Engine and template versions match the pinned versions exactly.
- [ ] `export_presets.cfg` grepped for secrets; no credentials, keystores or profiles in git.
- [ ] Test code, debug menus and cheat flags excluded from release presets.
- [ ] Translations complete and reviewed for every shipped locale (`game-localization`).
- [ ] Licences and attributions for third-party assets, fonts and addons included.

Build

- [ ] `--import` on a clean checkout, headless tests pass.
- [ ] Each preset exported with `--export-release`; exit codes 0; logs kept.
- [ ] Hashes and sizes recorded; web download size compared with the previous release.
- [ ] Signing and notarization done where required, and verified with the platform tool.

Test

- [ ] Smoke scenario on each released platform, on real hardware, recorded in the platform matrix.
- [ ] Upgrade test: install the previous release, create a save, install the new one, load the save.
- [ ] Fresh install test: first launch with no `user://` data.
- [ ] Both locales checked on the smallest supported screen.
- [ ] Performance measured on the reference devices and logged (`game-performance`).

Publish (only when authorised)

- [ ] Web: deployed to a versioned path or a preview first; headers and MIME types checked; then promoted.
- [ ] Native: artefacts uploaded with their hashes; download page states supported OS versions and known issues.
- [ ] Release notes list known issues and untested platforms honestly.

After

- [ ] Tag pushed (if pushing is authorised); build record archived; matrix and status docs updated.

## Store preparation (future work)

Not done until the owner authorises it. When it is, plan for:

- Google Play: AAB via Gradle build, current target SDK requirement, upload key and Play App Signing, content rating,
  data-safety form, store listing in each locale, screenshots per device class.
- Apple App Store: Xcode archive, App Store Connect record, TestFlight, privacy details, age rating, review notes.
- Desktop stores (Steam, itch.io, Microsoft Store and others): each has its own packaging, SDK and review rules.
- Store text, screenshots and trailers in every shipped locale; prices and payments follow the project's decisions.

Write these as checklists in the project docs first; do not create store accounts, listings or uploads as part of an
engineering task.
