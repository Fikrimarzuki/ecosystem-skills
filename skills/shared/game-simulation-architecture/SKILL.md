---
name: game-simulation-architecture
description: Structure a game core so authoritative state lives outside scene nodes - typed state with stable entity ids, validated commands as the only write path, a fixed simulation tick separate from rendering, layered simulation (world state, essential gameplay, device-local decoration), read-only projections, events out of the core, pausing, determinism and headless tests. Godot 4.7 GDScript examples. Use when designing or reviewing a core loop or deciding where state lives. Not for cell loading (world-streaming), NPC decisions (npc-behaviour), money (game-economy-ledger) or save files (game-persistence).
---

# Game Simulation Architecture

Keep the truth of the game in plain, typed data that no scene node owns, change it only through validated commands on a
fixed tick, and let nodes, animation and UI read projections of it. This makes the core testable headless, savable,
replayable and ready for a host-authoritative multiplayer model. The skill is about structure; gameplay rules and
numbers come from the project.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Writing state, commands, the tick driver, projections, the event bridge | `references/core-patterns.md` |
| Headless tests, replay and determinism checks, state hashing | `references/headless-testing.md` |

## The four layers

| Layer | Holds | Written by | Saved | Runs where |
| --- | --- | --- | --- | --- |
| 1. Authoritative world state | Entities by id, owners, inventories, balances, timers, RNG state, tick | Commands and essential systems only | Yes | The authority (single player: local; multiplayer: host) |
| 2. Essential gameplay simulation | Systems that advance state each tick (production, jobs, timers, NPCs whose actions matter) | Itself, inside the tick, through the same mutation API | Its results, via layer 1 | The authority |
| 3. Device-local decorative simulation | Crowds, birds, traffic flavour, cloth, particles | Nobody outside it; it has no write path to layer 1 | No | Every device, independently, may differ |
| 4. Presentation | Nodes, meshes, animation, audio, UI | Reads projections; sends commands | No | Every device |

The classification test for any piece of data: "If this differed between two players, or after save and reload, would
gameplay be wrong?" Yes means layer 1. No means layer 3 or 4.

## Workflow

1. **Read the project's decisions first.** If the project has a decision log, rules or architecture notes, they win
   over this skill. Tick rate, time scale, what counts as "essential" and any gameplay number are project decisions;
   if one is missing, propose options and ask. Do not invent them.
2. **Inventory state.** List every piece of state the feature touches and assign it a layer with the test above. Write
   the result into the design note or PR description.
3. **Give entities stable ids.** The state allocates ids from a counter stored in the state (`next_entity_id`). Never
   use `NodePath`, node names, `get_instance_id()`, array indices or peer ids as identity. Presentation keeps its own
   `Dictionary[int, Node]` from id to node.
4. **Define commands.** One command per player or system intent (move, buy, assign worker). Each has
   `validate(state) -> StringName` (empty means valid, otherwise a stable error code) and `apply(state, events)`.
   UI, AI, network and tests all go through the same command path. Validate on submit for fast feedback and again
   when applied, because earlier commands in the same tick can change the answer.
5. **Drive a fixed tick.** Advance the core in fixed steps from an accumulator (or `_physics_process` if the project
   ties the sim to physics). The tick counter is the gameplay clock. Cap catch-up steps per frame and drop the backlog
   rather than spiral. Never advance layer 1 with a variable `delta`.
6. **Send events out.** Each tick the core appends event records (`{"type": &"entity_moved", ...}`) to an outbox. One
   bridge node turns the outbox into signals. The core never calls nodes, never `await`s, never emits into the scene.
7. **Expose projections.** Presentation and layer 3 get a read-only query object or copied view records, never the
   mutable state object or the command queue. Interpolate visuals between the previous and current tick.
8. **Decide pausing explicitly.** "Simulation paused" (stop stepping ticks) and "tree paused" (`get_tree().paused`
   with `process_mode`) are different. Menus that must keep running use `PROCESS_MODE_ALWAYS`; the tick driver uses
   `PROCESS_MODE_PAUSABLE`. In multiplayer, one player cannot pause a shared world unless the design says so.
9. **Make determinism a scoped promise.** Where results must match (replays, lockstep, money, tests), use ints,
   a seeded `RandomNumberGenerator` whose `state` is saved, sorted iteration over ids, and no wall-clock time. Outside
   that scope, floats and per-device randomness are fine.
10. **Test the core headless** before building scenes on it (see Verify).

## Rules and pitfalls

- No node, `Resource` subclass with scene references, `Callable` to a node, or `NodePath` inside layer 1.
- A layer 3 system receives a projection, never the `Simulation` or command bus; that is how "no write path" is
  enforced, not by convention.
- Autoloads may host the simulation object, but no autoload may mutate state except through commands.
- Godot physics bodies keep their own state. If gameplay outcomes depend on them, that state is outside your core and
  is hard to save, replay or sync. Prefer grid or kinematic rules in the core; use physics for feel and decoration.
- Do not store derived values unless you also store how to invalidate them; recompute from state where cheap.
- `Engine.time_scale` scales `delta`. For a fast-forward feature, run more ticks per frame instead of longer ticks.
- Offline or "while away" progress is computed from saved tick and wall-clock time explicitly, with a cap the design
  sets, never by running the tick loop for hours.
- Dictionary iteration order in Godot follows insertion order; do not let outcomes depend on it unless insertion order
  is itself saved and restored. Sort ids where order matters.
- Do not claim performance numbers for tick cost without measuring on the target devices.

## Verify

- Run the core tests headless with the project's pinned Godot binary (or its wrapper script):
  `godot --headless --path <project> --script res://tests/run_core_tests.gd`. The script `extends SceneTree` and the
  exit code comes from `quit(n)`. Run `godot --headless --path <project> --import` first on a fresh checkout so
  resources and global class names resolve.
- Replay test: the same seed plus the same command list gives the same state hash at every tick.
- Save/load round trip: hash before save equals hash after load.
- Structure checks, expected to print nothing for the core folder:
  `grep -rnE "get_node|NodePath|get_tree|\\$[A-Za-z]|await " core/`
- If the project enables `debug/gdscript/warnings/untyped_declaration=2`, the core must load with no untyped
  declarations.

## Related skills

`godot-typed-gdscript`, `world-streaming`, `npc-behaviour`, `game-economy-ledger`, `game-persistence`,
`game-multiplayer-networking`, `game-performance`. Optional background (community skills, reviewed but not approved):
`godot-gdscript`, `godot-nodes-scenes`, `godot-signals-groups`.
