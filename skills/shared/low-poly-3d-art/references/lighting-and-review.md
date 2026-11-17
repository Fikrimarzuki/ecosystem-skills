# Lighting for the Compatibility renderer, and review at real size

## What the Compatibility renderer gives you

Recorded for Godot 4.7: the Compatibility renderer is the only renderer for web exports (WebGL 2), uses OpenGL 3 class
drivers (on macOS it reported "OpenGL API 4.1 Metal"), renders colour as LDR RGBA8, and lacks SDFGI, VoxelGI, SSIL,
SSR, volumetric fog, TAA/FSR2/FXAA, decals and compute shaders. Anything else in this file is a recommendation; check
feature support for the pinned version in the Godot docs before relying on it.

## A lighting rig that suits low-poly

1. **One key light.** A `DirectionalLight3D` at a raking angle (not straight down) so each facet orientation gets a
   distinct value. Facets that face the same way should read as one plane; facets that differ should differ clearly.
2. **Ambient from the environment.** A `WorldEnvironment` with ambient light from a flat colour or a simple sky, tuned
   so shadow sides stay readable and keep the palette hue (slightly cool or warm per the art bible), never black.
3. **Shadows on, cheap.** Directional shadows with a short max distance sized to the gameplay camera; soft shadows only
   if they cost little on the lowest target device. Measure on real devices (`game-performance`).
4. **Ground contact.** Without SSAO or decals, use baked vertex-colour darkening at bases, a small blob shadow mesh
   with an alpha texture, or baked lightmaps if the pinned version supports baking for Compatibility (check).
5. **No effect that the renderer lacks.** No reliance on glow from HDR values, screen-space reflections, volumetric
   fog or GI probes. Fake fog with the environment's distance fog if supported, or with colour grading in the palette.
6. **Day/night or weather variants** are separate light and environment presets reviewed one by one; assets must read in
   all of them.

Keep the rig in one scene the project reuses for review, so every asset is judged under the same light.

## Screenshots

Headless Godot cannot render. To capture:

1. Run with a real window: `--rendering-method gl_compatibility`.
2. In a review scene script, wait a few frames (`await RenderingServer.frame_post_draw`), then
   `get_viewport().get_texture().get_image().save_png(path)`.
3. Use the gameplay camera transform and field of view, and the target resolution(s) from the art bible.
4. Store screenshots where the project keeps review evidence, named by asset id, lighting preset and resolution.

Blender renders are useful for quick iteration but are not evidence: Blender's shading and lights differ from Godot's.

## Review routine

Look at each asset:

- at gameplay camera distance and angle, at the real on-screen size (no zoom), on desktop and the smallest target
  screen;
- next to its neighbours (the rest of the kit, a character, a 1 m reference);
- in every lighting preset;
- in greyscale (convert the screenshot) for value separation;
- as a silhouette (flat dark fill or squint) for identification.

## Checklist

| Check | Pass when |
| --- | --- |
| Silhouette | The asset is identifiable by outline alone at gameplay distance |
| Value | Key parts separate in greyscale; shadow side not crushed to black |
| Palette | Every colour is a palette entry; no stray materials |
| Facets | Faces read as deliberate planes; no smoothing smears, no shimmering thin triangles |
| Detail size | Nothing smaller than one or two on-screen pixels carries meaning |
| Scale | Matches the 1 m reference and the agreed exaggeration rules |
| Bevels | Same chamfer sizes as the rest of the kit; highlights read at distance |
| Consistency | Same face density, shading rule and edge treatment as neighbouring assets |
| Budget | Triangles and materials within the category target (validation report) |
| Lighting variants | Reads in every preset the project ships |
| Renderer | Looks right in Compatibility; no dependence on missing features |

Report findings with screenshot paths, the camera and resolution used, and what was not checked (for example "not
viewed on a phone"). Never mark the asset accepted; that is the owner's decision.
