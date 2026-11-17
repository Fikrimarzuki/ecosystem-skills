---
name: wargamaya-validation
description: Validate and report Wargamaya work honestly - the documentation check (node tools/check-docs.mjs for links, anchors, cited IDs and skill references), the toolchain check tools/validate-env.sh (Blender to GLB to Godot import, headless check, screenshot, web export), planned rule tests, measurement records (GFX-010) and status labels (PRC-004, PRC-008, "built, awaiting review"). Use when checking, testing or writing a milestone or task report for Wargamaya. Not for performance method (wargamaya-performance), asset rules (wargamaya-asset-generation) or export packaging (game-export-release).
---

# Wargamaya validation

In Wargamaya, "checked" means a named check was run with a recorded command and result, and every claim in a report
carries an honest status. This skill lists the checks that exist, the ones that are only planned, how to run them, and
how to report without promoting anything to done. Read each cited rule before acting; this skill does not restate
them.

All paths are relative to the `game-wargamaya` repository root.

## Before you start

1. Read `docs/planning/project-status.md`. This skill was last updated on 2026-12-10 (M0.4R.2): all game work so far
   is
   on the disposable prototype in `sandbox/m0.3-prototype/` and M1 is not authorized. The status file wins if newer.
   Do not run work that belongs to a later milestone to
   "validate" it (`PRC-001`, `docs/rules/process.md#prc-001`; prototype limits `PRC-011` to `PRC-018`,
   `docs/rules/process.md#prc-018`).
2. Read `AGENTS.md`, `docs/development/validation.md` and the rule rows below.
3. If a check would need an answer listed under "Open decisions", stop and ask the owner. Do not decide.

## Read only what the task needs

| Task | Read |
| --- | --- |
| What each stage checks | `docs/development/validation.md` |
| Status words | `docs/planning/decision-log.md#status-vocabulary`, `docs/rules/README.md#status-vocabulary` |
| Milestone acceptance criteria | `docs/planning/roadmap.md` (for example `#m0-2`) |
| Measurement log format | `docs/architecture/performance.md#measured-results` |
| Asset checks | `docs/development/validation.md#asset-checks`, `docs/art/asset-specification.md#validation` |
| Toolchain and pins | `docs/development/setup.md`, `tools/versions.env` |

## Rules

| Rule | Where | Topic | Status |
| --- | --- | --- | --- |
| `PRC-004` | `docs/rules/process.md#prc-004` | no silent promotion to Confirmed | Confirmed |
| `PRC-005` | `docs/rules/process.md#prc-005` | one canonical home per fact | Confirmed |
| `PRC-006` | `docs/rules/process.md#prc-006` | superseded decisions are history only | Confirmed |
| `PRC-008` | `docs/rules/process.md#prc-008` | complete only after owner acceptance | Confirmed |
| `PRC-001` | `docs/rules/process.md#prc-001` | one authorized milestone at a time | Confirmed |
| `PRC-003` | `docs/rules/process.md#prc-003` | no commits, pushes, deploys unless asked | Confirmed |
| `PRC-007` | `docs/rules/process.md#prc-007` | MCP approval before use | Confirmed |
| `GFX-010` | `docs/rules/graphics-performance.md#gfx-010` | measurements carry device, build, date | Confirmed |
| `AST-003` | `docs/rules/assets.md#ast-003` | command line path without MCP | Confirmed |
| `AST-013` | `docs/rules/assets.md#ast-013` | pinned Blender, version in report | Provisional |
| `ARC-011` | `docs/rules/architecture.md#arc-011` | pinned Godot build | Provisional |
| `SAV-017` | `docs/rules/persistence-trust.md#sav-017` | validation never touches the player's own saves | Confirmed |
| `PRC-013` | `docs/rules/process.md#prc-013` | device results only from physical devices | Confirmed |

Source decisions: `D-081`, `D-040`, `D-092` (Confirmed); `D-093` and `D-094` (**Provisional** pins), in
`docs/planning/decision-log.md`.

## Open decisions relevant to validation: stop and ask the owner; do not decide

| OD | Where | Question area |
| --- | --- | --- |
| `OD-50` | `docs/planning/open-decisions.md#od-50` | which MCP servers to approve |
| `OD-34` | `docs/planning/open-decisions.md#od-34` | reference devices and final targets |
| `OD-64` | `docs/planning/open-decisions.md#od-64` | commit GLBs or regenerate them |

## Checks

| Check | Command | Stage |
| --- | --- | --- |
| Documentation check | `node tools/check-docs.mjs` | Every documentation change |
| Toolchain check | `tools/validate-env.sh` | M0.2 environment |
| Engine import | `tools/godot --headless --path <proj> --import` | When a Godot project exists |
| Headless script | `tools/godot --headless --path <proj> --script res://tests/<x>.gd` | Same |
| Asset checks | planned (`docs/development/validation.md#asset-checks`) | From M2 |
| Prototype check | `tools/validate-prototype.sh` (`docs/development/validation.md#prototype-check`) | Prototype milestones (M0.3 to M0.4R.2) |
| Prototype core tests | `tools/godot --headless --path sandbox/m0.3-prototype/godot --script res://tests/run_core_tests.gd` | Same |
| Core rule tests | planned (`docs/development/validation.md#core-rule-tests`) | From M1 |
| Multiplayer checks | planned (`docs/development/validation.md#multiplayer-checks`) | From MP2 |
| Build and device checks | planned (`docs/development/validation.md#build-and-device-checks`) | From M0.3 |
| Visual review | `stylized-game-art` checklist (`docs/development/validation.md#visual-review`) | From M2 |

