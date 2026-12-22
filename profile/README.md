# Minecraftica

**Technology-Fantasy Minecraft Modding Ecosystem · 科技奇幻 Minecraft 模组生态**

> **Interactive Exhibition Hall & Download Portal · 交互式官方模组展厅**：[https://minecraftica.github.io](https://minecraftica.github.io)（在线试玩物理光谱坍塌沙盒、方形/球形空间规则模拟与三件套一键版本下载）

Welcome to the official GitHub organization of **Minecraftica**. Here we distribute our standalone multi-version physics & world-rule mods, documentation, example configurations, and issue trackers.

欢迎来到 **Minecraftica** 官方 GitHub 组织。这里集中发布我们的多版本独立物理三件套模组发行版、文档、配置示例与问题反馈通道。

---

## Minecraftica Physics Trilogy · 多版本独立物理三件套 (`Zone Rules v0.1.0-beta.5` · `Collapse v0.1.0-beta.4` · `Gravity Fields v0.1.0-beta.1`)

All standalone releases below are **zero-dependency single JARs** — drop straight into `mods/`, **no Kotlin for Forge or extra library mods required**. Each mod works completely standalone and automatically unlocks cross-mod synergy (shared 26-profile physical material catalog, unified Construction Edit Mode HUD, L0 safe-haven protection, and dynamic gravity coupling) when installed together!

以下独立模组均为**零前置单 JAR**——直接放入 `mods/` 即可运行，**无需安装 Kotlin for Forge 或任何额外前置库**；单装开箱即用，共装自动解锁统一物理材质目录、合并施工编辑 HUD、L0 安全区保护与跨模组重力联动。

| Mod | `modId` | Supported Versions | Highlights | Repository & Releases |
| :--- | :--- | :--- | :--- | :--- |
| **Spatial Zone Rules Engine** (空间区域规则引擎) | `minecraftica_zone_rules` | **MC 1.20.1** (Forge 47 / NF 47.1)<br/>**MC 1.21.1** (NeoForge 21.1)<br/>**MC 26.3** (NeoForge 26.3) | Modular spatial rule platform with room-aligned boxes + sphere toggle, 4-layer priority stack (`L0`–`L3`), **26-profile data-driven Physical Material SSOT (`/zrules material` + datapack overrides)**, Universal Construction Edit Mode + optional admin builder flight assist, **Unified Edit HUD SPI**, Obsidian UI with inline RGB Color Picker, and Iris `26.3` opaque wireframes. | [Minecraftica/spatial-zone-rules](https://github.com/Minecraftica/spatial-zone-rules) · [Releases](https://github.com/Minecraftica/spatial-zone-rules/releases) |
| **Structural Collapse Engine** (结构坍塌引擎) | `minecraftica_collapse` | **MC 1.20.1** (Forge 47 / NF 47.1)<br/>**MC 1.21.1** (NeoForge 21.1)<br/>*(MC 26.3 built into flagship)* | Opt-in structural support analysis, asymmetric toppling, mid-air fracture, explorable 90° ruins, walkable resting-slope ramps, smart single-click building detection, 3D pillar stress X-ray, Construction Edit Mode, **zero-residue rubble blueprint reset** with chest loot preservation, unified Zone Rules `beta.5` Edit HUD, and verified 17-mod compat (`VS2`, `Create 6`, `Embeddium`, `Oculus`). | [Minecraftica/structural-collapse](https://github.com/Minecraftica/structural-collapse) · [Releases](https://github.com/Minecraftica/structural-collapse/releases) |
| **Spatial Gravity Fields Engine** (空间引力场引擎) | `minecraftica_antigravity` | **MC 1.20.1** (Forge 47 / NF 47.1)<br/>**MC 1.21.1** (NeoForge 21.1)<br/>**MC 26.3** (NeoForge 26.3) | Ultra-light pure-Java redstone gravity fields: **Zero-G cabins, ceiling walking, inclined 3D orbital star-rings, repulsor lifts, ground-anchored auto-floating islands, rideable walkable platforms**, Smart Cluster Tuner, 2D-projected Obsidian HUD badges, Construction Edit Mode, and seamless optional integration with `Spatial Zone Rules Engine v0.1.0-beta.5`. | [Minecraftica/spatial-gravity-fields](https://github.com/Minecraftica/spatial-gravity-fields) · [Releases](https://github.com/Minecraftica/spatial-gravity-fields/releases) |

---

## Support & Distribution Policy · 支持与分发说明

- **Bug Reports & Mod Compatibility**: Please open an issue in the corresponding mod's repository with your Minecraft version, loader version, mod list, and `latest.log`.
- **License**: All standalone release binaries are distributed under **All Rights Reserved** — free for personal gameplay, dedicated servers, and Modrinth/CurseForge modpacks with credit. Redistribution of modified JARs or unauthorized re-hosting is prohibited.
- **Maintenance Fronts**: Standalone releases focus on the high-ecosystem versions **`MC 1.20.1`** and **`MC 1.21.1`**, alongside **`MC 26.3`** (NeoForge) where flagship Minecraftica mainline development runs.
