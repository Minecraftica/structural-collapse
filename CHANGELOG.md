# Changelog

## `v0.1.0-beta.2` (2026-12-20)

Major player-experience update introducing a **complete zero-command in-game UI & interaction closed loop** across **MC 1.20.1** and **MC 1.21.1**.

### Highlights
- **New Item — Collapse Surveyor (`minecraftica_collapse:collapse_surveyor`)**:
  - Custom `16×16` pixel-art item available in Creative *Tools & Utilities* and *Operator Utilities*.
  - Left-click sets Corner A (block break cancelled client-side), Right-click sets Corner B, and Shift+Right-click (or air Right-click) opens the Console.
- **New Native UI — Obsidian Precision 3-Tab Collapse Console (`CollapseConsoleScreen`)**:
  - **Structures & Demos**: One-click sample builders (`Tower`, `Apartment`, `Viaduct`), A..B enrollment & unenrollment (`/collapse unenroll` also added), direction selector, pillar severing, forced trigger, and single/all blueprint restore.
  - **Zones & Physics**: Create zones from A..B or around the player (`64m`), switch 7 built-in presets, and tune parameters with custom `ObsidianSlider` controls (zero thumb-over-text overlap) and the **Hero multi-stop Physics Spectrum gradient rail** (`0.0` Scripted Cinema ↔ `1.0` Full Physics Shatter).
  - **Display & Quick-Start Guide**: Client display toggles plus an in-game 4-step zero-command workflow guide.
  - Responsive layout tested cleanly at both GUI Scale 2 and compact 720p Auto GUI Scale 3 (`427×240`) with full vanilla hotbar clearance.
- **3D Wireframes & Pixel-Snapped 2D Projected HUD Pills (`CollapseBoundsVisualizer`)**:
  - Oculus shadow-pass safe 3D bounding boxes for A..B selection, enrolled structures, and physics zones.
  - 3D-to-2D projected integer-pixel Obsidian callout pills with solid `2 GUI px` color-coded left accent bars and automatic 2D AABB anti-overlap separation; hidden automatically during active collapses and modal screens.
- **Mods List Config & Keybindings**:
  - Added `CollapseClientSettingsScreen` hooked into the Forge (`1.20.1`) and NeoForge (`1.21.1`) Mods List Config button, plus assignable keybinds (`Open Console`, `Cycle 3D Preview`).
- **Server-Authoritative Networking & Bilingual Localization**:
  - OP level 2 validated actions over NeoForge `CustomPacketPayload` (`1.21.1`) and Forge `SimpleChannel` (`1.20.1`), with full `en_us` and `zh_cn` localization parity.

---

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
