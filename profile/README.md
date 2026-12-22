# Minecraftica

**Technology-Fantasy Minecraft Modding Ecosystem · 科技奇幻 Minecraft 模组生态**

> **Interactive Exhibition Hall & Download Portal · 交互式官方模组展厅**：[https://minecraftica.github.io](https://minecraftica.github.io)（在线试玩物理光谱坍塌沙盒、方形/球形空间规则模拟与一键版本下载）

Welcome to the official GitHub organization of **Minecraftica**. Here we distribute our standalone multi-version utility & physics mods, documentation, example configurations, and issue trackers.

欢迎来到 **Minecraftica** 官方 GitHub 组织。这里集中发布我们的多版本独立模组发行版、文档、配置示例与问题反馈通道。

---

## Standalone Multi-Version Releases · 多版本独立发行模组 (`Zone Rules v0.1.0-beta.4` · `Collapse v0.1.0-beta.3`)

All standalone releases below are **zero-dependency single JARs** — drop straight into `mods/`, **no Kotlin for Forge or extra library mods required**.

以下独立模组均为**零前置单 JAR**——直接放入 `mods/` 即可运行，**无需安装 Kotlin for Forge 或任何额外前置库**。

| Mod | `modId` | Supported Versions | Highlights | Repository & Releases |
| :--- | :--- | :--- | :--- | :--- |
| **Structural Collapse Engine** (结构坍塌引擎) | `minecraftica_collapse` | **MC 1.20.1** (Forge 47 / NeoForge 47.1)<br/>**MC 1.21.1** (NeoForge 21.1) | Opt-in structural support analysis, asymmetric toppling, mid-air fracture, explorable 90° ruins, walkable resting-slope ramps, **smart single-click building detection, 3D load-bearing pillar stress X-ray (green/amber/red), Construction Edit Mode (swap pillars without collapsing), chest/container loot preservation, 1-click aim-to-rewind**, and first-class compatibility with Embeddium, Oculus, Valkyrien Skies 2, Create 6 & Spatial Zone Rules (`v0.1.0-beta.4`). | [Minecraftica/structural-collapse](https://github.com/Minecraftica/structural-collapse) · [Releases](https://github.com/Minecraftica/structural-collapse/releases) |
| **Spatial Zone Rules Engine** (空间区域规则引擎) | `minecraftica_zone_rules` | **MC 1.20.1** (Forge 47 / NeoForge 47.1)<br/>**MC 1.21.1** (NeoForge 21.1)<br/>**MC 26.3** (NeoForge 26.3) | Modular opt-in spatial rule platform with composite zones, room-aligned default boxes + sphere toggle, nested priority stacks (`L0`–`L3`), **Universal Construction Edit Mode (priority & ownership-safe freeze + optional admin builder flight assist + generic lifecycle & client preview extension SPIs)**, Obsidian Precision UI with inline RGB Color Picker, datapack support, and seamless live integration with Structural Collapse Engine. | [Minecraftica/spatial-zone-rules](https://github.com/Minecraftica/spatial-zone-rules) · [Releases](https://github.com/Minecraftica/spatial-zone-rules/releases) |

---

## Support & Distribution Policy · 支持与分发说明

- **Bug Reports & Mod Compatibility**: Please open an issue in the corresponding mod's repository with your Minecraft version, loader version, mod list, and `latest.log`.
- **License**: All standalone release binaries are distributed under **All Rights Reserved** — free for personal gameplay, dedicated servers, and Modrinth/CurseForge modpacks with credit. Redistribution of modified JARs or unauthorized re-hosting is prohibited.
- **Maintenance Fronts**: Standalone releases focus on the high-ecosystem versions **`MC 1.20.1`** and **`MC 1.21.1`**, while flagship Minecraftica mainline development runs on **`MC 26.3`** (NeoForge).
