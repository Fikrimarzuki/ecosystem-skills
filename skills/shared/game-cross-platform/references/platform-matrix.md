# Platform facts, storage and the platform matrix

## Storage locations for `user://`

| Platform | Location | Status |
| --- | --- | --- |
| macOS | `~/Library/Application Support/Godot/app_userdata/<project name>` | Verified (4.7.2, macOS 26.6) |
| Web | Browser IndexedDB for the page's origin; not persistent in private browsing | Per the 4.7 docs; re-test persistence per browser |
| Windows | `%APPDATA%\Godot\app_userdata\<project name>` | From docs, unverified |
| Linux | `~/.local/share/godot/app_userdata/<project name>` (XDG data home) | From docs, unverified |
| Android | App-private internal storage | From docs, unverified |
| iOS | App sandbox (app's documents area) | From docs, unverified |

- With `application/config/use_custom_user_dir` and `custom_user_dir_name`, desktop paths drop the `Godot/app_userdata`
  part. Decide this before the first release: changing it later orphans existing saves.
- Self-contained editor mode keeps editor settings beside the editor, but a running project's `user://` still goes to
  the normal location (verified on macOS).
- Web: `OS.is_userfs_persistent()` reports whether storage persists. Browsers can also evict storage under pressure;
  offer an export/import of saves if losing them would hurt. Write, then reload the page, to confirm data persisted.
- Use one storage service that owns all paths, writes atomically (write temp file, then rename) and versions its
  formats; see `game-persistence`.

## Capability checks

| Question | API | Notes |
| --- | --- | --- |
| Which renderer is running? | `RenderingServer.get_current_rendering_method()` | `gl_compatibility` expected; log it at startup |
| Which driver / GPU? | `RenderingServer.get_current_rendering_driver_name()`, `get_video_adapter_name()`, `get_video_adapter_vendor()` | macOS Compatibility reported `opengl3`, "OpenGL API 4.1 Metal" (verified) |
| Touch screen present? | `DisplayServer.is_touchscreen_available()` | Some laptops have touch; do not equate with mobile |
| Gamepads? | `Input.get_connected_joypads()` | Changes at runtime |
| Persistent storage? | `OS.is_userfs_persistent()` | Mainly web |
| Threads available? | `OS.has_feature("threads")` | Check tag name against the pinned version; web defaults to no threads |
| CPU / memory | `OS.get_processor_count()`, `OS.get_memory_info()` | Use only to choose a presentation profile, never gameplay |
| Screen | `DisplayServer.screen_get_size()`, `screen_get_scale()`, `screen_get_dpi()` | Per screen; values differ on web |

Log a one-line capability summary at startup (engine version, platform, renderer, driver, adapter, screen, locale) so
every bug report and measurement carries it.

## Renderer choice

| Option | Where it runs | Notes |
| --- | --- | --- |
| Compatibility (`gl_compatibility`) | All six targets; the only option on web (WebGL 2) | Recommended single renderer for parity. Lacks SDFGI, VoxelGI, SSIL, SSR, volumetric fog, TAA/FSR2/FXAA, decals, compute shaders; colour is LDR RGBA8 |
| Mobile (`mobile`) | Desktop and mobile, not web | Different look and shader paths; a second visual review per release |
| Forward+ (`forward_plus`) | Desktop | Most features; heaviest; not available on web |

Mixing renderers is a project decision. If made, list per-renderer visual differences in the matrix and review both.

## Platform matrix template

Keep one matrix in the project's docs and update it in the same change as any platform work. A cell is "verified"
only with a dated run on named hardware; everything else says what it is.

| Platform | Target (min OS / browser) | Export built | Launched | Scenario passed | Save/reload | Input tested | Evidence | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Web (Chrome desktop) | project decides | date, build | date | date | date | kbd/mouse | log or screenshot path | verified / unverified / blocked |
| Web (Safari iOS) | | | | | | touch | | |
| Android | | | | | | touch, gamepad | | |
| iOS | | | | | | touch | | |
| Windows | | | | | | kbd/mouse, gamepad | | |
| macOS | | | | | | kbd/mouse | | |
| Linux | | | | | | kbd/mouse | | |

Each run record states: device model, OS version (and browser version), build version and commit, renderer and driver
reported at startup, date, who ran it, and what failed. "Exported successfully" is not "works"; "ran in an emulator or
simulator" is recorded as such, not as device-verified.

Status words:

- **verified**: ran the scenario on that platform recently, with evidence.
- **unverified**: expected to work (docs, similar platform) but not run.
- **blocked**: cannot test yet (missing SDK, signing identity, hardware); say what is missing.
- **known issue**: ran and failed; link the issue.

Never upgrade a status in a report without the run record. When the engine version changes, earlier verifications
become "re-test needed".
