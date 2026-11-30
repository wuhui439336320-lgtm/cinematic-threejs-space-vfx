# 物理着色器、轨道动力学与 VFX 工程配方

沉淀自本项目的核心 Three.js / GLSL 工程实现要点，供在同类 3D 太空场景中直接复用。

---

## 1. 对数深度缓冲 GLSL 强制模板
当 `WebGLRenderer({ logarithmicDepthBuffer: true })` 开启时，所有自定义 `ShaderMaterial` 必须包含以下四处宏，否则会出现远近遮挡错误：

```glsl
// Vertex Shader
#include <common>
#include <logdepthbuf_pars_vertex>
void main() {
  // ...
  gl_Position = projectionMatrix * viewMatrix * wp;
  #include <logdepthbuf_vertex>
}

// Fragment Shader
#include <common>
#include <logdepthbuf_pars_fragment>
void main() {
  #include <logdepthbuf_fragment>
  // ...
}
```

---

## 2. 统一 C² 引力弹弓轨道与两段式 S 曲线拉远
- **轨道**：将「绕行弧段（余弦半径平滑收紧至近木点，`dr/da = 0` 保证切向衔接）」与「近木点后五次 smootherstep 曲率衰减直线段（`κ(0+) = 1/r_peri -> 0`）」采样为 130+ 物理点，统一构造单条 `new THREE.CatmullRomCurve3(pts, false, 'centripetal')`（`arcLengthDivisions = 400`）。
- **时间查表**：按 `dt = du / rate(u)` 预计算 320 段 LUT，实现 `uToSeconds(u)` 与 `secondsToU(sec)` 精确双向映射，用于时间轴拖拽与近木点 3 秒窗口精准触发。
- **防“突然缩小”的两段式 `easeInOutCubic` 拉远**：
  ```ts
  const easeInOutCubic = (t: number) => {
    const c = THREE.MathUtils.clamp(t, 0, 1);
    return c < 0.5 ? 4 * c * c * c : 1 - Math.pow(-2 * c + 2, 3) / 2;
  };
  // Beat 1 (1.2s): entryPose -> fullGlobePose (straight retreat, admiring glowing subject)
  // Beat 2 (1.8s): fullGlobePose -> globalViewPose (graceful lateral widen revealing macro scene)
  ```
- **无漂移 0.25s 撞击微震（Camera Shake）**：
  在 `controls.update()` 之后、`composer.render()` 之前 `camera.position.add(shake)`，渲染完毕立刻 `camera.position.sub(shake)`，绝不污染 `OrbitControls` 状态。

---

## 3. 气态巨行星物理着色器配方（土星 & 海王星）

### 3.1 真实太空昼夜 + 临边昏暗（Minnaert Limb Darkening）
```glsl
float ndl = dot(N, L);
float diffuse = smoothstep(-0.08, 0.06, ndl) * pow(max(0.0, ndl + 0.04) / 1.04, 0.85);
float ndv = max(0.0, dot(N, V));
float limbDark = mix(0.38, 1.05, pow(ndv, 0.40));
// 约 40% 深暗夜面仅留极微弱星光轮廓，杜绝泛灰塑料感
vec3 nightCol = albedo * (0.010 + pow(1.0 - ndv, 3.4) * 0.018);
```
> **Bloom 安全曝光经验**：当后期使用 `UnrealBloomPass(threshold = 0.80)` 时，土星漫反射系数应控制在 `~0.92` 左右，海王星在 `~1.06` 左右，防止亮面云带触发过曝白晕。

### 3.2 土星本体解析光环投影（Ray-Plane Intersection）
在土星球面片元着色器中，从片元世界坐标 `relP = vWorldPos - uPlanetCenter` 沿太阳方向 `L` 射出射线，与光环赤道平面求交：
```glsl
float denom = dot(L, uRingNormal);
if (abs(denom) > 0.001 && ndl > -0.05) {
  float tHit = -dot(relP, uRingNormal) / denom;
  if (tHit > 0.0) {
    float rHit = length(relP + L * tHit);
    float rNorm = (rHit - uRingInnerR) / (uRingOuterR - uRingInnerR);
    ringShadow = 1.0 - sampleRingShadowOpacity(rNorm) * 0.84;
  }
}
```
> **轴倾角要点**：需确保 `dot(ringNormal, sunDir) ≈ 0.30 ~ 0.44`（太阳相对环面仰角约 18°~26°），才能在赤道云顶投出舒展美观的平行多带光环阴影（含卡西尼缝明亮透光带）。

### 3.3 海王星无限分辨率 GLSL 3D FBM 羽化卷云
使用独立同心球壳（`R * 1.007`，角速度略快于主体），在片元着色器直接采样各向异性拉伸的 3D 平滑噪声：
- 纬向遮罩聚焦中高纬 `|lat| ∈ [0.24, 0.88]`；
- 纵向缩放低频（`2.6`）、纬向高频（`14.5`）拉出自然风切细丝；
- 最终透明度上限控制在 `0.28` 并乘以 `smoothstep(-0.10, 0.26, ndl)`，保证暗面完全隐藏、近看零像素块。

---

## 4. 追尾视锥投影与外行星安全净距校验
设追尾相机位于 `ePos - T * 26 + right * 21 + up * 9.5`，注视 `ePos + T * 26 - right * 3.5 + up * 1.5`：
- 视线中心横向斜率：`right_center(T) = 21 - 0.471 * (T + 26)`；
- 视线中心纵向斜率：`up_center(T) = 9.5 - 0.154 * (T + 26)`；
- 放置远景外行星（如 `T_ahead ≈ 120~180u`）时，将横向偏移设在 `-right * 84 ~ -92`、`+up * 16`，可同时满足：
  1. 球面到地球表面物理净距 `>= 6~10 × R_earth`（土星含最外环也 `>= 6 × R_earth`）；
  2. 在主视口中恰好完整居中/偏上划过开阔深空，不被左右 HUD 卡片遮挡。

---

## 5. 三段式精细陨石大气撞击架构
1. **高精玄武岩建模**：`IcosahedronGeometry(1, 4)` 经 4 层 3D Simplex 噪声 + 3 个撞击坑置换后 `computeVertexNormals()`，配合无缝暗炭棕多孔玄武岩贴图与微颗粒凹凸图（`roughness: 0.95`），半径设为 `0.18~0.24 × R_earth`。
2. **阶段 ①（逼近灼烧）**：迎风面套贴合半椭球 `bowShockMesh`（朝向 `-escapeDir`，`entryHeat = 1 - smoothstep(frac, 0.02, 0.56)`），后端驱动 110 颗 GPU 火星尾迹沿 `+escapeDir` 流动衰减。
3. **阶段 ②（撞击瞬间）**：隐藏母陨石/弓形激波/尾迹；在地球迎风大气接触点播放 `0.25s` 锐利星芒闪光 + 贴合地球球面的弧形冲击波帽（`SphereGeometry(R_earth * 1.055, ...)`）+ `0.25s` 镜头微震。
4. **阶段 ③（熔岩碎石解体）**：`54` 块 `IcosahedronGeometry(1, 2)` 3D Simplex 切面碎石（`onBeforeCompile` 注入纯 Fresnel 熔岩橘红自发光边缘，在 `1.25s` 内平滑冷却熄灭）+ `110` 颗高速橙黄细火星；速度严格保证沿撞击法线向外偏转（`dot(vel, impactNormal) >= 0.22`）永不穿入地球，并指定 3 块小碎石朝镜头边缘偏移飞掠增强沉浸感。
