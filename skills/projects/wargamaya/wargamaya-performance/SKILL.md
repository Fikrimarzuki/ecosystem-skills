---
name: wargamaya-performance
description: Apply Wargamaya's graphics-profile and performance rules - Lightweight, Balanced and High profiles, essential vs decorative content, the multiplayer graphics lock, platform constraints (web WebGL 2, Compatibility renderer) and measurement discipline (GFX rules, GFX-010). Use when designing, profiling, measuring or reviewing Wargamaya rendering, LOD, budgets, frame rate, download size or graphics settings. Not for asset authoring (wargamaya-asset-generation), host clock or weather (wargamaya-environment-rules) or export and release steps (game-export-release).
---

# Wargamaya performance

Lightweight performance is a primary release requirement for Wargamaya, and graphics quality must never change
gameplay. This skill routes an agent to the canonical rules, the provisional targets and the measurement format, and
keeps targets, observations and measurements apart. Read the cited rule text before acting; this skill does not
restate it.

All paths are relative to the `game-wargamaya` repository root.

## Before you start

1. Read `docs/planning/project-status.md`. This skill was last updated on 2026-12-10 (M0.4R.2): measurements so far
   come
   from the disposable prototype in `sandbox/m0.3-prototype/` on the development Mac, and no physical device has run
   it.
   The status file wins if it says otherwise. Do not exceed the authorized milestone: `PRC-001`
   (`docs/rules/process.md#prc-001`); prototype limits `PRC-011` to `PRC-018` (`docs/rules/process.md#prc-018`).
2. Read `AGENTS.md`, `docs/glossary.md` (Lightweight, essential and decorative simulation), `docs/rules/README.md` and
   the rule rows below.
3. Every number in `docs/architecture/performance.md` and the asset budgets is **Provisional**. Never describe one as
   met, confirmed or measured (`PRC-004`, `docs/rules/process.md#prc-004`).
4. If the task needs an answer under "Open decisions", stop and ask the owner. Do not decide.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Profile intent, targets, measurement log | `docs/architecture/performance.md` |
| Platform constraints, Godot vs Babylon.js | `docs/architecture/platform-compatibility.md` |
| Rule text | `docs/rules/graphics-performance.md` |
| Layer 1/2/3 split | `docs/architecture/simulation-layers.md`, `docs/rules/architecture.md#arc-003` |
| Triangle and texture budgets, LODs | `docs/art/asset-specification.md#polygon-and-texture-budgets` |
| Streaming | `docs/architecture/world-streaming.md` |
| Pinned engine | `tools/versions.env`, `docs/rules/architecture.md#arc-011` |
| Building visibility and graduated detail | `docs/architecture/world-streaming.md#building-rendering` |
| Prototype measurements, comparisons and their limits | `docs/development/prototype-m0.4r.md`, `docs/development/prototype-m0.4r1.md` |

## Rules

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `GFX-001` | `docs/rules/graphics-performance.md#gfx-001` | three profiles, Lightweight default | Confirmed |
| `GFX-002` | `docs/rules/graphics-performance.md#gfx-002` | settings are per-device preferences | Confirmed |
| `GFX-003` | `docs/rules/graphics-performance.md#gfx-003` | profile never changes authoritative outcomes | Confirmed |
| `GFX-004` | `docs/rules/graphics-performance.md#gfx-004` | decorative entities never interfere | Confirmed |
| `GFX-005` | `docs/rules/graphics-performance.md#gfx-005` | essential entities exist on every profile | Confirmed |
| `GFX-006` | `docs/rules/graphics-performance.md#gfx-006` | multiplayer graphics locked before play | Confirmed |
| `GFX-007` | `docs/rules/graphics-performance.md#gfx-007` | character switching keeps the lock | Confirmed |
| `GFX-008` | `docs/rules/graphics-performance.md#gfx-008` | emergency optimization: presentation only | Confirmed (constraint) |
| `GFX-009` | `docs/rules/graphics-performance.md#gfx-009` | Lightweight targets gate every release | Confirmed |
| `GFX-010` | `docs/rules/graphics-performance.md#gfx-010` | targets and measurements recorded separately | Confirmed |
| `ARC-003` | `docs/rules/architecture.md#arc-003` | layer 3 never writes layers 1-2 | Confirmed |
| `ARC-009` | `docs/rules/architecture.md#arc-009` | no engine-only assumptions before M0.4 | Provisional |
| `ARC-011` | `docs/rules/architecture.md#arc-011` | pinned Godot build | Provisional |
| `AST-007` | `docs/rules/assets.md#ast-007` | polygon and texture budgets | Provisional |
| `AST-010` | `docs/rules/assets.md#ast-010` | every asset has a Lightweight version | Confirmed |
| `GFX-011` | `docs/rules/graphics-performance.md#gfx-011` | nearby buildings always visible, no holes or toggling | Confirmed |
| `GFX-012` | `docs/rules/graphics-performance.md#gfx-012` | graduated exterior detail | Confirmed |
| `WLD-009` | `docs/rules/world-plots.md#wld-009` | interiors not loaded in the exterior | Confirmed |

Source decisions: `D-035` to `D-040` (Confirmed), `D-008` and `D-093` (**Provisional**: engine and pinned build), in
`docs/planning/decision-log.md`.

## Open decisions: stop and ask the owner; do not decide

| OD | Where | Question area |
| --- | --- | --- |
| `OD-34` | `docs/planning/open-decisions.md#od-34` | reference devices and final targets |
| `OD-35` | `docs/planning/open-decisions.md#od-35` | polygon and texture budgets |
| `OD-31` | `docs/planning/open-decisions.md#od-31` | final engine |
| `OD-30` | `docs/planning/open-decisions.md#od-30` | which non-profile settings the lock covers |
| `OD-48` | `docs/planning/open-decisions.md#od-48` | where emergency optimization is allowed |

