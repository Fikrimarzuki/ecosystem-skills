# Skeleton, skinning, clothing, faces, sockets, budgets

"Verified" means run headless on Blender 5.2.3 LTS. Godot details are from the Godot docs; check them against the
pinned version.

## Bone naming

If clips may ever be shared or retargeted in Godot, name bones like Godot's `SkeletonProfileHumanoid` so its bone map
fills itself. Core set (check the full list, including fingers and eyes, in the pinned Godot docs):

```
Root (optional) > Hips > Spine > Chest > UpperChest (optional) > Neck > Head
Chest/UpperChest > LeftShoulder (optional) > LeftUpperArm > LeftLowerArm > LeftHand
Hips > LeftUpperLeg > LeftLowerLeg > LeftFoot > LeftToes (optional)
(and the Right* mirror)
```

- `bpy.utils.flip_name("LeftUpperArm")` returns `RightUpperArm` (verified), so Blender's mirror tools work with these
  names, as they do with `upper_arm.L` / `hand_l` styles (verified).
- Choose one style per project and never mix. Additional bones (props, cape, hair, face) get a clear prefix and are
  documented as optional.
- Keep a machine-readable skeleton table (name, parent, head, tail per body type, deform) in the project; generators
  and checks read it.

## Building the armature by script (verified pattern)

```python
ad = bpy.data.armatures.new("RIG_humanoid")
arm = bpy.data.objects.new("RIG_humanoid", ad)
bpy.context.scene.collection.objects.link(arm)
bpy.context.view_layer.objects.active = arm; arm.select_set(True)
bpy.ops.object.mode_set(mode="EDIT")                  # works in background with an active armature
for name, head, tail, parent, deform in SKELETON:     # rows from the project's skeleton table, sorted parents first
    eb = ad.edit_bones.new(name); eb.head = head; eb.tail = tail
    eb.use_deform = deform
    if parent: eb.parent = ad.edit_bones[parent]; eb.use_connect = False
bpy.ops.object.mode_set(mode="OBJECT")
deform = ad.collections.new("DEF")                     # bone collections replace layers (4.0+)
for b in ad.bones:
    if b.use_deform: deform.assign(b)
```

Set bone roll explicitly (`eb.roll` or `eb.align_roll(vector)`) from the table so every body type has the same local
axes; differing rolls make rotation keys mean different things. (Roll handling was not part of the verification run.)

## Rest pose and orientation

- One rest pose for every body type, T or A, as the project decides. Godot's retargeting compares against the
  profile's reference pose and has import options to adjust differing rests (for example "Fix Silhouette"; check).
- Character faces -Y in Blender (becomes +Z in glTF), feet at Z = 0, origin between the feet.
- Armature object: location (0,0,0), rotation 0, scale 1. Apply transforms before skinning. If a pose must become the
  rest pose, `pose.armature_apply` exists (verified to exist; then re-check skinned meshes).
- Export with `export_rest_position_armature=True` (default) so the glTF bind pose is the rest pose.

## Skinning

- Vertex group names equal bone names. Verified pattern for rigid weights:
  `vg = obj.vertex_groups.new(name=bone); vg.add(indices, 1.0, "REPLACE")`, then
  `mod = obj.modifiers.new("Armature", "ARMATURE"); mod.object = arm; obj.parent = arm`.
- Automatic weights (`object.parent_set(type="ARMATURE_AUTO")`, type verified to exist) are a starting point for
  organic meshes; low-poly segmented bodies often look better with rigid or hand-blended weights at joints.
- Clean-up operators exist (verified to exist): `object.vertex_group_limit_total(limit=4)`,
  `object.vertex_group_normalize_all`, `object.vertex_group_clean`. They act on the active object; set it first.
- Checks: every vertex has total weight > 0; influences per vertex <= limit; no vertex group without a matching bone;
  no deforming bone without weights unless intended.

## Modular clothing

- Each garment is its own mesh object, parented to the same armature with its own Armature modifier and vertex groups
  named after the same bones. Verified: body and clothing on one armature export with one shared glTF skin.
- Copy weights from the body (Data Transfer modifier or a nearest-vertex copy in the generator) so cloth follows the
  body exactly; then smooth only where cloth hangs free.
- Prevent poke-through: per outfit, hide body faces fully covered by clothing (delete in a variant mesh, or split the
  body into regions toggled per outfit). Test extreme poses from the clip library.
- Layer order (underwear, shirt, jacket) is a fixed list; each layer is slightly offset outward, constant across
  garments.
- In Godot each garment becomes its own `MeshInstance3D` under the skeleton; outfits toggle visibility or swap meshes.
  Each visible garment is at least one more draw call.

## Faces on low-poly characters

| Approach | Good for | Cost |
| --- | --- | --- |
| Shape keys (morph targets) | blink, mouth open/closed, a few expressions | per-vertex data per key; animated as weights |
| Face bones (jaw, eyes, brows) | jaw talk, eye look-at; shares clips across faces | more bones and influences |
| Texture or UV swap | very low-poly faces painted in a texture | needs a material parameter or atlas offset per state |

- Shape keys (verified): `obj.shape_key_add(name="Basis")`, `obj.shape_key_add(name="Blink", from_mix=False)`, move
  `key_block.data[i].co`. Exported as glTF morph targets with names in mesh `extras.targetNames`.
- A shape-key action is a separate action (its slot identifier was `KEKey`), so it becomes a separate glTF animation
  (`clips-and-export.md`).
- Clothing that covers a face region needs matching shape keys or must not overlap animated areas.
- Check that the pinned Godot version and renderer handle blend shapes on all target platforms before relying on many.

## Sockets (attachment points)

- Empty parented to a bone (verified): `sock.parent = arm; sock.parent_type = "BONE"; sock.parent_bone = "RightHand"`.
  With location (0,0,0) it sits at the bone's tail. It exports as a child node of that joint.
- Name with the project's socket prefix and the purpose (`SOCKET_hand_r_tool`). Orient so local axes match how held
  items are modelled (for example item grip along +Y).
- In Godot, attach items with a `BoneAttachment3D` on the skeleton, or use the imported socket node; check what the
  importer creates for nodes parented to joints in the pinned version.

## Budgets (project targets)

| Item | Note |
| --- | --- |
| Deform bones | Count per skeleton; optional bones counted separately |
| Influences per vertex | 4 is the exporter default (`export_influence_nb`); more needs `export_all_influences` and engine support |
| Shape keys | Count per face mesh |
| Meshes per character | Body plus garments plus attachments, each a draw call |
| Triangles | Per body type and per outfit combination (`low-poly-3d-art`) |
| Clips | Count, length and frame rate from the clip library |

Record the targets in the project and let the check script read them.
