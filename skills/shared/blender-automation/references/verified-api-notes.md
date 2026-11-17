# bpy facts checked against Blender 5.2.3 LTS

Checked 2026-11-30 on macOS (Apple silicon), Blender 5.2.3 LTS, Python 3.13.13, run headless through a wrapper that
adds `--background --factory-startup --python-exit-code 1`. Each line was exercised by a script that printed the
result; "exists" means the operator's RNA was found but the operator was not run. Anything not listed here is
unverified: check it against the pinned version before relying on it. Other platforms were not tested.

## Process and environment

- `bpy.app.version == (5, 2, 3)`, `bpy.app.version_string == "5.2.3 LTS"`, `bpy.app.binary_path` is the binary.
- `blender --version` first line: `Blender 5.2.3 LTS`.
- Uncaught exception: exit 1 with `--python-exit-code 1`, exit 0 without it. `sys.exit(2)` exits 2.
- `sys.flags.ignore_environment == 1` by default; `--python-use-system-env` makes `PYTHONHASHSEED` take effect.
- `bpy.ops.wm.read_factory_settings(use_empty=True)` leaves 0 objects and 1 scene; the glTF exporter still works.
- `scene.unit_settings.system = "METRIC"`, `scale_length = 1.0`.

## Mesh building and shading

- `mesh.from_pydata(verts, [], faces)` + `mesh.update()`; `bpy.data.objects.new(name, mesh)` +
  `scene.collection.objects.link(obj)`.
- Primitive face order: see `determinism.md` (UV sphere not stable; cube, cylinder, cone, ico sphere, grid, torus,
  monkey stable in 3 runs).
- `bmesh` `verts.sort(key=...)` / `faces.sort(key=...)` require a numeric key.
- `polygon.use_smooth = False` gives flat shading.
- `mesh.set_sharp_from_angle(angle=radians(30))` runs and creates a `sharp_edge` attribute.
- Operators exist: `object.shade_flat`, `object.shade_smooth`, `object.shade_smooth_by_angle`,
  `object.shade_auto_smooth` (props `use_auto_smooth`, `angle`).
- `mesh.color_attributes.new("Color", "BYTE_COLOR", "CORNER")`, `color_attributes.active_color = attr`.
- Shader node `ShaderNodeVertexColor` with `layer_name` linked to Principled BSDF `Base Color`.
- Principled BSDF inputs `"Base Color"`, `"Roughness"` by name.

## Modifiers

- `modifiers.new("Decimate", "DECIMATE")`, `decimate_type = "COLLAPSE"`, `ratio = 0.5`: 80 -> 40 triangles on an ico
  sphere (subdivisions 2); 224 -> 112 on a UV sphere.
- `bpy.ops.object.modifier_apply(modifier="Decimate")` with the object active and selected.
- `export_apply=True` exports the modifier result (224 -> 112 triangles in the GLB without applying first).
- `modifiers.new("Bevel", "BEVEL")` with `width`, `segments`, `limit_method = "ANGLE"`, `angle_limit` accepted (effect
  not measured).

## Counting and validation

- Evaluated triangles: `obj.evaluated_get(depsgraph).to_mesh()`, `calc_loop_triangles()`, `len(loop_triangles)`,
  then `to_mesh_clear()`.
- World bounds from `obj.matrix_world @ Vector(corner)` for `corner in obj.bound_box`.
- Applied-transform check via `obj.scale`, `obj.rotation_euler` (after `transform_apply`).

## Empties, extras, hierarchy

- `bpy.data.objects.new("MK_spawn", None)` creates an empty; `empty_display_type = "ARROWS"`.
- Custom property `obj["marker_kind"] = "spawn"` appears as node `extras` with `export_extras=True`.
- Object parenting becomes glTF node `children`.

## glTF exporter (io_scene_gltf2 bundled with 5.2.3)

- Options listed from `bpy.ops.export_scene.gltf.get_rna_type().properties`; names used in these skills exist,
  including `export_animation_mode` (ACTIONS, ACTIVE_ACTIONS, BROADCAST, NLA_TRACKS, SCENE; default ACTIONS),
  `export_force_sampling` (default True), `export_def_bones`, `export_influence_nb` (default 4),
  `export_vertex_color` (MATERIAL, ACTIVE, NAME, NONE; default MATERIAL), `export_rest_position_armature`,
  `export_anim_slide_to_zero`, `export_optimize_animation_size`, `export_morph*`, `export_materials`
  (EXPORT, PLACEHOLDER, VIEWPORT, NONE), `export_image_format` (AUTO, JPEG, WEBP, NONE), `export_gpu_instances`.
- `export_vertex_color="MATERIAL"` and `"ACTIVE"` wrote `COLOR_0` when the material used the colour attribute;
  `"NONE"` omitted it.
- Static GLB and a skinned, animated GLB were byte-identical across separate processes when the meshes were built with
  stable element order.

## Armatures, skinning, animation

- `bpy.data.armatures.new`, `bpy.ops.object.mode_set(mode="EDIT")` in background with the armature active,
  `edit_bones.new`, `head`/`tail`/`parent`/`use_connect`/`use_deform`.
- Bone collections: `armature.collections.new("DEF")`, `collection.assign(bone)`.
- `bpy.utils.flip_name`: `LeftUpperArm -> RightUpperArm`, `upper_arm.L -> upper_arm.R`, `hand_l -> hand_r`.
- `vertex_groups.new(name=bone)`, `vg.add(indices, 1.0, "REPLACE")`; `modifiers.new("Armature", "ARMATURE").object`.
- Shape keys: `obj.shape_key_add(name="Basis")`, `shape_key_add(name="Blink", from_mix=False)`,
  `key_block.data[i].co`; exported as morph target with mesh `extras.targetNames`.
- Bone-parented object: `parent = armature`, `parent_type = "BONE"`, `parent_bone = "RightHand"`, location (0,0,0)
  puts it at the bone's tail; exported as a child node of that joint.
- Slotted actions: `Action` has `slots` and `layers`, no `fcurves` or `groups` property. Keying a pose bone after
  `animation_data.action = act` creates slot `OBRIG_humanoid` (object named RIG_humanoid); a shape-key action slot
  is `KEKey`. F-curves: `bpy_extras.anim_utils.action_get_channelbag_for_slot(action, slot).fcurves`.
- `fcurve.modifiers.new("CYCLES")`, `keyframe_point.interpolation = "LINEAR"`, `action.frame_range`,
  `action.use_fake_user`.
- NLA: `animation_data.nla_tracks.new()`, `track.strips.new(name, start, action)`; `strip.action_slot` was set
  automatically.
- Operators exist: `object.parent_set` (types include ARMATURE_AUTO, BONE), `pose.armature_apply`,
  `object.vertex_group_limit_total`, `object.vertex_group_normalize_all`, `object.vertex_group_clean`,
  `nla.action_pushdown`.