## Workflow

1. **Classify every entity** as essential (layer 2) or decorative (layer 3) using `docs/glossary.md` and
   `docs/architecture/simulation-layers.md`. Only decorative content and presentation may scale with profile
   (`GFX-003`, `GFX-004`, `GFX-005`, `ARC-003`).
2. **Design for Lightweight first** (`GFX-001`, `GFX-009`, `AST-010`). The profile table in
   `docs/architecture/performance.md#graphics-profiles` is design intent; exact settings come from measurements.
3. **Respect the renderer.** The provisional engine is Godot with the Compatibility renderer. Observed in M0.2
   (Godot 4.7.2-stable, 2026-11-30): web supports only Compatibility (WebGL 2), not WebGPU; Compatibility lacks SDFGI,
   VoxelGI, SSIL, SSR, volumetric fog, TAA/FSR2/FXAA, decals and compute shaders, and colour is LDR RGBA8. Do not plan
   effects that need them, and name the Babylon.js equivalent or gap where it matters (`ARC-009`).
4. **Web constraints.** Web `variant/thread_support` defaults to false; threads need COOP/COEP headers. The tab pauses
   when hidden. Treat other per-platform facts in `docs/architecture/platform-compatibility.md` as unverified until
   checked against the
   pinned version.
5. **Multiplayer lock.** Graphics are chosen before play and stay locked until the player leaves, including across
   character switches (`GFX-006`, `GFX-007`). Which other device settings lock is open (`OD-30`).
6. **Adaptive optimization** may touch presentation only, and may not ship at all until validated (`GFX-008`,
   `OD-48`).
7. **Measure honestly** (`GFX-010`): see the next section. Never write a measured number into a targets table, and
   never fill a "to be set from the M0.3 baseline" target yourself.

## Measurement discipline

- A number counts as measured only with device, OS, runtime or browser version, build, profile, scene and date
  (`GFX-010`). Record it in `docs/architecture/performance.md#measured-results` only when the task asks for it.
- Headless Godot cannot render. Frame time and screenshots need a real window
  (`--rendering-method gl_compatibility`); say which renderer and driver were reported.
- The development Mac is not a reference device; reference devices are not chosen (`OD-34`). No measurement can show
  `GFX-009` is met until they are.
- M0.2 observation you may cite as such (macOS 26.6.2, Apple M5 Pro, Godot 4.7.2-stable, 2026-11-30): a trivial
  no-threads web export was 38 MB on disk; `index.wasm` was 39,514,754 bytes (10,054,769 gzip -9, 6,902,599 brotli
  q11). That is the engine floor, not a game budget.
- Prototype lessons (M0.4R to M0.4R.2): freeze a copy of the previous build and compare with identical scenarios,
  durations, window and ticks, one process at a time; on the development Mac the load average swings widely, so
  repeat runs in A/B/A order and report frame times as not comparable when repeats disagree (they did, by up to
  about ±60 %); compare load-independent measures (draw calls, triangles, nodes, memory) instead.
- On the web the engine's WebAssembly memory is fixed (79.8 MB for the prototype town) and the Chrome page's highest
  memory comes in the first second of loading; report settled memory separately from that transient. A benchmark's
  own per-frame arrays grow engine memory: turn them off for memory runs.
- Never repeat a comparison known to be unreliable or claim an improvement that was not measured (`PRC-018`).

## Review checklist

- [ ] Profile changes only decorative or presentation content (`GFX-003`, `GFX-004`, `GFX-005`).
- [ ] Essential customers, employees, service vehicles and interactive objects present on Lightweight (`GFX-005`,
      `AST-010`).
- [ ] Graphics settings stored as device preferences, not in portfolio or world saves (`GFX-002`).
- [ ] Multiplayer lock respected, switching does not unlock (`GFX-006`, `GFX-007`).
- [ ] No adaptive change reaches layers 1-2 (`GFX-008`, `ARC-003`).
- [ ] Every number labelled target, observation or measurement; measurements carry all `GFX-010` fields.
- [ ] Budgets cited as Provisional (`AST-007`, `OD-35`); no target described as met.
- [ ] No feature the Compatibility renderer lacks.
- [ ] Nearby buildings stay drawn on every profile (`GFX-011`), checked with the building-visibility audit, and
      timed runs kept apart from audited runs.

## Verify

- `tools/godot --version` reports the pinned build from `tools/versions.env`.
- Render checks need a window: `tools/godot --path <proj> --rendering-method gl_compatibility ...` and a script that
  awaits `RenderingServer.frame_post_draw` before saving a screenshot.
- Web size: `ls -l <export>/index.wasm` and `gzip -9 -c <export>/index.wasm | wc -c`; record the export settings with
  the numbers.
- Documentation edits: `node tools/check-docs.mjs` (the documentation check). See `wargamaya-validation`.

## Related skills

- Wargamaya: `wargamaya-asset-generation` (budgets at source), `wargamaya-art-direction`, `wargamaya-npcs` and
  `wargamaya-transportation` (decorative vs essential agents), `wargamaya-multiplayer` (the lock in sessions),
  `wargamaya-validation` (reporting).
- Reusable: `game-performance` (profiling method), `game-cross-platform` (platform constraints), `world-streaming`,
  `low-poly-3d-art`, `game-export-release`, `godot-typed-gdscript`. The community `godot-export` skill is optional
  background reading only (reviewed, not approved).
