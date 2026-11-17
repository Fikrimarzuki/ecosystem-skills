# Working within the Compatibility renderer

The Compatibility renderer (`gl_compatibility`) is the only renderer on web (WebGL 2) and runs on every target, which
makes it the parity choice. On macOS it reported driver `opengl3` with "OpenGL API 4.1 Metal" (verified, 4.7.2).
Exact feature support changes between versions; check the pinned version's renderer comparison page.

## Not available (4.7)

SDFGI, VoxelGI, SSIL, SSR, volumetric fog, TAA, FSR2, FXAA, decals and compute shaders. Colour is LDR RGBA8, so HDR
glow and wide-range tonemapping behave differently from Forward+.

## Cheaper alternatives

| Wanted | In Compatibility, try | Notes |
| --- | --- | --- |
| Global illumination | Ambient light colour/energy, a sky or colour background, hand-placed fill lights, baked vertex colour or ambient occlusion in the asset | Check LightmapGI support on the pinned version before planning around it |
| Reflections | ReflectionProbe or simple matcap-like materials; mostly avoid | Each probe costs; measure |
| Volumetric fog | Distance fog in `Environment`, fog cards (transparent quads) | Transparent overdraw is expensive on mobile |
| Decals | Extra geometry with alpha, or texture variation baked into the asset | |
| Anti-aliasing | MSAA (2x/4x) per profile | Costs fill rate; off in the lightest profile |
| Outlines / stylised shading | Unshaded or simple shaded materials, vertex colours, inverted-hull outlines | Fits low-poly styles well |
| Many lights | Few real-time lights, one shadowed directional light | Per-object light limits exist; check the project setting for the pinned version |

## Draw calls first

On web and mobile with Compatibility, the number of draw calls is usually the first limit (measure to confirm):

- One material per mesh where possible; share materials between props (same `Material` resource, not equal copies).
- Merge static props per material (in Blender at generation time, or at load time) for things that never move.
- `MultiMeshInstance3D` for many copies of the same mesh (trees, fences, crowds of identical decoration).
- `VisibilityRange` (begin/end distances) and LOD for decoration; cull small props early in light profiles.
- Shadows multiply draw calls: limit shadow-casting objects and shadow distance per profile.
- Transparent materials are sorted and drawn separately; keep them few.
- Count with `RENDER_TOTAL_DRAW_CALLS_IN_FRAME` in a release export on the device, not in the editor.

## Textures and memory

- Enable `rendering/textures/vram_compression/import_etc2_astc=true` when targeting mobile (and web on mobile) so
  textures import in a GPU-compressed format the device supports.
- Prefer small textures, atlases and vertex colours for low-poly styles; every unique texture costs memory and
  possibly a material.
- Check `RENDER_TEXTURE_MEM_USED` and `RENDER_VIDEO_MEM_USED` on the device per profile.
- Mipmaps for 3D textures viewed at a distance; none for pixel-exact UI.

## Shaders

- Write shaders that compile for GLSL ES 3.0 (the web/mobile path). Test on the web export, not only desktop.
- The first frame a material appears may stall while its shader compiles; show new materials during loading (an
  off-screen warm-up) so stalls do not happen in play.
- Avoid features listed as unavailable above; a shader that needs them silently looks different or fails on web.

## Web size

- The engine floor for 4.7.2 (trivial project, no threads) was `index.wasm` 39,514,754 bytes raw, 10,054,769 gzip -9,
  6,902,599 brotli q11; total export 38 MB on disk (measured). Game content comes on top.
- Keep the `.pck` lean: exclude tests, tools, source art (`.blend`, layered images) and unused assets via export
  filters; check what was included in the export log or by listing the pack.
- Audio: compressed formats; short loops; long music streamed. Web audio has no bus effects.
- Fonts: subset only if the project's locales allow it (see `game-localization`); fonts with full CJK coverage are
  large.
- Ideas that need measurement before relying on them: custom templates with unused engine modules disabled, loading
  extra content packs after start.

## Verify a renderer-dependent change

1. Export the web preset and a desktop preset.
2. Run the same scenario in both; compare screenshots taken with a real window (headless cannot render).
3. Log draw calls and frame time for each profile on the reference devices.
4. A visual change is reviewed by a human at gameplay size; automated checks prove it renders, not that it looks right.
