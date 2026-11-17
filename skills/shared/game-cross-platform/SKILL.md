---
name: game-cross-platform
description: Keep one Godot 4.7 codebase running on web, Android, iOS, Windows, macOS and Linux - feature tags (OS.has_feature), input abstraction for keyboard/mouse, touch and gamepad with landscape-first mobile, user:// storage per platform (web IndexedDB), Compatibility renderer for parity, capability checks, multiplayer compatibility groups, and an honest verified-vs-unverified platform matrix. Use when adding platform-specific code, input, storage or a new target. Not for building/signing exports (game-export-release) or frame budgets (game-performance).
---

# Game Cross-Platform

One codebase, one simulation, many targets. Platform differences are isolated behind small typed seams (input
actions, storage paths, capability checks, presentation settings) so gameplay code never branches on the platform.
Every claim that a platform works is backed by a dated test on a named device, or it is labelled unverified.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Input actions, touch controls, gamepad, orientation, safe areas | `references/input-abstraction.md` |
| Storage paths, platform facts, the platform matrix template | `references/platform-matrix.md` |

## Workflow

1. **Read the project's platform decisions** (decision log, platform matrix, target list). Never add or drop a target,
   or promise cross-play between platforms, without a recorded decision; ask the owner.
2. **Keep the simulation platform-free.** Game rules, economy and saves behave identically everywhere. Platform code may
   change presentation (UI scale, controls, graphics profile), never outcomes. See `game-simulation-architecture`.
3. **Branch on capabilities, not platform names**, through one typed `PlatformInfo` helper:

   ```gdscript
   class_name PlatformInfo
   extends RefCounted

   static func is_web() -> bool:
   	return OS.has_feature("web")

   static func is_mobile() -> bool:
   	return OS.has_feature("mobile")        # android, ios; also check web_android / web_ios for mobile browsers

   static func has_touch() -> bool:
   	return DisplayServer.is_touchscreen_available()

   static func storage_is_persistent() -> bool:
   	return OS.is_userfs_persistent()       # false e.g. in private browsing on web
   ```

   Standard feature tags include `web`, `android`, `ios`, `windows`, `macos`, `linux`, `mobile`, `pc`, `debug`,
   `release`, `editor`, `template`; web builds add `web_android`, `web_ios`, `web_macos`, `web_windows`,
   `web_linuxbsd`. Check the list against the pinned version's "Feature tags" docs. Custom tags (set per export
   preset) are fine for build flavours, not for gameplay.
4. **Use project-setting overrides** for per-platform defaults instead of code, e.g.
   `rendering/renderer/rendering_method.mobile="gl_compatibility"` or `display/window/stretch/scale.mobile=...`.
5. **Abstract input** into named `InputMap` actions plus a pointer/touch layer. Gameplay reads actions, never raw keys
   or touch events. Mobile is landscape-first. See `references/input-abstraction.md`.
6. **Store everything under `user://`** through one storage service; `res://` is read-only in exports. Treat web
   storage as possibly non-persistent and tell the player when it is. See `references/platform-matrix.md`.
7. **Use the Compatibility renderer everywhere** for visual parity: web only supports Compatibility (WebGL 2; WebGPU is
   not supported), and one renderer means one set of shaders and one look to review. Using Forward+ or Mobile on some
   targets is a project decision with a parity cost.
8. **Handle lifecycle events.** Web pauses the tab when hidden; mobile apps are suspended. Listen for
   `NOTIFICATION_APPLICATION_FOCUS_OUT`, `NOTIFICATION_APPLICATION_PAUSED` / `RESUMED` and `NOTIFICATION_WM_CLOSE_REQUEST`,
   save at those points, and make the simulation handle a wall-clock gap deliberately (as the project's rules say), not
   by accident.
9. **Update the platform matrix** with what you actually tested, then verify.

## Platform facts to design around

- Web: Compatibility renderer only; `user://` is IndexedDB and not persistent in private browsing; threads are off by
  default (enabling them needs COOP/COEP headers, see `game-export-release`); audio uses sample playback, so audio
  effects are unavailable and positional audio can be unreliable; the tab pauses when hidden. The engine alone is a
  large download (see `game-performance`).
- Web networking: browsers cannot open raw UDP sockets, so ENet is not available; WebSocket or WebRTC peers are the
  options there (check against the pinned version). This drives the multiplayer design.
- macOS: `user://` is `~/Library/Application Support/Godot/app_userdata/<project name>` (verified), unless the project
  sets a custom user directory.
- Mobile and other desktop paths, GPU features and input behaviour: from the docs only until tested; mark unverified.

## Multiplayer compatibility groups (generic)

Players can only share a session when their builds agree on everything that affects outcomes. Define a
**compatibility group** as the tuple the server or host checks on join:

- protocol version and content/data version (hash of rule data);
- simulation version (any change to rules, tick or formulas bumps it);
- capability class where it matters: transport available (web needs WebSocket/WebRTC), and any feature some platforms
  lack.

Clients in different groups are refused with a clear message (update required, or not available on this platform).
Which platforms share a group, and whether cross-play is offered at all, is a project decision; never assume it.
Networking design belongs in `game-multiplayer-networking`.

## Rules and pitfalls

- No `if OS.get_name() == "..."` in gameplay code. All platform branches live in the platform, input, storage and
  presentation seams, and each has a test or a matrix row.
- Never let a graphics or platform setting change simulation results, timers, prices, spawn counts or AI decisions.
- Never write into `res://` at runtime; never hard-code absolute paths. Use `user://` and `ProjectSettings.globalize_path`
  only for display or logging.
- Do not rely on hover, right-click or keyboard shortcuts as the only way to do something: touch has none of them.
- Do not assume a physical keyboard on mobile or a gamepad anywhere; show prompts for the device last used.
- Text input on mobile and web opens a virtual keyboard that can cover the UI; keep text fields in the upper half or
  move the layout.
- File names: `user://` and exported `res://` paths are case-sensitive on some platforms; keep files lower-case
  snake_case and reference them exactly.

## Verify

- Headless tests pass for the simulation with no platform-specific branches (grep gameplay folders for `OS.get_name`,
  `has_feature`).
- Each target you changed: export, launch, play a short scripted scenario, save, quit, relaunch, confirm the save
  loaded. Record device, OS (and browser), build version, date and result in the matrix.
- Web: reload the page and confirm data persisted; test once in a private window and confirm the warning shows.
- Touch: complete the scenario with touch only; gamepad: with gamepad only (if supported).
- Anything not run on real hardware stays "unverified" in the matrix and in your report.

## Related skills

- `godot-typed-gdscript`, `game-export-release`, `game-performance`, `game-persistence`,
  `game-multiplayer-networking`, `game-simulation-architecture`, `game-localization`.
- Community `godot-ui-control` and `godot-export`: optional background only, not vetted for this repository.
