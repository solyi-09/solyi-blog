<div align="center">

<img src="./public/favicon/sun-192.png" width="96" height="96" alt="Solyi" />

# Solyi Blog

> Sun & Hope! —— 坚定自信，来日方长

[![Blog](https://img.shields.io/badge/blog-blog.solyi.cc-4fd1a5)](https://blog.solyi.cc)
[![Home](https://img.shields.io/badge/home-www.solyi.cn-f59e0b)](https://www.solyi.cn)
![Astro](https://img.shields.io/badge/Astro-7-orange)
![Svelte](https://img.shields.io/badge/Svelte-5-ff3e00)
![Theme](https://img.shields.io/badge/theme-Firefly-8b5cf6)

**简体中文** | [English](README.en.md)

</div>

![博客首页预览](./.github/assets/preview.webp)

## 👋 关于

这里是 Solyi 的个人博客：[blog.solyi.cc](https://blog.solyi.cc)

一个用来记录生活碎碎念和技术分享的小站，也会写写 celebrate 莎头网站、后台管理等项目背后的实现。

## 📚 站点内容

| 栏目 | 说明 |
|---|---|
| 文章 | 生活记录、技术分享，支持归档、分类、标签与系列 |
| 动态 | 随手记录的碎碎念 |
| 项目 | 自己做过的网站与项目展示 |
| 收藏 | 相册、书签导航、视频收藏 |
| 关于 | 关于我、友链、留言板、打赏 |

## 🚀 我的项目

| 项目 | 说明 |
|---|---|
| [Solyi の 主页](https://www.solyi.cn) | 个人主站 |
| [celebrate-莎头网站](https://celebrate.solyi.cc) | 记录孙颖莎、王楚钦赛事、时间线、商务、公益等内容的球迷网站 |
| [celebrate-文档](https://celebrate-docs.solyi.cn) | celebrate 网站介绍与使用说明 |
| [celebrate-后台管理](https://celebrate-admin.solyi.cc) | celebrate 配套的后台管理系统 |
| [celebrate-巴黎混双纪念](https://celebrate.solyi.cc/paris/) | 巴黎奥运会混双夺冠纪念专题页 |

## 🛠️ 本地开发

环境要求：Node.js >= 22、pnpm

```bash
# 安装依赖
pnpm install

# 启动开发服务器（http://localhost:4321）
pnpm dev

# 构建生产版本
pnpm build

# 预览构建结果
pnpm preview
```

### 常用命令

| 命令 | 说明 |
|---|---|
| `pnpm new-post <文件名>` | 新建一篇文章 |
| `pnpm new-d <内容>` | 新建一条动态 |
| `pnpm lqips` | 重新生成图片模糊占位数据 |
| `pnpm check` | Astro 类型与错误检查 |
| `pnpm lint` / `pnpm format` | Biome 代码检查与格式化 |

### 内容与配置

```text
src/
├── config/            # 站点配置：站点信息、导航栏、侧边栏、壁纸、打赏等
├── content/
│   ├── posts/         # 文章（.md / .mdx）
│   ├── dynamic/       # 动态
│   ├── projects/      # 项目
│   └── spec/          # 关于、留言等特殊页面
└── ...
```

文章 Frontmatter 示例：

```yaml
---
title: 文章标题
published: 2026-12-08
description: 文章摘要
tags: [标签1, 标签2]
category: 分类
draft: false   # 设为 true 时不对外展示
pinned: false  # 是否置顶
---
```

## 🙏 致谢

本博客基于 [Firefly](https://github.com/CuteLeaf/Firefly) 主题搭建，Firefly 则基于 [fuwari](https://github.com/saicaca/fuwari) 二次开发，感谢原作者们的开源贡献。

- 技术栈：[Astro](https://astro.build)、[Svelte](https://svelte.dev)、[Tailwind CSS](https://tailwindcss.com)、[Iconify](https://iconify.design)
- 主题文档：[Firefly 使用文档](https://docs-firefly.cuteleaf.cn/)

## 📝 许可协议

代码部分遵循 [MIT license](./LICENSE) 开源协议，需保留以下版权声明：

- Copyright (c) 2024 [saicaca](https://github.com/saicaca) - [fuwari](https://github.com/saicaca/fuwari)
- Copyright (c) 2025 [CuteLeaf](https://github.com/CuteLeaf) - [Firefly](https://github.com/CuteLeaf/Firefly)

博客中的文章、图片等内容版权归作者所有，转载请注明出处。
