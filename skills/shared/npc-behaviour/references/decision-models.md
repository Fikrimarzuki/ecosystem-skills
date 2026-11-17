# Decision models (Godot 4.7, typed GDScript)

Sketches to adapt. All ids and numbers below are examples; real schedules, roles and values come from the project.

## In-game time from the tick

```gdscript
# npc/game_clock.gd
class_name GameClock
extends RefCounted

const MINUTES_PER_DAY: int = 1440

@warning_ignore("integer_division")
static func minute_of_day(tick: int, ticks_per_game_minute: int) -> int:
	return (tick / ticks_per_game_minute) % MINUTES_PER_DAY

@warning_ignore("integer_division")
static func day_index(tick: int, ticks_per_game_minute: int) -> int:
	return tick / ticks_per_game_minute / MINUTES_PER_DAY
```

`ticks_per_game_minute` is a project decision. Never read `Time.get_*` for NPC decisions.

## Schedules

Data, one file per NPC role or per NPC, loaded and validated at start:

```json
{
  "role": "example_shopkeeper",
  "entries": [
    { "start": 480, "end": 1080, "activity": "work", "location": "loc_example_shop" },
    { "start": 1080, "end": 1320, "activity": "leisure", "location": "loc_example_square" },
    { "start": 1320, "end": 480, "activity": "sleep", "location": "loc_example_home" }
  ]
}
```

Minutes are minutes of day; `end <= start` means the entry wraps past midnight.

```gdscript
# npc/schedule.gd
class_name Schedule
extends RefCounted

class Entry:
	var start: int
	var end: int
	var activity: StringName
	var location: StringName

	func covers(minute: int) -> bool:
		if start < end:
			return minute >= start and minute < end
		return minute >= start or minute < end

var entries: Array[Entry] = []

func entry_at(minute: int) -> Entry:
	for entry: Entry in entries:
		if entry.covers(minute):
			return entry
	return null
```

Validation (in a test and at load): every minute of the day is covered exactly once (or gaps are explicit), every
`location` exists, every `activity` is known. JSON numbers arrive as floats: convert with a range check.

Exceptions (holidays, events, closures) are layered on top as higher-priority rules, still as data.

## Finite state machine

```gdscript
# npc/worker_brain.gd
class_name WorkerBrain
extends RefCounted

enum State { IDLE, TRAVEL, WORK, REST }

var state: State = State.IDLE
var target_location: StringName = &""

## Called on the NPC's staggered decision tick. Returns events for the outbox.
func decide(npc_location: StringName, scheduled: Schedule.Entry, events: Array[Dictionary], npc_id: int) -> void:
	var wanted_location: StringName = scheduled.location if scheduled != null else npc_location
	match state:
		State.IDLE, State.WORK, State.REST:
			if wanted_location != npc_location:
				_enter(State.TRAVEL, events, npc_id)
				target_location = wanted_location
			elif scheduled != null and scheduled.activity == &"work" and state != State.WORK:
				_enter(State.WORK, events, npc_id)
		State.TRAVEL:
			if npc_location == target_location:
				_enter(State.IDLE, events, npc_id)

func _enter(next: State, events: Array[Dictionary], npc_id: int) -> void:
	events.append({"type": &"npc_state", "id": npc_id, "from": state, "to": next})
	state = next
```

Keep the brain's fields serialisable (enums as ints, ids as StringName or int) so functional NPCs save with the world.

## Behaviour tree (minimal)

```gdscript
# npc/bt.gd
class_name BT
extends RefCounted

enum Status { SUCCESS, FAILURE, RUNNING }

class BTNode:
	var key: StringName # unique within the tree; used to keep per-NPC memory in the blackboard
	func tick(_bb: Dictionary) -> Status:
		return Status.FAILURE

class Sequence extends BTNode:
	var children: Array[BTNode] = []
	func tick(bb: Dictionary) -> Status:
		var start: int = bb.get(key, 0)
		for i: int in range(start, children.size()):
			var result: Status = children[i].tick(bb)
			if result == Status.RUNNING:
				bb[key] = i
				return Status.RUNNING
			if result == Status.FAILURE:
				bb.erase(key)
				return Status.FAILURE
		bb.erase(key)
		return Status.SUCCESS

class Selector extends BTNode:
	var children: Array[BTNode] = []
	func tick(bb: Dictionary) -> Status:
		for child: BTNode in children:
			var result: Status = child.tick(bb)
			if result != Status.FAILURE:
				return result
		return Status.FAILURE
```

The tree is shared and stateless; each NPC owns its blackboard `Dictionary`. Leaves read facts from the blackboard and
from a read-only query; actions on functional NPCs submit commands rather than mutating state.

## Utility scoring

```gdscript
# npc/utility.gd
class_name Utility
extends RefCounted

## scores: option id -> score in 0..1000 (integers keep replays exact across platforms).
## current: the option chosen last time; it gets `inertia` added to resist flip-flopping.
static func choose(scores: Dictionary[StringName, int], current: StringName, inertia: int) -> StringName:
	var best: StringName = &""
	var best_score: int = -1
	var ids: Array[StringName] = []
	ids.assign(scores.keys())
	ids.sort_custom(func(a: StringName, b: StringName) -> bool: return String(a) < String(b))
	for id: StringName in ids:
		var score: int = scores[id] + (inertia if id == current else 0)
		if score > best_score:
			best = id
			best_score = score
	return best
```

Each consideration is a small function of facts returning 0..1000 (for example "hunger", "distance to job",
"job pays"); combine by multiplying and rescaling, or by weights from data. Show every consideration's value in the
debug overlay, or tuning becomes guesswork. Weights are design data, not constants in code.

## Choosing between them

| Symptom | Likely fix |
| --- | --- |
| State machine has many states that differ only by target | Make the target data; keep states generic (travel, work, rest) |
| Long `if` chains to pick what to do next | Utility scoring over a short option list |
| Tasks with "try A, else B, else wait" | Behaviour tree selector |
| NPC oscillates between two choices | Inertia in utility, hysteresis in distance checks, minimum time in state |
| Different behaviour near vs far from the player | A bug unless decorative; see the simulation LOD rule |
