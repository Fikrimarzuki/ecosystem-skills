# Input abstraction

Gameplay asks "did the player confirm, move, select this cell?", never "was the E key pressed?". Three device families
feed the same actions: keyboard and mouse, touch, and gamepad.

## Layers

| Layer | Owns | Example |
| --- | --- | --- |
| `InputMap` actions | Discrete and axis inputs from keys and gamepad | `move_left`, `confirm`, `cancel`, `open_menu`, `camera_zoom_in` |
| Pointer layer | Mouse and touch positions, taps, drags, pinches, mapped to world intents | tap cell, drag camera, pinch zoom |
| Intent / command | What gameplay receives | `SelectCell(cell)`, `PanCamera(delta)`, `Confirm()` |
| Prompt layer | Which glyphs and hints to show | "Tap" vs "Click" vs gamepad button icon |

Gameplay consumes intents only. A replay or test can feed intents without any device.

## Actions

- Define actions in Project Settings > Input Map with keyboard and gamepad bindings for each. Name them by meaning
  (`interact`), not by key (`press_e`).
- Read actions with `Input.is_action_just_pressed(&"interact")` or in `_unhandled_input` with
  `event.is_action_pressed(&"interact")`. Use `Input.get_vector(&"move_left", &"move_right", &"move_up", &"move_down")`
  for movement with a dead zone set on the actions.
- Let UI `Control` nodes consume input first; gameplay uses `_unhandled_input` so clicks on buttons do not also hit
  the world.
- Rebinding (if the project offers it) saves to `user://` and reapplies on start through the same storage service.

## Touch

- Project setting `input_devices/pointing/emulate_mouse_from_touch` (on by default) lets mouse-only UI work with taps;
  `emulate_touch_from_mouse` helps test touch code on desktop. Neither replaces testing on a real touch device.
- Handle `InputEventScreenTouch` and `InputEventScreenDrag` in the pointer layer. Track touches by `index` for
  multi-touch (two-finger pan, pinch). Distinguish tap from drag with a movement threshold in device-independent units
  (scale by `DisplayServer.screen_get_scale()` or the viewport's stretch factor).
- Touch targets: big enough for a finger at the smallest supported screen; the exact minimum is a project UI decision.
- No hover on touch: anything shown on hover needs a tap or long-press path. Long-press timing is a project decision.
- On-screen controls (virtual stick, action buttons) emit the same actions as keys:
  `Input.action_press(&"interact")` / `Input.action_release(&"interact")`, or call the intent directly.

## Gamepad

- `Input.get_connected_joypads()` and the `joy_connection_changed` signal tell you what is present. Do not require a
  gamepad unless the project says so.
- UI must be fully navigable with focus (`focus_neighbor_*`, `grab_focus()` on the first control of each screen).
- Gamepad support on web depends on the browser's Gamepad API; mark it unverified until tested per browser.

## Prompts for the last-used device

```gdscript
class_name InputPrompts
extends Node

enum Device { KEYBOARD_MOUSE, TOUCH, GAMEPAD }

signal device_changed(device: Device)

var current: Device = Device.KEYBOARD_MOUSE

func _input(event: InputEvent) -> void:
	var next: Device = current
	if event is InputEventScreenTouch or event is InputEventScreenDrag:
		next = Device.TOUCH
	elif event is InputEventJoypadButton or event is InputEventJoypadMotion:
		next = Device.GAMEPAD
	elif event is InputEventKey or event is InputEventMouseButton:
		next = Device.KEYBOARD_MOUSE
	if next != current:
		current = next
		device_changed.emit(current)
```

Ignore small joypad motion (drift) before switching; with `emulate_mouse_from_touch` on, a tap also produces mouse
events, so let touch win for a short period after a touch event.

## Landscape-first mobile

- Set `display/window/handheld/orientation` to a landscape value (sensor landscape if both landscape directions are
  allowed). Portrait support is a separate design decision.
- Stretch: `display/window/stretch/mode="canvas_items"` with `aspect="expand"` keeps UI crisp and fills wide phones;
  anchor HUD elements to edges, not fixed positions.
- Safe areas: notches and rounded corners. Read `DisplayServer.get_display_safe_area()` and inset HUD containers;
  test on a device with a notch or in the platform simulator, and say which.
- Design the smallest supported landscape resolution first (the project defines it), then check large tablets and
  ultrawide desktop.

## Text input

- `LineEdit` and `TextEdit` show the virtual keyboard on mobile and web automatically; check it does not cover the
  field. `DisplayServer.virtual_keyboard_get_height()` helps lift the layout (check behaviour per platform).
- Mobile web keyboards and IME input are a common failure point; test them on a real phone browser.

## Accessibility

- Every action reachable from at least two device families where the platform has them.
- Avoid timing-critical multi-finger gestures for essential actions.
- Respect any project settings for reduced motion, text size and hold-vs-toggle.
