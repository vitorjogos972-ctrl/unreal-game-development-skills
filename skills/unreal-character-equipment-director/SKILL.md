---
name: unreal-character-equipment-director
description: Design and validate game-ready semi-realistic or stylized characters, modular equipment, independent garments, hair, skin, rigging, skinning, LODs and runtime cloth for Blender and Unreal Engine. Use for visible equip and unequip, character QA, cape and robe simulation, body compatibility and scalable character production.
metadata:
  version: "0.1.0"
---
# Unreal Character & Equipment Director

Coordinate character art and engineering. Adapt to the project style, engine versions, tools, existing rigs and gameplay needs. Use the companion technical art skill when available for general export, materials and performance.

## Workflow
1. Inspect current meshes, skeletons, animations, asset licenses and installed tools. Define target style, body types, reference pose, scale, skeleton contract, sockets and equipment slots. Preserve existing approved versions.
2. Compare viable body bases (hand-authored, MPFB/MakeHuman, MetaHuman if available). Verify license, automation constraints, facial quality and runtime cost; do not require a specific vendor or login.
3. Refine anatomy, face, eyes, hands and silhouette. Retopologize, UV, bake and author skin, hair and PBR materials. Check deforming poses, not only portraits.
4. Build garments independently with sewing patterns or authored geometry where appropriate. Simulate drape in Blender, then retopologize and skin. Model boots and rigid pieces as structured forms rather than inflated body copies.
5. Use the same body recipe and proportions for fitting and gameplay. Add garment volume, seams, hems and thickness at visible edges. Fit layers before adding thickness. Preserve the body; hide covered regions reversibly.
6. Export skeleton and meshes with verified transforms, root scale, slots, LODs and materials. Test animations and retargeting in Unreal.
7. Build modular equipment data separately from render meshes. Define slot compatibility, body-region masks and attach points. Test equip/unequip, restoration and combinations. Equipment abilities are gameplay data, not cloth physics.
8. Choose Leader Pose, Copy Pose, mesh merge, sockets or cloth component according to requirements. Cloth pieces need an independently validated simulation path; do not assume follower physics works.
9. Configure cloth anchors, simulation mesh, mass, stiffness, damping and collision proxies. Test actual gravity, movement, stops, turns, jumps, and teleport/reset. Prefer simplified distant representations with no gameplay impact.
10. Measure and review in engine, fix defects, record limitations and request owner approval. See [technical lessons](references/licoes.md).

## Quality gates
- Inspect full-body front/back, close-up and gameplay distance; check anatomy, normals, seams, UVs, material response, weights and clipping.
- Test rest, walk, run, sharp turns, jump, landing, equipment changes, LOD changes and teleport. Record actual simulation output; do not fake cloth with an animation loop while claiming physics.
- Check finite simulation values, excessive stretch, penetrations, instability and visible movement. Set thresholds appropriate to garment dimensions, frame rate and collision geometry. A raw intersection count alone can miss a detached garment.
- Verify equip/unequip restores body-region masks and does not reset animation unnecessarily.
- In multiplayer, replicate validated item/slot state through the server; simulate cosmetic cloth locally where appropriate. Do not replicate each vertex or allow visual settings to affect gameplay.
- Report measured, estimated and target values separately. Do not promise AAA output or compatibility without tests.

## Optional tools
MPFB/MakeHuman, MetaHuman, OpenSew 2 or equivalent tailoring workflows, Blender specialist skills and Unreal Chaos Cloth are options, not bundled dependencies. Review licenses, scripts and versions before installing anything. Do not request or expose credentials. The public skill contains instructions and technical lessons only.
