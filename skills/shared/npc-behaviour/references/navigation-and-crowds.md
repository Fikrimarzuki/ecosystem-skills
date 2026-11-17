# Navigation, graphs, crowds and NPC level of detail

Check exact signatures against the pinned Godot 4.7 class reference; the calls below are the 4.x API as this skill
knows it.

## Three movement tools

| Tool | Use for | Notes |
| --- | --- | --- |
| `NavigationAgent3D` on a navmesh (`NavigationRegion3D`) | NPCs near the camera that need free movement around obstacles | Per-agent cost; avoidance optional and extra cost |
| `NavigationServer3D.map_get_path` | One-off path queries without an agent node | Returns `PackedVector3Array`; empty while the map is not synchronised or unreachable |
| `AStar3D` graph (road graph, pedestrian graph) | Vehicles on lanes, sidewalks, abstract travel, far-tier NPCs, reachability tests | Pure data, deterministic, works headless, independent of loaded cells |

Typical split: graphs are authoritative for where NPCs and vehicles can go (they are data and survive streaming);
navmeshes give local, visual detail near the camera.

## Navigation agent (full tier)

```gdscript
# npc/npc_mover.gd
extends CharacterBody3D

@export var speed: float = 1.4 # placeholder
@onready var agent: NavigationAgent3D = $NavigationAgent3D

func go_to(target: Vector3) -> void:
	agent.target_position = target

func _physics_process(_delta: float) -> void:
	if agent.is_navigation_finished():
		velocity = Vector3.ZERO
		return
	var next: Vector3 = agent.get_next_path_position()
	velocity = (next - global_position).normalized() * speed
	move_and_slide()
```

With `avoidance_enabled`, set the desired velocity with `agent.velocity = ...` and move in the `velocity_computed`
signal handler instead. Measure the agent count the target devices can afford before enabling avoidance broadly.

Direct query without an agent:

```gdscript
var map: RID = get_world_3d().navigation_map
var path: PackedVector3Array = NavigationServer3D.map_get_path(map, from, to, true)
if path.is_empty():
	pass # not synchronised yet, or unreachable: retry after NavigationServer3D.map_changed
```

Streaming: each cell scene can carry its own baked `NavigationRegion3D`; regions join the map when the cell loads and
leave when it unloads. Paths across unloaded cells therefore do not exist on the navmesh; use the graph for long trips.

## Road and pedestrian graphs (AStar3D)

```gdscript
# npc/travel_graph.gd
class_name TravelGraph
extends RefCounted

var _astar: AStar3D = AStar3D.new()
var _node_ids: Dictionary[StringName, int] = {}

## nodes: stable string id -> position. edges: pairs of ids. Both from authored data.
func build(nodes: Dictionary[StringName, Vector3], edges: Array[PackedStringArray]) -> void:
	var keys: Array[StringName] = []
	keys.assign(nodes.keys())
	keys.sort_custom(func(a: StringName, b: StringName) -> bool: return String(a) < String(b))
	for i: int in keys.size():
		_node_ids[keys[i]] = i
		_astar.add_point(i, nodes[keys[i]])
	for edge: PackedStringArray in edges:
		_astar.connect_points(_node_ids[StringName(edge[0])], _node_ids[StringName(edge[1])], true)

func route(from_id: StringName, to_id: StringName) -> PackedVector3Array:
	if not _node_ids.has(from_id) or not _node_ids.has(to_id):
		return PackedVector3Array()
	return _astar.get_point_path(_node_ids[from_id], _node_ids[to_id])

func is_reachable(from_id: StringName, to_id: StringName) -> bool:
	return not route(from_id, to_id).is_empty() or from_id == to_id
```

- Keep stable string ids for graph nodes in data; AStar's integer ids are an internal detail assigned in sorted order
  so they are the same every run.
- One-way lanes: `connect_points(a, b, false)`. Closures: `set_point_disabled(id, true)`.
- Per-point cost: `add_point(id, pos, weight_scale)`; slower segments get larger weights (values are design data).
- Author graphs in the editor (marker nodes plus an export script) or generate them from road meshes; either way the
  game loads a data file and tests run on that file.

## NPC level of detail

| Tier | Node | Movement | Decision rate | Animation |
| --- | --- | --- | --- | --- |
| Full | Yes | Navigation agent, optional avoidance | Every few ticks, staggered | Full state machine |
| Reduced | Yes, cheaper scene | Interpolate along graph polyline at scheduled speed | Lower, staggered | Walk loop only |
| Abstract | No | Position derived from schedule/trip when asked | On schedule boundaries only | None |

Tier changes come from `world-streaming` bands with hysteresis. Changing tier must not change where a functional NPC
ends up or when it arrives.

## Crowds (decorative)

- Spawn from density data per cell and time of day, around the camera, from a pool with a hard cap.
- Walk the pedestrian graph with simple steering; no avoidance unless measured cheap enough.
- Visual variety from a small set of meshes, materials and animation offsets, not unique scenes.
- Despawn outside the view frustum or behind occluders; never pop in or out in front of the camera.
- Use `MultiMeshInstance3D` for very distant, non-interactive figures if the art direction allows it (animated
  multimesh crowds need shader work; treat as unverified until prototyped).

## Debugging tools

- Toggle: draw graph edges and the current path per NPC (an `ImmediateMesh` or debug lines).
- Label above each NPC (`Label3D`): id, tier, state, activity, top utility scores.
- Built-in navigation debug: Debug menu "Visible Navigation" in the editor run.
- A per-NPC event log in the core outbox, filterable by id, and a "time jump" debug command that sets the clock and
  re-resolves schedules, to check catch-up.
