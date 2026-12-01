---
id: pancake-cafe
name: Pancake Café
scope: page
category: brand-lifestyle
format: prompt
tech_stack:
  - HTML5
  - CSS3
  - Vanilla JS
  - HTML5 Canvas 2D
  - requestVideoFrameCallback
  - Polar Blob Mask Compositing
  - Google Fonts
tags:
  - Restaurant
  - Pancake Café
  - STACKS
  - Pinned Scroll Story
  - Video Frame Scrubbing
  - Canvas Compositing
  - Interactive Swatches
  - Shopping Cart
recommended_ai:
  - Claude Fable 5.1
  - GPT-6 Astra
  - Gemini 3.8 Flash
  - Claude Code
  - Cursor
description:
  zh: "STACKS 美式酪乳松饼屋单屏固定滚动叙事落地页——三段 25fps AI 视频逐帧解码缓存与子帧混合、极坐标有机糖浆染色遮罩、三层松饼热点聚光暗化、旋转滚徽章与右侧滑动购物车"
  en: "STACKS buttermilk pancake café pinned scroll-story landing page with 25fps video frame caching and sub-frame blending, polar-blob syrup dye compositing, three-layer pancake hotspot dimming, rotating scroll badge, and slide-over cart drawer"
preview: ""
author: Community
source_url: ""
---

# STACKS — Buttermilk Pancakes Pinned Scroll Story

> 为虚构松饼屋品牌 **STACKS** 打造的单页单区块固定滚动叙事体验。全页零外部框架与构建步骤，以 12.35 屏长的 `#story` 驱动黏性全屏 `<canvas id="scene">`，将三段 1920×1080 25fps 视频流预解码为 JPEG 帧缓存并执行连续子帧混合，串联「盘坐松饼 → 飘升离场 → 糖浆有机晕染 → 第三层松饼落下 → 人物回归落座」的八段式叙事。

## 效果预览

<!-- 将效果截图放在本目录下，推荐命名为 preview.png，并在 frontmatter 中更新 preview 字段 -->

## 简介

- **视口自适应 `--u` 比例系统**：桌面端基于 `1440×900` 的 `min(100vw / 1440, 100vh / 900)` 等比缩放；小于等于 `820px` 宽或竖屏视口下自动切换 `100vw / 430` 移动端排版与人像构图定位。
- **视频逐帧缓存与子帧混合**：页面后台依次使用 `requestVideoFrameCallback`（无则回退定点 `seeked`）将 3 段视频抽帧为预解码 JPEG 图像，配合指数阻尼 `shown` 实现正向与反向丝滑擦洗与边缘羽化融合。
- **极坐标有机糖浆染色遮罩（Beat 3）**：切换 Honey / Vanilla cream / Strawberry / Cocoa maple 四色糖浆按钮时，在离屏画布生成 72 点极坐标有机波动模糊遮罩并通过 `destination-in` 叠加晕染。
- **三层松饼热点聚光暗化（Beat 5）**：三枚脉冲圆点与饼层热区联动，悬停或点击某层时通过 `evenodd` 反向裁剪涂覆半透明奶油遮罩暗化其余两层，并在上方浮现标签胶囊。
- **完整购物抽屉交互**：右上角 `CART` 徽章计数缩放弹跳，侧滑抽屉按 330% 静态图定位裁剪展示单品缩略图，实时累计总额并支持 `Escape` 与蒙层关闭。

## 使用说明

- **推荐 AI 工具**：Claude / GPT / Gemini / Cursor
- **使用方式**：
  - 复制 [prompt.md](prompt.md) 中的完整提示词，粘贴至 AI 编程助手即可生成完整单文件代码。
  - 或直接在浏览器打开本目录下的 [index.html](index.html) 预览现成可运行版本。

## 来源

- 来源：社区收录
- 作者：Community
