# Welcome to the Clash Mini Wiki 🚀

【Clash Mini】 is a customized enhancement of 【Clash Verge Rev】, optimized for tailored workflows, enhanced 3D visual styles, and performance.

> **宗旨**：优先保证连接不断流；极简，零门槛，开箱即用，为小白首选。

---

Clash Mini 实际上是用 Clash Verge 的核心骨架（如 Tauri 系统接口调用、基础配置载入），在 90% 以上的可见用户界面和 70% 以上的后台通信守护逻辑中进行了完全的定制重写与轻量化优化。与其说是“修改了百分之多少的函数”，不如说是在 Clash Verge Rev基础上做了一次脱胎换骨的重构。
Clash Mini的所有代码均由AI Agent自动生成，并且所有代码都未经过人工审核（本人以前从未学过Rust和TypeScript）。到目前为止，开发中使用过主流大模型十余种，主流开发工具环境五，六种。

### 系统资源占用对比（轻量模式，静止状态）

| 指标 | Clash Mini | Clash Verge Rev | 差异 |
|---|---|---|---|
| **主进程工作集** | **12.78 MB** | **96.01 MB** | **Mini 仅占 13.3%** |
| **主进程私有内存** | **12.67 MB** | **47.34 MB** | **Mini 仅占 26.8%** |
| **主进程虚拟内存** | **4.34 GB** | **53.71 GB** | **Mini 仅占 8.1%** |
| **内核进程工作集** | **39.08 MB** | **55.22 MB** | **Mini 仅占 70.8%** |
| **内核进程私有内存** | **60.44 MB** | **69.37 MB** | **Mini 仅占 87.1%** |
| **内核进程虚拟内存** | **5.42 GB** | **5.47 GB** | 基本相当 |
| **---** | **---** | **---** | **---** |
| **总工作集** | **51.86 MB** | **151.23 MB** | **Mini 仅占 34.3%** |
| **总私有内存** | **73.11 MB** | **116.71 MB** | **Mini 仅占 62.6%** |
| **总虚拟内存** | **9.76 GB** | **59.18 GB** | **Mini 仅占 16.5%** |

**说明**：轻量模式下，Clash Mini 主进程内存仅为 Clash Verge Rev 的 **13.3%**，总物理内存占用仅为 **34.3%**。这得益于轻量模式下的 DOM 卸载、数据流切断和组件按需渲染优化。

---

## 📖 Wiki Navigation (导航菜单)

To get the most out of Clash Mini, please refer to the following guide sections:

1. **[一步入门与客户端代理配置 (Getting Started & Client Configuration)](Getting-Started)**
   Learn how to quickly import node subscriptions, configure system settings, and enable browser/client proxy settings.
   
2. **[核心特色功能与硬核机制说明 (Advanced Features & Core Mechanics)](Advanced-Features)**
   Detailed documentation on continuity-first zero-drop self-healing, manual node rotation, Allow LAN hot reloading, right-click route control, and lightweight mode.
   
3. **[六大换肤与双控制滑块指南 (Skin & Theme Guide)](Skin-and-Theme-Guide)**
   Explore the 6 customized visual skins and master how the custom dual slider control variables (like Depth, Opacy, Glow, etc.) affect the user interface.
   
4. **[开发者手册与静默发布规范 (Developer Guide & Release SOP)](Developer-Guide)**
   Technical manual for local verification, compilation checklist, and the one-click silent release double-track system.

---

## 🎨 Visual Showcase & Themes

Clash Mini supports 6 unique skin styles that completely separate the visual presentation from the standard, flat appearance of other clients. Below is a preview of the Trump-3D visual style and the micro-monitoring traffic widget:

* **Trump-3D Style (川总爱黄金风格)**: A tactile, premium gold bar dashboard with golden bevel keycaps and linear reflective gradients.
* **Compact Traffic Widget (微缩流量计)**: Minimizing the window transforms it into a tiny desktop meter.
* **Cyberpunk & Frosted glass (暗黑霓虹与毛玻璃)**: Dynamic neon outer borders and transparent acrylic panels.
