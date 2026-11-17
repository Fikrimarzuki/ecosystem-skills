---
name: low-poly-3d-art
description: Make and review a stylized low-poly look for Godot games - silhouette first, flat or selectively smoothed shading, palette materials, a small palette atlas or vertex colours, triangle budgets per category as project targets, consistent bevel and scale rules, readability at gameplay camera distance, lighting for the Compatibility renderer (no SDFGI or decals) and review at real size. Use when modelling, generating or reviewing low-poly props, buildings, vehicles or characters. Not for the art bible (stylized-game-art), generator plumbing (procedural-3d-assets) or rigs (character-rigs-animation).
---

# Low-Poly 3D Art

Low-poly is a style, not a polygon limit: few, deliberate planes that read clearly from the gameplay camera, a tight
palette and lighting that flatters faceted surfaces. This skill turns a project's art bible (made with
`stylized-game-art`) into concrete modelling, shading, colour and lighting rules for Blender-made assets shown in
Godot's Compatibility renderer, and into a review routine at real screen size.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Flat vs smoothed shading, palette materials, atlas, vertex colours, Godot material settings | `references/shading-and-colour.md` |
| Lighting a scene for the Compatibility renderer, screenshots, review checklist | `references/lighting-and-review.md` |
| Palette ramps, pillars, proportions, originality | `stylized-game-art` (art bible) |

## Before you start

- Read the project's art bible and art rules: palette, camera (angle, distance, field of view), on-screen size of key
  objects, budgets per category, bevel and scale rules. Budgets and sizes are project decisions; if one is missing,
  ask the owner rather than choosing a number.
- Know the gameplay camera. Every decision below is judged from it, not from a close orbit view.

## Workflow

1. **Silhouette first.** Block the asset as 3-8 primary shapes and judge it as a flat dark shape at gameplay distance.
   Exaggerate what identifies it (a shop's awning, a vehicle's cab, a character's head and hands). If the silhouette
   does not read, no shading or colour will save it.
2. **Spend triangles where the outline is.** Curves that touch the silhouette get the segments; flat fronts and backs
   get almost none. Interior detail is colour, not geometry.
3. **Choose shading per part.** Flat shading for hard-surface and faceted forms; smoothed (by angle, with marked sharp
   edges) only where a rounded read matters (heads, tree canopies, rocks if the style wants soft). One rule per
   category, written down.
4. **Apply bevel and scale rules.** Chamfer only edges that catch light at gameplay distance, with the project's fixed
   chamfer sizes; real-world scale with any agreed exaggeration (doors, handles, steps) applied the same everywhere.
5. **Colour from the palette.** Materials or atlas cells are named palette entries; no ad hoc colours. Value contrast
   between neighbouring parts carries readability; hue is secondary.
6. **Check the budget** against the category target in the validation report (`procedural-3d-assets`).
7. **Light and review in Godot** with the project's real lighting rig, renderer and camera, at real size, on the
   target screens. Take screenshots as evidence (`references/lighting-and-review.md`).

## Budgets (project-defined)

Record targets per category in the project, for example as a table the validator reads:

| Category | Triangles (target) | Materials or atlas cells | Notes |
| --- | --- | --- | --- |
| Small prop | project value | project value | often merged per material |
| Kit module | project value | project value | per piece |
| Building | project value | project value | sum of kit pieces plus unique parts |
| Character | project value | project value | per outfit combination |

Measure the scene in the running game as well (draw calls, total triangles, frame time; `game-performance`). An asset
inside its triangle target can still cost too much if it uses many materials.

## Rules and pitfalls

- No detail smaller than about one or two on-screen pixels at gameplay distance; it becomes noise or shimmer.
- No smoothing across hard edges: it produces dark smears on faceted forms. Mark sharp edges or keep flat.
- Keep face sizes roughly even within an asset; one dense part next to large flat planes looks like two styles.
- Avoid long thin triangles on visible surfaces; they shade badly and shimmer.
- Do not fake form with texture gradients that fight the lighting; let the planes do it.
- Keep material count low and shared across assets; a palette atlas or vertex colours let many props share one
  material.
- Compatibility renderer is LDR (RGBA8) and lacks SDFGI, VoxelGI, SSIL, SSR, volumetric fog and decals. Do not design
  assets that need them to look right (glowing details that rely on HDR bloom, decal-based dirt, reflective surfaces).
- Never call an asset final, accepted or approved; report what was checked and leave acceptance to the owner.

## Verify

- Validation report within the category targets (`procedural-3d-assets`).
- Godot screenshot at gameplay camera and size, in every lighting variant the project uses, next to neighbouring assets
  and a 1 m reference. Screenshots need a real window with `--rendering-method gl_compatibility`; headless mode cannot
  render.
- Greyscale version of the screenshot: key parts still separate by value.
- Silhouette check: the shape alone identifies the asset at gameplay distance.
- Review checklist in `references/lighting-and-review.md` filled in, with screenshot paths.

## Related skills

- `stylized-game-art` - art bible, palette ramps, proportions, originality and licensing.
- `procedural-3d-assets` - generators, kits, validation report, GLB export.
- `blender-automation` - running the generators headless and reproducibly.
- `character-rigs-animation` - character meshes, clothing and clips.
- `game-performance`, `game-cross-platform` - frame budgets and renderer limits per platform.
