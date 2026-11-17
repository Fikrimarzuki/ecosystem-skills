---
name: wargamaya-asset-generation
description: Generate or review Wargamaya 3D assets through the pinned Blender command line - deterministic seeded Python generators run with tools/blender (Blender 5.2.3 LTS, pinned in tools/versions.env), GLB/glTF export, naming, scale, origins, collision and NAV_/INT_ markers, LODs, provisional budgets, reuse checks and asset reports (AST rules, AST-013, D-009). Use when writing a Blender generator, exporting GLB for Wargamaya, importing it into Godot or reviewing an asset. Not for art style decisions (wargamaya-art-direction), rigs (wargamaya-characters) or general Blender scripting (blender-automation).
---

# Wargamaya asset generation

Every Wargamaya asset must be reproducible from the command line: a seeded Python generator (or a committed `.blend`
exported by script) run in the pinned Blender, producing the same GLB every time, with no MCP required. This skill
routes asset work to the canonical rules, the pinned tools and the open policy questions. Read each cited rule before
acting; this skill does not restate them.

All paths are relative to the `game-wargamaya` repository root.

## Before you start

1. Read `docs/planning/project-status.md`. When this skill was written (2026-11-30) the current milestone was M0.2 and
   M0.3 was **not** authorized. The status file wins if newer. M0.2 allows disposable technical validation only, no
   production assets (`PRC-010`, `docs/rules/process.md#prc-010`); M0.3 assets are labelled prototypes (`AST-011`).
   Do not exceed the authorized milestone (`PRC-001`, `docs/rules/process.md#prc-001`).
2. Read `AGENTS.md`, `docs/glossary.md`, `docs/rules/README.md` and the rule rows below.
3. Much of `docs/art/asset-specification.md` is an **M0.1 guideline (Proposal)** and the budgets are **Provisional**.
   Follow them, keep them replaceable, never call them final (`PRC-004`, `docs/rules/process.md#prc-004`).
4. If the task needs an answer under "Open decisions", stop and ask the owner. Do not decide.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Flow, command line, determinism, MCP use | `docs/development/asset-pipeline.md` |
| Naming, axes, origins, collision, markers, LODs, budgets | `docs/art/asset-specification.md` |
| Style | `docs/art/art-direction.md` (use `wargamaya-art-direction`) |
| Rigs and clips | `docs/art/character-rig.md`, `docs/art/animation-library.md` |
| Rule text | `docs/rules/assets.md` |
| Pinned versions and wrapper | `tools/versions.env`, `tools/blender` |
| Blender MCP risks | `docs/development/mcp-plan.md#blender-mcp` |
| Asset checks | `docs/development/validation.md#asset-checks` |

## Rules

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `AST-001` | `docs/rules/assets.md#ast-001` | art bible style | Confirmed |
| `AST-002` | `docs/rules/assets.md#ast-002` | Blender, GLB, deterministic generators | Confirmed |
| `AST-003` | `docs/rules/assets.md#ast-003` | command line, never MCP-dependent | Confirmed |
| `AST-004` | `docs/rules/assets.md#ast-004` | scale, up axis, pivots | Proposal (M0.1 guideline) |
| `AST-005` | `docs/rules/assets.md#ast-005` | naming scheme | Proposal (M0.1 guideline) |
| `AST-006` | `docs/rules/assets.md#ast-006` | collision, navigation, interaction markers | Proposal (M0.1 guideline) |
| `AST-007` | `docs/rules/assets.md#ast-007` | polygon and texture budgets | Provisional |
| `AST-008` | `docs/rules/assets.md#ast-008` | shared skeleton, modular clothing | Confirmed |
| `AST-009` | `docs/rules/assets.md#ast-009` | modular kits in plot-local coordinates | Confirmed |
| `AST-010` | `docs/rules/assets.md#ast-010` | Lightweight version of every asset | Confirmed |
| `AST-011` | `docs/rules/assets.md#ast-011` | no production assets yet; prototypes labelled | Confirmed |
| `AST-012` | `docs/rules/assets.md#ast-012` | original content, no real brands | Confirmed |
| `AST-013` | `docs/rules/assets.md#ast-013` | pinned Blender via `tools/blender` | Provisional |
| `GFX-004` | `docs/rules/graphics-performance.md#gfx-004` | decorative props never block gameplay | Confirmed |
| `PRC-007` | `docs/rules/process.md#prc-007` | MCP evaluated and approved before use | Confirmed |

Source decisions: `D-007`, `D-009`, `D-010`, `D-022` (Confirmed) and `D-094` (**Provisional**: the Blender pin), in
`docs/planning/decision-log.md`.

## Open decisions: stop and ask the owner; do not decide

