---
name: godot-typed-gdscript
description: Write strictly typed GDScript for Godot 4.7 projects - project settings that make untyped code an error, typed signatures, arrays, dictionaries and lambdas, class_name and Resource data, autoload services, headless test scripts with exit codes, --check-only, import/run/export CLI, project layout and .gitignore (.godot/, .uid files). Use when creating or editing a Godot project, .gd scripts, project.godot or headless tests. Not for scene/node structure (godot-nodes-scenes), export pipelines (game-export-release) or simulation design (game-simulation-architecture).
---

# Godot Typed GDScript

Write GDScript for Godot 4.7 that the engine type-checks, so mistakes fail at parse time instead of in a player's
session. Typing is enforced by project settings, tests run headless from the command line with real exit codes, and
game state lives in plain typed objects rather than in scene nodes. Everything here targets the standard (non-.NET)
build and the Compatibility renderer.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Typed arrays, dictionaries, lambdas, casts, Resources, autoloads, 4.7 changes | `references/typed-patterns.md` |
| Writing or running headless tests, a test runner, CI exit codes, GUT/gdUnit4 | `references/headless-testing.md` |

## Workflow

1. **Use the pinned engine.** Run the project's own Godot binary or wrapper (for example `tools/godot`), never
   whatever `godot` is on `PATH`. Print `Engine.get_version_info().string` in tests so logs show the version.
2. **Enforce typing in `project.godot`** before writing code (0 = ignore, 1 = warn, 2 = error):

   ```ini
   [debug]
   gdscript/warnings/untyped_declaration=2
   gdscript/warnings/unsafe_property_access=1
   gdscript/warnings/unsafe_method_access=1
   gdscript/warnings/unsafe_cast=1
   gdscript/warnings/unsafe_call_argument=1
   ```

   `untyped_declaration=2` turning untyped declarations into errors was verified on 4.7.2. Raise the `unsafe_*`
   warnings to 2 once the codebase is clean. Decide once whether inferred `:=` is allowed (it is typed); if not, also
   set `inferred_declaration=2`. Check warning names against the pinned version's Project Settings.
3. **Set the renderer** for lightweight, web and mobile targets:

   ```ini
   [rendering]
   renderer/rendering_method="gl_compatibility"
   renderer/rendering_method.mobile="gl_compatibility"
   ```

4. **Type every declaration**: variables, constants, parameters, return types (`-> void` included), signal
   parameters, `for` loop variables (`for item: ItemDef in items:`), lambda parameters and returns. Variants appear only
   at boundaries (JSON, `get_node` by string, engine APIs returning `Variant`) and are cast or validated immediately.
5. **Model data as typed classes.** Definitions (item types, building specs) are `class_name X extends Resource` with
   `@export` fields saved as `.tres`. Runtime state is `RefCounted` classes owned by services. See
   `references/typed-patterns.md`.
6. **Keep game state out of scene nodes.** Nodes render and collect input; they read state from a service and send
   commands back. A node being freed, hidden or culled must never lose or change game state. Design the state model
   with `game-simulation-architecture`.
7. **Register services as autoloads** only for genuinely global, long-lived services (clock, save, settings,
   localisation). Keep the logic in a plain class the autoload wraps, so tests can construct it without the tree.
8. **Write a headless test with every change** (`extends SceneTree`, `quit(code)`). See
   `references/headless-testing.md`.
9. **Verify** with the commands below before reporting.

## Command line (verified on 4.7.2 unless marked)

```bash
GODOT=tools/godot   # the project's pinned binary
$GODOT --headless --path . --import                                  # import resources, then quit
$GODOT --headless --path . --script res://tests/run_all.gd           # exit code comes from quit(n)
$GODOT --headless --path . --check-only --script res://src/foo.gd    # parse only, runs nothing
$GODOT --path . --rendering-method gl_compatibility res://main.tscn  # run a scene in a window
$GODOT --headless --path . --export-release "Web" ../build/web/index.html
```

