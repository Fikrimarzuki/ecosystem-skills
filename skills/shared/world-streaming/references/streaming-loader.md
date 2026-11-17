# Streaming loader (Godot 4.7, typed GDScript)

A compact cell streamer. Values in `@export` defaults are placeholders; set them from measurements and the project's
decisions.

## Pure helpers (unit-test these)

```gdscript
# streaming/cell_math.gd
class_name CellMath
extends RefCounted

static func cell_of(position: Vector3, cell_size: float) -> Vector2i:
	return Vector2i(floori(position.x / cell_size), floori(position.z / cell_size))

## Chebyshev distance in cells: a square ring around the focus.
static func ring_distance(a: Vector2i, b: Vector2i) -> int:
	return maxi(absi(a.x - b.x), absi(a.y - b.y))

## Hysteresis: load inside `radius`, keep until beyond `radius + margin`.
static func should_be_loaded(distance: int, currently_loaded: bool, radius: int, margin: int) -> bool:
	return distance <= (radius + margin if currently_loaded else radius)

static func cells_in_radius(center: Vector2i, radius: int) -> Array[Vector2i]:
	var cells: Array[Vector2i] = []
	for y: int in range(center.y - radius, center.y + radius + 1):
		for x: int in range(center.x - radius, center.x + radius + 1):
			cells.append(Vector2i(x, y))
	cells.sort_custom(func(a: Vector2i, b: Vector2i) -> bool:
		return ring_distance(a, center) < ring_distance(b, center))
	return cells
```

`floori` matters: `int(-0.5)` is 0, but the cell of x = -0.5 is -1.

## Streamer

```gdscript
# streaming/cell_streamer.gd
class_name CellStreamer
extends Node3D

signal cell_loaded(cell: Vector2i)
signal cell_unloaded(cell: Vector2i)

@export var cell_size: float = 64.0 # placeholder
@export var load_radius: int = 2 # placeholder, in cells
@export var unload_margin: int = 1 # placeholder, in cells
@export var max_in_flight: int = 2
@export var max_instances_per_frame: int = 1
@export var cell_path_format: String = "res://world/cells/cell_%d_%d.tscn"
## Off by default on web: the default web export has no threads. Feature tags for thread support
## exist in recent Godot versions; check them against the pinned version before switching on them.
@export var use_threaded_loading: bool = not OS.has_feature("web")

var _focus: Vector2i = Vector2i.ZERO
var _loaded: Dictionary[Vector2i, Node3D] = {}
var _in_flight: Dictionary[Vector2i, String] = {}
var _ready_scenes: Dictionary[Vector2i, PackedScene] = {}

func set_focus(world_position: Vector3) -> void:
	_focus = CellMath.cell_of(world_position, cell_size)

func _process(_delta: float) -> void:
	_unload_far_cells()
	_poll_in_flight()
	_request_wanted_cells()
	_instance_ready_cells()

func _is_wanted(cell: Vector2i) -> bool:
	var distance: int = CellMath.ring_distance(cell, _focus)
	return CellMath.should_be_loaded(distance, _loaded.has(cell), load_radius, unload_margin)

func _request_wanted_cells() -> void:
	for cell: Vector2i in CellMath.cells_in_radius(_focus, load_radius):
		if _in_flight.size() >= max_in_flight:
			return
		if _loaded.has(cell) or _in_flight.has(cell) or _ready_scenes.has(cell):
			continue
		var path: String = cell_path_format % [cell.x, cell.y]
		if not ResourceLoader.exists(path):
			continue # empty cell: nothing to stream
		if use_threaded_loading:
			var err: Error = ResourceLoader.load_threaded_request(path, "PackedScene")
			if err == OK:
				_in_flight[cell] = path
		else:
			# One blocking load per frame at most; keep cells small enough for this.
			var scene: PackedScene = ResourceLoader.load(path, "PackedScene") as PackedScene
			if scene != null:
				_ready_scenes[cell] = scene
			return

func _poll_in_flight() -> void:
	for cell: Vector2i in _in_flight.keys():
		var path: String = _in_flight[cell]
		var status: ResourceLoader.ThreadLoadStatus = ResourceLoader.load_threaded_get_status(path)
		if status == ResourceLoader.THREAD_LOAD_IN_PROGRESS:
			continue
		_in_flight.erase(cell)
		if status != ResourceLoader.THREAD_LOAD_LOADED:
			push_warning("cell load failed: %s" % path)
			continue
		var scene: PackedScene = ResourceLoader.load_threaded_get(path) as PackedScene
		if scene != null and _is_wanted(cell):
			_ready_scenes[cell] = scene
		# else: consumed and dropped; the player moved away

func _instance_ready_cells() -> void:
	var order: Array[Vector2i] = []
	order.assign(_ready_scenes.keys())
	order.sort_custom(func(a: Vector2i, b: Vector2i) -> bool:
		return CellMath.ring_distance(a, _focus) < CellMath.ring_distance(b, _focus))
	var made: int = 0
	for cell: Vector2i in order:
		if made >= max_instances_per_frame:
			return
		var scene: PackedScene = _ready_scenes[cell]
		_ready_scenes.erase(cell)
		if not _is_wanted(cell):
			continue
		var root: Node3D = scene.instantiate() as Node3D
		root.position = Vector3(cell.x * cell_size, 0.0, cell.y * cell_size)
		add_child(root)
		_loaded[cell] = root
		made += 1
		cell_loaded.emit(cell)

func _unload_far_cells() -> void:
	for cell: Vector2i in _loaded.keys():
		if not _is_wanted(cell):
			var root: Node3D = _loaded[cell]
			_loaded.erase(cell)
			cell_unloaded.emit(cell)
			root.queue_free()
```

Notes:

- `cell_loaded` / `cell_unloaded` are where the entity presenter spawns and frees nodes for persistent entities in that
  cell (from the state's projection, not from the cell scene) and where NPCs switch simulation tier.
- A count cap (`max_instances_per_frame`) is simpler to reason about than a time budget. If cells vary a lot, add a
  time budget with `Time.get_ticks_usec()` and stop instancing when it is spent, but always allow at least one
  instance per frame or a large cell never loads.
- If one cell still hitches on instantiation, split it into several scenes, or instance its root and add heavy
  children over the next frames from a queue.
- `ResourceLoader.load_threaded_request` has a `use_sub_threads` parameter; leave it off unless measured, it competes
  with other work.
- Feed the focus from the camera or the player through `set_focus`; for fast movement, lead the focus by velocity.

## Making it testable

Hide `ResourceLoader` behind a small loader object (`request(path)`, `status(path)`, `take(path)`) and inject a fake in
tests. The fake returns scripted statuses, so tests can assert: nearest-first request order, `max_in_flight` respected,
stale results dropped, hysteresis prevents reload when the focus oscillates across a boundary.

## Far band options

- Visibility ranges on meshes inside loaded cells (cheap, per-instance fade options in 4.x).
- A separate always-loaded "far" scene of merged, low-detail silhouettes per region.
- Nothing, with fog or terrain hiding the edge. Choose with the art direction and measure draw calls.
