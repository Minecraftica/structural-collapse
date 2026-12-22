# Changelog

## `v0.1.0-beta.4` (2026-12-22)

Physics Trilogy polish & unification release synchronized with **`Spatial Zone Rules Engine v0.1.0-beta.5`** across **MC 1.20.1** and **MC 1.21.1**.

### Highlights / 更新亮点
- **Zero-Residue Blueprint Rubble Cleanup (`neighborRubbleReset` · 复位残块彻底清零)**:
  - Fixed an edge case where neighbor-connected rubble blocks (such as `iron_bars`, glass panes, walls, and fences) whose blockstate connection flags mutated during collapse survived `/collapse reset`.
  - Reset now matches expected rubble by block identity while preserving player-placed replacement blocks and `BlockEntity` containers/inventories 100% untouched.
- **Unified Edit HUD Deduplication, Coordinate-Card Avoidance & F1 Suppression**:
  - Added an optional reflective bridge into **`Spatial Zone Rules Engine v0.1.0-beta.5`** (`isUnifiedEditHudActive` / `activeEditHudBottomY`) to suppress duplicate Amber Edit Mode banners when standing inside a Zone Rules edit volume, with safe fallback when Zone Rules is absent or older.
  - Surveyor & Edit Mode HUD pills now respect the top-left `192×40` coordinate-card safe zone, stack cleanly below Zone Rules banners, and hide cleanly when pressing **F1** (`hideGui`).
- **Verification**:
  - Passed 26 Java 17 core suites, 8/8 standalone JAR audits (0 Kotlin ABI leaks), 8/8 standalone FML server smokes on BOTH `1.20.1` and `1.21.1` (both asserting `neighborRubbleReset: true` with connected iron bars cleared and replacement blocks/chests preserved), and 10/10 `MC 1.20.1` **17-mod co-load smoke** paired with **`minecraftica_zone_rules 0.1.0-beta.5`**.

---

## `v0.1.0-beta.3` (2026-12-22)

Major usability, builder-workflow, and visual feedback upgrade across **MC 1.20.1** and **MC 1.21.1**.

### Highlights / 更新亮点
- **Hand-Break Auto-Discovery & BlockEntity Loot Safety (防坑与容器保护)**:
  - Hand-mining structural blocks inside a collapse zone now automatically discovers & snapshots buildings before the block breaks (matching explosion discovery), while filtering out natural terrain, grass, and flowers so players never see false error spam.
  - Buildings containing chests, furnaces, barrels, beds, or signs (`BlockEntity`) are no longer silently rejected: container blocks are cleanly skipped during enrollment, collapse, and blueprint restoration so **100% of player items remain untouched**.
  - Genuine discovery rejections now display clear, rate-limited bilingual ActionBar explanations.
- **Construction Edit Mode (`施工编辑模式` — 换柱不倒 + 退出自动刷新蓝图)**:
  - Added per-zone Edit Mode (`/collapse zone edit <id> <on|off|toggle>` + Console toggle) and automatic optional soft-bridge integration with **`Spatial Zone Rules Engine v0.1.0-beta.4`** (`isEditModeAt`).
  - While Edit Mode is active, collapse evaluation, auto-discovery, placement restrictions, and piston locks are cleanly paused so players can swap pillars and remodel freely.
  - Exiting Edit Mode automatically rescans connected standing blocks to refresh blueprints & load-bearing pillars while preserving sample landing modes and ignoring disconnected neighboring structures.
- **Surveyor Overhaul — Smart Single-Click Detection, Aim-Target & Quick Rewind (勘测仪质变)**:
  - **Smart Single-Click Detection (`智能单点认楼`, default mode)**: Right-click any structural block to highlight the auto-detected building bounds & pillar count in bright cyan; right-click again within 15s to confirm enrollment, or press `Shift+Left-click` air to switch back to classic `A..B` box selection.
  - **Aim-Target & Instant Rewind**: Opening the Console pre-selects the aimed structure & current zone; `Shift+Left-click` aiming at a ruin (or pressing the new Quick Rewind keybind) immediately restores it without opening the Console.
- **3D Load-Bearing Pillar X-Ray & Live Stress Colors (承重柱透视与受力变色)**:
  - Holding the Surveyor displays standing load-bearing pillar boxes color-coded live by remaining integrity (**Emerald ≥75% · Amber 35–74% · Crimson <35%**), alongside Construction Amber Edit Mode wireframes and a top-center HUD status pill.
- **Streamlined Console, Unsaved Draft Guard & 100% Bilingual Feedback**:
  - Zones tab now features **3 instant preset cards** (`Scripted Cinema 0.0` / `Balanced Hybrid 0.5` / `Full Shatter 1.0`) + the Hero Physics Spectrum slider, with 15 fine-grained parameters tucked into a clean collapsible drawer (`1/8` centered pagination).
  - Unsaved parameter edits show a high-contrast white + amber `*` Apply button and confirmation guard (canceling cleanly restores selector state); active slider dragging/text entry defers background refreshes.
  - Added per-player 500ms sync rate-limiting and server-side zone/structure caps; 100% of server feedback is now localized across **183 matching `en_us` / `zh_cn` keys**.
- **Verification**:
  - Passed 8/8 standalone JAR audits, 8/8 FML server smoke checks on BOTH `1.20.1` and `1.21.1` (including chest-with-7-diamonds preservation across collapse & reset), 10/10 `MC 1.20.1` 17-mod co-load checks with **`minecraftica_zone_rules 0.1.0-beta.4`**, and 9-screenshot `MC 1.21.1` independent blind visual QA (`PASS`).

---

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
