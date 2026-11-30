# Cinematic Three.js Space VFX Skill (`cinematic-threejs-space-vfx`)

面向 **Antigravity / AI Coding Agents** 的电影级 Three.js / WebGL 太空科幻 3D 场景创作 Skill。沉淀自「流浪地球 · 引力弹弓逃逸 & HELIOS-IX 行星发动机」全流程实战，涵盖可直接复制的标准提示词模板、物理着色器配方、镜头防踩坑准则与实时截图验收闭环。

## 核心内容

```text
cinematic-threejs-space-vfx/
├── README.md                              # 仓库说明与安装指南
├── .gitignore
├── SKILL.md                               # Skill 主规范（触发条件、5 大视觉红线、工作流）
└── references/
    ├── prompt-blueprint.md                # 可直接复制的 Master Prompt、分模块精修模板与避坑对照表
    └── shader-and-vfx-patterns.md         # 对数深度缓冲、C² 轨道、土星/海王星物理着色器、三段式陨石撞击配方
```

## 主要特性

- **视觉与工程红线**：彻底规避默认方块 `PointsMaterial` 星空、低面粗糙地面、橡皮筋式指数拉远、糊屏大光球爆炸与外行星贴脸穿模。
- **可直接复用的提示词模板**：包含从零启动的完整 Master Prompt，以及高空蓝白云海曲面开场、卡西尼号土星 / 旅行者 2 号海王星光影、三段式陨石弓形激波碎裂、极简航天测控准星等分模块精修提示词。
- **经过实拍验证的 GLSL 与数学配方**：
  - `logarithmicDepthBuffer` 自定义着色器兼容规范
  - 单条 C² `centripetal` `CatmullRomCurve3` + `uToSeconds` 查表 + 两段式 `easeInOutCubic` S 曲线慢拉远
  - 气态巨行星 40% 深暗夜面 + Minnaert 临边昏暗 + 土星光环/球面双向解析投影 + 海王星无限分辨率 GLSL 3D FBM 羽化甲烷卷云
  - `IcosahedronGeometry(r, 4)` + 3D Simplex 玄武岩建模 + 弓形激波 / 0.25s 核心闪光 / 1.2s 熔岩红边冷却 54 块碎石四散 + 无漂移 0.25s 微震

## 安装到 Antigravity

### 方式一：全局安装（推荐，所有项目通用）

将本仓库的 `SKILL.md` 与 `references/` 目录放到本地全局 Skill 目录：

- **Windows**: `%USERPROFILE%\.gemini\config\skills\cinematic-threejs-space-vfx\`
- **macOS / Linux**: `~/.gemini/config/skills/cinematic-threejs-space-vfx/`

### 方式二：单项目安装

将 `SKILL.md` 与 `references/` 放到项目根目录下的：

```text
.agents/skills/cinematic-threejs-space-vfx/
```

## 使用方式

安装完成后，在对话中直接提出 Three.js 太空 / 行星 / 科幻 3D 场景需求，或显式说明：

> “请按 `cinematic-threejs-space-vfx` 技能来制作一个……场景”

Agent 将自动按需加载规范、提示词模板与物理渲染配方，并配合实时浏览器截图完成视觉闭环验收。