- Run `--import` on every fresh clone and in CI before tests: `.godot/` is not committed, and `class_name` lookups
  need the global class cache it builds.
- `--headless` cannot render. Screenshots need a real window (see `game-performance` and `references/headless-testing.md`).
- CLI export needs `--headless`; a relative output path resolves from the project directory and the target directory
  must already exist. Export outside the project folder, or Godot imports the output. Details: `game-export-release`.
- Pass your own arguments after `--` and read them with `OS.get_cmdline_user_args()`.
- **Exit codes do not report parse errors (verified on 4.7.2).** `--check-only --script` and `--script` both exit 0
  when the script fails to parse; only the output shows `SCRIPT ERROR: Parse Error`. Gate on the output: fail when it
  contains `SCRIPT ERROR` or lacks the explicit PASS line your test prints.

## Project layout

```text
project.godot            export_presets.cfg (no secrets)     .gitignore
src/                     game code by domain (sim/, ui/, world/ ...); one class_name per file
src/autoload/            thin autoload wrappers around services
data/                    .tres definitions (Resources)
scenes/                  .tscn files; scripts next to their scene or in src/
assets/                  imported art, audio, fonts (with their .import files)
tests/                   headless tests and the runner; excluded from exports (exclude_filter="tests/*")
tools/                   pinned engine wrapper, scripts
```

Folders Godot must not import (tool output, reference material) get an empty `.gdignore` file.

## Version control

```gitignore
# Godot 4
.godot/
/android/
# local build output, if inside the repo
/build/
```

- Commit `project.godot`, `export_presets.cfg`, every `.tscn`, `.tres`, `.gd`, every `*.import` file next to an asset,
  and every `*.uid` sidecar (for example `main.gd.uid`). Godot 4.4+ references scripts and resources by UID; a missing
  `.uid` file breaks references on other machines.
- Never commit `.godot/`: it is a regenerable cache. Export credentials are stored under `.godot/` in 4.x (check the
  exact file against the pinned version), so ignoring `.godot/` also keeps them out of git.
- Move or rename files inside the editor (or move the `.uid`/`.import` sidecar with them) so references survive.

## Rules and pitfalls

- An autoload script's `class_name` must differ from its autoload name, or Godot reports that the class hides the
  singleton.
- A loaded `Resource` is cached and shared. Never mutate a definition at runtime; copy values into state objects, or
  `duplicate()` deliberately.
- Use `maxi`/`maxf`, `mini`/`minf`, `clampi`/`clampf`, `absi`/`absf`: the untyped `max`/`min`/`clamp`/`abs` return
  `Variant`.
- `@onready var label: Label = %ScoreLabel` types node references; never leave `$Node` results untyped.
- Do not compare values of different Variant types with `==` in generic helpers; check `typeof()` first.
- After `quit()` the current function keeps running; `return` straight after it.
- 4.7 changes (verified): an overriding method inherits the parent's typed return, so every path must return a value;
  setting one element of a packed-array property no longer calls the property's setter (assign the whole array to
  trigger it).
- Never invent gameplay rules, numbers or balancing in code. If the project has a decision log or rule files, read and
  follow them, and ask the owner when something is undecided.

## Verify

- `--import` then the test runner exit with code 0, and the log shows the expected Godot version.
- The project opens without warnings promoted to errors; `--check-only` passes on changed scripts.
- `git status` shows new `.uid` and `.import` sidecars staged with their files, and nothing under `.godot/`.
- No `Variant` leaks: grep changed files for `var [a-z_]* =` (untyped) and `func .*):$` (missing return type).

## Related skills

- `game-simulation-architecture` (state outside nodes), `game-persistence` (saving typed state),
  `game-cross-platform`, `game-export-release`, `game-performance`, `game-localization`.
- Community `godot-gdscript`, `godot-nodes-scenes`, `godot-signals-groups`, `godot-ui-control`, `godot-animation`:
  optional background only, not vetted for this repository; this skill wins where they differ (their examples are not
  strictly typed).
