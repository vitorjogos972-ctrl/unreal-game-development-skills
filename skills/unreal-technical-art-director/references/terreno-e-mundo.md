# Terrain and procedural worlds

## Heightmaps and Landscape
Record source resolution, orientation, sample spacing, elevation range and units. Export supported 16-bit heightmaps and appropriately formatted weight maps. Preserve source samples when resampling; quantify interpolation and quantization error. Choose valid Landscape section/component dimensions from the target Unreal documentation. Example: 63 quads × 2 sections per axis × 8 components gives 1009 vertices per side. Verify vertical scale, actual world bounds, seams and collision.

Use edit layers or other reversible approaches for terrain changes. Editor APIs vary by version; confirm availability rather than assuming Python can create or edit every Landscape feature. Test C++ tooling in a sandbox if needed. Keep low-resolution surroundings or a suitable horizon for isolated regional prototypes.

## Distribution
Use reproducible seeds and meaningful rules: slope, soil, moisture, altitude, rivers, road buffers, buildings, density and natural clusters. Avoid uniform scattering; mix sizes, allow empty clearings and transitional areas. Ground assets properly. Preserve collision and routes. Use instancing, HISM or PCG when measured benefits justify them; document whether generation is editor-time or runtime.

Plan habitats, settlements, resources and points of interest with the environment, not as arbitrary spawn coordinates. Keep ecology metadata and server-controlled spawn logic separate from cosmetic procedural placement. World Partition, HLOD and streaming are scale-dependent decisions; prototype before expanding.

## Optimization
Analyze layers actually used by components. Move repeated calculations into shared functions where possible; test static switches for absent features and simpler distant material variants. Per-component overrides may supersede per-LOD settings; inspect the effective material. Measure shader costs in runtime scenes. Avoid wrapping terrain erosion across map edges (e.g. unpadded array rolls). Compare water, roads, soil and rock transitions at player height. Check navigation and collision after changing slopes or topology.
