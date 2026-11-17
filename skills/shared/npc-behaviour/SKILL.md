---
name: npc-behaviour
description: Rule-based NPC behaviour for Godot 4.7 games with no generative AI at runtime - schedules, state machines, behaviour trees, utility scoring, navigation with NavigationServer3D and AStar3D road and pedestrian graphs, functional vs decorative crowd NPCs, NPC simulation level of detail, dialogue tables keyed for localisation, debug overlays. Use when designing, implementing, reviewing or debugging NPC routines, movement, crowds or dialogue. Not for core state layout (game-simulation-architecture), cell loading (world-streaming) or translation workflow (game-localization).
---

# NPC Behaviour

Make NPCs believable with deterministic rules and data, not runtime text or behaviour generation. Every decision must
be explainable from state and data, reproducible in a test, and cheap enough to scale with level of detail. What NPCs
do, when, and what they say are design decisions; this skill covers how to build and debug them.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Schedules, state machines, behaviour trees, utility scoring (code) | `references/decision-models.md` |
| Navigation meshes, road and pedestrian graphs, crowds, NPC level of detail | `references/navigation-and-crowds.md` |
| Dialogue tables, conditions, localisation keys, barks | `references/dialogue-tables.md` |

## Two kinds of NPC

| | Functional NPC | Decorative NPC |
| --- | --- | --- |
| Effect on gameplay | Changes authoritative state (works a job, sells, delivers, owns) | None |
| Identity | Stable id in world state, saved | None, or a pool slot; not saved |
| Decisions | Run in the essential simulation on the tick, through commands | Run locally per device, any rate |
| Determinism | Required (seeded RNG from state, sorted iteration) | Not required |
| Exists when far away | Yes, as an abstract record | No |
| Multiplayer | Decided on the authority, results replicated | Each device spawns its own |

Never let a decorative NPC trigger a command, and never let a functional NPC's outcome depend on whether a player is
watching (see `world-streaming`, simulation LOD).

## Workflow

1. **Read the project's design and decision log.** Roles, schedules, opening hours, dialogue content and any numbers
   come from there. If missing, list what is needed and ask; do not invent them.
2. **Classify each NPC type** as functional or decorative with the table above.
3. **Pick the simplest decision model that fits:**
   - Schedule table plus a small state machine: most townsfolk and workers.
   - Behaviour tree: multi-step tasks with fallbacks (fetch, carry, wait, retry).
   - Utility scoring: choosing among several competing needs or jobs. Keep the considerations few and visible.
   Mixing is normal: a schedule picks the activity, a state machine runs it, utility picks between jobs.
4. **Make time explicit.** Decisions read in-game time derived from the simulation tick, never wall-clock time.
5. **Choose movement per tier:** navigation agent on a navmesh near the camera, path following on a graph in the
   middle band, schedule-derived position with no node far away.
6. **Stagger updates.** Decide every N ticks per NPC with an offset from its id (`(tick + id) % N == 0`), not all on
   the same tick. N per tier is a measured value.
7. **Write dialogue as data** keyed for localisation, selected by conditions on state. No string concatenation of
   sentences in code.
8. **Build the debug view early:** label per NPC with id, state, current goal, utility scores, path; a toggle to draw
   paths and graph edges; a log filtered by NPC id.
9. **Test headless**: schedule resolution at given times, state machine transitions, utility choice for fixed inputs,
   graph paths between known nodes.

## Rules and pitfalls

- No generative AI, network calls or randomly generated text at runtime. Randomness is allowed only from a seeded
  RNG (authoritative for functional NPCs, local for decorative ones).
- A functional NPC must always be able to answer "where am I and what am I doing at tick T?" without having been
  simulated in detail. That is what makes streaming and catch-up work.
- State machines: one current state, explicit transitions, entry and exit actions. Avoid boolean soup
  (`is_walking and not is_sitting and ...`).
- Behaviour trees: keep node state per NPC, not in shared tree resources; a tree instance shared between NPCs must be
  stateless.
- Utility scoring: normalise each consideration to 0..1, multiply or weight explicitly, break ties by id for
  determinism, and add hysteresis (a bonus for the current choice) so NPCs do not flip every tick.
- Navigation queries can return empty paths in the first frames after a navigation map changes, before the server has
  synchronised it; handle empty paths and retry after the map has updated (`NavigationServer3D.map_changed`).
- Avoidance (`NavigationAgent3D.avoidance_enabled`) costs per agent; use it only in the full tier and measure.
- Reachability: validate at authoring time that every schedule location is reachable on the graph from every other one
  used by the same NPC type. Do it in a test, not by playing.
- Localisation: dialogue keys are stable ids; never reuse a key for a different meaning; plurals use `tr_n`, names and
  numbers go through placeholders.

## Verify

- `godot --headless --path <project> --script res://tests/<npc_tests>.gd` with the project's pinned binary; exit code
  from `quit(n)`.
- Data checks (in a test): every schedule entry references an existing location id and activity; every dialogue row has
  a key present in the translation source; every condition names a known fact; no duplicate keys.
- Determinism: two runs of the functional NPC simulation with the same seed give the same state hash.
- Visual behaviour (crowds, animation, avoidance) needs a real window and a person watching; record a short capture
  and say what was observed. Do not claim crowd sizes or frame rates without measuring on target devices.

## Related skills

`game-simulation-architecture`, `world-streaming`, `game-localization`, `game-performance`, `character-rigs-animation`,
`godot-typed-gdscript`. Optional background (community, not approved): `godot-animation`, `godot-nodes-scenes`,
`godot-signals-groups`.
