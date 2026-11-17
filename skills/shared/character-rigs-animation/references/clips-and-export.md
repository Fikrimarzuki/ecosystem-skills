# Clips, the animation library, glTF export and Godot import

"Verified" means run headless on Blender 5.2.3 LTS with a test rig (18 bones, 17 deforming, body plus one garment,
one shape key, two bone clips and one shape-key clip). Godot details come from the Godot docs; check them against the
pinned version.

## Clip library

Keep a project file listing every clip; generators, check scripts and the game read it. Example shape:

```json
{ "fps": "<project value>",
  "clips": [
    { "name": "idle_loop", "loop": true,  "root_motion": false },
    { "name": "walk_loop", "loop": true,  "root_motion": false },
    { "name": "sit_down",  "loop": false, "root_motion": false }
  ] }
```

- Names: lower snake case, `<verb>[_<variant>]`, suffix `_loop` for looping clips. Godot's scene importer treats
  animation names ending in `-loop` or `_loop` as looping (check the pinned docs; loop mode can also be set in the
  import options).
- One Blender action per clip, named exactly as the clip. The glTF animation name equals the action name (verified).
- Facial clips (shape-key actions) are separate actions named for the face state (`face_blink`).
- Frame rate fixed by the project (`scene.render.fps`); all clips use it.

## Authoring clips in Blender 5.x (slotted actions)

- `Action` has `slots` and `layers` and no `fcurves`/`groups` properties (verified). Old scripts using
  `action.fcurves` fail.
- Pattern (verified):

```python
arm.animation_data_create()
act = bpy.data.actions.new("walk_loop"); act.use_fake_user = True
arm.animation_data.action = act
pb = arm.pose.bones["LeftUpperLeg"]; pb.rotation_mode = "XYZ"
pb.rotation_euler = (0.5, 0, 0); pb.keyframe_insert("rotation_euler", frame=1)   # creates slot "OB<object name>"
slot = arm.animation_data.action_slot
from bpy_extras import anim_utils
for fc in anim_utils.action_get_channelbag_for_slot(act, slot).fcurves:
    for kp in fc.keyframe_points: kp.interpolation = "LINEAR"
```

- `use_fake_user = True` keeps an unassigned action when a `.blend` is saved; a generator that exports in the same
  process does not need it, but it costs nothing.
- Pushing actions to NLA tracks (`animation_data.nla_tracks.new()`, `track.strips.new(name, start, action)`; the strip
  slot was set automatically) is needed only for the NLA-based export modes.
- Clear the active action (`animation_data.action = None`) and reset pose bones before exporting the mesh, so the
  default pose is the rest pose.

### Looping and in-place locomotion

- Loop clips: the last keyed frame equals the first pose; with 30 fps, frames 1-31 exported as 0.0-1.0 s with 31
  samples (verified with `export_anim_slide_to_zero=True` and forced sampling). Check in Godot for a hitch at the wrap
  and adjust the clip range if the duplicated end frame shows.
- In place: no horizontal translation of Root or Hips; vertical hip bob is fine. Movement speed belongs to the game,
  with foot-slide tuned against it.
- Root motion, if the project chooses it: keep a deforming `Root` bone carrying the travel, and in Godot set the
  AnimationTree's root motion track to that bone (check the pinned docs).

## Export settings

Verified option names and behaviour (5.2.3):

```python
bpy.ops.export_scene.gltf(
    filepath=out, export_format="GLB", export_yup=True, export_apply=False,
    export_animations=True, export_animation_mode="ACTIONS",
    export_force_sampling=True, export_frame_step=1, export_anim_slide_to_zero=True,
    export_optimize_animation_size=False, export_bake_animation=False,
    export_def_bones=True, export_skins=True, export_influence_nb=4, export_all_influences=False,
    export_rest_position_armature=True, export_reset_pose_bones=True, export_leaf_bone=False,
    export_morph=True, export_morph_normal=False, export_morph_animation=True,
    export_extras=False,
)
```

| `export_animation_mode` | Result in the test |
| --- | --- |
| `ACTIONS` (default) | One glTF animation per action that has a slot for the exported object, named after the action, including the shape-key action; with or without NLA tracks or fake user |
| `NLA_TRACKS` | One animation per NLA track, named after the track; the shape-key action that was only active (not on a track) was not exported |
| `ACTIVE_ACTIONS` | Only active actions, merged into one animation named by `export_nla_strips_merged_animation_name` (default `Animation`) |
| `BROADCAST`, `SCENE` | Exist; not tested |

- `export_force_sampling=True` (default) bakes every frame for every exported joint: the test clips had 51 channels
  (17 joints x translation, rotation, scale) with `export_optimize_animation_size=False`. Sampling is also how
  constraint- or driver-based motion becomes plain keys (from the exporter's documentation; not tested here).
- `export_def_bones=True` dropped the non-deforming `Root` from the joints.
- `export_apply=False` here: applying modifiers to skinned meshes would apply the Armature modifier. Apply other
  modifiers in the generator before skinning instead.
- More influences than `export_influence_nb`: the exporter keeps the highest weights, normalises them, and logs
  `WARNING: There are more than 4 joint vertex influences` (verified). Fail the check on that line.
- The skinned, animated test GLB was byte-identical across two processes.

## Reading the GLB back (check script)

```python
j, _ = glb_json(path)                    # JSON chunk, see blender-automation determinism reference
names = [n["name"] for n in j["nodes"]]
joints = [j["nodes"][i]["name"] for i in j["skins"][0]["joints"]]
clips = [a["name"] for a in j.get("animations", [])]
morphs = {m["name"]: (m.get("extras") or {}).get("targetNames", []) for m in j["meshes"]}
```

Assert: one skin per character, `joints` equal to the deform bones in the skeleton table, `clips` equal to the
library entries meant for this file, morph names as expected, socket nodes present and parented to the right joint
(build a child-to-parent map from `nodes[*].children`).

## Godot import (check against the pinned version)

- The armature becomes a `Skeleton3D`, each skinned mesh a `MeshInstance3D` using it, and clips go into an
  `AnimationPlayer` in the imported scene.
- Animation-only files: Godot can import a glTF as an animation library instead of a scene (import type option);
  useful for keeping clips in separate files from the character meshes. Names must stay unique across libraries.
- Retargeting: in the advanced import settings select the `Skeleton3D`, assign a `BoneMap` with the
  `SkeletonProfileHumanoid` profile; with profile-style bone names it maps automatically. Options exist to fix rest
  differences and to remove tracks for unmapped bones. Use the same profile for characters and clip files.
- Use `AnimationTree` with a state machine or blend spaces for locomotion; keep clip names from the library as the
  only interface between game code and animation.
- Loop mode, root motion and per-clip settings set in import options live in the `.import` file; commit it.
- Test in a review scene: every clip on every body type and outfit, at gameplay camera distance, in the Compatibility
  renderer. Watch for clothing poke-through, foot slide, popping at loop wrap and wrong attachment orientation.
