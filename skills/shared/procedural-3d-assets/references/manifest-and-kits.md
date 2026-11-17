# Manifests, kits, origins, naming, collision, markers, LODs

All numbers and prefixes below are placeholders to show the shape. Use the project's own values; if a value is not
recorded, ask the owner.

## Manifest

One file (JSON or TOML) lists every generated asset. Example shape:

```json
{
  "schema": 1,
  "blender": "5.2.3",
  "assets": [
    {
      "id": "kit_wall_straight_a",
      "category": "kit_wall",
      "generator": "gen/kit_walls.py",
      "generator_version": 3,
      "seed": 11,
      "params": { "length_modules": 1, "height_modules": 1, "style": "plaster" },
      "output": "assets/generated/kit/kit_wall_straight_a.glb"
    }
  ]
}
```

- `id` is stable and unique; it becomes the file name and the root object name.
- `generator_version` changes whenever the generator's output for the same params changes on purpose. The report
  records it, so a hash change without a version bump is a bug.
- `params` hold only values the generator reads. Validate them (types, ranges) before building; reject unknown keys.
- The generator takes `--manifest` and `--id` (or `--all`) and the output root from arguments, so CI can redirect it.
- Keep budgets out of the manifest unless the project says so; reference the category and let the validator read
  category targets from the project's art or asset rules.

## Generator structure

```
gen/
  common/        materials.py (palette lookup), export.py (one export function), validate.py, names.py
  kit_walls.py   build(params, rng) -> list of objects
  props_crates.py
```

- `build()` returns the objects it created; a shared `main()` resets the scene, calls `build`, validates, exports,
  writes the report. Generators never call export themselves.
- Materials come from one palette module keyed by palette entry name, so the same colour is the same material
  everywhere.
- Prefer `bpy.data` and `mesh.from_pydata` / `bmesh` for geometry; they are faster and deterministic. Use `bpy.ops`
  primitives only after checking their element order is stable (`blender-automation`).

## Metric grid and kits

- 1 Blender unit = 1 metre. The project defines the module (for example a floor tile size and a storey height).
- Kit pieces measure whole or simple fractional modules. Wall thickness sits either centred on the grid line or fully
  inside the cell; choose once per project and never mix.
- Connection edges and openings (doors, windows) land exactly on grid coordinates. Snap generated vertex coordinates
  with `round(x / step) * step` where the design is on-grid, to avoid 0.0001 m seams.
- Corners, ends and junctions are separate pieces, not scaled straights.
- Roofs: generate per footprint (gable, hip, flat) from the same module, with overhang as a parameter recorded in the
  manifest.
- Props: build from a few shared shape functions (box with chamfer, prism, cylinder with low side count) so the kit
  shares a shape language.

## Origins and pivots

Typical conventions (confirm against the project):

| Category | Origin |
| --- | --- |
| Floor-standing prop or building | Bottom centre, or centre of the front edge at ground height for frontage-aligned pieces |
| Kit module (wall, floor) | A grid corner or edge centre at floor level, the same for every piece of the kit |
| Wall-mounted | On the wall plane, at the mounting point |
| Door or hinged part | On the hinge axis, as a separate object so it can rotate |
| Character | Between the feet at ground level |

Front direction: in Blender the model's front faces -Y. After glTF export with `export_yup=True` that is +Z, which
Godot 4 treats as a model's front (`Vector3.MODEL_FRONT`; check against the pinned Godot docs). Up is Blender +Z,
glTF and Godot +Y.

Set the origin by placing geometry relative to the object origin while building (verts in local coordinates), then
apply rotation and scale. Do not rely on `origin_set` operators that depend on the 3D cursor.

## Naming

- Object, mesh data and the GLB root use the manifest `id` (`kit_wall_straight_a`). Parts that stay separate get
  `<id>_<part>` names.
- Materials use the palette entry name with a project prefix (`M_<palette_entry>`), never per-asset names for shared
  colours.
- Collision and markers use the project's prefixes (examples only: `COL_`, `MK_`, `SOCKET_`). The validator rejects
  unknown prefixes and Blender's `.001` duplicate suffixes.
- Lower snake case, ASCII, no spaces. Godot node names follow the glTF node names.

## Collision objects

- Simple shapes: boxes, convex hulls with few faces, a reduced copy of the floor. Never the render mesh itself for
  anything complex.
- No materials on collision meshes; exclude them from render LODs.
- Engine side, choose one mechanism:
  - Godot import name hints (suffixes such as `-col`, `-colonly`, `-convcolonly`, documented in the Godot 3D scene
    import pages; unverified here, check the pinned docs), or
  - the project's prefixes plus an editor import script (a `EditorScenePostImport` script set in import options) that
    replaces prefixed meshes with collision shapes.
- Record the choice in the project's asset rules and test one asset end to end before converting a kit.

## Marker empties

- Empties mark positions and orientations the game needs: spawn points, interaction points, snap or door points,
  attachment sockets, light positions.
- Create with `bpy.data.objects.new(name, None)`; parent to the asset root so they move with it. Verified in 5.2.3:
  empties export as glTF nodes, children keep their parent, and custom properties export as node `extras` when
  `export_extras=True`.
- Put data in the name prefix or in a small custom property (`obj["marker_kind"] = "spawn"`), never as gameplay
  numbers the project has not decided.
- How Godot exposes glTF extras (node metadata) differs between versions; check the pinned version, or encode the
  marker type in the name only.

## LODs

- Ask first whether the project wants authored LODs, engine-generated LODs or none for a category.
- Godot 4 can generate mesh LODs on import (import option for LOD generation; check the pinned docs). For flat-shaded
  low-poly meshes check the result at distance, since automatic simplification can break hard edges and silhouettes.
- Authored LODs: separate objects `<id>_LOD0`, `<id>_LOD1`, built by the generator with fewer segments, or by a
  Decimate modifier (`decimate_type = "COLLAPSE"`, `ratio`; verified 80 -> 40 triangles at 0.5). Fewer segments in
  the generator usually look better than Decimate on low-poly input.
- Switching authored LODs in Godot uses visibility ranges on the instances (check the pinned docs) or the project's
  own scene setup.
- The validator checks each LOD's triangle count against the category target and that LODs share origin and bounds
  within a tolerance.
