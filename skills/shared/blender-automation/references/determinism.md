# Deterministic Blender output

Goal: the same generator, parameters, seed and pinned Blender produce byte-identical files in separate processes on
the same platform. Anything less makes asset diffs and regeneration checks useless.

## Sources of non-determinism and the fix

| Source | Fix |
| --- | --- |
| `random` module global state, `numpy.random` without a seed | One `rng = random.Random(seed)` passed everywhere; never call module-level `random.*` |
| Iterating a Python `set` or `dict` built from strings | Sort first. String hashing is randomised per process, and Blender ignores `PYTHONHASHSEED` unless started with `--python-use-system-env` (verified) |
| `bpy.data.objects` / collections iteration after renames or deletes | Iterate `sorted(..., key=lambda o: o.name)` |
| Some mesh primitives produce faces in a varying order (see below) | Build with `mesh.from_pydata` or stable primitives, or canonicalise element order before export |
| Exporter defaults changing between versions | Pass every relevant exporter argument explicitly; record the Blender version in the report |
| Time stamps, absolute paths, user names in extras or names | Never write them into the asset; put them in the log |
| Name collisions (`Cube.001`) | Name every object, mesh and material explicitly and check for `.001` suffixes in validation |
| Floating point from parallel evaluation | Keep geometry generation in your own Python where possible; re-check after Blender upgrades |

## Known case: UV sphere face order (verified, Blender 5.2.3, macOS)

`bpy.ops.mesh.primitive_uv_sphere_add` and `bmesh.ops.create_uvsphere` produced a different polygon order in separate
processes (3-4 runs each), so the exported GLB index buffer and hash changed every run while positions and the set of
triangles were identical. `--threads 1` did not help. In the same runs these were stable across 3 processes:
`primitive_cube_add`, `primitive_cylinder_add`, `primitive_cone_add`, `primitive_ico_sphere_add`,
`primitive_grid_add`, `primitive_torus_add`, `primitive_monkey_add`, `bmesh.ops.create_cone` and meshes built with
`from_pydata`. Three runs is weak evidence: test any primitive you rely on.

Exporting the same scene twice inside one process gave identical files even when separate processes did not. A
determinism check must use two processes.

Canonical element order fixed it (three processes, identical GLB, verified):

```python
import bmesh

def canonical_order(me):
    """Reorder verts by position and faces by vertex indices so element order is reproducible."""
    bm = bmesh.new(); bm.from_mesh(me)
    bm.verts.index_update()
    order = sorted(bm.verts, key=lambda v: (round(v.co.z, 5), round(v.co.y, 5), round(v.co.x, 5)))
    rank = {v.index: r for r, v in enumerate(order)}       # sort() needs a numeric key
    bm.verts.sort(key=lambda v: rank[v.index]); bm.verts.index_update()
    bm.faces.index_update()
    forder = sorted(bm.faces, key=lambda f: sorted(v.index for v in f.verts))
    frank = {f.index: r for r, f in enumerate(forder)}
    bm.faces.sort(key=lambda f: frank[f.index]); bm.faces.index_update()
    bm.to_mesh(me); bm.free(); me.update()
```

`BMElemSeq.sort(key=...)` raises `ValueError` if the key returns a tuple; map to an integer rank as above. Coincident
vertices would tie; round to a precision the generator never needs to distinguish.

## Fixed exporter settings

Pass every option the output depends on. The minimum verified set for a static GLB:

```python
bpy.ops.export_scene.gltf(
    filepath=out, export_format="GLB", use_selection=False,
    export_apply=True, export_yup=True,
    export_animations=False, export_extras=False,
)
```

Add the mesh, material and animation options the project uses (see `procedural-3d-assets` and
`character-rigs-animation`) and keep them in one shared function, so every generator exports the same way.
Draco, meshopt and gltfpack options exist in the 5.2.3 exporter; their determinism was not tested.

## Hash comparison

```sh
<wrapper> --python gen.py -- --out "$A/x.glb" --seed 7
<wrapper> --python gen.py -- --out "$B/x.glb" --seed 7
shasum -a 256 "$A/x.glb" "$B/x.glb"
```

When hashes differ, find where before guessing. A GLB is a 12-byte header, a JSON chunk and a BIN chunk:

```python
import json, struct
def glb_json(path):
    b = open(path, "rb").read()
    n = struct.unpack_from("<I", b, 12)[0]
    return json.loads(b[20:20 + n]), b[20 + n + 8:]        # (gltf json, binary chunk)
```

- JSON differs: names, extras, material settings, node order. Diff the two JSON documents.
- JSON equal, BIN differs: map differing byte offsets to `bufferViews` and their accessors to see which mesh and
  attribute changed. Indices-only differences mean element order (the case above); position differences mean the
  geometry itself varies.

Run this with system Python using `python3 -I` when the GLB came from somewhere you do not control.

## What to record

Per output: generator path, generator version or commit, parameters, seed, Blender version string, exporter settings
name or hash, output SHA-256. Commit the record (or the validation report that contains it), not just the binary.
