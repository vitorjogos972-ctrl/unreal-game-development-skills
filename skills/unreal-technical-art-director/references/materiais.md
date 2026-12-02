# Material architecture

Use editable master materials, functions and material instances. Create separate masters when shading/blend models differ; prefer parameters for variation. Group parameters clearly. Preserve asset references when rebuilding graphs.

## Surface and landscape materials
- Share samplers where appropriate, monitor platform limits and test compiled permutations.
- Document channel packing explicitly. Example ORH: R occlusion, G roughness, B height; linear mask data, not sRGB.
- Verify normal-map conventions: OpenGL-to-DirectX conversion may require flipping green; do not flip twice.
- Choose texture resolution from texel density, camera distance, memory budget and visual tests, not a fixed universal 1K/2K limit.
- Avoid visible repetition using two distance-dependent scales, rotated sampling, macro noise, height-aware blending and slope-aware projection.
- Evaluate biplanar/triplanar projection cost and normal transforms. Restrict expensive features to components or variants where needed, when supported.
- Profile actual Landscape components and permutations rather than assuming all layers cost the same everywhere. Preview statistics alone are insufficient.
- For foliage, verify two-sided lighting, alpha masks, vertex color, wind, distant fade and material usage flags before scaling up.
- Diagnose pink/default/checkerboard materials using compile logs and screenshots after shader warmup; isolate switches in minimal tests.
- Do not hide geometry or color defects with bloom, fog or excessive roughness changes.
