# GLB export for Godot, validation report, regeneration check

## One export function

Keep the exporter settings in one place and pass them explicitly. The block below ran on Blender 5.2.3 (verified:
option names exist, export succeeds, identical output across processes for stable meshes).

```python
EXPORT = dict(export_format="GLB", use_selection=False, export_apply=True, export_yup=True,
              export_animations=False, export_extras=True, export_materials="EXPORT",
              export_vertex_color="MATERIAL", export_normals=True, export_texcoords=True,
              export_tangents=False, export_cameras=False, export_lights=False)

def export_glb(path):
    bpy.ops.export_scene.gltf(filepath=path, **EXPORT)
```

| Option | Why |
| --- | --- |
| `export_format="GLB"` | One binary file; nothing to lose between `.gltf`, `.bin` and textures |
| `export_apply=True` | Bake modifiers (Decimate, Bevel, Mirror) into the file (verified for Decimate) |
| `export_yup=True` | glTF is Y-up; Godot reads it as-is |
| `export_extras` | `True` only if markers carry custom properties the importer reads; otherwise `False` |
| `export_vertex_color` | `MATERIAL` writes `COLOR_0` when a material uses the colour attribute; `NONE` drops it (verified) |
| `export_cameras/lights=False` | Scene cameras and lights belong in Godot scenes, not in asset files |
| `export_animations=False` | Static assets; animated assets follow `character-rigs-animation` |

Texture options (`export_image_format` AUTO/JPEG/WEBP/NONE) only matter if the asset has image textures; a palette
atlas should stay PNG (AUTO keeps PNG sources as PNG; check on your file). Compression options (Draco, meshopt,
gltfpack) exist in 5.2.3 but were not tested for determinism or for Godot import; leave them off unless the project
decides otherwise.

## Godot import notes (check against the pinned Godot version)

- `godot --headless --path <project> --import` imports new or changed resources and quits.
- A GLB imports as a scene: meshes become `MeshInstance3D`, empties become `Node3D`, materials become
  `StandardMaterial3D`. In a recorded test on Godot 4.7.2 a three-material joined mesh imported as one
  `MeshInstance3D` with three surfaces.
- Per-file import options live in the `.import` file next to the GLB. Commit them; they change how the asset behaves
  (LOD generation, shadow meshes, light baking mode, root type, materials extraction).
- Vertex colours reach the shader only if the imported material uses them as albedo. Check the imported material; set
  it in the import options, a material override, or an import script if it is off.
- Put generated GLBs in a folder Godot imports; put build scratch (second-run outputs, logs) outside the project or in a
  folder with a `.gdignore`, or Godot imports those too.

## Validation in the generator

Run before export, write a JSON report, exit non-zero when `errors` is not empty. Verified on 5.2.3:

```python
import hashlib, re
from mathutils import Vector

def triangles(obj, depsgraph):
    ev = obj.evaluated_get(depsgraph); me = ev.to_mesh()
    me.calc_loop_triangles(); n = len(me.loop_triangles); ev.to_mesh_clear()
    return n

def validate(prefixes, budgets):
    """prefixes and budgets come from the project's asset rules."""
    dg = bpy.context.evaluated_depsgraph_get()
    rows, errors = [], []
    for o in sorted(bpy.context.scene.objects, key=lambda o: o.name):
        row = {"name": o.name, "type": o.type}
        if re.search(r"\.\d{3}$", o.name) or not o.name.startswith(tuple(prefixes)):
            errors.append(f"bad name {o.name}")
        if any(abs(s - 1.0) > 1e-6 for s in o.scale) or any(abs(r) > 1e-6 for r in o.rotation_euler):
            errors.append(f"unapplied transform {o.name}")
        if o.type == "MESH":
            pts = [o.matrix_world @ Vector(c) for c in o.bound_box]
            row["bounds_min"] = [round(min(p[i] for p in pts), 4) for i in range(3)]
            row["bounds_max"] = [round(max(p[i] for p in pts), 4) for i in range(3)]
            row["triangles"] = triangles(o, dg)
            row["materials"] = sorted(m.name for m in o.data.materials if m)
        rows.append(row)
    tris = sum(r.get("triangles", 0) for r in rows)
    mats = len({m for r in rows for m in r.get("materials", [])})
    if "triangles" in budgets and tris > budgets["triangles"]:
        errors.append(f"triangles {tris} > {budgets['triangles']}")
    if "materials" in budgets and mats > budgets["materials"]:
        errors.append(f"materials {mats} > {budgets['materials']}")
    return {"objects": rows, "triangles": tris, "materials": mats, "errors": errors}
```

Add project-specific checks next to these, for example:

- root object at the world origin; bounds minimum Z at 0 for floor-standing categories;
- bounds a whole number of grid modules for kit pieces (with a tolerance);
- every collision object has no material; every marker prefix is known;
- LOD triangle counts and matching bounds;
- no empty mesh, no loose vertices (`len(mesh.vertices)` versus vertices used by polygons), no zero-area faces;
- material names all in the palette list.

## Report shape

```json
{
  "id": "kit_wall_straight_a",
  "generator": "gen/kit_walls.py", "generator_version": 3,
  "params": { "length_modules": 1 }, "seed": 11,
  "blender": "5.2.3 LTS",
  "export_settings": "EXPORT v2",
  "objects": [ { "name": "kit_wall_straight_a", "triangles": 44, "materials": ["M_plaster"],
                 "bounds_min": [0, 0, 0], "bounds_max": [2, 0.2, 3] } ],
  "triangles": 44, "materials": 1,
  "budget": { "category": "kit_wall", "triangles": "<project target>", "status": "within" },
  "sha256": "...",
  "errors": []
}
```

Keep reports sorted and free of time stamps and absolute paths so the report itself is reproducible and diffable.
Commit reports (or an aggregated `assets-report.json`) next to the manifest.

## Regeneration check

1. Build all manifest entries into a clean folder A, then in a new process into folder B.
2. A and B must be byte-identical. If not, find the cause (`blender-automation`, determinism reference).
3. Compare A with the committed hashes or report. Any difference must be explained by a changed generator version,
   params or seed in the same change. Unexplained differences fail the check.
4. After a Blender pin change, expect hashes to move; regenerate, review the report differences (triangles, bounds,
   materials should normally stay equal) and look at the assets before committing new hashes.
5. Re-import in Godot headless and confirm no import errors; then the visual review in `low-poly-3d-art`.
