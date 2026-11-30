---
name: cinematic-threejs-space-vfx
description: >-
  Use this skill when building, upgrading, or prompting cinema-grade Three.js / WebGL
  deep-space scenes, orbital mechanics long-takes, planetary flybys (Earth, Jupiter,
  Saturn, Neptune), sci-fi megastructure intros, asteroid impact VFX, or minimalist
  aerospace telemetry HUDs. Provides battle-tested prompt blueprints, physical shader
  recipes, camera choreography rules, and live screenshot verification steps.
---

# Cinematic Three.js Space & Sci-Fi VFX Playbook

将“太空科幻大片级 Three.js / WebGL 实时交互场景”的正确创作提示词、物理渲染规范、运镜防踩坑准则与视觉验收流程固化为可复用工作流。

## 核心触发场景
- 创建或重构 Three.js + React + TypeScript 太空/天体/科幻工程实时 3D 场景
- 设计跨尺度长镜头（地表/高空巨构特写 → 太空拉远 → 引力弹弓轨道 → 追尾穿越小行星带 → 外行星飞掠）
- 精修天体物理光照、大气散射、光环互相投影、等离子尾迹、陨石大气摩擦弓形激波与碎裂、航天测控准星 HUD
- 用户希望获得可直接复用的高质量 3D 创作提示词模板

## 铁律与视觉红线（Hard Guardrails）
执行任何实现或编写提示词时，必须显式约束以下红线：

1. **严禁默认粗糙渲染原语**：
   - 星空严禁使用默认 `THREE.PointsMaterial`（会渲染成正方形方块），必须用自定义 `ShaderMaterial` 抗锯齿圆形高斯矢量恒星（`depthWrite: false`, `AdditiveBlending`），优先兼容本地 8K 银河图，无图则保持纯净 `#020307` 深空，严禁低分辨率 Canvas 画蓝紫马赛克。
   - 严禁在高精度写实场景中用低面尖山/纯色塑料球/粗大圆角发光框；高空开场优先使用高分段大半径曲面 + 真实地球贴图 + 流动云海 + 淡蓝大气弧光，保持与太空镜头色调 100% 统一。
   - 爆炸/撞击特效严禁做成糊屏大光球，必须拆解为「紧贴迎风面的短促核心闪光（`0.25~0.35s` 衰减）+ 贴合大气球面的细薄冲击波涟漪 + 冷却火星微粒 + 高细分 3D 噪点碎石 `InstancedMesh`」。
2. **对数深度缓冲兼容（Logarithmic Depth Buffer）**：
   - 只要渲染器开启 `logarithmicDepthBuffer: true`（跨尺度太空场景必备），**所有**自定义 `THREE.ShaderMaterial` 必须包含 `#include <logdepthbuf_pars_vertex>`、`#include <logdepthbuf_vertex>`、`#include <logdepthbuf_pars_fragment>`、`#include <logdepthbuf_fragment>`；且 GLSL 模板字符串注释内严禁出现未转义反引号。
3. **运动与镜头连续性**：
   - 全程轨道使用单条 C² 连续 `centripetal` `CatmullRomCurve3` + 连续速率函数 `du/dt` + `uToSeconds` 查表，杜绝折线硬拐弯。
   - 镜头拉远/转场禁止直接用高阻尼指数插值（`1 - exp(-k*dt)` 初速度最大，会导致“主体突然变小”的橡皮筋感），必须使用 **两段式 `easeInOutCubic` S 型缓动**（先缓步直线后退展示主体，再平滑侧移拉宽带入远景）。
   - 轨道重置/重播时，必须同步清空历史拖尾环形队列、复位碰撞/碎裂状态机与镜头阻尼，严禁出现跨屏瞬移长线。
4. **物理净空与构图防穿模**：
   - 小行星走廊必须建立中心安全净空隧道（`>= 2.85 × R_earth + rockRadius`）。
   - 外行星飞掠必须显式校核质心偏移与表面最小净距（`>= 4~6 × R_earth`，土星需从最外侧光环边缘起算），并反算追尾相机视锥投影，确保天体划过开阔空域而不贴脸或被 HUD 面板遮挡。
5. **交互与性能底线**：
   - 稳定 60+ FPS，批量粒子/碎石统一使用 `InstancedMesh` 或 GPU 粒子着色器，渲染循环内零每帧对象分配。
   - 保留“鼠标拖拽随时接管自由观察”与顶部一键视角切换，HUD 保留 `20px` 安全边距不遮挡视觉主体。

## 标准创作工作流

### Step 1：需求拆解与提示词校准
当用户准备从零启动或迭代此类项目时，直接参考并套用结构化提示词模板：
- 阅读 [提示词标准模板与反模式对照](./references/prompt-blueprint.md)

### Step 2：核心技术模块与物理着色器实现
按「资产优先加载 + 高细节程序化回退」原则实现各模块，具体数学与 GLSL 配方见：
- 阅读 [物理着色器、轨道与特效工程配方](./references/shader-and-vfx-patterns.md)

关键检查清单：
- **本地贴图优先**：自动扫描 `public/assets/textures/`（如 `2k_earth_daymap.jpg`、`2k_earth_clouds.jpg`、`2k_saturn.jpg`、`2k_neptune.jpg`、`8k_stars_milky_way.jpg`），缺失时无缝回退至高细节程序化纹理。
- **真实太空物理光照**：气态巨行星压低泛环境光（约 40% 深暗夜面）、叠加 Minnaert 临边昏暗（Limb Darkening）、太阳光照感知 Fresnel 大气散射边缘、土星光环与球体双向解析投影、海王星动态风带 + 大暗斑 + 无限分辨率 GLSL 3D FBM 羽化甲烷卷云。
- **精细陨石与三段式撞击**：陨石半径控在 `0.18~0.25 × R_earth`，用 `IcosahedronGeometry(r, 4)` + 4 层 3D Simplex 噪声 + 深炭玄武岩高粗糙度 PBR（`roughness: 0.95`）；实现「① 逼近弓形激波 + 火星尾迹 → ② 0.25s 锐利闪光 + 球面大气冲击涟漪 + 0.25s 无漂移镜头微震 → ③ 45~60 块 1.2s 熔岩红边冷却碎石 + 80~120 颗高速火星四散（含 2~3 块擦镜飞掠）」。
- **极简航天测控准星**：重要轨道节点采用空心小圆环 + 十字微刻度 + `2~3px` 矢量锚点 + `1px` 45° 无框引线微字，闲时 `0.25` 低透明度，抵达窗口期亮起并扩散单圈脉冲细环，离开后平滑淡出至 `0`。

### Step 3：构建与实时视觉闭环验证（必做）
每次重大视觉改动后，严禁仅凭代码盲报完成，必须执行闭环验收：
1. **类型与生产构建检查**：运行 `npx tsc --noEmit && npm run build`，确认退出码 `0`。
2. **浏览器实时截图与高频连拍验收**：
   - 在 `1440×900` 桌面视口打开本地服务，检查控制台 `0` WebGL/JS 报错、`0` 网络失败、实时帧率 `>= 60 FPS`。
   - 对关键分镜抓图并用图像查看工具逐帧人工审视：开场待机/点火、转场拉远两拍、近木点准星三态、撞击瞬间 `~180ms` 高频连拍、外行星飞掠净距与云带细节。
   - 若发现曝光溢白、白块拉伸、贴脸穿模或 Bloom 过曝，立即收紧参数重拍复验，直至每一帧达到电影级观感。
   - 验收结束后点击「重播」复原至 `00:00` 流畅运行状态。
