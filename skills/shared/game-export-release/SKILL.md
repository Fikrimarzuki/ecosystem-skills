---
name: game-export-release
description: Export and release a Godot 4.7 game - export templates matching the editor exactly, export_presets.cfg, headless CLI exports, web serving (no-threads default, COOP/COEP when threads, optional PWA), Android/iOS/Windows/macOS/Linux prerequisites, signing and notarization, versioning, keeping secrets out of presets, reproducible builds and a release checklist. Use when creating presets, exporting builds, serving a web build or preparing a release. Not for platform-specific code (game-cross-platform) or size/frame budgets (game-performance).
---

# Game Export and Release

Turn a Godot project into builds that can be rebuilt, traced to a commit and handed to players without leaking
signing secrets. Exports run from the command line with the pinned engine and matching templates. A build that was
exported but never launched on its platform is reported as untested.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Android, iOS, Windows, macOS, Linux requirements, signing, notarization | `references/platform-prerequisites.md` |
| Hosting a web export: headers, threads, compression, PWA, local testing | `references/web-serving.md` |
| Cutting a release: versioning, reproducibility, checklist, store preparation | `references/release-checklist.md` |

## Workflow

1. **Check authorisation.** Producing a local test build is routine; publishing, uploading to a store, signing with
   real identities or deploying a public site needs the owner's explicit go-ahead. Read the project's decisions first.
2. **Install templates for the exact editor version.** Templates are tied to the full version string (for example
   `4.7.2.stable`); a 4.7.1 template does not work with a 4.7.2 editor. With a self-contained editor (`._sc_` beside the
   binary) templates live in its `editor_data/` folder (verified on macOS); otherwise in the user's Godot data
   directory under `export_templates/<version>/`. Record the template version and checksum.
3. **Create presets** in the editor (Project > Export) or by editing `export_presets.cfg`, which is committed. Set:
   - `export_filter` and `exclude_filter` (exclude `tests/*`, tool scripts, docs);
   - `export_path` outside the project folder (for example `../build/web/index.html`), or put an empty `.gdignore` in
     the output folder: export output inside the project gets imported by Godot (verified);
   - version fields (see `references/release-checklist.md`);
   - texture compression: `rendering/textures/vram_compression/import_etc2_astc=true` in `project.godot` when
     targeting mobile or web on mobile.
4. **Keep secrets out of `export_presets.cfg`.** Keystore passwords, Apple team credentials and certificate passwords
   go in the editor's export credentials file under `.godot/` (git-ignored; check the exact file name on the pinned
   version) or in environment variables on the build machine. Before committing presets, grep them for `password`,
   `keystore`, `team_id`, `.p12`, `.p8`.
5. **Export headless from the command line** (verified on 4.7.2):

   ```bash
   mkdir -p ../build/web ../build/macos
   tools/godot --headless --path . --import
   tools/godot --headless --path . --export-release "Web" ../build/web/index.html
   tools/godot --headless --path . --export-release "macOS" ../build/macos/Game.zip
   tools/godot --headless --path . --export-debug "Web" ../build/web-debug/index.html
   tools/godot --headless --path . --export-pack "Web" ../build/game.pck   # data pack only
   ```

   `--headless` is required; a relative output path resolves from the project directory; the target directory must
   exist. The preset name must match exactly. Check the exit code and the log; treat warnings about missing templates
   or failed signing as failures.
6. **Record the build**: version, commit, engine and template version, preset, date, SHA-256 of every output file, and
   output sizes. Keep the export log.
7. **Launch it** on the target and run the smoke scenario; update the platform matrix (`game-cross-platform`). Untested
   targets are reported as untested.

## Web essentials

- Web runs only the Compatibility renderer (WebGL 2); WebGPU is not supported.
- `variant/thread_support` defaults to false (verified). Keep it off unless the project needs threads or GDExtension;
  with threads on, the server must send `Cross-Origin-Opener-Policy: same-origin` and
  `Cross-Origin-Embedder-Policy: require-corp`, which also restricts third-party embeds and resources.
- Serve `.wasm` as `application/wasm` and serve precompressed files: the trivial engine `index.wasm` was 39,514,754
  bytes raw, 10,054,769 gzip -9, 6,902,599 brotli q11 (measured on 4.7.2). Details and PWA option:
  `references/web-serving.md`.
- Opening `index.html` from `file://` does not work; test through an HTTP server.

## Rules and pitfalls

- Never ship a build exported with mismatched templates, a different engine version than the one tested, or a dirty
  working tree; the build record must name a commit.
- Never commit keystores, `.p12`/`.p8` files, provisioning profiles, notarization credentials or API keys. If one was
  committed, tell the owner: rotating the secret is required, deleting the file is not enough.
- `export_credentials` data and `.godot/` are local; a fresh CI machine needs credentials injected from its secret
  store.
- Release exports exclude test code and debug tools; debug exports are labelled as such and never published.
- PCK encryption requires custom-compiled templates; official templates do not provide it. Do not claim exported
  assets are protected.
- Do not rename presets casually: scripts and CI refer to them by name.
- Android `version/code` must increase with every upload; desktop and iOS version strings follow the project's scheme.
- Store submission (Google Play, App Store, Steam, itch.io and others) is future work until the owner authorises it;
  prepare checklists, not uploads.

## Verify

- `export_presets.cfg` contains no secrets (grep) and `git status` shows no build output or credentials.
- Each export command exits 0; outputs exist; hashes and sizes are recorded.
- Two clean exports from the same commit produce the same file hashes, or the differences are listed
  (`references/release-checklist.md`).
- Web: served over HTTP(S) with the right MIME types and headers; loads in at least one desktop and one mobile browser,
  each recorded in the platform matrix.
- Native: launched on the target; signing verified with the platform's tool (`codesign --verify`, `spctl --assess`,
  `apksigner verify`, `signtool verify`) where signing was done.

## Related skills

- `godot-typed-gdscript` (CLI and project layout), `game-cross-platform` (platform matrix), `game-performance`
  (download size, budgets), `game-persistence` (save compatibility between versions), `game-localization`
  (store text in both locales).
- Community `godot-export`: optional background only, not vetted for this repository; this skill wins where they
  differ.
