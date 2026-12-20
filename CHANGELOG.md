# Changelog

## `v0.1.0-beta.1` (2026-12-20)

First public beta release of **Structural Collapse Engine** (`minecraftica_collapse`) for **MC 1.20.1** and **MC 1.21.1**.

### Highlights
- **Zero-Dependency Single JARs**: Relocated internal runtime (`javafml`, no Kotlin for Forge required) for MC `1.20.1` (Forge 47 / NeoForge 47.1, Java 17) and MC `1.21.1` (NeoForge 21.1, Java 21).
- **Structural Solver & Collapse Modes**:
  - 6-neighbor support analysis, asymmetric pillar/cantilever toppling, mid-air flexural fracture, and localized center-bay `PANCAKE_CAVE_IN`.
  - 90°-transposed explorable ruins with material conservation, classic rubble mounds, and grounded `RESTING_SLOPE` ramps with invisible 1/8-block collision proxies.
  - Persistent blueprint restoration (`/collapse reset <id|all>`).
  - 7 zone presets (`heavy_monolith`, `director_stage`, `colossal_slowmo`, `fast_breach`, `dramatic_tremor`, `scripted_cinema`, `full_physics_shatter`) and continuous `physics_blend` (`0.0`..`1.0`).
- **Rendering & Ecosystem Polish**:
  - Uses moving-block `DefaultVertexFormat.BLOCK` render types (`solid` / `cutoutMipped` / `translucentMovingBlock`) for chunk-matched shading across Vanilla, Embeddium, and Oculus.
  - Frame-accurate async chunk handoff for Vanilla & Embeddium/Sodium, synchronous mesh baking for medium buildings (`<= 1,800` cells), and smooth pancake ground compression.
  - Verified server + client co-load compatibility with Valkyrien Skies 2, Create 6, Clockwork, Eureka, Kelvin, Embeddium, Oculus, ModernFix, FerriteCore, and `minecraftica_zone_rules`.
