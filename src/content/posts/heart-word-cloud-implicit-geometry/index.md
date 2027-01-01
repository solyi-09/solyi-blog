---
title: 不引词云库：用隐函数几何手写一个“心形词云”布局算法
published: 2026-12-28
description: 放弃笨重的 Canvas 像素碰撞词云库，用 130 行纯 TypeScript + 心形隐函数水平切片，配合 SVG 渲染、HSL 二维色板与依赖注入单测，做出清晰、克制、适配暗黑模式与移动端的心声词云。
image: ""
tags: [前端算法, SVG, 几何, Vue3, CSS, Celebrate]
category: 前端实战
series: Celebrate 前端工程实战
seriesOrder: 2
draft: false
---

<!-- 建议后续补充一张心声墙词云在明/暗模式下的实拍图放到同目录（如 cover.webp），并在 frontmatter 填 image: ./cover.webp -->

在 [Celebrate](https://celebrate.solyi.cc/home) 的「心声墙」里，我想按年份把大家写下的祝福汇成一朵**心形词云**。

动笔之前，我先试着评估过几个常见的词云方案（`wordcloud2.js`、`echarts-wordcloud`、`d3-cloud`），结果越看越觉得别扭：

- **依赖偏重**：为了一个社区小板块，要么再挂一套 ECharts 词云插件，要么拉一套靠 Canvas 逐像素扫描碰撞的传统库；
- **清晰度与交互感差**：基于 `<canvas>` 位图画出来的词云，做 hover 高亮其他词变暗、键盘 Tab 聚焦、读屏无障碍、暗黑模式秒切换，全得自己另写一套点击命中反算；
- **中文排版不友好**：传统词云热衷于把词随机旋转 $90^\circ$ 竖着塞缝隙，英文看着还行，中文里一堆横七竖八的祝福语挤在一起，既难读又显得杂乱；
- **心形轮廓靠 PNG 遮罩**：用一张固定比例的黑白心形图做 mask，一到 `320px` 窄屏手机上，要么留大片空白，要么核心大词直接放不进去被丢弃。

后来干脆停下来想：**我们的词云只有 50 个以内的高频词，为什么不直接用数学方程把心形算出来，自己排坐标，交给 SVG 渲染？**

最终写完，整个核心布局算法 `boardWordCloud.ts` 只有 **130 行纯 TypeScript，零第三方依赖**。这篇记录一下从几何直觉到排版细节的完整思考。

---

## 一、整体思路：放弃“螺旋随机碰运气”，改用“隐函数水平切片”

传统词云（如 `d3-cloud`）用的是阿基米德螺线逐点试探 + 像素级碰撞检测：每次排一个词，从中心往外画螺旋，每走一步就检查像素有没有撞上已放的词。算法通用，但计算不可控、容易乱旋转、且很难保证小屏幕下高权重词一定留在视野中心。

换个角度看，**汉字和中文短语天然适合按行阅读**。既然我们要的是“整齐、克制、像一封手写情书般的心形”，完全可以把问题转化成：

1. 用**心形隐函数**在画布上切出 8 条水平行带（Horizontal Bands）；
2. 按**从中心向外**的顺序，把按权重降序排好的词贪心塞进各条行带；
3. 每条行带内再做一次**居中对称重排**，让最重的词落在视觉轴线上。

![心形隐函数水平带状切片与中心优先填充原理](./heart-band-slicing.svg)

这个思路写起来出奇地干净，没有一点像素扫描的黑魔法，所有边界都可以用数学直接推导和断言。

---

## 二、心形轮廓怎么切：隐函数 + 5 点纵向全高采样

在解析几何里，最经典的心形隐函数是：

$$
(n_x^2 + n_y^2 - 1)^3 - n_x^2\, n_y^3 \le 0
$$

把像素坐标 $(x, y)$ 归一化到心形所在的标准坐标系（横向跨度 `2.4`，纵向从顶部 `1.3` 到底部 `-1.2`）：

```ts title="boardWordCloud.ts — 心形隐函数判定"
function insideHeart(x: number, y: number, width: number, height: number) {
  const nx = (x / width - 0.5) * 2.4
  const ny = 1.3 - (y / height) * 2.5
  return (nx * nx + ny * ny - 1) ** 3 - nx * nx * ny ** 3 <= 0
}
```

接下来我在纵向预设了 8 条水平带（`[中心位置比例, 行高比例]`）：

```ts
const bands = [
  [0.10, 0.065], [0.20, 0.08], [0.31, 0.10], [0.43, 0.11],
  [0.55, 0.10],  [0.66, 0.085], [0.76, 0.075], [0.84, 0.065],
]
```

这里有一个很容易踩的几何细节：**扫描每一条水平带的左右边界 `[left, right]` 时，千万不能只测行带的中心线 `centerY`！**

如果只测 `centerY`，在心形顶部凹槽和底部心尖这些曲率陡峭的地方，文字的中线虽然在心形里，但文字的上下四个角会戳出轮廓之外。

解法是**全高 5 点采样**——对每个横向采样点 `x`（步长 `2px`），要求该行带上下 `[0, 0.25, 0.5, 0.75, 1]` 五个高度全部落在心形内部，才算有效区间：

```ts title="boardWordCloud.ts — 水平切片与自动分裂顶部双瓣"
const rows: HeartRow[] = []

for (const [center, fraction] of bands) {
  const centerY = center * height
  const bandHeight = Math.max(24, Math.floor(fraction * height))
  let left: number | null = null

  // 贯穿整条行带高度做 5 点采样，而非只测水平基线
  for (let x = 0; x <= width; x += 2) {
    const fits = [0, 0.25, 0.5, 0.75, 1].every(t =>
      insideHeart(x, centerY + (t - 0.5) * bandHeight, width, height),
    )
    if (fits && left === null) left = x
    if ((!fits || x + 2 > width) && left !== null) {
      const right = x - 2
      if (right - left >= 32) {
        rows.push({
          centerY,
          height: bandHeight,
          left,
          right,
          priority: Math.abs(center - 0.43),
          words: [],
        })
      }
      left = null
    }
  }
}
```

这段 20 行循环带来一个非常漂亮的“白捡效果”：**在最上面两条带（`center = 0.10, 0.20`）扫描时，遇到心形顶部的 V 形凹槽，`fits` 会先变 `true` → 进凹槽变 `false` → 到右瓣再变 `true`，代码不用写任何特判，就会自动切出左右两段独立的 `HeartRow`！** 心形的双瓣轮廓天然成立。

---

## 三、四个排版细节，决定词云看起来“高级”还是“土气”

轮廓切出来后，怎么把词填进去才好看？实际调教过程中，有四个取舍影响最大：

### 1. 对数 + 幂次压缩字号，驯服极端词频

真实社区数据几乎都服从长尾分布：排第一的「健康」可能出现 400 次，第二名 80 次，后面几十个词集中在 5~20 次。如果直接线性映射字号，画面上只会剩一个巨无霸和一群看不清的小蚂蚁。

先对权重做 $\ln(1 + w)$ 对数平滑，再叠一层 $1.6$ 次幂拉开头部层次：

$$
r = \frac{\ln(1 + w) - \ln(1 + w_{\min})}{\ln(1 + w_{\max}) - \ln(1 + w_{\min})}, \quad \text{fontSize} = \operatorname{round}\!\left(16 + r^{1.6} \cdot (\text{maxSize} - 16)\right)
$$

当所有词权重相等（`max === min`）时，`ratio` 兜底为 `0.5`，所有词统一落到中等档位（`level: 3`），不会出现 `0 / 0 = NaN` 的边界崩坏。

### 2. 从视觉腹地 `0.43` 向外优先填充

切好的 `rows` 按 `Math.abs(center - 0.43)` 排序，先填最宽、最居中的“心腹”行，再上下辐射到双瓣和心尖。

这么做在手机窄屏（比如 `320px`）上价值巨大：当画布太小装不下全部 50 个词时，**能挤上画面的永远是排名最靠前的核心词，绝不会出现“大词塞不下，最后画布里全是排第 40 名的边角小词”的事故。**

### 3. 长短语宁缺毋滥：拒绝“过度缩字”破坏权重诚实度

用户常会写比较长的祝福短语。如果剩余宽度不够，稍微按比例微调一下字号可以接受；但要是强行把一个权重很高的词压到它应有字号的 50%，读者一眼看过去会误以为这是个冷门词。

因此在 `addWord` 中加了一道“诚实度红线”：

```ts title="boardWordCloud.ts — 长词自适应与 75% 下限保护"
const bandSize = Math.floor((row.height - 8) / 1.25)
let fontSize = Math.min(desired, bandSize)
if (fontSize < 16) continue

// 长短语在不折行的前提下微调字号，但不允许低于可读下限或应有字号的 75%
const fitted = Math.min(
  fontSize,
  Math.floor((fontSize * (available - 8)) / Math.max(1, measure(item.word, fontSize))),
)
if (fitted < 16 || fitted < fontSize * 0.75) continue
```

压得太狠就直接 `continue`，把当前空位留给后面更短、更契合尺寸的词；而这个长词会在下一条更宽的行带里体面落位。

### 4. 行内奇偶交替排布 + 克制的 `±6°` 微倾

同一行里如果按贪心放入顺序从左到右排，大词全堆在左边，整颗心会向左倾斜失衡。

最终落位坐标前，做一个两行代码的**奇偶交替重排**：

```ts title="boardWordCloud.ts — 行内高权重词居中对称排布"
const ordered: PositionedBoardWord[] = []
row.words.forEach((word, index) => {
  if (index % 2) ordered.unshift(word)
  else ordered.push(word)
})
```

假设一行进了 `[#0, #1, #2, #3, #4]`（权重递减），重排后变成 `[#3, #1, #0, #2, #4]`——最重的 `#0` 稳稳坐镇中心，次重的 `#1`、`#2` 护在左右，整行再在 `[row.left, row.right]` 内居中摊开间距。

至于旋转角度，我把范围死死锁在 `0°` 和极少数词的 `±6°`（且少于 10 个词时完全不转）：既有一点手写便签的呼吸感，又完全不影响中文横向扫读。

---

## 四、把布局与渲染解耦：Canvas 测字 + SVG 渲染 + HSL 二维色板

布局算法写好了，怎么测文字宽度、怎么渲染到页面，才既精准又方便维护？

### 1. 依赖注入 `measure`，把 DOM 隔离在算法之外

`layoutBoardWords(list, width, height, measure)` 自己不碰任何浏览器 API，而是把测宽函数 `measure(word, fontSize)` 作为参数注入进去：

- **运行时（Vue 组件内）**：用离屏 `<canvas>` 的 `context.measureText()` 搭配容器实时 `getComputedStyle(element).fontFamily` 精确测宽；同时监听 `document.fonts.ready`，等站点的温润自定义字体加载完再重排一次，彻底避免“系统字体算出的宽 → 自定义字体渲染溢出”的经典坑。
- **测试时（Vitest）**：直接传 `(word, size) => Array.from(word).length * size`，无 DOM、零异步，毫秒级跑完所有几何边界测试。

```ts title="BoardWordCloud.vue — ResizeObserver + 字体就绪重绘"
function draw() {
  const element = canvasRef.value
  if (!element) return
  activeWord.value = null
  canvasWidth.value = Math.floor(element.getBoundingClientRect().width)
  const context = document.createElement('canvas').getContext('2d')
  if (!context) return
  const family = getComputedStyle(element).fontFamily

  positionedWords.value = layoutBoardWords(
    words.value,
    canvasWidth.value,
    canvasHeight.value,
    (word, size) => {
      context.font = `600 ${size}px ${family}`
      return context.measureText(word).width
    },
  )
}

onMounted(() => {
  void document.fonts.ready.then(() => {
    if (!disposed) scheduleDraw()
  })
})
```

### 2. 为什么最终选 SVG 渲染而不是 Canvas？

算完坐标后，页面直接用 `<svg :viewBox="0 0 w h">` 渲染每个 `<text>` 节点。对于 50 个以内的词，SVG 相比 Canvas 几乎是降维打击：

- **任意缩放永远锐利**，高分屏无需折腾 DPR 放大与模糊问题；
- **纯 CSS 驱动交互与入场动效**：给每个词绑定 `--i: word.rank - 1`，用 `animation-delay: calc(var(--i) * 8ms)` 做出从高热词到边缘词的涟漪浮现；悬停或聚焦某个词时，一行 CSS `.is-focusing .wish-cloud__word:not(.is-active) { opacity: .28 }` 就能让其余词退暗，配合 `transform-box: fill-box; transform-origin: center` 原地放大当前词；
- **天然无障碍**：每个 `<text>` 自带 `tabindex="0"` 和 `aria-label`，配合 `sr-only` 语义列表和 `@media (prefers-reduced-motion: reduce)`，键盘用户和读屏用户都能完整阅读。

### 3. 纯 CSS HSL 二维色板：零硬编码搞定暗黑模式

很多词云配色会把颜色写死在 JS 数组里，一切暗黑模式字就糊成一团。这里我把颜色拆成两个正交维度交给 CSS 变量：

- **色相维度（`--hue`）**：5 组低侵略性色相（玫红 `345`、钴蓝 `215`、暖橙 `28`、柔紫 `265`、青绿 `158`），按 `rank % 5` 循环错开；
- **热度维度（`--sat` / `--light`）**：按词频分 5 档（`l1 ~ l5`）。浅色模式下热度越高越深沉（明度 `56% → 32%`），暗黑模式下**反转明度曲线**，热度越高越明亮（明度 `54% → 82%`）！

```css title="BoardWordCloud.vue — HSL 二维色板与暗黑模式明度反转"
.wish-cloud__word { fill: hsl(var(--hue) var(--sat) var(--light)); }
.wish-cloud__word--h0 { --hue: 345; }
.wish-cloud__word--h1 { --hue: 215; }
.wish-cloud__word--h2 { --hue: 28; }
.wish-cloud__word--h3 { --hue: 265; }
.wish-cloud__word--h4 { --hue: 158; }

/* 浅色背景：越热门饱和度越高、越深（对比度越高） */
.wish-cloud__word--l1 { --sat: 26%; --light: 56%; }
.wish-cloud__word--l5 { --sat: 56%; --light: 32%; }

/* 暗黑背景：反转明度曲线，越热门越明亮 */
.dark .wish-cloud__word--l1 { --sat: 24%; --light: 54%; }
.dark .wish-cloud__word--l5 { --sat: 62%; --light: 82%; }
```

这样既不用在 JS 里写任何颜色逻辑，又能顺利通过项目里的“暗黑模式硬编码颜色棘轮测试”。

### 4. 顺手打磨的两个小细节

- **气泡防裁切钳制**：悬停/点击词时弹出的热度气泡 `wish-cloud__tip`，按文字长度估算半宽，用 `Math.min(Math.max(centerX, half + 8), canvasWidth - half - 8)` 锁死在画布左右边缘内，且顶部空间不足 `44px` 时自动翻转到文字下方展示。
- **年份切换请求竞态**：`useBoardWordCloud.ts` 里用自增 `sequence` 编号，用户快速在 `2025 / 2026` 之间来回切年份时，慢响应的旧年份数据不会覆盖新一年。

---

## 五、用几何不变量写单元测试，彻底告别“肉眼看像不像”

把 `layoutBoardWords` 抽成纯函数后，最爽的莫过于可以用数学断言替肉眼把关。在 `boardWordCloud.test.ts` 中，我们直接校验了 4 类几何不变量：

1. **严格心形包络验证**：遍历每个已放置词的包围盒 9 个关键点（左/中/右 × 上/中/下），全部代入心形隐函数，断言值 $\le 10^{-5}$；
2. **零重叠断言**：任意两词的 AABB 矩形严格分离；
3. **轮廓形态断言**：首行必须同时在画布中线左右两侧都有词（证明顶部双瓣成形），末行跨度必须小于腰部跨度的 60%（证明心尖收窄成形）；
4. **极端手机窄屏保障**：在 `320×440` 画布下，至少放入 12 个词，全部字号 $\ge 16\text{px}$，且留下的都是最高排名的头部词。

```ts title="boardWordCloud.test.ts — 校验每个词的 9 个包围盒顶点都在心形轮廓内"
it('fits every word inside the heart silhouette, including its top notch', () => {
  const words = layoutBoardWords(
    Array.from({ length: 50 }, (_, i) => ({ word: `愿${i}`, weight: 50 - i })),
    600,
    520,
    measure,
  )
  expect(words.length).toBeGreaterThan(15)

  for (const word of words) {
    for (const x of [word.x, word.x + word.width / 2, word.x + word.width]) {
      for (const y of [word.y, word.y + word.height / 2, word.y + word.height]) {
        const nx = (x / 600 - 0.5) * 2.4
        const ny = 1.3 - (y / 520) * 2.5
        expect((nx * nx + ny * ny - 1) ** 3 - nx * nx * ny ** 3).toBeLessThanOrEqual(0.00001)
      }
    }
  }
})
```

---

## 复盘与一点反思

写完这套心形词云后，我最大的感受是：**很多时候我们以为必须引一个重型可视化库才能做出的效果，如果先把业务约束想清楚（比如“只需 50 词”“中文优先横向阅读”“要融入全站暗黑主题”），自己用几十行几何代码写出来的方案，反而比通用库更轻、更锐利、更可控。**

当然，这套水平切片方案也有它的边界和后续可优化空间：
- **适合场景**：50~80 词以内、追求整齐克制、需要清晰交互和无障碍支持的中文词云；如果是几百上千个高频词的大屏密度图，依然应该用位图碰撞或 Canvas/WebGL 渲染。
- **未来可扩展方向**：因为 `insideHeart` 只是一个 `(x, y, width, height) => boolean` 谓词函数，只要把它抽象成参数，换一个隐函数（比如五角星、圆环、乒乓球拍轮廓），整套切片、排序、SVG 渲染与暗黑 HSL 色板就能直接复用。
