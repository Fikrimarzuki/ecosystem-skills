# Measurement log

A measurement without its context cannot be compared or trusted. Keep one append-only log in the project docs (for
example `docs/performance/measurements.md` or a CSV next to it).

## Required fields

| Field | Example | Why |
| --- | --- | --- |
| date | 2026-11-30 | Engine, drivers and OS change over time |
| device | phone model, laptop model, CPU/GPU | Results do not transfer between devices |
| os / browser | OS version; browser name and version for web | Web performance varies by browser |
| build | game version, commit, export type (release/debug) | Debug builds are slower |
| engine | Godot version string, renderer, driver, adapter (from startup log) | Confirms Compatibility actually ran |
| profile | Lightweight / Balanced / High (project names) | Budgets are per profile |
| resolution | window size and render scale | Fill-rate depends on it |
| scenario | scenario id, seed, duration | Same scenario for before/after |
| metrics | frame time median and p95 (ms), FPS, draw calls, primitives, video memory, script ms per tick | The numbers |
| conditions | plugged in or battery, power mode, ambient warm/cool, first or later run | Thermal and power affect results |
| measured by | person or agent | Accountability |
| notes | what changed since the baseline | Links the result to a change |

Mark each entry's source: `device` (real hardware, release export), `editor` (editor play), `headless` (no rendering;
script timing only) or `simulator/emulator`.

## Example entry

```text
date: 2026-11-30  device: <model>  os: <version>  browser: n/a
build: 0.1.0 (abc1234, release)  engine: 4.7.2.stable gl_compatibility opengl3 "<adapter>"
profile: Balanced  resolution: 1280x720 @ scale 1.0  scenario: town-walk seed=7 120s
metrics: frame_ms median 9.8 p95 14.1; draw_calls median 212 max 260; prims 85k; vmem 310 MB; sim_tick_ms p95 0.9
conditions: plugged in, normal power, second run  source: device
notes: baseline before merging static prop meshes
```

The numbers above are illustrative of format only.

## A repeatable scenario

- Load a fixed save or seed, drive a scripted camera path or input sequence, run for a fixed time, then quit.
- Skip the first seconds (shader compilation, loading) or log them separately as warm-up.
- Run at least three times; report the median of runs. Note outliers instead of dropping them silently.
- Pass scenario options as user arguments: `tools/godot --path . res://perf/scenario.tscn -- --scenario=town-walk
  --seconds=120 --out=user://perf.csv` and read them with `OS.get_cmdline_user_args()`.

## In-game sampler (typed)

```gdscript
class_name PerfSampler
extends Node

var _frame_ms: PackedFloat32Array = PackedFloat32Array()
var _draw_calls: PackedInt32Array = PackedInt32Array()

func _process(delta: float) -> void:
	_frame_ms.append(delta * 1000.0)
	_draw_calls.append(int(Performance.get_monitor(Performance.RENDER_TOTAL_DRAW_CALLS_IN_FRAME)))

func percentile(values: PackedFloat32Array, p: float) -> float:
	if values.is_empty():
		return 0.0
	var sorted: PackedFloat32Array = values.duplicate()
	sorted.sort()
	var index: int = clampi(roundi(p * float(sorted.size() - 1)), 0, sorted.size() - 1)
	return sorted[index]

func summary() -> String:
	return "frame_ms median %.2f p95 %.2f" % [percentile(_frame_ms, 0.5), percentile(_frame_ms, 0.95)]
```

`delta` is the frame interval including waiting for vsync; for CPU cost also log `TIME_PROCESS`. Disable vsync and the
FPS cap when measuring headroom, and say so in the log.

Write results to `user://` (CSV or JSON) and copy them off the device; on web, print them to the console or offer a
download.

## Thermal runs (mobile)

1. Start from a cool device, charged, screen brightness fixed, battery saver off (record the state).
2. Run the scenario in a loop for the project's sustained duration.
3. Log minute 1 and the last minute separately, plus the device's thermal state if the OS exposes it.
4. Repeat on battery if players will play on battery.
5. A profile that holds the target only for the first minutes does not meet it.

## Web download size

Record per release: raw and compressed size of `index.wasm`, `index.pck` and total transfer as reported by the browser
network panel on a fresh load. The 4.7.2 engine floor measured for a trivial project: `index.wasm` 39,514,754 bytes raw,
10,054,769 gzip -9, 6,902,599 brotli q11; 38 MB total on disk. Game content adds to this. Options that may reduce size
(custom export templates with unused modules disabled, splitting content into packs loaded later) are unverified for a
given project until measured.

## Reading results

- Frame time over target but low draw calls and low script time: likely GPU fill-bound; test lower render scale.
- High draw calls: merge meshes per material, MultiMesh repeats, fewer materials, cull decoration by distance.
- High script time: profile functions; move work out of `_process`, cache lookups, batch updates per tick.
- Stutters at intervals: garbage from creating objects each frame, loading on the main thread, or shader compilation
  the first time a material is seen (warm up materials during loading).
