# 《七年星契 · THE 7-YEAR PACT》Unity 原生工程包（v3.6）

本工程包将《七年星契》v3.6 完整核心架构（364 周养成循环、18 组动态女团榜单、队友与恋爱系统、v3.4 回归打歌节奏小游戏、粉丝生态四层、Solo/小分队、三轮筹码谈判桌、宿舍治愈宠物、伤病与理疗、年末颁奖礼、以及 URP 原生液态玻璃折射 Shader 与 60/90/120Hz 高刷控制）迁移至 **Unity C# + UI Toolkit + URP**。

## 1. 环境要求
- **Unity 2022.3 LTS** 或 **Unity 6 (6000.x)**
- 新建项目时选择 **2D (URP)** 模板（内置 UI Toolkit 与 URP，无需安装额外第三方插件）

## 2. 三步导入并运行（零手动拖拽）
1. 解压本压缩包，将里面的 `Assets/` 文件夹直接复制到你的 Unity 项目根目录覆盖合并。
2. 等待 Unity 编译完成（无任何外部依赖）。
3. 点击 Unity 顶部菜单栏：
   - **`SevenYearPact → 1. 一键搭建主场景与 UI`**（自动创建 `PanelSettings`、`UIDocument`、绑定 `SevenYearPact.uxml` 和全部管理器，并保存 `Assets/SevenYearPact_Main.unity`）。
   - 直接点击 **Play ▶** 即可游玩！

## 3. 打包安卓 120Hz 原生 APK（骁龙 8 Gen 3 满帧）
1. 点击 Unity 顶部菜单栏 **`SevenYearPact → 2. 配置安卓 120Hz 打包参数`**（自动配置竖屏锁定、ARM64 + IL2CPP、VSync=0）。
2. 在 `File → Build Settings` 中切换到 **Android**，添加 `Assets/SevenYearPact_Main.unity`，点击 **Build** 即可导出原生 APK。
3. （可选）若要在 URP 背景面板启用真实斯涅尔边缘折射与棱镜色散，新建一个 Material 选用 **`SevenYearPact/LiquidGlassUI`** Shader，在 URP Asset 中勾选 **Opaque Texture**，再将该 Material 拖入 `SevenYearPactRoot` 的 `LiquidGlassTheme` 组件中即可实时跟随触控追光。

## 4. 目录架构说明
- `Assets/Scripts/Core/`：纯 C# 存档模型（`GameModels.cs`）、静态配置库（`GameConfig.cs`）、本地 JSON 多槽位存档迁移（`SaveManager.cs`）、原生 120Hz 帧率控制（`PerformanceBootstrap.cs`）
- `Assets/Scripts/Simulation/`：364 周核心模拟（`CareerSimulator.cs`）、18 组女团榜单（`RivalEngine.cs`）、粉丝生态四层（`FanEcosystem.cs`）、队友与恋爱引擎（`PeerRomanceEngine.cs`）
- `Assets/Scripts/UI/`：六页签 UI Toolkit 主控（`GameUIController.cs`）、8 拍打歌节奏小游戏（`StageRhythmMiniGame.cs`）、液态玻璃四预设与 Shader 追光桥接（`LiquidGlassTheme.cs`）
- `Assets/Scripts/Editor/`：一键搭场景与安卓高刷配置菜单（`SevenYearPactSetup.cs`）
- `Assets/UI/`：`SevenYearPact.uxml` 竖屏布局 + `SevenYearPact.uss` 液态玻璃样式表
- `Assets/Shaders/`：`LiquidGlassUI.shader` 原生 URP HLSL 斯涅尔边缘折射与棱镜色散着色器
