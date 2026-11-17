# Shading and colour for low-poly assets

Blender calls marked "verified" ran on Blender 5.2.3 LTS headless. Godot behaviour is from documentation unless a
project test says otherwise; check against the pinned version.

## Flat, smooth, or smooth by angle

| Look | How (Blender 5.2) | Use for |
| --- | --- | --- |
| Fully faceted | `for p in mesh.polygons: p.use_smooth = False` (verified) | buildings, props, vehicles, rocks in a faceted style |
| Soft with hard creases | `use_smooth = True` on all faces, then `mesh.set_sharp_from_angle(angle=radians(30..45))` (verified: creates the `sharp_edge` attribute) | heads, canopies, rounded props |
| Hand-picked creases | `use_smooth = True`, mark chosen edges sharp in `bmesh` or the `sharp_edge` attribute | silhouettes that need one soft and one hard side |

- Blender 4.1+ removed the old mesh "auto smooth" flag. Operators `object.shade_smooth_by_angle` and
  `object.shade_auto_smooth` exist in 5.2.3 (verified to exist; the second adds a modifier, so apply or export with
  `export_apply=True`). In scripts, the mesh-level call above is simpler and has no viewport dependency.
- glTF has no smoothing flags: the exporter splits vertices along flat faces and sharp edges and writes normals.
  Flat-shaded meshes therefore have more vertices than the Blender vertex count; budget triangles, and watch vertex
  counts if the project tracks them.
- Do not use a Weighted Normal or custom normals workflow unless the art bible asks for it; it is easy to make
  non-deterministic edits by hand.

## Colour: three options

### 1. One material per palette entry

- Simplest. Each face gets a material slot; join parts so one mesh has a few surfaces.
- Godot imports one surface per material (recorded on Godot 4.7.2: three materials gave three surfaces on one
  `MeshInstance3D`). Each surface is a draw call per visible instance unless batched by the renderer; keep counts low.
- Name materials after palette entries and reuse them across assets.

### 2. Palette atlas texture

- One small PNG of solid swatches (for example a grid of cells, each one palette entry). Every asset uses one material
  with this texture; faces get colour by UV.
- Generator: place every UV of a face at the centre of its swatch cell (all corners of the face on the same point, or a
  small square inside the cell). Then filtering and mipmaps cannot bleed neighbouring colours.
- Leave a border inside each cell, or disable mipmaps for this texture in Godot's import settings, if UVs are not
  collapsed to points.
- Godot: use nearest filtering for the atlas on the material if cells are tiny; prefer lossless import for a palette
  texture so compression does not shift colours (check the import options in the pinned version).
- Gradients are possible: a cell can hold a vertical ramp and UVs span it, still one material.

### 3. Vertex colours

- Colour attribute per face corner, multiplied into or replacing the base colour in a single material.
- Blender (verified): `mesh.color_attributes.new("Color", "BYTE_COLOR", "CORNER")`, set `active_color`, and in the
  material connect a `ShaderNodeVertexColor` (`layer_name = "Color"`) to Principled BSDF `Base Color`. With
  `export_vertex_color="MATERIAL"` the GLB has `COLOR_0`; with `"NONE"` it does not.
- Godot: the imported `StandardMaterial3D` must have vertex colour used as albedo. Check the imported material; if it
  is off, enable it in an import material override or an import script (check against the pinned version).
- Vertex colours are also the cheapest way to bake soft ambient occlusion into low-poly props: darken corners near the
  ground and under overhangs in the generator, deterministically.
- BYTE_COLOR stores sRGB-encoded 8-bit values; check that the colour in Godot matches the palette swatch, since colour
  space handling between Blender, glTF and Godot is easy to get wrong.

Pick one primary method per project. Mixing (atlas for most, a few unique materials) is fine when written down.

## Materials in general

- Principled BSDF with `"Base Color"` and `"Roughness"` set by name (verified). High roughness (0.8-1.0) suits matte
  low-poly; metallic only where the art bible wants it, since the Compatibility renderer has no SSR and reflections
  come from the sky or reflection probes.
- No emissive details that need bloom to read; the Compatibility renderer is LDR. Use a bright palette colour and, if
  needed, an unshaded material for lights and signs.
- Transparent materials cost sorting and overdraw; prefer cut-out (alpha scissor) for foliage cards, and solid
  geometry where possible.

## Bevels and edge treatment

- Fixed chamfer sizes from the project (for example one size for small props, one for buildings). Same values in every
  generator, kept in the shared helper module.
- Bevel only outer edges that catch light at gameplay distance. A one-segment chamfer is usually enough to break a hard
  edge into a highlight line.
- Bevel modifier (verified to accept these properties): `modifiers.new("Bevel", "BEVEL")`, `width`, `segments = 1`,
  `limit_method = "ANGLE"`, `angle_limit`. Generating chamfers directly in your own vertex lists is more predictable.
- Count bevel triangles in the budget; a bevelled box goes from 12 to roughly 44 triangles.

## Scale and proportion

- Real metric scale is the base (1 Blender unit = 1 m). Gameplay readability may need exaggeration (wider doors,
  bigger handles, thicker frames, larger signs). Record the factors in the project's art rules and apply them
  everywhere; mixed exaggeration reads as mistakes.
- Keep a 1 m cube or a reference character in the review scene.
