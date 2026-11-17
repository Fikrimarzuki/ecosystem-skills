---
name: procedural-3d-assets
description: Build 3D game assets with deterministic Blender Python generators driven by a manifest (generator, params, seed, output) - modular kits on a metric grid, origins and pivots, naming, collision and marker empties, LODs, GLB export for Godot 4 import, validation reports (triangles, materials, bounds, applied transforms, hash) and regeneration checks. Use when adding or changing a generator, a kit piece, a manifest entry or the asset build. Not for running Blender itself (blender-automation), the visual style (low-poly-3d-art) or rigs and clips (character-rigs-animation).
---

# Procedural 3D Assets

A generated asset is a manifest entry plus a generator, not a file someone edited. Anyone can delete the outputs, run
one command and get the same GLBs back with a report that proves they fit the project's rules. This skill covers the
manifest, kit conventions, export for Godot and the validation report. How to invoke Blender is in
`blender-automation`; what the assets should look like is in `low-poly-3d-art`.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Manifest format, kits, grid, origins, naming, collision and marker empties, LODs | `references/manifest-and-kits.md` |
| GLB export settings, Godot import notes, validation report, regeneration check | `references/export-and-validation.md` |
| Running Blender, determinism, hash debugging | `blender-automation` |

## Before you start

- Read the project's asset rules and decision log: grid size, axis and front conventions, name prefixes, triangle and
  material budgets, output folders, which assets are generated. Projects define these; this skill only gives the
  shape. If a number you need is not written down, stop and ask the owner. Never invent budgets, sizes or prefixes.
- Check whether the project marks generators or outputs as disposable experiments versus pipeline code, and keep
  experiments out of the pipeline folders.

## Workflow

1. **Add or change the manifest entry first**: id, generator, generator version, params, seed, output path, category.
   The manifest is the list of what exists; a GLB without an entry is an error.
2. **Write the generator as a pure function** of (params, seed): read the manifest entry, reset to an empty factory
   scene, build only with the seeded `random.Random(seed)`, never read the clock, the network or other outputs.
3. **Build on the grid.** Kit pieces (walls, floors, roofs, props) snap to the project's metric module; openings and
   connection edges sit exactly on grid lines so pieces join without gaps or z-fighting.
4. **Set origin and pivot by category** (floor-standing, wall-mounted, kit module, character) as the project defines;
   apply rotation and scale so exported transforms are identity.
5. **Name everything explicitly**: objects, meshes, materials, empties, using the project's prefixes. No `Cube.001`.
6. **Add collision and markers** as separate objects with the project's prefixes (shapes simpler than the render
   mesh; empties for spawn, interaction, attachment, door and snap points).
7. **Make LODs** only when the category asks for them: authored meshes or a Decimate pass, reviewed for silhouette.
8. **Export through one shared function** with explicit settings (`references/export-and-validation.md`).
9. **Validate and write the report**: per object triangles, materials, bounds, transforms, names; per file hash and
   budget checks against project targets. Exit non-zero on a failure.
10. **Regenerate in a second process and compare hashes.** Then import into Godot and look at it (`low-poly-3d-art`
    for the visual review).

## Rules and pitfalls

- Outputs are build products. Never hand-edit a generated GLB or `.blend`; change the generator or params.
- One generator may produce many variants from params and seeds; do not copy-paste generators per variant.
- Join parts per material where the project wants one mesh per asset; keep separate objects only for things that
  move, toggle, collide or carry markers.
- Keep materials shared by name across a kit (same palette entries), so Godot can batch and reuse them.
- Apply transforms before export (`transform_apply`), and keep `export_apply=True` so modifiers are baked into the
  file (verified: a Decimate modifier was applied in the GLB, 5.2.3).
- `bpy.ops.mesh.primitive_uv_sphere_add` gave a different face order each process in 5.2.3 (verified); use stable
  primitives or `from_pydata`, or canonicalise order (`blender-automation`, determinism reference).
- Collision and marker conventions must match whatever imports them in the engine (name hints or an import script).
  Pick one mechanism per project and document it.
- A Godot import that "works" proves loading, not that the asset is right; budgets and look are separate checks.

## Verify

```sh
<wrapper> --python gen/<family>.py -- --manifest assets.json --id <id> --out build/a/ --report build/a/report.json
<wrapper> --python gen/<family>.py -- --manifest assets.json --id <id> --out build/b/ --report build/b/report.json
shasum -a 256 build/a/*.glb build/b/*.glb        # pairs must match
```

- Report: every object named with a project prefix, no `.001` suffixes, identity transforms, triangles and material
  counts within the project targets, bounds within the expected module size, origin where the category says.
- Godot: `<godot> --headless --path <project> --import` imports without errors; open the scene or a test scene and
  check scale against a 1 m reference, the front direction, collision shapes and marker nodes.

## Related skills

- `blender-automation` - wrapper, flags, script skeleton, determinism.
- `low-poly-3d-art` - shapes, palette, shading, budgets per category, review.
- `character-rigs-animation` - characters, clothing, clips.
- `stylized-game-art` - the art bible these generators follow.
- `world-streaming`, `game-performance` - how many assets and LODs the runtime can afford.
- `ecosystem-assets` - storing shared outputs with provenance.
- `godot-nodes-scenes` (community, optional background reading) - scene structure after import.
