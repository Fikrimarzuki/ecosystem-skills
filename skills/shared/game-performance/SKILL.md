---
name: game-performance
description: Plan, measure and improve Godot 4.7 game performance - graphics profiles (e.g. Lightweight/Balanced/High) that never change gameplay, provisional budgets for draw calls, triangles, texture memory and script time, Performance monitors and the profiler, dated measurement logs per device and build, Compatibility renderer limits, web download size, mobile thermal caveats and presentation-only adaptive quality. Use when setting budgets, adding quality settings, profiling or optimising. Not for export steps (game-export-release) or art style (stylized-game-art).
---

# Game Performance

Performance work starts with a measurement on a named device and ends with another one. Budgets are provisional until
measured on the project's reference devices, and every optimisation, including automatic ones, changes only how the
game looks, never what happens in it. Targets Godot 4.7 with the Compatibility renderer.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Recording measurements, the log format, a monitor overlay, thermal runs | `references/measurement-log.md` |
| What the Compatibility renderer lacks, cheap alternatives, draw-call reduction, web size | `references/compatibility-renderer.md` |

## Workflow

1. **Read the project's targets.** Reference devices, frame-rate target, budgets and graphics profiles are project
   decisions. If they do not exist, propose them to the owner labelled "provisional, unmeasured"; never present an
   invented number as a requirement.
2. **Measure before changing anything.** Use a repeatable scenario (fixed seed, fixed camera path or scripted input,
   fixed duration) on a real device with a release-like export. Log it (`references/measurement-log.md`).
3. **Find the bottleneck**: CPU script time (`TIME_PROCESS`, `TIME_PHYSICS_PROCESS`, profiler), draw calls and
   primitives, GPU fill rate (lower the render scale; if frame time drops, it is fill-bound), memory, or loading.
4. **Change one thing**, re-run the same scenario on the same device and build type, log the result next to the
   baseline.
5. **Put the change in the right place**: a global optimisation (fewer materials, merged meshes, MultiMesh, cheaper
   script) or a graphics-profile setting. Never a gameplay change.
6. **Report** with the before/after log lines. Headless or editor numbers are labelled as such.

## Graphics profiles

Offer a small set of named profiles (for example Lightweight, Balanced, High; names and contents are the project's
decision). Profiles may change only presentation:

| May change | Must never change |
| --- | --- |
| Render scale (`scaling_3d_scale`), MSAA, shadow size and distance, light count | Simulation tick rate, physics step, RNG use |
| Decorative density: grass, props, particles, ambient crowd *visuals* | Number of simulated agents, prices, timers, spawn rules |
| LOD bias (`mesh_lod_threshold`), visibility ranges for decoration | What a player can see that affects decisions (if hiding it changes play, it is gameplay) |
| Post effects available in Compatibility, texture quality, max FPS, vsync | Collision, navigation, line-of-sight rules, save data |

- Decoration hidden at Lightweight is still simulated if it is simulated at High; hide the view, keep the state.
- A test proves it: run the same seeded scenario under each profile headless and compare the simulation state hash.
- Store the chosen profile in settings (`user://`), apply it at startup, and let players override the default.
- Default profile per platform comes from the project's decisions plus measurements, not from guesses.

## Budgets

Budget categories to define per profile and reference device: frame time (CPU and GPU), draw calls per frame,
rendered primitives, visible objects, texture and video memory, script time per frame and per simulation tick, load
time, and web download size. Record each as:

```text
budget: draw_calls  profile: Balanced  device: <reference device>  target: <number>  status: provisional (unmeasured)
```

A budget changes from provisional to measured only after a logged run on that device. Art budgets (triangles,
materials, texture sizes per asset) are derived from these and kept with the art bible (`stylized-game-art`).

## Godot measurement tools

```gdscript
var fps: float = Performance.get_monitor(Performance.TIME_FPS)
var process_ms: float = Performance.get_monitor(Performance.TIME_PROCESS) * 1000.0
var draw_calls: int = int(Performance.get_monitor(Performance.RENDER_TOTAL_DRAW_CALLS_IN_FRAME))
var primitives: int = int(Performance.get_monitor(Performance.RENDER_TOTAL_PRIMITIVES_IN_FRAME))
var video_mem_mb: float = Performance.get_monitor(Performance.RENDER_VIDEO_MEM_USED) / 1048576.0
var nodes: int = int(Performance.get_monitor(Performance.OBJECT_NODE_COUNT))
```

- Custom monitors: `Performance.add_custom_monitor(&"sim/tick_ms", callable)` shows game metrics in the editor's
  Monitors tab.
- Time a simulation tick with `Time.get_ticks_usec()` before and after; log the median and the 95th percentile, not
  only the average.
- The editor debugger's Profiler and Visual Profiler work on a device through remote debugging (one-click deploy or
  `--remote-debug`); debug builds are slower, so confirm final numbers on a release export with the in-game overlay.
- Headless runs cannot render (verified): render monitors there are meaningless. Use headless only for simulation and
  script timing.

## Platform caveats

- **Web**: the trivial 4.7.2 engine `index.wasm` was 39,514,754 bytes, 10,054,769 gzip -9, 6,902,599 brotli q11, and
  the whole no-threads export was 38 MB on disk (measured). That is the floor before any game content, not a budget.
  Track total compressed transfer per release. Threads are off by default, so heavy script work competes with
  rendering on one thread.
- **Mobile thermal**: phones throttle after minutes of load. Short runs are optimistic; measure sustained sessions
  (for example 15 to 20 minutes, project's choice) and log the first and last minute separately. Battery saver and
  device temperature change results; record them.
- **Compatibility renderer**: no SDFGI, VoxelGI, SSIL, SSR, volumetric fog, TAA/FSR2/FXAA, decals or compute shaders;
  colour is LDR RGBA8. Plan the look around that (`references/compatibility-renderer.md`).

## Emergency adaptive quality

Automatic adjustment is allowed only as a safety net and only for presentation:

- Trigger on sustained frame time over target (for example a rolling window of several seconds), not single spikes.
- Step down one presentation setting at a time (render scale first, then shadows, then decoration density), with
  hysteresis so it does not oscillate, and log every change with its trigger.
- Never touch simulation rate, agent counts, AI, physics or anything that a test of gameplay determinism covers.
- Tell the player (or at least the settings screen) that quality was reduced; let them turn it off.

## Rules and pitfalls

- No performance claim without a log line: device, OS/browser, build version and commit, renderer/driver, profile,
  scenario, date.
- Do not optimise from editor-play numbers; the editor adds overhead.
- Do not compare runs across different builds, profiles or scenarios as if they were the same test.
- Prefer fewer draw calls over fewer triangles on web and mobile with Compatibility: merge static meshes per material,
  use MultiMesh for repeats, share materials, atlas textures.
- Freeing and creating nodes every frame, `get_node` in loops and string-keyed lookups in hot paths are common script
  costs; cache typed references.
- Visibility and LOD settings must be tested for popping at the profile's camera distances.

## Verify

- Baseline and after-change log entries exist for the same scenario, device and build type.
- Simulation state hash is identical across all graphics profiles for the seeded scenario.
- Budgets in the docs say provisional or measured, with the measuring log reference.
- Web: compressed transfer size recorded for the release.

## Related skills

- `game-simulation-architecture` (determinism, tick), `game-cross-platform` (devices, renderer), `game-export-release`
  (release builds, web serving), `world-streaming` (loading and memory), `low-poly-3d-art` and `stylized-game-art`
  (asset budgets), `procedural-3d-assets`, `godot-typed-gdscript`.
