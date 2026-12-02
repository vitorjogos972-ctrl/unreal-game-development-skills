# Technical lessons from prior project experiments

These are observations from a private Blender/Unreal production pilot, not independently reproduced universal engine behavior. Confirm in your installed versions. Private helper scripts, maps and assets are not included.

## Import and animation
- A static FBX arrived 100× too small when scene-unit conversion was off. Matching FBX export/import unit flags resolved the test; validate with known dimensions.
- Reimport can retain old settings. Test fresh imports at temporary paths; do not delete referenced production assets.
- Interchange and classic FBX differed in UCX handling and import options in the tested setup. Confirm actual convex collision and importer settings.
- A skeletal root scale of 100 caused major retarget displacement despite correct-looking geometry. Centimeter authoring and root scale 1 resolved the tested workflow.
- Scripted skeletal import may not save skeleton and physics packages automatically. Save and reopen. Python property access can return copies (material slots, blend-space samples); read back changes.
- Retarget batch APIs may support clips but not animation blueprints; verify supported asset types.

## Materials and terrain
- In a tested Python material API, TextureSample input was `Tex`; alpha needed the explicit `A` output rather than the default RGB. Parameter sampler types must match textures.
- `LayerBlendInput` initialization and editor properties were version-sensitive. Check signatures and compile logs.
- For foliage, verify two-sided normals (including backface sign), imported normals and vertex colors. A prior BYTE_COLOR/CORNER + sRGB FBX path worked for some assets; another export path lost vertex color. Never assume all exporters behave identically.
- `PerInstanceFadeAmount` was 1 when visible, 0 at cutoff; reversing it made foliage disappear and invalidated benchmarks.
- Set material usage flags before graph construction where possible; changing flags while shaders compiled caused a crash in one test.
- Landscape layer overrides and per-LOD overrides interact; verify actual variants. A paint layer appeared as the wrong material and was removed pending diagnosis.
- Avoid wrapping thermal erosion across boundaries; use bounded padding. High-frequency erosion can create visible grooves; test coarser resolution and smoothing.
- Place water surfaces against actual terrain geometry; check shoreline intersection and drainage, not just height at the center.

## Editor automation and QA
- Heavy startup maps and loading multiple worlds in one editor process caused intermittent crashes in the pilot. Prefer controlled startup and isolated runs where necessary.
- Require fresh success markers and output timestamps; do not read a stale report as a new test.
- Offscreen resolution flags did not set the actual viewport in a test. Verify viewport dimensions before sampling; use supported runtime resolution controls if needed.
- Shader complexity debug views did not appear in one offscreen game capture. Verify that the requested view mode actually took effect.
- LFS lockable/read-only files can prevent Unreal saving while automation continues. Check logs, status and reopened assets. Do not disable team locking policies without permission.
- Engine configuration can contain generated security tokens. Keep secrets in appropriate ignored local configuration; scan staged diffs and revoke any exposed credentials.
- Runtime collision may differ from editor traces; verify in game. Use stable geometry queries for editor placement if needed.
- FPS caps, foliage visibility, shader warmup and internal resolution substantially affected measured performance. See the benchmark protocol.

## Modeling
- Match wood grain to UV orientation; inspect end grain and seams. Verify shader node creation in the installed Blender version.
- Check rotation conventions before procedural placement.
- Recessed infill, eaves, closed floor edges and actual foundations improve architectural readability.
- Garments derived directly from the body can inherit anatomical normals and unwanted contours. Clear inappropriate custom normals and model independent volume; see companion character skill.
