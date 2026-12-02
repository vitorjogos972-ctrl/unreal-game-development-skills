# Visual QA and iterative correction

Use a controlled reference → plan → generate → inspect → correct cycle. Capture real engine output, not only DCC renders. Compare identical cameras, time of day, exposure, resolution and quality settings. Neutral lighting helps evaluate materials; gameplay lighting helps evaluate integration.

Prioritize defects:
1. Holes, missing faces, seams, broken terrain and exposed boundaries.
2. Scale, proportions, grounding, pivots and collision.
3. Lighting and exposure.
4. Material plausibility, colors, normal direction and roughness.
5. Repetition, unnatural distribution and silhouettes.
6. Fine details.

Fix the cause, then rerun the smallest meaningful comparison. Inspect each image; a metric cannot establish artistic quality by itself. Record up to five main issues per iteration, screenshots, measured changes and unresolved limitations. A viewport capture is not evidence of gameplay responsiveness, collision or stable performance unless those were tested.

Blender and Unreal tone mapping may differ; compare under controlled color management rather than demanding identical raw pixels.
