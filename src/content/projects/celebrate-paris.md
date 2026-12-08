---
title: "celebrate-巴黎混双纪念"
slug: celebrate-paris
published: 2026-07-29
order: 70
description: "为孙颖莎、王楚钦巴黎奥运会混双夺冠制作的纪念专题页。从 2017 年的亚青赛到 2024 年的巴黎，用一页滚动长卷回顾这段并肩八年的混双之路。"
image: "images/celebrate-paris.avif"
status: "published"
tags:
  - HTML
  - CSS
  - JavaScript
link:
  - label: "访问"
    icon: "material-symbols:language"
    value: "https://celebrate.solyi.cc/paris/"
  - label: "celebrate"
    icon: "material-symbols:home"
    value: "https://celebrate.solyi.cc"
---

## 简介

celebrate-巴黎混双纪念 是 [celebrate 莎头网站](/projects/celebrate/) 的一个特别专题页，纪念孙颖莎、王楚钦在 2024 年巴黎奥运会上夺得国乒奥运史上第一枚混双金牌。

> 2024 年 7 月 30 日 · 巴黎南竞技场 · 决赛 4-2

整个页面是一份可以向下滚动浏览的「纪念档案」，用法式插画风格和米白纸张质感，串起从 2017 年韩国牙山到 2024 年巴黎的八年。

## 页面章节

- **开篇**：埃菲尔铁塔插画、巴黎奥运会标识与决赛信息
- **ROAD TO PARIS · 展望那个夏天**：从杭州亚运会到巴黎出征，一路喊出的「莎头，巴黎见！」
- **THAT SUMMER · 回到那个夏天**：回到巴黎南竞技场的比赛现场
- **THE PODIUM · 并肩，站上最高处**：领奖时刻与现场原声解说
- **THE JOURNEY · 一起走过的路**：芽山初冠、雅加达摘金、青奥咬金、休斯敦加冕、德班卫冕、杭州相见、巴黎加冕、多哈三连冠
- **THREE CROWNS · 世乒赛混双三连冠**：休斯敦、德班、多哈，三座城市，同一座兹·赫杜塞克杯
- **A LOVE LETTER · 幸福它永远满座**：写给所有喜欢他们的人

## 技术实现

⚡ 原生实现：不依赖任何框架，使用原生 HTML、CSS 与 JavaScript 编写，页面轻量、加载快。

⚡ 滚动叙事：基于 IntersectionObserver 监听各章节进入视口，触发渐显动画，并同步右侧的章节导航圆点。

⚡ 星空粒子：开篇使用 Canvas 2D 绘制星点粒子，配合 requestAnimationFrame 驱动动画，并在画布离开视口时暂停绘制，节省性能。

⚡ 分章节配乐：不同章节对应不同的配乐，切换时通过音量渐变实现淡入淡出；播放现场原声时自动压低背景音乐，结束后再恢复。

⚡ 无缝画廊：「一起走过的路」等章节使用纯 CSS 动画实现左右反向、无缝循环滚动的图片长廊。
