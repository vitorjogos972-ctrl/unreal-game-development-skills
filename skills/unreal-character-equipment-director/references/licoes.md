# Character, clothing and cloth lessons

The following observations come from a prior private production pilot. Verify against current Blender, Unreal and add-on versions. Example thresholds are starting points, not guarantees.

## Body, skin and hair
- MetaHuman creation exposed editable parameters in the tested environment, but assembly required authenticated cloud services. Do not bypass login or assume headless automation.
- A small head UV island limited facial detail; a dedicated head UV/material increased texel density. Preserve mouth interior UVs and check seams. Layer skin features using 3D position where useful; avoid artificial straight beard edges or exaggerated eye creases.
- Inspect eye/cornea geometry and shader separation. Calibrate skin color and subsurface under neutral and gameplay light.
- Hair strands grown along surface normals produced spiky results in a short hairstyle. Directional hair cards in layers, trimmed around ears/nape, with gradual root alpha gave a better pilot result.

## Clothing and boots
- Keep fitting mannequins consistent with the final body. The tested OpenSew workflow used expected bone/group names and arm pose; hidden helper geometry distorted measurements.
- Overlapping jacket panels and stacked sleeves crumpled; separate tunic panels and sleeveless outer layers were useful alternatives. Fit clearance by garment type rather than applying a single percentage globally.
- Shrinkwrap against already thickened double surfaces flattened sleeves. Fit against the appropriate pre-thickness surface first, then add thickness; uniform offsets can create thin-triangle spikes.
- Close only unintended small holes; preserve neck, wrist and other intended openings. Blender operations may require the correct active object, not just context overrides.
- Boots benefited from a shaft built with smoothed calf rings and a shoe built in heel-to-toe sections, rather than inflating foot geometry (which exposed toe shapes).

## Chaos Cloth: legacy skeletal-section workflow
- In one Unreal editor implementation, binding cloth (`BindToSkeletalMesh`) within a single `FScopedSkeletalMeshPostEditChange` and recording section data in `UserSectionsData` preserved binding and mapping. Test the active API; the modern Panel Cloth workflow may differ.
- Regenerating LODs after binding removed the tested attachment. Plan LOD generation before binding or explicitly rebuild and validate cloth mappings for every intended LOD.
- Reimport retained previous slots and LODs; choose actual section indices, not assumed indices.
- A Leader Pose follower created a simulation but did not produce usable cloth data; Copy Pose From Mesh resolved that case.
- Reading `GetCurrentClothingData_GameThread` required `bWaitForParallelClothTask` in the tested setup. Use safe synchronization and measure its cost.
- Automatic Physics Asset shapes were oversized. Fit anatomical collision proxies and include relevant collision bones in the evaluated pose; test armor and garment combinations.
- Direct cloth simulation on a single render section worked in the pilot. A separate low-resolution proxy mapping was not validated; treat it as a future experiment rather than an established recipe.

## Measurement examples
Require zero NaNs, no sustained penetrations, controlled stretch and movement without explosive resets. A prior cape test used example tolerances of mean penetration ≤1% during running and brief peaks ≤3%, zero at rest, and maximum anchor-to-particle distance no more than cape length plus 15 cm. These are not universal acceptance thresholds; tune to mesh, collider, movement and measurement method. Compare still vs running vs jumping drape and inspect captures directly.
