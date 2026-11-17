---
name: blender-automation
description: Run Blender 5.2 headless from the command line on macOS, Linux or Windows - pinned binary and version check, --background --factory-startup --python-exit-code 1, script arguments after --, clean scenes, logs and exit codes, deterministic output (seeds, sorted iteration, fixed exporter settings, two-process hash comparison) and CI. Use when writing or running any bpy script, a Blender wrapper script or a CI job that calls Blender. Not for what to model (procedural-3d-assets, low-poly-3d-art) or rigs and clips (character-rigs-animation).
---

# Blender Automation

Every asset a project ships must be rebuildable by one command, on a clean machine, with the same bytes out. This skill
covers how to call Blender for that: the pinned binary, the flags, the script skeleton, exit codes, determinism and CI.
It says nothing about what to build; the asset skills do.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Binary paths per OS, wrapper script, flags, logs, CI job | `references/cli-and-ci.md` |
| Byte-identical output, seeds, hash checks, known non-deterministic calls | `references/determinism.md` |
| Which bpy facts were checked against Blender 5.2.3, and how | `references/verified-api-notes.md` |

## Workflow

1. **Find the pin.** Read the project's toolchain file (for example a `versions.env` or `tools/versions.*`) for the
   Blender version and default binary path. If the project has no pin, stop and ask the owner which version to pin;
   do not pick one. Changing a pin is a project decision, not an agent edit.
2. **Call Blender only through the project wrapper** (or write one if the task asks: `references/cli-and-ci.md`). The
   wrapper checks `--version` against the pin, refuses a mismatch unless an explicit override variable is set, and adds
   `--background --factory-startup --python-exit-code 1`. Usage shape:
   `<wrapper> --python gen.py -- --out build/x.glb --seed 7`.
3. **Start every script from the skeleton below:** parse arguments after `--`, assert the Blender version, reset to an
   empty factory scene, build, validate, export, print one summary line with a fixed prefix.
4. **Fail loudly.** Raise an exception or `sys.exit(n)` on any validation failure. With `--python-exit-code 1` an
   uncaught exception exits 1; without the flag Blender exits 0 even after a traceback (verified, 5.2.3).
5. **Make it deterministic** (`references/determinism.md`): one seeded `random.Random(seed)`, sorted iteration,
   explicit exporter arguments, no wall-clock or path in output, canonical mesh element order when a primitive is not
   stable. Prove it by running in two separate processes and comparing SHA-256.
6. **Keep a log.** Redirect stdout and stderr to a log file next to the output or in the build folder; grep your prefix
   lines for the report. Do not parse Blender's own banner text for anything except the version line.
7. **Wire CI** only when asked: the same wrapper, a cached pinned Blender with a checked download hash, the two-run hash
   check, and the validation report as a build artefact.

## Script skeleton

```python
import argparse, random, sys
import bpy

def parse_args():
    argv = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
    p = argparse.ArgumentParser(prog="gen")
    p.add_argument("--out", required=True)
    p.add_argument("--seed", type=int, default=0)
    return p.parse_args(argv)

def main():
    args = parse_args()
    if bpy.app.version[:2] != (5, 2):          # the wrapper checks the exact pin; this is a second guard
        sys.exit(f"[gen] wrong Blender {bpy.app.version_string}")
    rng = random.Random(args.seed)               # the only source of randomness
    bpy.ops.wm.read_factory_settings(use_empty=True)   # 0 objects, 1 scene
    # ... build with bpy.data / bmesh, validate, export with explicit settings ...
    print(f"[gen] ok out={args.out} seed={args.seed}")

main()
```

To import a helper module next to the script, insert the script's folder into `sys.path`; Blender ignores
`PYTHONPATH` by default (`sys.flags.ignore_environment == 1`, verified).

## Rules and pitfalls

- Never depend on user preferences, startup files, user add-ons or the UI. `--factory-startup` plus
  `read_factory_settings(use_empty=True)` gives a known state; the bundled glTF exporter is available there (verified).
  If a script needs an extra bundled add-on, enable it explicitly in the script and record that in the generator notes.
- Prefer the data API (`bpy.data`, `bmesh`, `mesh.from_pydata`) over `bpy.ops`. Operators that need a 3D viewport or
  editor context fail in background mode. Object-mode operators with an active, selected object work
  (`object.join`, `object.transform_apply`, `object.modifier_apply`, `object.mode_set` were used in background, 5.2.3).
- Do not save `.blend` files as a side effect. If the project keeps source `.blend` files, the generator writes them
  only when asked by a flag, to a stated path.
- Environment variables reach Blender's Python only with `--python-use-system-env` (verified with `PYTHONHASHSEED`).
  Do not rely on it for determinism; sort instead.
- Never write outputs inside a tool or engine folder by accident; take every output path from arguments.
- Units: set `scene.unit_settings.system = "METRIC"` and `scale_length = 1.0`; 1 Blender unit = 1 metre.
- Exit codes: 0 success, 1 uncaught exception (with the flag), any `sys.exit(n)` value passes through (verified 2).
  A wrapper can reserve its own codes (for example 127 binary missing, 3 version mismatch).

## Blender MCP (optional)

An MCP server that drives a running Blender (for example the Blender Lab add-on over a local socket) is useful to
inspect a scene or try an idea interactively. It is never part of the pipeline:

- Anything learned through MCP must be turned into a script change and rerun headless through the wrapper.
- Never ship a `.blend` or GLB edited live through MCP; the generator is the source.
- Every documented workflow must work with MCP absent.

## Verify

```sh
<wrapper> --python gen.py -- --out /tmp/a/x.glb --seed 7 > a.log 2>&1; echo "exit=$?"
<wrapper> --python gen.py -- --out /tmp/b/x.glb --seed 7 > b.log 2>&1; echo "exit=$?"
shasum -a 256 /tmp/a/x.glb /tmp/b/x.glb        # must match (Linux: sha256sum)
<wrapper> --python gen.py -- --out /tmp/c/x.glb --seed 8   # different seed: should differ if the seed is used
grep '^\[gen\]' a.log
```

Also run one deliberate failure (bad argument or a forced validation error) and confirm a non-zero exit.

## Related skills

- `procedural-3d-assets` - manifests, kits, validation reports, GLB export for Godot.
- `low-poly-3d-art` - the look the generators should produce.
- `character-rigs-animation` - armatures, clips and their export.
- `game-export-release`, `game-cross-platform` - pinning and CI for the rest of the toolchain.
- `ecosystem-assets` - where shared generated art may be stored.