**Documentation check.** Run `node tools/check-docs.mjs` from the repository root. It checks relative links and
`#anchors`, that every cited rule ID, `D-###`, `SD-##` and `OD-##` exists, and skill references. Report its exit code
and any findings. Do not rely on it to judge whether a status label is honest; review that by hand against
`docs/development/validation.md#documentation-checks` (`PRC-004`, `PRC-006`, `PRC-008`, `GFX-010`).

**Toolchain check.** `tools/validate-env.sh` runs, in order: a Blender generator to GLB through `tools/blender`, Godot
import of that GLB, a headless check script, a windowed Compatibility-renderer screenshot, and a web export. Read the
script header for its arguments and output locations before running it. It validates the toolchain only; its outputs
are disposable and are not assets (`AST-011`).

Facts about the pinned tools (observed in M0.2, Godot 4.7.2-stable, Blender 5.2.3, macOS, 2026-11-30):
- `--script` runs a script that `extends SceneTree`; the exit code comes from `quit(n)`. `--check-only` with
  `--script` only parses.
- CLI export needs `--headless`; a relative output path resolves from the project directory, and the directory must
  exist. Export inside the project folder gets imported; export outside it or add `.gdignore`.
- Headless mode cannot render. A screenshot needs a window (`--rendering-method gl_compatibility`), a wait for
  `RenderingServer.frame_post_draw`, then saving the viewport image.
- `tools/blender` refuses another Blender version unless `BLENDER_ALLOW_VERSION_MISMATCH=1`; a run with that override
  is not a reproducibility check (`AST-013`).
- MCP servers are optional; every check above has a command-line path (`AST-003`, `PRC-007`).

**Prototype check.** `tools/validate-prototype.sh` runs the whole prototype validation and ends `RESULT: PASS` or
`RESULT: FAIL` in `sandbox/m0.3-prototype/out/validate/SUMMARY.txt` (about 25 minutes; run it in the background and
do not edit prototype scripts while it runs). Godot can exit 0 after a parse error, so judge each run by its
`[m0.3] PASS` line and the absence of `SCRIPT ERROR`. A new `class_name` needs `--import` before other scripts can use
it. Run Godot through `sandbox/m0.3-prototype/tools/godot-locked` when several agents share the machine.

**The player's own data (`SAV-017`).** The prototype's evidence runs (`--bench`, `--shot`, `--autoplay`, `--flow`,
headless scripts) run in isolated save contexts and print `[m0.4r2] save context {...}`; the validation fails if any
run used the player's context or could not prepare its own location (`evidence-runs-isolated`), and if the player's
saves, profiles or device preferences on the machine changed (`player-data-untouched`). Before adding a new kind of
run, check where it saves. A benchmark once overwrote the owner's real earlier save this way (M0.4R.1); recovery
backups are kept in `sandbox/m0.3-prototype/out/recovery-backups/` and are never deleted.

**Measurements.** Timed comparisons need a frozen copy of the previous build, identical settings and A/B/A repeats;
when repeats disagree under machine load, report the timing as not comparable rather than as a result (`PRC-018`).

## Workflow

1. **Pick the checks** from the table that match what changed. A check marked "planned" does not exist yet; say so
   instead of claiming it passed.
2. **Run them** from the repository root, capturing command, exit code and the key output lines. Note tool versions.
3. **Label every number** as target, observation or measurement. A measurement needs device, OS, runtime or browser,
   build, profile, scene and date (`GFX-010`).
4. **Label every claim's status** with the vocabulary in the decision log. Never upgrade a Proposal, Provisional value
   or Recommendation (`PRC-004`); never cite an `SD-##` as a requirement (`PRC-006`).
5. **Report** in the format below. Never write "complete", "done", "approved", "accepted" or "production-ready" for
   unreviewed work (`PRC-008`). Do not commit, push or publish to make a check pass (`PRC-003`).

## Report format

```
Status: built, awaiting review
Milestone: <id> (authorized per docs/planning/project-status.md)
Changed: <files>
Checks run:
  - <command> -> exit <n>; <key result>
Checks not run, and why:
  - <check> -> <reason, e.g. planned from M1; needs a window; tool missing>
Measurements: <none | rows with device, OS, runtime, build, profile, scene, date>
Rules touched: <IDs>
Open decisions waiting: <OD-## list>
Known issues: <list>
```

## Review checklist

- [ ] Every claimed check has a command and an exit code; planned checks are not claimed.
- [ ] Documentation check run after doc edits, or its absence stated.
- [ ] Measurements carry all `GFX-010` fields; targets not described as met.
- [ ] Status words honest (`PRC-004`); no `SD-##` cited as a requirement (`PRC-006`).
- [ ] Report says "built, awaiting review" (`PRC-008`).
- [ ] Tool versions match `tools/versions.env` (`ARC-011`, `AST-013`).
- [ ] Nothing committed, pushed or published (`PRC-003`).
- [ ] The player's own saves and device preferences unchanged by the run (`SAV-017`); every evidence run in an
  isolated save context.
- [ ] Device results only from physical devices; emulation and desktop windows labelled as such (`PRC-013`).

## Verify

- `node tools/check-docs.mjs; echo "exit $?"`
- `tools/godot --version` and `tools/blender --raw --version` match `tools/versions.env`.
- `tools/validate-env.sh; echo "exit $?"` when the toolchain changed.

## Related skills

- Wargamaya: `wargamaya-performance` (measuring), `wargamaya-asset-generation` (asset reports), and every other
  `wargamaya-*` skill for the rules its checks map to.
- Reusable: `game-export-release`, `game-performance`, `godot-typed-gdscript` (typed test scripts),
  `blender-automation`, `game-cross-platform`, `stylized-game-art` (visual review).
