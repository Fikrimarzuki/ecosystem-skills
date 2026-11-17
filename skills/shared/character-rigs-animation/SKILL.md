---
name: character-rigs-animation
description: Rig and animate humanoid characters in Blender 5.2 for Godot 4 - one shared skeleton, bone naming for SkeletonProfileHumanoid retargeting, rest pose, modular clothing skinned to the same armature, shape keys vs bones for low-poly faces, in-place locomotion clips, a named clip library, glTF export of actions (export_animation_mode, export_force_sampling), Skeleton3D, AnimationPlayer/AnimationTree, sockets, bone and influence budgets. Use when rigging, skinning, animating or exporting characters. Not for static props (procedural-3d-assets) or the art bible (stylized-game-art).
---

# Character Rigs and Animation

Every humanoid in a project shares one skeleton definition, so clothing, attachments and clips work on all of them.
This skill covers building that skeleton in Blender 5.2 (by script or by hand), skinning body and clothing to it,
faces, clips, export to GLB and import into Godot 4 with checks that catch mismatches early.

## Read only what the task needs

| Task | Read |
| --- | --- |
| Bone list and naming, rest pose, weights, clothing, faces, sockets, budgets | `references/skeleton-and-skinning.md` |
| Actions and slots in 5.x, clip naming, library, glTF export options, Godot import and retargeting | `references/clips-and-export.md` |
| Running Blender headless, determinism | `blender-automation` |

## Before you start

- Read the project's character and animation rules: skeleton definition, body types, rest pose, clip list, frame rate,
  bone and influence budgets, face approach, attachment points. These are project decisions; if one is missing, ask
  the owner. Never invent clip lists, timings or budgets.
- Find the existing skeleton source (generator script or `.blend`) before creating another. A second skeleton is a
  decision, not a convenience.

## Workflow

1. **Define the skeleton once** in data: bone names, parents, head/tail positions per body type, deform flag. Build the
   armature from that table (script in `references/skeleton-and-skinning.md`).
2. **Fix the rest pose and orientation**: character faces -Y in Blender, feet on Z = 0, armature object at the origin
   with identity transform, one rest pose (T or A) for every body type.
3. **Skin the body** with vertex groups named exactly as bones; at most the project's influence limit per vertex,
   normalised weights, no unweighted vertices.
4. **Skin clothing and accessories** as separate meshes with their own Armature modifier on the same armature. Hide
   or remove body faces under clothing per outfit so they cannot poke through.
5. **Add faces**: a few shape keys or face bones, or texture swaps, per the project's choice.
6. **Add sockets** as empties parented to bones (hand, back, head) with the project's prefix.
7. **Author clips as actions**, one action per clip, named from the clip library; locomotion in place.
8. **Export** with explicit animation settings; read the GLB back and check skins, joints, clip names and morph
   targets (`references/clips-and-export.md`).
9. **Import into Godot**, set up retargeting if clips come from another skeleton, and test every clip on every body
   type and outfit at gameplay size.

## Rules and pitfalls

- Bone names are an API. Renaming a bone breaks every clip, socket and retarget map; treat it as a migration.
- Never scale the armature object or bones to resize a character; build body types at true size with their own bone
  positions and the same names and hierarchy.
- Blender 5.x actions are slotted: `Action` has no `fcurves` property; use
  `bpy_extras.anim_utils.action_get_channelbag_for_slot(action, slot).fcurves` (verified, 5.2.3).
- `export_def_bones=True` exports only deform bones (verified: a non-deform `Root` was dropped). Keep any bone the game
  needs (root motion, sockets) deforming, or leave the option off.
- Clothing must not add bones the base skeleton lacks unless the project defines optional bones (cape, hair) that all
  tools tolerate being absent.
- Keep influence count at or below the exporter's `export_influence_nb` (default 4, verified); extra influences are
  reduced at export: it keeps the highest weights, normalises them and only logs a `WARNING` line (verified, 5.2.3).
  Treat that warning as a failure in the check script.
- Locomotion clips are in place: no horizontal travel on the root or hips unless the project chose root motion.
- Godot behaviour in this skill comes from the Godot docs; check it against the pinned version.

## Verify

Run a check script headless (`blender-automation`) that fails on:

- bone set or hierarchy differing from the skeleton table; non-identity armature transform;
- vertex groups that are not bones, vertices with no weights, more influences than the limit;
- clothing meshes not using the shared armature;
- actions not in the clip library, missing library clips, wrong frame ranges or frame rate;
- sockets missing or parented to the wrong bone.

Then export and inspect the GLB JSON: one skin per character (verified: two meshes on one armature share one skin),
joint names equal to the deform bones, one animation per clip with the clip's name, morph target names in mesh
`extras.targetNames`. Export twice in separate processes and compare hashes. In Godot: import headless without errors,
then play every clip on every body type in a review scene and take screenshots or recordings.

## Related skills

- `blender-automation` - wrapper, determinism, verified API list.
- `low-poly-3d-art` - character silhouettes, shading and budgets.
- `procedural-3d-assets` - manifests and validation reports that also cover characters.
- `stylized-game-art` - proportions and animation states in the art bible.
- `npc-behaviour`, `game-simulation-architecture` - which states drive which clips.
- `godot-animation` (community, optional background reading) - AnimationPlayer and AnimationTree details.