| OD | Where | Question area |
| --- | --- | --- |
| `OD-64` | `docs/planning/open-decisions.md#od-64` | commit GLBs or regenerate them |
| `OD-35` | `docs/planning/open-decisions.md#od-35` | polygon and texture budgets |
| `OD-50` | `docs/planning/open-decisions.md#od-50` | which MCP servers to approve |
| `OD-05` | `docs/planning/open-decisions.md#od-05` | plot-local coordinate convention |
| `OD-02` | `docs/planning/open-decisions.md#od-02` | plot-class dimensions |

Until `OD-64` is answered, do not add generated GLBs to version control or delete them as policy; report what you
produced and where.

## Workflow

1. **Reuse check** in Ecosystem Assets first (`ecosystem-assets` skill) and record the result
   (`docs/development/asset-pipeline.md#flow`).
2. **Manifest**: generator name, parameters, seed and target name per asset or kit (`docs/development/asset-pipeline.md#flow`), named
   per `AST-005`.
3. **Generator.** A Python script that reads its arguments after `--`, starts from an empty factory scene, draws every
   random choice from one seeded `random.Random`, applies transforms, sets exporter options in code and exports GLB
   (`AST-002`, `docs/development/asset-pipeline.md#determinism`). Follow `AST-004` and `AST-006` for axes, origins, collision and
   markers. For the general pattern use `blender-automation` and `procedural-3d-assets`.
4. **Run in the pinned Blender** (`AST-013`):
   `tools/blender --python <generator.py> -- --out <file.glb> --seed <n>`. The wrapper adds `--background
   --factory-startup --python-exit-code 1` and refuses another Blender version unless
   `BLENDER_ALLOW_VERSION_MISMATCH=1` is set; never set it for an asset you report as reproducible.
5. **Determinism**: generate twice and compare hashes. In M0.2 the export settings `export_format="GLB"`,
   `export_apply=True`, `export_yup=True`, `export_animations=False`, `export_extras=False` produced byte-identical
   GLBs in Blender 5.2.3. If output differs, find the varying source; do not paper over it.
6. **Import into Godot** with `tools/godot --headless --path <proj> --import`, then a headless script that loads the
   GLB as a `PackedScene` and counts meshes, surfaces and triangles.
7. **Check against the spec**: budgets (`AST-007`, Provisional), Lightweight version (`AST-010`), decorative collision
   layer (`GFX-004`), originality (`AST-012`).
8. **Asset report**: generator path, parameters, seed, Blender version (`AST-013`), output hash, triangle and material
   counts, and the label "prototype" or "disposable" as applicable (`AST-011`). Unreviewed work is "built, awaiting
   review" (`PRC-008`, `docs/rules/process.md#prc-008`).

## Disposable example, not a production generator

`sandbox/m0.2-env-check/blender/make_test_prop.py` is a disposable M0.2 environment check. It shows the mechanics
(argument parsing after `--`, factory reset, seeded RNG, flat shading, fixed exporter options). It is **not** a
production generator: it uses `TEST_` names instead of `AST-005`, has no manifest, markers, collision or LODs, and must
not be copied into `assets-src/` or extended into production work.

## MCP

Blender MCP is optional and never required (`AST-003`). Installing or enabling one needs owner approval of a specific
version (`PRC-007`, `OD-50`). Anything made through it counts only once a generator or committed `.blend` reproduces
it from the command line (`docs/development/asset-pipeline.md#mcp-use`).

## Review checklist

- [ ] Reproducible from the command line without MCP (`AST-003`); generator and manifest recorded.
- [ ] Ran in the pinned Blender through `tools/blender`; version in the report (`AST-013`).
- [ ] Two runs, same hash (`AST-002`).
- [ ] Naming, axes, origins, collision and markers per the guidelines (`AST-004` to `AST-006`).
- [ ] Within provisional budgets and has a Lightweight version (`AST-007`, `AST-010`).
- [ ] Kits in plot-local coordinates (`AST-009`); characters on the shared skeleton (`AST-008`).
- [ ] Original; no real brands, logos or people (`AST-012`).
- [ ] Labelled prototype or disposable; nothing called production (`AST-011`, `PRC-010`).
- [ ] GLB commit policy not decided by the change (`OD-64`).

## Verify

- `tools/blender --raw --version` prints the version pinned in `tools/versions.env`.
- `shasum -a 256 run1.glb run2.glb` shows identical hashes.
- The Godot headless load script exits 0 and prints mesh and triangle counts.
- End to end: `tools/validate-env.sh` runs Blender to GLB to Godot import to headless check to screenshot to web export
  (see `wargamaya-validation`).

## Related skills

- Wargamaya: `wargamaya-art-direction`, `wargamaya-characters`, `wargamaya-world-plots` (plot-local kits),
  `wargamaya-performance` (budgets), `wargamaya-validation`.
- Reusable: `blender-automation`, `procedural-3d-assets`, `low-poly-3d-art`, `character-rigs-animation`,
  `stylized-game-art`, `ecosystem-assets` (reuse check and provenance).
