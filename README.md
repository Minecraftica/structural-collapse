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

### Built-In Zero-Command UI & Surveyor Tool (`v0.1.0-beta.2` · MC 1.21.1)

| Collapse Surveyor & 2D Projected HUD Pills (勘测仪选区与 1:1 投影铭牌) | Structures & One-Click Demos Console (建筑登记与示例演示控制台) | Zones & Hero Physics Spectrum Tuning (区域物理光谱与精细调参) |
| :---: | :---: | :---: |
| ![Surveyor HUD](media/surveyor-hud-wireframes.png) | ![Structures Console](media/console-structures.png) | ![Physics Spectrum](media/console-physics-spectrum.png) |

### Live Collapse Physics (`MC 1.20.1` · 24-Mod Co-Load with Embeddium, Oculus, VS2, Create 6 & Spatial Zone Rules)

| Tower Asymmetric Topple (高塔偏心倾倒) | Apartment Center-Bay Cave-In (公寓中部局部塌陷) | Viaduct Grounded Slope Ramp (高架桥贴地真斜坡) |
| :---: | :---: | :---: |
| ![Tower Topple](media/tower-topple.png) | ![Apartment Cave-In](media/apartment-cavein.png) | ![Viaduct Ramp](media/viaduct-ramp.png) |

---

## Key Features · 核心特性

- **Zero Dependencies (零前置单 JAR)**: Built on `javafml` with relocated internals — drop the single JAR into `mods/`. **No Kotlin for Forge required.**
- **Zero-Command In-Game Closed Loop (`NEW in v0.1.0-beta.2` · 零指令玩家闭环)**:
  - **Collapse Surveyor (`minecraftica_collapse:collapse_surveyor`)**: Found in Creative *Tools & Utilities* / *Operator Utilities*. Left-click a block to set Corner A (block break cancelled), Right-click to set Corner B, and **Shift+Right-click** (or air Right-click) to open the native **Structural Collapse Console**.
  - **3-Tab Obsidian Precision Console**: Spawn built-in showcase structures (`Tower`, `Apartment`, `Viaduct`), enroll/unenroll A..B selections, sever pillars, trigger collapses, restore original blueprints, tune physics zones on the **Hero Physics Spectrum** (`0.0` Scripted Cinema ↔ `1.0` Full Physics Shatter), and follow the built-in 4-step Quick-Start Guide.
  - **3D Wireframes + Pixel-Snapped HUD Callout Pills**: Crisp 1:1 projected Obsidian badges with color-coded left accent bars and automatic 2D overlap separation — Oculus shadow-pass safe and automatically hidden during live collapses and modal screens.
  - **Mods List Config & Keybindings**: Open local display settings directly from the Forge/NeoForge Mods list or assign custom keybinds (`Open Console`, `Cycle 3D Preview`).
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
2. **Shift+Right-click** (or right-click air) to open the **Structural Collapse Console**, then click **`+ 示例高塔` / `+ 示例公寓` / `+ 示例高架桥`** to spawn a ready-to-test building in front of you.
3. Or Left-click Corner A & Right-click Corner B on any building you built, then click **Enroll Selection (`登记选区建筑`)**.
4. Break load-bearing columns, detonate TNT, or click **Sever Pillar (`切断承重柱`)** — and click **Restore (`复原选中建筑`)** anytime to reset pixel-for-pixel!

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

## Verified Compatibility Matrix (`v0.1.0-beta.2`)

| Target | Loader & Java | Verified Scope |
| :--- | :--- | :--- |
| **MC 1.20.1** | Forge `47.3.12` (Java 17) | Standalone server + client + **17-mod server & 24-mod client compat** (`Embeddium 0.3.31`, `Oculus 1.8.0`, `Valkyrien Skies 2.4.11`, `Create 6.0.8`, `Clockwork`, `Eureka`, `Kelvin`, `ModernFix`, `FerriteCore`, `Corpse`, `Curios`, `minecraftica_zone_rules 0.1.0-beta.2`) |
| **MC 1.21.1** | NeoForge `21.1.172` (Java 21) | Standalone server + live graphical client + **L5 Built-In UI Visual QA (Scale 2 & compact Scale 3 `427×240`)** |

*Note: Active external shaderpack ZIP rendering under Oculus and standalone NeoForge 47.1.x runs are community-testing beta targets — please report any findings in [Issues](https://github.com/Minecraftica/structural-collapse/issues).*

---

## License · 许可协议

Copyright © 2026 Minecraftica Team. **All Rights Reserved.** See [LICENSE](LICENSE) for full terms (free for personal play, servers, and Modrinth/CurseForge modpacks).
