<div align="center">

<img src="docs/images/logo.svg" alt="FlowStudio 3D Logo" width="112" height="112" />

# WindsimPlus FlowStudio 3D

**现代化、免安装的 OpenFOAM 3D CFD 可视化与电影级渲染平台**

[![下载最新版](https://img.shields.io/badge/立即下载-FlowStudio%20v1.1.1%20(Windows%20x64)-0284c7?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/ymg2007/FlowStudio/releases/latest/download/WindsimPlus.FlowStudio.exe)
[![支持平台](https://img.shields.io/badge/平台-Windows%2010%2F11%20x64-1e293b?style=for-the-badge)](https://github.com/ymg2007/FlowStudio/releases/latest)
[![OpenFOAM](https://img.shields.io/badge/OpenFOAM-v8%20%7C%20v2206--v2606-0f766e?style=for-the-badge)](https://github.com/ymg2007/FlowStudio)
[![双语支持](https://img.shields.io/badge/界面语言-简体中文%20%7C%20English-6366f1?style=for-the-badge)](README.md)

**[English](README.md) | [简体中文](README_CN.md)**

*告别繁琐笨重的传统后处理流程。单个 47 MB 免安装 `.exe` 文件，秒开原生 OpenFOAM `polyMesh` 算例，轻松呈现多切面云图、建筑表面物理场、光脉冲流线、动态矢量箭头与 60 fps 电影级运镜视频。*

<br />

![FlowStudio 3D 主界面预览 — 室内壁面热流云图、多切面与电影级分镜时间轴](docs/images/hero-surface-storyboard.png)

</div>

---

## 为什么做 FlowStudio？

ParaView 等传统后处理工具功能强大，但日常做汇报级建筑风环境、暖通空调（HVAC）室内热舒适或通用 CFD 演示时，调配色、拼多物理场、做丝滑相机运镜往往耗费大量精力。**WindsimPlus FlowStudio 3D** 兼顾 **ParaView 级精确网格计算精度** 与 **现代影棚级 WebGL2 实时渲染质感**，开箱即用。

### 核心特性一览

- **单文件免安装独立 `.exe`（约 47 MB）**：自包含 Windows 64 位纯 GUI 程序（`WinExe`），启动无控制台黑框、无需安装 .NET 运行时或 ParaView、运行不在同级生成任何杂乱文件夹，关闭窗口自动释放后台进程。
- **原生 OpenFOAM `polyMesh` 与并行分区（Decomposed Case）无缝引擎**：直接读取 ASCII / Binary / `.gz` 压缩网格与时间步数据，**全面支持 `processor0..N-1` 并行分区算例免 `reconstructPar` 直接可视化**！自动焊接跨分区节点并将 `processor` 孪生交界面合并为标准内部面（跨分区切面、等值线、流线与表面云图零接缝、零假隔墙），支持 `自动 / 已重构 / 并行分区` 自由切换及一键导出标准 **ParaView `.vtp`** 文件。
- **建筑与围护结构表面物理场云图**：支持室外风压系数 `Cp`、静压 `p`、室内摄氏温度 `T_C`、壁面热流密度 `wallHeatFlux`、`yPlus`、`wallShearStress` 等体场与纯壁面场；保留 90° 建筑硬棱法线、支持室内单面剖切透视与悬停精确探针。
- **任意多切面管理器（1–8 切面）**：同屏叠加多张 X / Y / Z 正交切面，每张切面可独立控制物理场、色带、值域、不透明度、锐利单层等值线与原始多面体网格线框。
- **全图层独立物理场解耦（零变量冲突）**：同一画面中可让「切面 #1 看 `T_C`、切面 #2 看 `k`、3D 流线看 `|U|`、建筑立面看 `Cp`、3D 等值面看 `Vorticity`」。顶栏「全部场分类搜索浮层」轻松驾驭 15–25+ 物理场，底部「图层色标胶囊栏」一键切换对应色标。
- **电影级 3D 流动特效**：GPU GLSL 彗尾光脉冲 3D 流线（支持自定义 3D 发射盒/平面/线 + 场景点击拾取中心）、下游接力 Hermite 平滑动态 3D 矢量锥箭、Fresnel 透视 3D 涡核等值面。
- **电影级分镜时间轴与一键出图录屏**：内置 Centripetal Catmull-Rom 丝滑运镜引擎与 4 套模板（*环绕 / 穿行 / 剖面扫掠 / 涡核聚焦*），支持自定义关键帧捕获、**带专业图例的高清 PNG 截图** 及 **60 fps WebM 视频导出**。
- **中英双语自动适配**：首次启动按操作系统语言自动选择中文或英文，顶栏右上角 **`中 / EN`** 支持毫秒级无刷新即时切换。

---

## 实机界面预览

### 多物理场分类搜索与各图层独立着色
轻松检索并管理 15+ 个物理场（速度涡量、压力风荷载、温湿环境 `T_C`/`Yv`、湍流输运 `k`/`omega`/`alphat`/`nut`），各图层独立色带与值域互不干扰：

![多物理场分类搜索浮层与异构物理场同屏](docs/images/multifield-popover.png)

### 建筑立面风压系数 (`Cp`) 与正交多切面
室外建筑群风压系数立面云图与正交多切面、3D 流线同屏展示：

![室外双塔立面风压 Cp 与多切面](docs/images/urban-surface-cp-multislice.png)

### 原生并行分区算例（`processor0..N-1`，免 `reconstructPar`）
多线程并行加载全部分区网格与场文件，哪怕是尚未重构的中间演化时间步（如 4 分区算例中的 `t = 1300`），跨分区切面、等值线、流线与壁面热流同样 100% 无缝连续，并支持一键在并行分区与已重构模式间切换：

![4 分区并行算例免重构无缝切面与壁面热流](docs/images/decomposed-4procs.png)

### 快速打开本地算例、算例模式切换与最近历史
弹窗支持 `自动 / 已重构 / 并行分区` 三态选择，并自动记录最近算例与分区数量标签：

![打开本地算例与最近打开历史弹窗](docs/images/open-case-modal.png)

---

## 快速上手

### 1. 下载程序
直接从 GitHub Releases 下载独立可执行文件：

👉 **[下载 `WindsimPlus.FlowStudio.exe`（最新版）](https://github.com/ymg2007/FlowStudio/releases/latest/download/WindsimPlus.FlowStudio.exe)**

> **运行环境**：Windows 10 / 11（64 位），具备支持 WebGL2 的显卡，系统已安装 Microsoft Edge 或 Google Chrome（自动以无边框 `--app` 桌面应用模式打开）。无需安装 .NET 或 ParaView。

> **Windows SmartScreen 提示说明**：免费社区预览版 `.exe` 暂未购买 EV 代码签名证书，首次双击时 Windows Defender 可能会弹出「Windows 已保护你的电脑」常规提示，点击 **「更多信息」→「仍要运行」** 即可（也可先核对下方 SHA-256 校验码）。

### 2. 双击运行
- **直接双击** `WindsimPlus.FlowStudio.exe` 即可打开独立窗口，程序自带 2 个内置 3D 演示算例（室外双塔风场 & 室内中庭热羽流），无需准备算例即可立即体验全部功能。
- 点击顶栏 **`📁 打开算例`**，粘贴任意包含 `constant/polyMesh` 与时间步结果（如 `100/`、`500/`、`800/`）的本地 OpenFOAM 算例目录路径即可加载。
- 关闭软件窗口后，本地后台引擎会自动优雅退出并释放端口与内存。

### 3. 命令行直开参数（可选）
```powershell
# 直接加载指定本地 OpenFOAM 算例（中文界面）
.\WindsimPlus.FlowStudio.exe --case "F:\OpenFOAM\my_case" --lang zh

# 强制免 reconstructPar 直接加载并行分区 processor0..N-1
.\WindsimPlus.FlowStudio.exe --case "F:\OpenFOAM\parallel_case" --decomposed --lang zh

# 以纯英文出海界面启动，指定自定义端口
.\WindsimPlus.FlowStudio.exe --port 5200 --lang en
```

---

## 支持的 OpenFOAM 数据格式

| 类别 | 支持范围 |
| :--- | :--- |
| **OpenFOAM 版本** | OpenFOAM 8 (blueCFD-Core)、OpenFOAM.org v9–v12、ESI OpenFOAM v2006–v2606 |
| **算例形态** | 已重构算例 & **并行分区算例（`processor0..N-1`，支持有无 `*ProcAddressing` 双路径）** |
| **网格与场文件格式** | `ascii`、`binary`（`float32` / `float64`）及 `.gz` 压缩格式的 `polyMesh` 与时间步结果 |
| **体物理场** | `U`（自动派生 `|U|`、`Ux`、`Uy`、`Uz`、`Vorticity`、`WindSpeedRatio`）、`p`、`p_rgh`、`T`（自动派生 `T_C`）、`k`、`omega`、`epsilon`、`nut`、`alphat`、`Yv`、`H2O`、`RH`、`age`、`CO2`、`PMV`、`PPD` 及任意自定义标量场 |
| **建筑/壁面表面场** | `Cp`（自动派生风压系数）、`wallHeatFlux`、`yPlus`、`wallShearStress`、`T_C`、`p`、`|U|` 及纯边界物理场 |
| **标准导出** | ParaView `.vtp` 切面文件、带图例高清 PNG 截图、60 fps WebM 视频 |

---

## 3D 视口操作与快捷键

| 操作 | 键位 |
| :--- | :--- |
| **旋转视角** | 鼠标左键拖拽 |
| **平移视角（屏幕空间）** | 鼠标右键拖拽 或 中键拖拽 |
| **以光标为中心缩放** | 鼠标滚轮 |
| **实时 3D 数值探测** | 鼠标悬停在任意切面或建筑表面云图上 |
| **隐藏 / 显示全部面板** | 按 `H` 键（适合纯净截屏与录屏） |
| **取消拾取 / 关闭浮层** | 按 `Esc` 键 |

---

## 版本校验（v1.1.1）

| 文件名 | 文件大小 | SHA-256 校验值 |
| :--- | ---: | :--- |
| `WindsimPlus.FlowStudio.exe` | 49,582,128 字节 (47.3 MB) | `af4ebd504a25d6874632b484dfde6cfe5e206561b2fe1cd67b5ca59f7a59c9d5` |

校验命令：
```powershell
certutil -hashfile .\WindsimPlus.FlowStudio.exe SHA256
```

---

## 反馈与交流

感谢来自 LinkedIn 与 CFD / 建筑模拟社区各位朋友的点赞与支持！

- 如在特定 OpenFOAM 网格或物理场算例中遇到问题，欢迎提交 **[GitHub Issue](https://github.com/ymg2007/FlowStudio/issues)** 并附上 OpenFOAM 版本与目录结构；
- 欢迎提出你最期待的新特性建议！

---

## 许可协议

本仓库仅用于公开发布 **WindsimPlus FlowStudio 3D** 免费预览版可执行文件与使用文档，详见 [LICENSE](LICENSE)。
