# Headless testing patterns (Godot 4.7)

Tests run without a window, from the command line, and report through the process exit code. No framework is chosen
here; a small runner is enough to start, and GUT or gdUnit4 are options a project may adopt later.

## The basic test script (verified pattern on 4.7.2)

```gdscript
extends SceneTree
## Run: tools/godot --headless --path . --script res://tests/test_inventory.gd

func _initialize() -> void:
	var inv: Inventory = Inventory.new()
	inv.add(&"rice", 2)
	var ok: bool = inv.count_of(&"rice") == 2
	print("[test_inventory] %s" % ("PASS" if ok else "FAIL"))
	quit(0 if ok else 1)
```

- The exit code comes from `quit(n)`. Code after `quit()` still runs to the end of the function, so `return` after it.
- Print `Engine.get_version_info().string` once per run so logs record the engine version.
- `class_name` types resolve only after `--import` has built the class cache in `.godot/`. Run `--import` first on a
  fresh clone and in CI.

## A small typed runner

```gdscript
# tests/test_suite.gd
class_name TestSuite
extends RefCounted

func run(_t: TestContext) -> void:
	pass                     # suites override run(t: TestContext)
```

```gdscript
# tests/test_context.gd
class_name TestContext
extends RefCounted

var failures: PackedStringArray = PackedStringArray()
var current: String = ""

func check(condition: bool, message: String) -> void:
	if not condition:
		failures.append("%s: %s" % [current, message])

func equal(actual: Variant, expected: Variant, message: String) -> void:
	var same: bool = typeof(actual) == typeof(expected) and actual == expected
	check(same, "%s (expected %s, got %s)" % [message, var_to_str(expected), var_to_str(actual)])
```

```gdscript
# tests/run_all.gd
extends SceneTree

const SUITES: Array[String] = [
	"res://tests/test_inventory.gd",
	"res://tests/test_ledger.gd",
]

func _initialize() -> void:
	print("[tests] godot=%s" % Engine.get_version_info().string)
	var t: TestContext = TestContext.new()
	for path: String in SUITES:
		var script: GDScript = load(path) as GDScript
		if script == null:
			t.failures.append("%s: could not load" % path)
			continue
		var suite: TestSuite = script.new() as TestSuite
		if suite == null:
			t.failures.append("%s: does not extend TestSuite" % path)
			continue
		t.current = path
		suite.run(t)
	for f: String in t.failures:
		printerr("[tests] FAIL %s" % f)
	print("[tests] %s (%d failures)" % ["PASS" if t.failures.is_empty() else "FAIL", t.failures.size()])
	quit(0 if t.failures.is_empty() else 1)
```

List suites explicitly (a forgotten file then shows up in review) or scan `res://tests/` with `DirAccess` for
`test_*.gd`; pick one convention per project.

## Guarding against hangs and silent passes

A runtime script error in GDScript aborts the current function but does not end the process. If `quit()` is never
reached, the SceneTree keeps running and the process hangs.

- Add a frame cap: `--quit-after <frames>` ends the run, but with exit code 0, so it is a hang guard, not a pass.
- Make the shell require both the exit code and the final `PASS` line:

```bash
out=$(tools/godot --headless --path . --script res://tests/run_all.gd --quit-after 600 2>&1); code=$?
echo "$out"
[ "$code" -eq 0 ] && grep -q '^\[tests\] PASS' <<<"$out" && ! grep -q 'SCRIPT ERROR' <<<"$out"
```

- Check the exact error prefix Godot prints (`SCRIPT ERROR:`) on the pinned version and adjust the grep.

## Tests that need frames, nodes or autoloads

- To test a node, instantiate it, add it to `root`, and wait: `await process_frame` (a `SceneTree` signal) inside a
  coroutine called from `_initialize`, then `quit()` at the end. Verify on the pinned version that awaiting from
  `_initialize` behaves as expected before relying on it.
- Whether project autoloads exist in `--script` mode: check against the pinned version. Prefer testing the service
  class directly (`Inventory.new()`), which works either way.
- Physics: step deterministically by advancing frames; do not assert on wall-clock time.

## Determinism

- Seed every random source: `var rng: RandomNumberGenerator = RandomNumberGenerator.new(); rng.seed = 12345`.
  Never use the global `randi()` in simulation code under test.
- Do not depend on dictionary iteration order unless the code inserts in a defined order.
- Do not compare floats with `==`; use `is_equal_approx` or integer units.

## What headless cannot test

`--headless` uses a dummy renderer: nothing is drawn, so render monitors, shaders and visuals cannot be checked.
For a screenshot (approach verified on macOS with 4.7.2):

```bash
tools/godot --path . --rendering-method gl_compatibility res://main.tscn -- --screenshot=/tmp/shot.png
```

where `--screenshot=` is a user argument your own scene reads with `OS.get_cmdline_user_args()`. The scene waits some
frames (or `await RenderingServer.frame_post_draw`) and then calling
`get_viewport().get_texture().get_image().save_png(path)`. This needs a real window and an unlocked desktop session.
A screenshot proves something rendered, not that it looks right; a human reviews visuals.

## Parse checks

```bash
for f in $(git ls-files '*.gd'); do
  if tools/godot --headless --path . --check-only --script "res://$f" 2>&1 | grep -q 'SCRIPT ERROR'; then
    echo "parse failed: $f"
  fi
done
```

`--check-only` only parses. On 4.7.2 it **exits 0 even when parsing fails** (verified 2026-11-30 with a typed
assignment error), and so does `--script` on a script that does not parse. Decide pass or fail from the output
(`SCRIPT ERROR: Parse Error`) and from an explicit PASS line printed by the test, never from the exit code alone.
Typing warnings promoted to errors appear the same way (`Parse Error: ... (Warning treated as error.)`).

## Frameworks (options, not chosen)

| Option | Notes |
| --- | --- |
| Own runner (above) | No dependency; enough for simulation and data tests |
| GUT | Addon with assertions, doubles and a command-line runner |
| gdUnit4 | Addon with assertions, scene runner and a command-line runner |

Before adopting an addon: confirm it supports the pinned Godot version, record its version and licence, commit it under
`addons/`, and check that it does not break the strict typing settings (addon warnings may need excluding; check the
pinned version's option for that). Adopting one is a project decision; ask the owner.

## CI outline

1. Install or restore the pinned Godot binary (cache it; verify its checksum).
2. `--headless --path . --import`
3. Parse checks, then the test runner with the hang guard.
4. Optional: export the web preset to prove the export path still works (`game-export-release`).
