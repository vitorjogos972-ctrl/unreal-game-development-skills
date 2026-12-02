# Performance and graphics scalability

## Benchmark protocol
Declare hardware, driver, engine version, build type, scene, route, camera, quality preset, output and internal resolution, AA/upscaling, FPS cap, VSync and warmup. Confirm actual viewport dimensions; offscreen rendering may ignore requested window sizes.

Measure warmed stationary viewpoints and repeatable moving routes. Report mean FPS, frame-time p95/p99, clearly defined 1% low, fraction of frames above budget, GPU/game/render thread times, memory and relevant draw/instance statistics. Repeat milestone measurements and label run-to-run variation. A 60 FPS target corresponds to about 16.67 ms per frame; high averages alone do not demonstrate stability.

Use uncapped runs when investigating throughput, and controlled capped runs when studying pacing; explicitly distinguish the two. A prior DX12 test showed artificial stalls disappearing under a cap, but that is not a universal rule. Do not compare capped and uncapped results as equivalent. Confirm visible content; missing foliage can make invalid results look fast.

## Quality tiers
Set project-specific Low/Medium/High/Ultra targets. Use LODs, impostors, culling, texture streaming, shader variants, scalable shadows, foliage density and effects. Evaluate Lumen, Nanite, VSM, volumetrics and other advanced features against alternatives. Do not claim support or validation without compatible hardware. Keep gameplay-critical collision, spawn rules and telegraphs consistent across tiers.

Profile client and server separately. Render benchmarks cannot establish multiplayer scalability. Uncooked editor-game memory and packaged-game memory are not interchangeable.
