<div align="center">

<h1>Unreal 开源游戏精选</h1>
<img src="social-preview.svg" alt="Unreal 开源游戏精选 — SeeleAI 精选维护" width="100%">
<p>由 SeeleAI 精选维护的可运行 Unreal Engine 开源游戏和示例工程集合。</p>
<p><img src="https://img.shields.io/badge/Unreal%20Engine-5.x-0E1128?logo=unrealengine&logoColor=white" alt="Unreal Engine"> <img src="https://img.shields.io/badge/Curated%20by-SeeleAI-7C3AED" alt="Curated by SeeleAI"> <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="许可证：MIT"></a></p>
<p><a href="README.md">English</a> · <a href="README_zh-CN.md"><strong>中文</strong></a></p>
</div>

---

## 使用 AI 创建 Unreal 游戏

想更快制作原生 Unreal 游戏原型？SeeleAI 的 Seele Agent 可以将自然语言想法转化为浏览器中的可编辑 Unreal Engine 5 工程。

- 🧠 用自然语言描述游戏类型、场景、玩法机制或视觉方向，再通过 AI 生成的起始提示词塑造工程。
- 🏗️ 生成包含工程文件、Gameplay、摄像机、控制、环境和视觉方向的原生 `.uproject`，而不是非 Unreal 的演示页面。
- 🔍 通过 Pixel Streaming 在浏览器中查看运行中的游戏，迭代提示词，并在深入开发前检查生成结果。
- 🚀 继续进入 Unreal Editor，进行 Blueprint、C++、资产、平台和引擎级定制，然后打包、下载或发布结果。

如果希望快速从想法进入可玩的 Unreal 原型，可以试试 [SeeleAI Unreal Game Creator](https://www.seeles.ai/features/create/unreal-game)。

## 精选游戏与工程

> ★ Star 数量核验于 2026-08-29，后续可能随时间变化。

### 🏕️ 生存与恐怖

- **[EpicSurvivalGame](https://github.com/tomlooman/EpicSurvivalGame)** · ★ 3,397 · MIT · UE4

  围绕常见生存游戏模块组织的第三人称示例工程，适合查看背包、交互、物品使用和 Gameplay 循环的组织方式，作为具体的可运行参考。
- **[UnrealApocalypse](https://github.com/StenBone/UnrealApocalypse)** · ★ 0 · MIT · 未声明

  主题聚焦的开源 Unreal 生存恐怖游戏工程，适合研究如何将氛围、战斗、关卡设计和恐怖互动组合成一个边界清晰的项目。

### ⚔️ 动作、RPG 与格斗

- **[ActionRoguelike](https://github.com/tomlooman/ActionRoguelike)** · ★ 4,569 · Unreal Engine EULA（游戏资产） · UE4/UE5

  C++ 动作 Roguelike 工程，展示战斗、能力、AI、物品和面向联机的开发模式，适合作为组织紧凑但完整 Gameplay 原型的代码参考。
- **[ActionRPGGame](https://github.com/iniside/ActionRPGGame)** · ★ 1,038 · 未发现许可证文件 · UE4

  UE4 动作 RPG 入门工程，适合研究角色控制、战斗、能力等 RPG 基础系统，以及小型 Gameplay 代码库的组织方式。
- **[NightSkyEngine](https://github.com/WistfulHopes/NightSkyEngine)** · ★ 323 · MIT · 未声明

  C++ 格斗游戏框架，适合原型验证战斗、角色控制器和近战 Gameplay 系统，侧重研究框架化方案而非单一成品游戏。

### 🎯 FPS

- **[SimpleFPSTemplate](https://github.com/tomlooman/SimpleFPSTemplate)** · ★ 681 · Unreal Engine EULA · UE4

  具备可运行射击游戏基本结构的 C++ FPS 模板，适合学习玩家输入、武器、目标、地图以及 Unreal 工程的组织方式。
- **[Project-Isolation](https://github.com/whoisEllie/Project-Isolation)** · ★ 14 · MIT · 未声明

  开源 C++ 第一人称射击游戏，适合查看完整 FPS 代码库如何处理 Gameplay 循环、玩家系统和项目级工程组织。

### 🕺 动画与 Gameplay 系统

- **[GASPALS](https://github.com/PolygonHive/GASPALS)** · ★ 1,172 · [UE 专用内容许可证](https://www.unrealengine.com/en-US/eula/content) · UE5

  将 Gameplay Ability System 与 ALS 分层结合的 UE5 动画示例，适合研究移动、动画层和可复用角色系统的整合。
- **[FlowGraph](https://github.com/MothCocoon/FlowGraph)** · ★ 1,895 · MIT · UE5

  基于节点的流程系统，适合制作对话、分支剧情和其他叙事逻辑，也可参考其如何为序列和互相关联的 Gameplay 事件提供可视化编辑。
- **[MassSample](https://github.com/Megafunk/MassSample)** · ★ 1,117 · MIT · UE5

  Unreal 实验性 Mass Entity 框架的社区示例，适合研究面向数据的实体处理，并与以 Actor 为中心的 Gameplay 架构进行比较。

### 🏙️ 仿真与建造

- **[LifePlay](https://github.com/Vinfamy-New/LifePlay)** · ★ 29 · MIT · UE4

  UE4 生活模拟游戏工程，适合查看较大型的模拟类代码库，以及持久活动、角色和开放式 Gameplay 循环所需的系统。
- **[city-form](https://github.com/JonathanWMorris/city-form)** · ★ 1 · MIT · 未声明

  开源城市建造游戏，适合研究 Unreal 工程中的仿真、建造、空间组织和世界管理系统。

### 🧱 Gameplay 架构示例

- **[GASShooter](https://github.com/tranek/GASShooter)** · ★ 1,164 · MIT · UE4

  基于 Unreal Gameplay Ability System 的进阶 FPS/TPS 示例，展示能力、属性、效果、武器和联网射击 Gameplay 如何组合到较大型工程中。
- **[Bomber](https://github.com/JanSeliv/Bomber)** · ★ 379 · MIT · UE5

  以清晰代码库为目标的小型 Unreal 工程，结合现代 UE5 特性和多人联机功能，适合在阅读大型示例前先查看紧凑的项目结构。

### 🚪 独立聚焦项目

- **[Budget-Backrooms](https://github.com/dabardibid/Budget-Backrooms)** · ★ 31 · GPL-3.0 · UE4

  范围聚焦的 UE4 单人 Backrooms 游戏，适合研究氛围驱动的独立项目、紧凑关卡设计和目标明确的玩家体验。

## 项目信息

每个条目应包含原始仓库、许可证、支持的 Unreal Engine 版本、目标平台，以及是否已知可以构建或运行。请遵守原项目的许可证和署名要求，项目仍归原作者所有。

## 贡献

提交公开项目链接、许可证、支持的 UE 版本，以及项目值得学习或体验的简短说明。
