# Core patterns (Godot 4.7, typed GDScript)

Minimal shapes, not a framework. Rename to the project's conventions. Numbers shown as `@export` defaults are
placeholders: take real values from the project's decisions.

## State and identity

```gdscript
# core/entity_record.gd
class_name EntityRecord
extends RefCounted

var id: int = 0
var kind: StringName = &""
var cell: Vector2i = Vector2i.ZERO
var owner_id: int = 0
```

```gdscript
# core/world_state.gd
class_name WorldState
extends RefCounted

var tick: int = 0
var next_entity_id: int = 1
var rng_state: int = 0
var entities: Dictionary[int, EntityRecord] = {}
var blocked_cells: Dictionary[Vector2i, bool] = {}

func allocate_id() -> int:
	var id: int = next_entity_id
	next_entity_id += 1
	return id

func is_walkable(cell: Vector2i) -> bool:
	return not blocked_cells.has(cell)
```

Ids are allocated by the state and saved with it, so they survive reload and match across host and clients.

## Commands

```gdscript
# core/command.gd
class_name Command
extends RefCounted

## Empty StringName means valid; otherwise a stable, testable error code.
func validate(_state: WorldState) -> StringName:
	return &"not_implemented"

func apply(_state: WorldState, _events: Array[Dictionary]) -> void:
	pass
```

```gdscript
# core/commands/move_entity_command.gd
class_name MoveEntityCommand
extends Command

var entity_id: int
var target: Vector2i

func _init(p_entity_id: int, p_target: Vector2i) -> void:
	entity_id = p_entity_id
	target = p_target

func validate(state: WorldState) -> StringName:
	if not state.entities.has(entity_id):
		return &"unknown_entity"
	if not state.is_walkable(target):
		return &"blocked"
	return &""

func apply(state: WorldState, events: Array[Dictionary]) -> void:
	var entity: EntityRecord = state.entities[entity_id]
	var from: Vector2i = entity.cell
	entity.cell = target
	events.append({"type": &"entity_moved", "id": entity_id, "from": from, "to": target})
```

In Godot 4.7 an override inherits the parent's typed return, so every path of `validate` must return a value.

Commands that arrive from the network carry the sender's player id, filled in by the host from the connection, never
from the payload (see `game-multiplayer-networking`).

## Systems and the simulation

`SimSystem` is a `RefCounted` base class with
`func step(_state: WorldState, _rng: RandomNumberGenerator, _events: Array[Dictionary]) -> void`.

```gdscript
# core/simulation.gd
class_name Simulation
extends RefCounted

var state: WorldState
var outbox: Array[Dictionary] = []
var _queue: Array[Command] = []
var _systems: Array[SimSystem] = []
var _rng: RandomNumberGenerator = RandomNumberGenerator.new()

func _init(p_state: WorldState, systems: Array[SimSystem]) -> void:
	state = p_state
	_systems = systems
	_rng.state = state.rng_state

func submit(command: Command) -> StringName:
	var reason: StringName = command.validate(state)
	if reason == &"":
		_queue.append(command)
	return reason

func step() -> void:
	outbox.clear()
	for command: Command in _queue:
		var reason: StringName = command.validate(state)
		if reason == &"":
			command.apply(state, outbox)
		else:
			outbox.append({"type": &"command_rejected", "reason": reason})
	_queue.clear()
	for system: SimSystem in _systems:
		system.step(state, _rng, outbox)
	state.rng_state = _rng.state
	state.tick += 1
```

System order is part of the rules: keep it in one place and test it.

## Tick driver (the only node that steps the core)

```gdscript
# game/simulation_driver.gd
class_name SimulationDriver
extends Node

signal ticked(events: Array[Dictionary])

@export var ticks_per_second: int = 10 # placeholder: use the project's decided rate
@export var max_steps_per_frame: int = 4

var simulation: Simulation
var _accumulator: float = 0.0

func _ready() -> void:
	process_mode = Node.PROCESS_MODE_PAUSABLE

func _process(delta: float) -> void:
	if simulation == null:
		return
	var step_time: float = 1.0 / float(ticks_per_second)
	_accumulator += delta
	var steps: int = 0
	while _accumulator >= step_time and steps < max_steps_per_frame:
		simulation.step()
		ticked.emit(simulation.outbox.duplicate())
		_accumulator -= step_time
		steps += 1
	if steps == max_steps_per_frame and _accumulator >= step_time:
		_accumulator = 0.0 # drop the backlog instead of spiralling

## 0..1 between the previous and current tick, for visual interpolation.
func interpolation_alpha() -> float:
	return clampf(_accumulator * float(ticks_per_second), 0.0, 1.0)
```

Using `_physics_process` instead is fine when the project ties the sim to `Engine.physics_ticks_per_second`; then do not
also step it from `_process`. Godot 4.7 has built-in physics interpolation for physics-driven nodes; whether it fits a
custom core is a separate check against the pinned version.

## Projections (read-only for presentation and decoration)

```gdscript
# core/world_query.gd
class_name WorldQuery
extends RefCounted

var _state: WorldState

func _init(p_state: WorldState) -> void:
	_state = p_state

func entity_cell(id: int) -> Vector2i:
	var entity: EntityRecord = _state.entities.get(id)
	return entity.cell if entity != null else Vector2i.ZERO

func entity_ids_of_kind(kind: StringName) -> PackedInt64Array:
	var ids: PackedInt64Array = PackedInt64Array()
	for id: int in _state.entities:
		if _state.entities[id].kind == kind:
			ids.append(id)
	ids.sort()
	return ids
```

Return values and copies, never the `EntityRecord` itself. Decorative systems get a `WorldQuery`, not the `Simulation`.

## Presentation bridge

One presenter node connects to `SimulationDriver.ticked`, keeps `Dictionary[int, Node3D]` from entity id to node,
and for each event (`match event.get("type")`) moves, spawns or frees the matching node. A missing node is normal (the
entity may be in an unloaded cell, see `world-streaming`); when cells load, the presenter recreates nodes from
`WorldQuery`, not by replaying old events. Visual position = previous tick position lerped to current tick position
by `driver.interpolation_alpha()`.
