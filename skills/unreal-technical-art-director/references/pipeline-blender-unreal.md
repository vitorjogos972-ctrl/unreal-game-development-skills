# Blender → Unreal export contract

Blender handles geometry, rigs, animation, UVs and baking; Unreal handles final materials, lighting, Landscape, gameplay and world assembly. Export individual reusable assets or modular kits, not an entire world as a single mesh.

## Coordinate and scale validation
- Example static-mesh pipeline: Blender meters (unit scale 1.0), Unreal centimeters. For a world convention of Blender X east/Y north/Z up and corresponding handedness conversion, one tested mapping is (100x, -100y, 100z) cm and yaw = -degrees(z rotation). Verify with an asymmetric axis marker; import settings can change this mapping.
- In a prior static FBX workflow, `axis_forward=-Z`, `axis_up=Y`, `apply_unit_scale=True`, `apply_scale_options=FBX_SCALE_UNITS`, with classic Unreal import `convert_scene=True` and `convert_scene_unit=True`, corrected a 100× mismatch. Do not apply blindly to skeletal meshes.
- For skeletal FBX, a centimeter-authored scene (`scale_length=0.01`, geometry transformed consistently, root scale 1, tested export `FBX_SCALE_NONE`) avoided retarget scale failures. Verify root transform, reference pose and an actual animated clip.
- Verify import settings for the active importer (classic FBX vs Interchange). Check bounds in centimeters, orientation, pivots, imported normals, sockets, material slots and UCX collision.
- Preserve existing assets and references when reimporting. If testing fresh import options, use a disposable asset path.

## Pivots and manifests
Architectural pivots: base and logical snap point. Instances: consistent model transforms; record per-instance transforms separately. Store asset identifier, source/author/license, export hash, source and destination transform, bounds, triangle count, slots and textures. Record whether conversion involves non-uniform transforms.

## Validation
Test one static mesh with known dimensions and one skeletal mesh before batch export. Compare source vs imported bounds with a declared tolerance. Validate collision using runtime traces and a player capsule. Save related skeleton, physics and material packages and reopen the editor if needed to confirm persistence.
