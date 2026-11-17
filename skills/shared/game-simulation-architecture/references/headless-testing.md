# Headless testing of the core

Headless Godot runs scripts and imports resources but cannot render. Core tests need no rendering, which is the point
of keeping the core free of nodes.

## Runner

Run with the project's pinned binary or wrapper:

```sh
godot --headless --path <project> --import            # once per fresh checkout: imports, builds class cache
godot --headless --path <project> --script res://tests/run_core_tests.gd
echo $?                                               # 0 = pass; set by quit(n)
```

`--check-only` with `--script` only parses the script; use it as a fast syntax gate, not as a test.

```gdscript
# tests/run_core_tests.gd
extends SceneTree

var _failures: int = 0

func _init() -> void:
	_test_move_rejects_blocked_cell()
	_test_replay_is_deterministic()
	print("core tests: %d failure(s)" % _failures)
	quit(1 if _failures > 0 else 0)

func _check(condition: bool, label: String) -> void:
	if not condition:
		_failures += 1
		printerr("FAIL: " + label)

func _test_move_rejects_blocked_cell() -> void:
	var state: WorldState = WorldState.new()
	var id: int = state.allocate_id()
	var entity: EntityRecord = EntityRecord.new()
	entity.id = id
	state.entities[id] = entity
	state.blocked_cells[Vector2i(1, 0)] = true
	var no_systems: Array[SimSystem] = []
	var sim: Simulation = Simulation.new(state, no_systems)
	_check(sim.submit(MoveEntityCommand.new(id, Vector2i(1, 0))) == &"blocked", "blocked move rejected")
	_check(sim.submit(MoveEntityCommand.new(id, Vector2i(0, 1))) == &"", "free move accepted")
	sim.step()
	_check(state.entities[id].cell == Vector2i(0, 1), "move applied on step")
```

If class names do not resolve in a fresh checkout, run `--import` first, or `preload()` the scripts into constants.

## State hash

Hash a canonical, sorted representation, not object identity:

```gdscript
# core/state_hash.gd
class_name StateHash
extends RefCounted

static func of(state: WorldState) -> String:
	var ids: Array[int] = []
	ids.assign(state.entities.keys())
	ids.sort()
	var rows: Array[String] = []
	for id: int in ids:
		var e: EntityRecord = state.entities[id]
		rows.append("%d|%s|%d|%d|%d" % [e.id, e.kind, e.cell.x, e.cell.y, e.owner_id])
	var header: String = "%d|%d|%d" % [state.tick, state.next_entity_id, state.rng_state]
	return (header + "\n" + "\n".join(rows)).sha256_text()
```

Do not hash `str()` of floats when you need cross-platform equality; float formatting and float results can differ
between native and web builds (unverified for any specific function; assume they can).

## Replay test

Record `(tick, command)` pairs, run them twice from the same initial state and seed, compare hashes every tick:

```gdscript
func _test_replay_is_deterministic() -> void:
	var a: Array[String] = _run_script(12345)
	var b: Array[String] = _run_script(12345)
	_check(a == b, "same seed and commands give same hashes")
```

`_run_script(seed)` builds a fresh state with `rng_state` from the seed, submits a fixed command list at fixed ticks,
and returns `StateHash.of(state)` after every `step()`.

A mismatch usually means one of: iteration over an unsorted dictionary whose insertion order differs, a system using
`randf()`/`randi()` (global RNG) instead of the state's RNG, wall-clock time in the core, or float accumulation.

## What to test in the core

- Every command: each rejection code, and the success path with its events.
- System order: a fixture where order changes the outcome, so a reorder fails loudly.
- Id allocation: ids never repeat after delete, save and reload.
- Pause: stepping zero ticks changes nothing; `tick` does not advance.
- Catch-up: the driver caps steps per frame (unit-test the accumulator logic as a pure function if it grows).
- Layer separation: a decorative system receives a `WorldQuery`; a test can assert the hash is unchanged after running
  every decorative system for many frames.

## What headless cannot prove

Visual interpolation, animation and frame pacing need a real window: run with `--rendering-method gl_compatibility` (or
the project's renderer), wait for frames, and capture with `get_viewport().get_texture().get_image().save_png(path)`.
Frame-time claims need measurement on the target devices (see `game-performance`).
