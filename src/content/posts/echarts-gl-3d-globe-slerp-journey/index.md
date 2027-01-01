---
title: ECharts-GL 3D 地球叙事回放：球面大圆插值（SLERP）与向量几何实战
published: 2026-12-29
description: 不止于把点连成线：从绕开 targetCoord 陷阱出发，拆解 3D 地球镜头沿大圆飞行的 SLERP 插值、球面贴地箭头向量构造、Smoothstep 视角平滑收敛、WebGL 流光同步与 Vue 同步侦听时序。
image: ""
tags: [ECharts-GL, WebGL, 图形学, 前端算法, Vue3, Celebrate]
category: 前端实战
series: Celebrate 前端工程实战
seriesOrder: 1
draft: false
---

<!-- 建议后续补充一张 3D 星空地球航线实拍封面图放到同目录（如 cover.webp），并在 frontmatter 中填 image: ./cover.webp -->

在 [Celebrate](https://celebrate.solyi.cc/home) 里有一个我很喜欢的页面——「征战图」（`/map`）：在一颗深空 3D 地球上，按时间顺序回放一场场横跨亚洲、欧洲、美洲的赛事足迹。

如果只是用 `echarts-gl` 把城市经纬度连成几条弧线，半小时就能写完；但真正想把它做成**有电影叙事感的回放体验**——镜头跟着流光从上一站平滑飞向下一站、到站停顿看这一站的故事卡片、用户随时拖拽打断后再点击继续不会生硬瞬移、短途和跨洲航线有自然的节奏差——你会发现，`echarts-gl` 默认暴露的配置远远不够用。

> [!NOTE] 本文解决的 5 个核心工程问题
> 1. 为什么放弃 `echarts-gl` 自带的 `targetCoord`，改用 `OrbitControl` 直驱 `alpha / beta`？
> 2. 如何用 **球面线性插值（SLERP）** 和 **经度解缠（`unwrapDegrees`）** 让镜头真正贴着大圆弧飞，且跨 $\pm 180^\circ$ 经线不绕远路？
> 3. `lines3D` 没有方向箭头，如何用**球面切向量 + 叉乘法向量**在终点画一个紧贴地球曲面的 `>` 形箭头？
> 4. 如何解决**用户手动拖拽后的镜头瞬移**（Smoothstep 偏差收敛）和 **`lines3D` 流光起点随机导致与镜头不同步**（WebGL `_trailMesh` 顶点重置）？
> 5. 自动播放到最后一站时，为什么 `watch(index)` 必须配 `{ flush: 'sync' }`？以及 WebGL 降级与纯函数几何单元测试怎么写？

---

## 整体架构：把数学和状态从 WebGL 里彻底剥离

写图形/可视化页面最容易踩的坑，就是把业务分页、播放定时器、几何坐标计算和 ECharts 实例操作全揉在一个几百行的 `.vue` 文件里——既难调试，也没法写单测。

在 Celebrate 中，我将征战图拆成了职责非常清晰的三层：

```mermaid
flowchart LR
    API["赛事与地点接口<br/>loadJourneyPages"] --> PURE["纯几何与数据层<br/>journey.ts"]
    PURE -->|"航段/站点/贴地箭头"| VIEW["ECharts-GL 视图与镜头层<br/>map.vue"]
    PURE -->|"flightDuration / SLERP"| VIEW
    STATE["播放状态机<br/>useJourneyPlayback.ts"] -->|"index / playing"| VIEW
    VIEW -->|"直驱 OrbitControl & TrailMesh"| WEBGL["WebGL 3D 地球渲染"]
```

- **`journey.ts`（纯函数层）**：零 DOM、零 WebGL 依赖，负责坐标校验、几何分段、SLERP 插值、Haversine 距离、球面贴地箭头和跨项目年度合并。
- **`useJourneyPlayback.ts`（状态机层）**：负责播放/暂停、每站变长延迟调度、手动跳转打断、重播与作用域清理。
- **`map.vue`（渲染与控制层）**：只负责 WebGL 探测、ECharts-GL 初始化、`requestAnimationFrame` 镜头飞行与流光对齐。

这种分层直接带来一个巨大红利：**所有最容易算错的球面数学和播放时序，都能在 Vitest 里毫秒级跑完 100% 确定性断言**。

---

## 一、为什么放弃 `echarts-gl` 自带的 `targetCoord`？

最初我也试图直接把目的地经纬度喂给 `globe.viewControl.targetCoord`，但实测马上撞上三个硬伤：

1. **镜头不走大圆，高纬度航线会“跑偏”**：`lines3D` 渲染的是球面最短大圆弧，而 `targetCoord` 的内置过渡是对经度、纬度分别做线性插值。飞北京到巴黎这种跨亚欧高纬度航线时，弧线一路北抬穿过西伯利亚，镜头却贴着中纬度直直横穿，飞到一半流光直接跑出画面。
2. **跨 $\pm 180^\circ$ 经线反向狂转**：从东亚（`+170°`）飞往北美/太平洋对岸（`-170°`），实际只隔了 `20°`，线性插值却会让地球反向猛转 `340°`。
3. **配置残留劫持用户视角**：`targetCoord` 会持久留在 `option` 中。只要用户手动把地球拖到了某个角度，下一次 `setOption` 更新任意 series 数据，ECharts-GL 就会立刻把镜头强行弹回 `targetCoord`。

![经纬度线性插值与球面大圆插值对比](./slerp-vs-lerp.svg)

因此最终方案非常明确：**初始化和更新全程只使用 `alpha`（纬度）与 `beta`（经度 + 90°）**，并且绕过每次重绘都走 `setOption` 的开销，直接操作 `globe` 组件内部的 `OrbitControl` 实例：

```ts title="map.vue — 安全获取内部 OrbitControl 并保留降级路径"
const toView = ([lng, lat]: [number, number]) => ({ alpha: lat, beta: lng + 90 })

const globeControl = (): OrbitControl | undefined => {
  const chart = internals()
  const model = chart?.getModel?.()?.getComponent('globe')
  const control = model ? chart?.getViewOfComponentModel?.(model)?._control : undefined
  return typeof control?.setBeta === 'function' && typeof control.animateTo === 'function'
    ? control
    : undefined
}
```

> [!TIP] 访问第三方库内部属性一定要做好防御降级
> `_control` 属于 ECharts-GL 内部实现，未来小版本升级可能改名。通过运行时能力检测（`typeof control?.setBeta === 'function'`），一旦取不到就自动回退到 `chartInstance.setOption({ globe: { viewControl: { alpha, beta } } })`，保证页面永远不会白屏或报错。

---

## 二、球面大圆插值（SLERP）与经度解缠

要让镜头像航拍机一样严格贴着 `lines3D` 的大圆弧飞行，本质是在单位球面上求两点之间最短弧线的参数方程——也就是图形学里经典的 **SLERP（Spherical Linear Interpolation，球面线性插值）**。

### 1. 经纬度与单位球面三维向量互转

将经度 $\lambda$、纬度 $\varphi$（先转为弧度）映射到单位球面上的三维坐标 $\mathbf{v} = (x, y, z)$：

$$
\mathbf{v}(\lambda, \varphi) = \begin{pmatrix}
\cos\varphi \cos\lambda \\
\cos\varphi \sin\lambda \\
\sin\varphi
\end{pmatrix}
$$

逆变换则通过 `atan2` 还原回经纬度（注意纬度用 $\text{atan2}(z, \sqrt{x^2 + y^2})$，比直接 `asin(z)` 在两极附近数值更稳定）：

```ts title="journey.ts — 球面坐标互转与点积"
const RAD = Math.PI / 180
type Vec3 = [number, number, number]

const toVec = ([lng, lat]: [number, number]): Vec3 => [
  Math.cos(lat * RAD) * Math.cos(lng * RAD),
  Math.cos(lat * RAD) * Math.sin(lng * RAD),
  Math.sin(lat * RAD),
]

const toCoord = ([x, y, z]: Vec3): [number, number] => [
  Math.atan2(y, x) / RAD,
  Math.atan2(z, Math.hypot(x, y)) / RAD,
]

const dot = (a: Vec3, b: Vec3) => a[0] * b[0] + a[1] * b[1] + a[2] * b[2]
```

### 2. SLERP 公式与退化保护

已知起点单位向量 $\mathbf{a}$ 与终点单位向量 $\mathbf{b}$，两者夹角为 $\Omega = \arccos(\operatorname{clamp}(\mathbf{a}\cdot\mathbf{b}, -1, 1))$。在进度 $t \in [0, 1]$ 处，球面插值点满足：

$$
\mathbf{p}(t) = \frac{\sin((1 - t)\Omega)}{\sin\Omega}\,\mathbf{a} + \frac{\sin(t\Omega)}{\sin\Omega}\,\mathbf{b}
$$

当两点几乎重合（$\Omega \to 0$）或互为对跖点（$\Omega \to \pi$）时，$\sin\Omega \to 0$ 会导致除零且不存在唯一大圆，此时自动退化为经纬度线性插值即可：

```ts title="journey.ts — 大圆航线插值与经度解缠"
// 把经度（或 echarts-gl 的 beta 角）平移若干个 360°，使其最接近参考值
export const unwrapDegrees = (value: number, reference: number) =>
  value + 360 * Math.round((reference - value) / 360)

export const interpolateGreatCircle = (
  from: [number, number],
  to: [number, number],
  t: number,
): [number, number] => {
  const a = toVec(from)
  const b = toVec(to)
  const omega = Math.acos(Math.min(1, Math.max(-1, dot(a, b))))
  const sin = Math.sin(omega)

  // 重合点或对跖点没有唯一大圆，退化为经纬度线性插值
  if (sin < 1e-6) {
    return [
      from[0] + (unwrapDegrees(to[0], from[0]) - from[0]) * t,
      from[1] + (to[1] - from[1]) * t,
    ]
  }

  const k1 = Math.sin((1 - t) * omega) / sin
  const k2 = Math.sin(t * omega) / sin
  return toCoord(a.map((v, i) => k1 * v + k2 * b[i]) as Vec3)
}
```

这里的 `unwrapDegrees` 只有一行，却是消灭镜头抽风的关键：
- 当上一帧 `beta = 170`，下一帧经度跨过日界线变成 `-170` 时，`unwrapDegrees(-170, 170)` 会把它平滑映射到 **`190`**；
- 即使用户连续把地球转了两圈（`reference = 750`），`unwrapDegrees(30, 750)` 也能精准对齐到 **`750`**，镜头永远走最近角距离。

---

## 三、用向量几何在球面上“贴地画箭头”

解决了镜头，紧接着遇到视觉上的第二个痛点：当用户暂停或手动点到某一站时，球面上只有一条弧线，看不出是从哪飞向哪。

`echarts-gl` 的 `lines3D` 并没有内置 `symbol: 'arrow'`。但既然它支持 `polyline: true` 绘制多段贴地折线，我们就可以直接在目的地 $\mathbf{b}$ 处，用纯三维向量算出一个**紧贴球面、两翼对称张开 $\pm 30^\circ$ 的 `>` 形箭头**。

![球面贴地箭头的局部正交基构造](./spherical-arrow-basis.svg)

推导过程只有四步，非常优雅：

1. **求来程方向切向量 $\mathbf{t}$**：把出发地向量 $\mathbf{a}$ 减去沿 $\mathbf{b}$ 方向的径向投影，剩下的分量必然垂直于 $\mathbf{b}$（即落在目的地 $\mathbf{b}$ 的切平面内，且指向来程方向）：
   $$\mathbf{t} = \frac{\mathbf{a} - (\mathbf{a}\cdot\mathbf{b})\mathbf{b}}{\|\mathbf{a} - (\mathbf{a}\cdot\mathbf{b})\mathbf{b}\|}$$
2. **叉乘构造局部正交基 $\mathbf{n}$**：用单位法向 $\mathbf{b}$ 与来程切向 $\mathbf{t}$ 做叉乘：
   $$\mathbf{n} = \mathbf{b} \times \mathbf{t}$$
   此时 $\{\mathbf{b}, \mathbf{t}, \mathbf{n}\}$ 在目的地构成一组完美的两两垂直单位正交基。
3. **在切平面内左右张开 $\pm 30^\circ$**：
   $$\mathbf{d}_\pm = \cos 30^\circ \cdot \mathbf{t} \pm \sin 30^\circ \cdot \mathbf{n}$$
4. **沿球面细分采样**：如果只在两翼端点放一个点，长一点的箭头折线会像弦一样“扎进”地球内部穿模。将每翼按角半径 `size` 细分 3 段，沿大圆弧公式 $\cos\theta\,\mathbf{b} + \sin\theta\,\mathbf{d}_\pm$ 采样，再拼成 `[左翼3点, 目的地, 右翼3点]`，就能严丝合缝地浮贴在球面上。

```ts title="journey.ts — 球面贴地箭头生成"
export const buildArrowHead = (
  from: [number, number],
  to: [number, number],
): [number, number][] | null => {
  const a = toVec(from)
  const b = toVec(to)
  const along = dot(a, b)
  const back = a.map((v, i) => v - along * b[i]) as Vec3
  const backLength = Math.hypot(...back)
  if (backLength < 1e-6) return null

  const tangent = back.map(v => v / backLength) as Vec3
  const normal: Vec3 = [
    b[1] * tangent[2] - b[2] * tangent[1],
    b[2] * tangent[0] - b[0] * tangent[2],
    b[0] * tangent[1] - b[1] * tangent[0],
  ]

  // 箭头大小随航线长短变化，避免短航线上箭头比航线还长
  const size = Math.min(2.2, Math.max(0.5, greatCircleDegrees(from, to) * 0.2)) * RAD
  const spread = 30 * RAD

  const wing = (side: 1 | -1) => {
    const dir = tangent.map((v, i) => Math.cos(spread) * v + side * Math.sin(spread) * normal[i])
    return [3, 2, 1].map(k =>
      toCoord(b.map((v, i) => Math.cos((size * k) / 3) * v + Math.sin((size * k) / 3) * dir[i]) as Vec3),
    )
  }

  return [...wing(1), to, ...wing(-1).reverse()]
}
```

一个很实用的审美细节是 `size = Math.min(2.2, Math.max(0.5, greatCircleDegrees(from, to) * 0.2))`：长途洲际线用 `2.2°` 的舒展箭头，同城或邻省短航线自动缩到 `0.5°`，不会出现“箭头盖住整条航线”的尴尬。

---

## 四、电影感节奏的三个隐形细节

数学准确只是下限，真正让用户觉得“好丝滑”的，往往藏在动画衔接与交互打断的细节里。

### 1. 用 Haversine 大圆角动态缩放飞行时长

如果每段航线都固定飞 3 秒，那“北京 → 天津”会慢得像爬行，而“北京 → 休斯顿”又会快得让人头晕。

利用 **Haversine 公式** 计算两点的大圆夹角（$0^\circ \sim 180^\circ$），按 `1200 + 22 * deg` 线性映射飞行时长：
- 同城/邻近城市：约 **1.2 秒**；
- 北京 → 巴黎（约 $73^\circ$）：约 **2.8 秒**；
- 跨半个地球（$180^\circ$）：封顶约 **5.2 秒**。

并且每一站的总停留节拍 = `来程飞行时长 + 2500ms 故事阅读时间`，让用户每次都能等镜头稳稳停下来再看完这一站的故事。

### 2. 用户手动拖拽后的 Smoothstep 视角收敛

设想一个高频交互：用户在第 5 站停下来，用鼠标把地球拖偏了一点，接着点“继续播放”。如果下一帧 `flyAlong` 直接把镜头设成 `interpolateGreatCircle(from, to, t)`，画面会在 `t = 0` 的瞬间发生一次刺眼的跳变。

解法是把“当前镜头与出发地的偏差”（`offsetAlpha` / `offsetBeta`）记录下来，在前 **35%** 的飞行路程中，用三次 Hermite **Smoothstep** 曲线把偏差平滑衰减到 `0`：

$$
b = \min\!\left(1, \frac{t}{0.35}\right), \quad \text{fade}(b) = 1 - b^2(3 - 2b)
$$

```ts title="map.vue — 沿大圆飞行 + 前 35% 航程 Smoothstep 偏差收敛"
const flyAlong = (from: [number, number], to: [number, number], duration: number) => {
  const control = globeControl()
  if (!control) { moveCamera(to, duration); return }
  cancelFlight()
  control.stopAllAnimation()

  const startBeta = control.getBeta()
  const offsetAlpha = control.getAlpha() - from[1]
  const offsetBeta = startBeta - unwrapDegrees(from[0] + 90, startBeta)
  let lastBeta = startBeta - offsetBeta
  const startedAt = performance.now()
  flying.value = true

  const step = (now: number) => {
    const t = Math.min(1, (now - startedAt) / duration)
    const blend = Math.min(1, t / 0.35)
    const fade = 1 - blend * blend * (3 - 2 * blend)
    const [lng, lat] = interpolateGreatCircle(from, to, t)

    lastBeta = unwrapDegrees(lng + 90, lastBeta)
    control.setAlpha(lat + offsetAlpha * fade)
    control.setBeta(lastBeta + offsetBeta * fade)

    if (t < 1) { flightFrame = requestAnimationFrame(step); return }
    flightFrame = undefined
    flying.value = false
  }
  flightFrame = requestAnimationFrame(step)
}
```

因为 Smoothstep 在 $b = 0$ 和 $b = 1$ 两端一阶导数都为 0，镜头从任意用户拖拽角度“吸回”大圆轨道的过程完全没有加速度突变，肉眼几乎察觉不到修正痕迹。

### 3. 驯服 `lines3D` 的随机流光起点

这是整页里最硬核的一个 WebGL 细节：`echarts-gl` 为了让多条航线的流光错落有致，每次重建 `lines3D` 时都会给 `_trailMesh` 的顶点属性 `start` 塞随机相位。但在我们的单段叙事播放里，这会导致**镜头刚从北京起飞，流光却从半路冒出来**，视觉上完全割裂。

查看 ECharts-GL 源码可知，流光进度由 `_trailMesh.__time` 和顶点属性 `geometry.attributes.start` 共同决定。因此在每次起飞渲染时，我们顺手把它们归零并标记 `dirty()`：

```ts title="map.vue — 对齐 WebGL 流光起点与镜头同帧起飞"
const renderSeries = (alignTrail: boolean) => {
  if (!chartInstance) return
  const trail = alignTrail ? currentTrail() : undefined
  if (trail) trail.__time = 0

  chartInstance.setOption({
    series: seriesData(),
    globe: { viewControl: { animationDurationUpdate: 0 } },
  })

  const geometry = alignTrail ? currentTrail()?.geometry : undefined
  if (!geometry?.attributes.start) return
  for (let i = 0; i < geometry.vertexCount; i++) {
    geometry.attributes.start.set(i, 0)
  }
  geometry.dirty()
}
```

同时把 `effect.period` 设成 `currentFlightMs / 1000`——至此，**流光头部与镜头以完全相同的起始帧、相同的周期、相同的球面弧线一起冲向目的地**。

---

## 五、Vue 3 播放状态机与 `{ flush: 'sync' }` 的微妙时序

自动播放逻辑抽在 `useJourneyPlayback.ts` 中，核心调度非常紧凑：

```ts title="useJourneyPlayback.ts — 变长航段定时器调度"
const schedule = (delay: number) => {
  timer = setTimeout(() => {
    timer = undefined
    index.value++
    if (index.value >= count.value - 1) pause()
    else schedule(stepDelay(index.value))
  }, delay)
}
```

看似平平无奇，却藏着一个极具迷惑性的 Vue 响应式时序坑：**当播放推进到最后一站时，第 4 行刚把 `index.value++`，第 5 行紧接着就执行 `pause()` 把 `playing.value` 置为了 `false`！**

如果视图层写的是普通 `watch(index, updateChart)`（Vue 默认 `flush: 'pre'` 异步微任务批处理），执行顺序会变成这样：

```mermaid
sequenceDiagram
    participant T as setTimeout (末站触发)
    participant S as index / playing 状态
    participant W as watch(index, updateChart)

    Note over T,W: 默认异步 flush: 'pre'（踩坑）
    T->>S: index.value++ (触发队列，未执行回调)
    T->>S: pause() -> playing.value = false
    S-->>W: 微任务执行 updateChart
    W->>W: 读到 playing === false，跳过 flyAlong！末站丢失飞行动画

    Note over T,W: 改为 flush: 'sync'（修复）
    T->>S: index.value++
    S->>W: 同步立刻执行 updateChart
    W->>W: 读到 playing === true -> 启动 flyAlong & flying = true
    T->>S: pause() -> playing.value = false（flying 维持流光直到飞完）
```

于是在 `map.vue` 中，仅需显式声明同步侦听，并用独立的 `flying` 标记保住最后一站飞行期间的流光显示：

```ts title="map.vue — 同步侦听保证最后一站正常起飞"
const effectVisible = computed(() => (playing.value || flying.value) && !reducedMotion.value)

// sync：自动播放走到最后一站时，定时器在 index++ 之后立刻 pause()，必须在此之前判断这一步是否属于播放
watch(index, updateChart, { flush: 'sync' })
```

> [!WARNING] 不要滥用 `flush: 'sync'`
> 同步侦听会在每次变更时立刻触发回调，无批处理优化。此处 `index` 是低频标量且需要严格捕获紧随其后的 `pause()` 前状态，正好是 `flush: 'sync'` 最标准的适用场景。

---

## 六、上线前补齐的生产级工程细节

把核心交互做顺之后，真正决定用户在不同设备上不崩、不卡、不串数据的，是这些容易被忽略的收尾工作：

1. **WebGL 上下文探测后立刻释放配额**  
   浏览器对单页允许同时存活的 WebGL Context 数量有硬上限（通常 8~16 个）。初始化前用临时 `<canvas>` 探测 WebGL 支持后，马上调用 `context.getExtension('WEBGL_lose_context')?.loseContext()` 主动销毁测试上下文，避免白占名额。
2. **移动端性能降级 & 贴图异步超时兜底**  
   - 桌面端开启 `shading: 'realistic'` 和 `postEffect`，移动端（`< 768px`）降级为 `shading: 'color'` 并关闭后期特效，显著降低发热与掉帧；
   - 地球贴图 `earth.jpg` 不阻塞首屏地球渲染：先用深海底色 `#17394b` 渲染出可交互球体，贴图异步 `onload` 后再动态替换，并设 `12s` 超时兜底给出重试按钮。
3. **请求代数（`generation`）防竞态**  
   用户在顶部切换「混双 / 女单 / 男单 / 2026 全部」时，通过自增 `generation` 检查 `isCurrentRequest(request)`，老请求的异步分页数据或贴图晚到时直接静默丢弃；同时 `loadJourneyPages` 内置了重复页检测，防止后端分页异常导致前端死循环请求。
4. **无障碍与切后台保护**  
   - 接入 `@vueuse/core` 的 `usePreferredReducedMotion()`：当系统开启“减弱动态效果”时，跳过镜头飞行和流光特效，直接切站；
   - 监听 `document.visibilitychange`：页面切到后台时自动暂停飞行与站点音频，避免切回来时状态错乱。
5. **Vite 精细拆包释放首屏**  
   `echarts-gl` 及其底层 3D 引擎 `claygl`、`zrender` 体积不小。一方面在进入页面时才动态 `Promise.all([import('echarts'), import('echarts-gl')])` 懒加载，另一方面在 `vite.config.ts` 的 `manualChunks` 中将 `echarts-gl`、`claygl`、`zrender`、`echarts-core` 逐一拆出主包，完全不影响站点其他页面的首屏加载速度。

---

## 七、把 WebGL 之外的数学做成 100% 可单测的纯函数

因为前文已经把几何与状态从 WebGL 视图里彻底抽离，在 `journey.test.ts` 中，我们不需要起任何无头浏览器，就能直接验证最关键的几何不变量：

```ts title="journey.test.ts — 球面插值与贴地箭头的确定性几何断言"
it('interpolates along the great circle, keeping endpoints and crossing the antimeridian', () => {
  // 跨越 ±180° 经线，中点精准落在 180° 而非 0°
  expect(interpolateGreatCircle([170, 0], [-170, 0], 0.5)[0]).toBeCloseTo(180, 6)

  // 北京 → 巴黎的大圆航线中点在高纬度（途经西伯利亚），而非经纬度均值 44.4°
  expect(interpolateGreatCircle([116.46, 39.92], [2.35, 48.86], 0.5)[1]).toBeGreaterThan(60)
})

it('draws a symmetric arrow head at the destination pointing along the arriving leg', () => {
  const from: [number, number] = [116.46, 39.92]
  const to: [number, number] = [2.35, 48.86]
  const arrow = buildArrowHead(from, to)!

  // 两翼等长（2.2°），且两翼间距约为 2 × 2.2 × sin(30°) = 2.2°
  expect(greatCircleDegrees(arrow[0], to)).toBeCloseTo(2.2, 6)
  expect(greatCircleDegrees(arrow[6], to)).toBeCloseTo(2.2, 6)
  expect(greatCircleDegrees(arrow[0], arrow[6])).toBeCloseTo(2.2, 1)
})
```

配合 `vi.useFakeTimers()` + Vue 的 `effectScope()`，还可以毫秒级验证变长航段飞行延迟、手动跳转打断、末站自动暂停与卸载清理定时器。

---

## 总结：可迁移到任意 3D 地图项目的 4 条经验

哪怕你用的不是 `echarts-gl`，而是 Three.js、Cesium 或 Mapbox GL，这套工程思路依然通用：

1. **球面运动一律上单位向量与 SLERP**：只要涉及经纬度过渡、跨日界线、大圆贴地几何，先 `toVec` 转到 $\mathbb{R}^3$ 算完再 `toCoord` 回来，比在二维经纬度里打补丁干净十倍。
2. **用局部正交基在曲面上作图**：目的地法向 $\mathbf{b}$ + 投影切向 $\mathbf{t}$ + 叉乘法向 $\mathbf{n}$，几行加减乘除就能在球面上精准绘制任意角度的箭头、扇区或标注。
3. **把“用户打断”当成一等公民**：任何自动播放的 3D 镜头，都要考虑用户拖动后的平滑接管（Smoothstep 偏差收敛）和随时暂停/重置。
4. **图形渲染归图形，数学逻辑归纯函数**：让 `WebGL` 层越薄越好，把几何算法和状态机都抽成可单测的纯函数，后期迭代才敢放手重构。
