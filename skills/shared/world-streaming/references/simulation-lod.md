# Simulation level of detail and persistent entities

## The rule

Simulation bands change how finely something is simulated and drawn. They must not change authoritative outcomes,
or the game becomes exploitable (stand far away to make a factory faster) and multiplayer clients disagree.

The practical way to keep that rule: make the abstract model the authoritative one, and make the detailed model a
rendition of it.

| Thing | Authoritative (always, any distance) | Full detail (near) | Reduced (middle) | Abstract (far / unloaded) |
| --- | --- | --- | --- | --- |
| Delivery vehicle | Trip record: start tick, route ids, duration rule | Vehicle node driving the road path, animated | Node moved along the polyline at the scheduled position, no physics | No node; position derivable from the trip record if asked |
| Worker NPC with a job | Job assignment, schedule, output added on ticks | Navigation agent, animation, avoidance | Graph path, lower update rate | No node; schedule tells where they are |
| Production building | Inventory and timers in state | Animated machinery, particles | Static mesh | Nothing loaded |
| Crowd pedestrian (decorative) | Nothing | Spawned near camera, walks sidewalk graph | Fewer, cheaper | Does not exist |

If the design genuinely wants detailed simulation only near the player (for example physics puzzles), write that down
as a project decision and keep those systems out of the economy and anything shared.

## Bands with hysteresis

Use the same `should_be_loaded` pattern per tier:

```gdscript
# streaming/sim_tier.gd
class_name SimTier
extends RefCounted

enum Tier { FULL, REDUCED, ABSTRACT }

## `full_radius` < `reduced_radius`; widen each boundary by `margin` when leaving a tier.
static func next_tier(current: Tier, distance: int, full_radius: int, reduced_radius: int, margin: int) -> Tier:
	var full_limit: int = full_radius + (margin if current == Tier.FULL else 0)
	var reduced_limit: int = reduced_radius + (margin if current != Tier.ABSTRACT else 0)
	if distance <= full_limit:
		return Tier.FULL
	if distance <= reduced_limit:
		return Tier.REDUCED
	return Tier.ABSTRACT
```

Distances may be in cells or metres; tiers for entities can also depend on visibility (on screen or not), but keep the
input set small and deterministic per device.

## Catch-up when a cell loads

When a cell comes into the full or reduced band, presentation asks the state "where is entity X at tick T and what is
it doing?" and places the node there. It does not replay missed ticks. This requires that every entity's position or
activity is a function of authoritative data:

- Schedules: activity and location for the current in-game time (see `npc-behaviour`).
- Trips: progress = `(tick - start_tick) / duration_ticks`, clamped; position from the route.
- Stationary entities: stored position.

Write these as pure query functions on the core and test them headless.

## Persistent entity lifecycle

1. State holds the record and its cell (or position). Records never move into or out of memory with streaming.
2. On `cell_loaded(cell)`: the presenter asks the query for entity ids in that cell and spawns nodes.
3. Each tick: events move entities between cells; the presenter spawns or frees nodes as they cross loaded/unloaded
   boundaries.
4. On `cell_unloaded(cell)`: the presenter frees nodes for entities in that cell. Nothing is saved from the node.
5. A node that needs per-instance visual state (animation phase, decal) recreates it from the record or treats it as
   decorative and accepts a reset.

Entities that move continuously (vehicles) belong to the cell of their current position; update the index on cell
change, not every frame.

## Decorative populations

Spawn decorative crowds from density data (per cell, per time of day) around the camera, with a pool and a cap.
They have no ids in authoritative state, are not saved and may differ per device. Despawn out of view first, never in
the player's face.

## Tests

- `next_tier` table test, including oscillation across each boundary (no flapping inside the margin).
- Catch-up: for a trip, the position query at ticks 0, mid, end and beyond end.
- Equivalence: run the essential simulation for N ticks with all entities forced FULL and again forced ABSTRACT; the
  authoritative state hash must match. This is the most valuable streaming test.
- Soak: scripted walk loads and unloads cells repeatedly; the count of entity nodes equals the count of entities in
  loaded cells after every frame; no orphan nodes
  (`Performance.get_monitor(Performance.OBJECT_ORPHAN_NODE_COUNT)` does not grow).
