---
name: world-streaming
description: Stream a large Godot 4.7 world in regions or cells - distance bands for loading and for simulation level of detail, hysteresis, per-frame budgets, background loading with ResourceLoader.load_threaded_request plus a no-threads path for default web exports, persistent entities vs streamed scenery, abstract off-screen simulation and tests. Use when a world is too big to keep loaded, cell loads hitch, or you must decide what runs far from the player. Not for core state design (game-simulation-architecture), NPC decisions (npc-behaviour) or general profiling (game-performance).
---

# World Streaming

Streaming changes what is loaded and drawn, never what is true. Authoritative state stays complete in memory (it is
small data); scenery scenes and entity nodes come and go by distance, within a per-frame budget, without hitches and
without assuming threads exist. Cell size, band distances and budgets are project decisions made from measurements.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Cell grid, bands, hysteresis, the load queue, threaded and no-threads loading code | `references/streaming-loader.md` |
| Simulation level of detail, persistent entities, catch-up when a cell loads, tests | `references/simulation-lod.md` |

## Vocabulary

- **Cell:** a fixed-size square (or region) of the world keyed by `Vector2i`. One scenery scene per cell, or a few
  per cell for heavy content.
- **Scenery:** static meshes, props, colliders, navigation regions and decorative spawn points belonging to a cell.
  Streamed. Not saved (it is rebuilt from the project files).
- **Persistent entity:** anything with an id in authoritative state (vehicles, buildings that change, NPCs whose
  actions matter). Never lives inside a cell scene. Presentation spawns its node when its cell is in a visible band
  and frees the node when it leaves; the record stays.
- **Band:** a distance range that decides a cell's or entity's treatment. Separate band sets for loading (what is
  in memory and drawn) and for simulation detail (how finely something is simulated).
- **Hysteresis:** load at distance `r`, unload only beyond `r + margin`, so standing on a boundary does not thrash.

## Workflow

1. **Read the project's decisions** (world size, target devices, budgets). Do not invent cell sizes, radii or budgets;
   propose them with the measurements that justify them.
2. **Separate scenery from entities.** Audit the content: anything that can change during play and must survive is a
   persistent entity in state, not a node baked into a cell scene. Cell scenes contain only what can be rebuilt.
3. **Choose the grid.** Cell key = `floor(position / cell_size)` on the ground plane. Name cell scenes by key
   (`cell_<x>_<y>.tscn`). Keep cells roughly even in content; split dense areas into extra sub-scenes rather than
   making every cell big.
4. **Define load bands with hysteresis.** At least: loaded and drawn (with Godot visibility ranges or LOD meshes
   inside), and unloaded. Optional far band with impostors or merged low-detail meshes.
5. **Define simulation bands separately** (full, reduced, abstract). Rule: these bands change the fidelity of
   presentation and decoration, never authoritative outcomes. See `references/simulation-lod.md`.
6. **Build the loader** with a request queue sorted nearest-first, a cap on in-flight requests, a per-frame budget for
   instantiation and `add_child`, and discard of results that are no longer wanted.
7. **Plan for no threads.** The default web export has `variant/thread_support` off. Treat background loading as an
   optimisation: the design must still work if each request loads on the main thread. Keep each cell's load small,
   prefetch a ring ahead of the player, and use a loading screen for teleports and fast travel.
8. **Handle the camera and the player separately.** The focus point for streaming may lead the player in the direction
   of travel. Multiplayer: each device streams around its own player; the authority never streams out state.
9. **Instrument it.** Count loads, unloads, discarded results and the slowest frame per load. Show them in a debug
   overlay and log them in soak tests.

## Rules and pitfalls

- `PackedScene.instantiate()` and `add_child()` run on the main thread and are often the real hitch, not the disk read.
  Measure both. Split heavy cells, or add their children over several frames.
- There is no cancel call for `load_threaded_request` in the API this skill knows of (check the pinned docs). Track
  requests yourself; when a result arrives for a cell no longer wanted, call `load_threaded_get` once (so the request is
  consumed) and drop it.
- Call `load_threaded_get` once per request; poll with `load_threaded_get_status` until loaded or failed.
- What `load_threaded_request` does in a no-threads build (synchronous load, or work spread over polling) is unverified
  for 4.7: measure it in a real web export before relying on either behaviour.
- Free a cell with `queue_free()` on its root; everything in it (colliders, navigation regions, audio) goes with it.
  Entities must not hold references to nodes inside cells.
- Physics and navigation stop existing in unloaded cells. Entities there must use abstract rules, never wait for a
  collider that is not loaded.
- Standard Godot builds use 32-bit floats for positions; precision degrades far from the origin. For very large worlds
  either keep play near the origin or re-centre (shift the world origin) under the project's decision; double-precision
  builds need a custom engine build.
- Godot's visibility ranges (`visibility_range_begin/end` on `GeometryInstance3D`) and mesh LOD reduce draw cost inside
  loaded cells. They do not reduce memory; streaming does.
- Do not keep a reference to every loaded `PackedScene` forever; the resource cache holds it while referenced.

## Verify

- Pure-function tests (headless): band selection with hysteresis, cell key from position (negative coordinates
  included), nearest-first ordering. Run with `godot --headless --path <project> --script res://tests/<file>.gd`.
- Loader test with a fake loader object (no real scenes): requests, discards and budget caps behave as specified.
- Soak walk: a scripted path across many cells and back; assert loaded-cell count stays bounded and no cell is loaded
  twice without an unload between. Headless is fine for counts.
- Hitch measurement needs a real window (`--rendering-method gl_compatibility` or the project's renderer) on the
  target devices, plus one web export with threads off. Report the worst frame time per cell load, with device and
  build. Never quote timings from headless runs.

## Related skills

`game-simulation-architecture`, `npc-behaviour`, `game-performance`, `game-cross-platform`, `game-export-release`,
`godot-typed-gdscript`, `low-poly-3d-art`. Optional background (community, not approved): `godot-nodes-scenes`,
`godot-export`.
