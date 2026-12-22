# Structural Collapse Engine (`minecraftica_collapse`)

**Opt-in Structural Collapse, Built-In Zero-Command Console, Explorable Ruins & Blueprint Restoration for Minecraft 1.20.1 & 1.21.1**
**可选物理结构坍塌、零指令内置控制台与勘测仪、可探索废墟与一键蓝图复原（零前置单 JAR）**

[![Exhibition Portal](https://img.shields.io/badge/Portal-minecraftica.github.io-1D9A5C)](https://minecraftica.github.io) [![Latest Release](https://img.shields.io/github/v/release/Minecraftica/structural-collapse?include_prereleases&label=Release)](https://github.com/Minecraftica/structural-collapse/releases)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1%20%7C%201.21.1-4c9a2a)](https://github.com/Minecraftica/structural-collapse/releases)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20(No%20KFF)-0b7285)](#installation--安装方式)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-555555)](LICENSE)

> **Release Portal Notice / 仓库说明**: This repository is the official public release hub, documentation portal, and issue tracker for **Structural Collapse Engine**. Compiled zero-dependency single JARs are published under [GitHub Releases](https://github.com/Minecraftica/structural-collapse/releases); source code remains private (`All Rights Reserved`).

---

## Visual Showcase · 实机画面

### Built-In Zero-Command UI, Pillar X-Ray & Construction Edit Mode (`v0.1.0-beta.4` · MC 1.21.1)

| Smart Building Detection & Pillar X-Ray (智能单点认楼与承重柱透视) | Construction Edit Mode & Damaged Pillars (施工编辑模式与绿/黄/红受损柱) | Simplified Quick Presets & Collapsible Advanced Tuning (三档快捷卡与折叠高级调参) |
| :---: | :---: | :---: |
| ![Surveyor HUD](media/surveyor-hud-wireframes.png) | ![Edit Mode & Pillar Stress](media/edit-mode-damaged-pillars.png) | ![Physics Spectrum](media/console-physics-spectrum.png) |

### Live Collapse Physics (`MC 1.20.1` · 24-Mod Co-Load with Embeddium, Oculus, VS2, Create 6 & Spatial Zone Rules)

| Tower Asymmetric Topple (高塔偏心倾倒) | Apartment Center-Bay Cave-In (公寓中部局部塌陷) | Viaduct Grounded Slope Ramp (高架桥贴地真斜坡) |
| :---: | :---: | :---: |
| ![Tower Topple](media/tower-topple.png) | ![Apartment Cave-In](media/apartment-cavein.png) | ![Viaduct Ramp](media/viaduct-ramp.png) |

---

## Key Features · 核心特性

- **Zero Dependencies (零前置单 JAR)**: Built on `javafml` with relocated internals — drop the single JAR into `mods/`. **No Kotlin for Forge required.**
- **Spotless Rubble Reset & Unified Zone Rules `beta.5` HUD (`NEW in v0.1.0-beta.4` · 复位残块清零与统一编辑 HUD)**:
  - **Zero-Residue Blueprint Restore**: Fixed edge cases where connected blocks (such as iron bars, glass panes, walls, and fences) mutated their neighbor connection properties during demolition and survived `/collapse reset`; reset now cleans neighbor-mutated rubble cleanly by block identity while keeping player-placed chests and replacement blocks 100% protected.
  - **Unified Edit HUD & Coordinate-Card Clearance**: Automatically merges into **`Spatial Zone Rules Engine v0.1.0-beta.5`**'s unified Amber Edit Mode banner when both are installed (zero duplicate stacked banners), gracefully falls back on standalone or older Zone Rules installs, avoids top-left coordinate overlays, and respects F1 HUD hiding.
- **Major Player-UX Overhaul (易用性全面跃升)**:
  - **Smart Single-Click Building Detection (`智能单点认楼` — Default Surveyor Mode)**: Right-click any block on a building to auto-detect its tight 3D footprint and load-bearing pillars in a bright cyan preview; right-click again inside the preview to enroll in 1 click, or press **Shift+Left-click air** to toggle back to classic **A..B** manual box selection.
  - **Aim-Target Auto-Focus & 1-Click Ruin Quick-Rewind**: Opening the Console automatically focuses the building you're aiming at and the zone you're standing in; **Shift+Left-click** while aiming at a ruined building (or press the Quick Rewind keybind) restores it instantly without opening the modal!
  - **3D Load-Bearing Pillar X-Ray & Live Stress Colors**: Holding the Surveyor reveals each standing building's load-bearing pillars color-coded live by remaining integrity (**Emerald ≥75% · Amber 35–74% · Crimson <35%**).
  - **Construction Edit Mode (`施工编辑模式` — Swap Pillars Without Collapsing!)**: Toggle Edit Mode on any collapse zone (`/collapse zone edit <id> toggle` or Console button) — or inherit it automatically from **`Spatial Zone Rules Engine v0.1.0-beta.5`** — to pause collapse & placement locks while remodeling. Exiting Edit Mode automatically rescans connected standing blocks to refresh blueprints and pillars!
  - **Hand-Break Auto-Discovery & Container/Chest Protection**: Breaking structural blocks by hand inside a collapse zone now auto-discovers buildings just like explosions (while ignoring grass/dirt/flowers cleanly). Chests, furnaces, barrels, beds, and signs (`BlockEntity`) are safely skipped so player loot is **100% preserved** across collapse and restoration!
  - **Streamlined Console + Unsaved Draft Guard + 100% Bilingual Feedback**: Zones tab leads with 3 instant preset cards (**Scripted Cinema 0.0 / Balanced Hybrid 0.5 / Full Shatter 1.0**) + the Hero Physics Spectrum slider, folding 15 advanced parameters behind an expandable drawer; unsaved edits show a crisp `*` guard with confirmation on discard; all 183 server & client messages are localized in English & Chinese.
- **Strict Opt-In & Safe by Default (严格按需启用)**: Nothing collapses unexpectedly in your survival world until you enroll a building or define a collapse physics zone.
- **Structural Support & Failure Solver (结构承重与力学求解)**:
  - 6-neighbor connectivity analysis & asymmetric support/cantilever tipping moment
  - Mid-air flexural bending fracture for tall slender towers
  - Localized center-bay `PANCAKE_CAVE_IN` on wide multi-bay buildings (flanking wings stay standing!)
  - Grounded `RESTING_SLOPE` bridge/viaduct ramps with invisible 1/8-block walkable collision proxies
  - 90°-transposed explorable ruins with material-conservation accounting & classic rubble mounds
- **One-Click Blueprint Restoration (蓝图持久化与一键复原)**: Compressed snapshots survive world restarts; restore structures from the Console or `/collapse reset <id|all>`.
- **First-Class Mod Compatibility (一等生态兼容)**:
  - **Valkyrien Skies 2 / Clockwork / Eureka**: Shipyard isolation ensures physics ships & vehicles are never accidentally enrolled or collapsed.
  - **Create 6 / Flywheel / Pistons**: Slope proxy blocks carry `create:non_movable`, `forge:relocation_not_supported` / `c:relocation_not_supported`, and `minecraft:wither_immune` tags without breaking batch rendering.
  - **Embeddium / Sodium & Oculus / Iris**: Moving-block `DefaultVertexFormat.BLOCK` rendering matches static chunk lighting identically, avoids duplicate shadow-pass rendering, and synchronizes async chunk-rebuild handoffs.
  - **Spatial Zone Rules Engine ([`minecraftica_zone_rules`](https://github.com/Minecraftica/spatial-zone-rules))**: Optional zero-dependency soft bridge — `L0` protected safe havens automatically veto collapses, and low/high gravity zones dynamically modulate toppling acceleration.

---

## Installation · 安装方式

1. Download the matching JAR from [GitHub Releases](https://github.com/Minecraftica/structural-collapse/releases):
   - **MC 1.20.1 (Forge 47.x / NeoForge 47.1.x)**: `minecraftica_collapse-<version>+mc1.20.1-forge-neoforge.jar` (Java 17+)
   - **MC 1.21.1 (NeoForge 21.1.x)**: `minecraftica_collapse-<version>+mc1.21.1-neoforge.jar` (Java 21+)
2. Place the JAR into your `mods/` folder (required on both server and client).
3. No extra library mods are needed. Verify optional checksums against `SHA256SUMS.txt`.

---

## Quick Start · 快速上手

### Option A: Zero-Command In-Game UI (Recommended · 推荐零指令操作)
1. Grab **Collapse Surveyor (`结构坍塌勘测仪`)** from the Creative *Tools & Utilities* tab (requires OP level 2 for server mutations).
2. **Smart Single-Click Enroll**: Right-click any building block to preview its auto-detected bounds & pillars, then right-click again to enroll (`Shift+Left-click` air switches to classic A..B box selection).
3. **Shift+Right-click** (or right-click air) to open the **Structural Collapse Console** — spawn showcase buildings (`+ 示例高塔 / 公寓 / 高架桥`), create a 64m collapse zone, pick from 3 instant physics cards, or toggle **Edit Mode (`编辑模式`)** to swap pillars freely without collapsing.
4. Break load-bearing columns, detonate TNT, or click **Sever Pillar (`切断承重柱`)** — then aim at the ruins and press **Shift+Left-click** (or click **Restore**) anytime to rewind pixel-for-pixel with all chests/items untouched!

### Option B: Server Commands (OP Level 2 · 服务端指令)

```mcfunction
# 1. Spawn built-in showcase structures (tower / apartment / viaduct)
/collapse sample tower demo_tower
/collapse sample apartment demo_apt
/collapse sample viaduct demo_viaduct

# 2. Sever supports to trigger structural analysis & realistic collapse
/collapse sever demo_tower west
/collapse sever demo_apt center
/collapse trigger demo_viaduct east

# 3. Restore or unenroll structures
/collapse reset demo_tower
/collapse reset all
/collapse unenroll demo_tower

# 4. Enroll any player-built structure (up to 64x96x64)
/collapse enroll <x1> <y1> <z1> <x2> <y2> <z2> my_building

# 5. Create & tune a dynamic collapse zone (auto-enrolls explosion-damaged buildings inside)
/collapse zone add arena -50 60 -50 50 140 50
/collapse zone preset arena heavy_monolith
/collapse zone tune arena physics_blend 0.75
/collapse zone tune arena gravity_scale 0.85
```

**Built-in Zone Presets**: `heavy_monolith`, `director_stage`, `colossal_slowmo`, `fast_breach`, `dramatic_tremor`, `scripted_cinema`, `full_physics_shatter`.

---

## Verified Compatibility Matrix (`v0.1.0-beta.4`)

> **Physics Trilogy Paired Release**: Pair with **`Spatial Zone Rules Engine v0.1.0-beta.5`** and **`Spatial Gravity Fields Engine v0.1.0-beta.1`** for unified Edit Mode HUD banners, L0 safe-haven protection, and dynamic gravity coupling!

| Target | Loader & Java | Verified Scope |
| :--- | :--- | :--- |
| **MC 1.20.1** | Forge `47.3.12` (Java 17) | Standalone server (`8/8`, incl. `neighborRubbleReset`) + **17-mod server co-load (`10/10`)** (`Valkyrien Skies 2.4.11`, `Create 6.0.8`, `Clockwork`, `Eureka`, `Kelvin`, `ModernFix`, `FerriteCore`, `Corpse`, `Curios`, **`minecraftica_zone_rules 0.1.0-beta.5`**) |
| **MC 1.21.1** | NeoForge `21.1.172` (Java 21) | Standalone server (`8/8`, incl. `neighborRubbleReset`) + **L5 Built-In UI, Pillar X-Ray & Edit Mode Visual QA (9 screenshots, Scale 2 & compact Scale 3 `427×240`)** |

*Note: Active external shaderpack ZIP rendering under Oculus and standalone NeoForge 47.1.x runs are community-testing beta targets — please report any findings in [Issues](https://github.com/Minecraftica/structural-collapse/issues).*

---

## License · 许可协议

Copyright © 2026 Minecraftica Team. **All Rights Reserved.** See [LICENSE](LICENSE) for full terms (free for personal play, servers, and Modrinth/CurseForge modpacks).
