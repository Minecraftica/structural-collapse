# Structural Collapse Engine (`minecraftica_collapse`)

**Opt-in Structural Collapse, Explorable Ruins & Blueprint Restoration for Minecraft 1.20.1 & 1.21.1**
**可选物理结构坍塌、可探索废墟与一键蓝图复原（零前置单 JAR）**

[![Latest Release](https://img.shields.io/github/v/release/Minecraftica/structural-collapse?include_prereleases&label=Release)](https://github.com/Minecraftica/structural-collapse/releases)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1%20%7C%201.21.1-4c9a2a)](https://github.com/Minecraftica/structural-collapse/releases)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20(No%20KFF)-0b7285)](#installation--安装方式)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-555555)](LICENSE)

> **Release Portal Notice / 仓库说明**: This repository is the official public release hub, documentation portal, and issue tracker for **Structural Collapse Engine**. Compiled zero-dependency single JARs are published under [GitHub Releases](https://github.com/Minecraftica/structural-collapse/releases); source code remains private (`All Rights Reserved`).

---

## Visual Showcase · 实机画面

*Captured live in-game on MC 1.20.1 (Forge 47.3.12) running alongside **Embeddium 0.3.31 + Oculus 1.8.0 + Valkyrien Skies 2 + Create 6 + Spatial Zone Rules**.*

| Tower Asymmetric Topple (高塔偏心倾倒) | Apartment Center-Bay Cave-In (公寓中部局部塌陷) | Viaduct Grounded Slope Ramp (高架桥贴地真斜坡) |
| :---: | :---: | :---: |
| ![Tower Topple](media/tower-topple.png) | ![Apartment Cave-In](media/apartment-cavein.png) | ![Viaduct Ramp](media/viaduct-ramp.png) |

---

## Key Features · 核心特性

- **Zero Dependencies (零前置单 JAR)**: Built on `javafml` with relocated internals — drop the single JAR into `mods/`. **No Kotlin for Forge required.**
- **Strict Opt-In & Safe by Default (严格按需启用)**: Nothing collapses unexpectedly in your survival world until you enroll a building (`/collapse enroll`) or define a collapse combat zone (`/collapse zone add`).
- **Structural Support & Failure Solver (结构承重与力学求解)**:
  - 6-neighbor connectivity analysis & asymmetric support/cantilever tipping moment
  - Mid-air flexural bending fracture for tall slender towers
  - Localized center-bay `PANCAKE_CAVE_IN` on wide multi-bay buildings (flanking wings stay standing!)
  - Grounded `RESTING_SLOPE` bridge/viaduct ramps with invisible 1/8-block walkable collision proxies
  - 90°-transposed explorable ruins with material-conservation accounting & classic rubble mounds
- **One-Click Blueprint Restoration (蓝图持久化与一键复原)**: Compressed snapshots survive world restarts; run `/collapse reset <id>` (or `/collapse reset all`) to restore buildings pixel-for-pixel cleanly.
- **Continuous Physics Spectrum & 7 Presets (连续物理光谱与 7 套预设)**: Tune `physics_blend` (`0.0` scripted cinema monolith -> `1.0` full physics shatter), `gravity_scale`, `warning_ticks`, `max_angular_vel`, `dust_scale`, and placement/arrest policies per zone.
- **First-Class Mod Compatibility (一等生态兼容)**:
  - **Valkyrien Skies 2 / Clockwork / Eureka**: Shipyard isolation ensures physics ships & vehicles are never accidentally enrolled or collapsed.
  - **Create 6 / Flywheel / Pistons**: Slope proxy blocks carry `create:non_movable`, `forge:relocation_not_supported` / `c:relocation_not_supported`, and `minecraft:wither_immune` tags without breaking batch rendering.
  - **Embeddium / Sodium & Oculus / Iris**: Moving-block `DefaultVertexFormat.BLOCK` rendering matches static chunk lighting identically, avoids duplicate shadow-pass glass rendering, and synchronizes async chunk-rebuild handoffs.
  - **Spatial Zone Rules Engine ([`minecraftica_zone_rules`](https://github.com/Minecraftica/spatial-zone-rules))**: Optional zero-dependency soft bridge — `L0` protected safe havens automatically veto collapses, and low/high gravity zones dynamically modulate toppling acceleration.

---

## Installation · 安装方式

1. Download the matching JAR from [GitHub Releases](https://github.com/Minecraftica/structural-collapse/releases):
   - **MC 1.20.1 (Forge 47.x / NeoForge 47.1.x)**: `minecraftica_collapse-<version>+mc1.20.1-forge-neoforge.jar` (Java 17+)
   - **MC 1.21.1 (NeoForge 21.1.x)**: `minecraftica_collapse-<version>+mc1.21.1-neoforge.jar` (Java 21+)
2. Place the JAR into your `mods/` folder (required on both server and client).
3. No extra library mods are needed. Verify optional checksums against `SHA256SUMS.txt`.

---

## Quick Start Commands · 快速上手指令（OP 权限 2）

```mcfunction
# 1. Spawn built-in showcase structures (tower / apartment / viaduct)
/collapse sample tower demo_tower
/collapse sample apartment demo_apt
/collapse sample viaduct demo_viaduct

# 2. Sever supports to trigger structural analysis & realistic collapse
/collapse sever demo_tower west
/collapse sever demo_apt center
/collapse trigger demo_viaduct east

# 3. Restore any collapsed structure back to its exact original blueprint
/collapse reset demo_tower
/collapse reset all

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

## Verified Compatibility Matrix (`v0.1.0-beta.1`)

| Target | Loader & Java | Verified Scope |
| :--- | :--- | :--- |
| **MC 1.20.1** | Forge `47.3.12` (Java 17) | Standalone server + client + **17-mod server & 24-mod client compat** (`Embeddium 0.3.31`, `Oculus 1.8.0`, `Valkyrien Skies 2.4.11`, `Create 6.0.8`, `Clockwork`, `Eureka`, `Kelvin`, `ModernFix`, `FerriteCore`, `Corpse`, `Curios`, `minecraftica_zone_rules`) |
| **MC 1.21.1** | NeoForge `21.1.172` (Java 21) | Standalone server + live graphical client |

*Note: Active external shaderpack ZIP rendering under Oculus and standalone NeoForge 47.1.x runs are community-testing beta targets — please report any shaderpack findings in [Issues](https://github.com/Minecraftica/structural-collapse/issues).*

---

## License · 许可协议

Copyright © 2026 Minecraftica Team. **All Rights Reserved.** See [LICENSE](LICENSE) for full terms (free for personal play, servers, and Modrinth/CurseForge modpacks).
