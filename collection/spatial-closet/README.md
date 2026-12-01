---
id: spatial-closet
name: Spatial Closet
scope: page
category: brand-lifestyle
format: prompt
tech_stack:
  - HTML5
  - CSS3
  - Vanilla JS
  - CSS 3D Transforms
  - FLIP Animation
  - CSS Sprite Clipping
  - Google Fonts
tags:
  - Dashboard
  - Spatial Closet
  - AR Concept
  - Spatial UI
  - 3D Perspective
  - FLIP Animation
  - CSS Sprite
  - Fashion E-Commerce
recommended_ai:
  - Claude Fable 5.1
  - GPT-6 Astra
  - Gemini 3.8 Flash
  - Claude Code
  - Cursor
description:
  zh: "Atelia 暗胡桃木衣帽间 AR 空间购物交互首屏——零 backdrop-filter 高性能渐变玻璃窗框、斜向攀升标签药丸、2×4 透视旋转商品墙、FLIP 飞出卡片与 4×2 孤立单品雪碧图精确裁剪"
  en: "Atelia AR spatial closet shopping hero inside a dark-walnut walk-in closet with zero-backdrop-filter tinted glass, climbing tab pills, rotated 2x4 tile wall, FLIP pop-out card, and clipped 4x2 product sprites"
preview: ""
author: Community
source_url: ""
---

# Atelia — Spatial Closet (AR Shopping Hero)

> 为虚构时尚概念品牌 **Atelia** 打造的全视口空间计算 / AR 衣帽间购物首屏。单文件零依赖实现，画面悬浮于高分辨率暗胡桃木步入式衣帽间实景之中，严格禁用 `backdrop-filter` 与逐帧布局重排，纯以渐变玻璃质感、CSS 3D 透视平面与 FLIP 飞出动画还原空间橱窗体验。

## 效果预览

<!-- 将效果截图放在本目录下，推荐命名为 preview.png，并在 frontmatter 中更新 preview 字段 -->

## 简介

- **三大空间层次结构（16:9 居中舞台 `--u` 单位体系）**：
  - **左侧特写窗框（`#win`）**：暖灰褐渐变玻璃框架微倾 `rotateY(-7deg) rotateZ(-0.8deg)`，顶部 `rotateZ(-4deg)` 攀升排列 **TRENDING / COLLECTIONS / EXPLORE** 药丸标签（激活项自动伸出连接茎），内部三套时尚大片与品类视图以 `0.7s` 交叉淡入切换。
  - **右侧 2×4 透视商品墙（`#wall`）**：以 `rotateY(-24deg)` 向观察者倾转，右列（Shoes / Accessories / Bags / Sale）比左列（Jewelry / Outerwear / Clothing / Editorial）更大更近，悬停时沿 `Z` 轴弹出 `2.4u`。
  - **前景悬浮弹出卡片（`#pop`）**：独立于 3D 平面之外，默认停靠 `"Clothing · 345 items ↗"` 并跨越窗框右缘。
- **FLIP 飞出联动与单品雪碧图防溢出裁切**：
  - 点击任意分类磁贴，原位磁贴隐身并由 `#pop` 在 650ms 内按 `cubic-bezier(.2,.85,.25,1.05)` 从磁贴屏幕矩形 FLIP 飞入前景卡位，同时左侧窗框同步切入该分类单品展示及 `"Shop now" / "← Back"` 操作胶囊。
  - 8 件商品均源自同一张 `2048×1360` 透明 4×2 单品图集，基于 `offsetWidth/offsetHeight` 缩放并配合 `clip-path: inset(...)` 精确限定边框，彻底杜绝相邻商品串影。
- **零抖动光标视差与竖屏自适应**：
  - 指针视差按 `×0.06` 缓动逼近并在静止时自动停写样式；支持 `← / →` 切换标签与 `Esc` 返回；竖屏（宽高比 `≤ 1:1`）自动转为上下双段无旋转布局。

## 使用说明

- **推荐 AI 工具**：Claude / GPT / Gemini / Cursor
- **使用方式**：
  - 复制 [prompt.md](prompt.md) 中的完整提示词至 AI 编程助手即可生成完整单文件实现。
  - 或直接在浏览器打开本目录下的 [index.html](index.html) 体验交互效果。

## 来源

- 来源：社区收录
- 作者：Community
