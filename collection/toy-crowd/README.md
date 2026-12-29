---
id: toy-crowd
name: Toy Crowd
scope: page
category: brand-lifestyle
format: prompt
tech_stack:
  - HTML5
  - CSS3
  - Vanilla JS
  - WebGL Chroma Key
  - WAAPI
  - requestVideoFrameCallback
  - Google Fonts
tags:
  - Ecommerce
  - Toy Crowd
  - FIGGO
  - Vinyl Figures
  - 360 Turntable
  - Chroma Key
  - Editorial Lookbook
  - Interactive Receipt
recommended_ai:
  - Claude Fable 5.1
  - GPT-6 Astra
  - Gemini 3.8 Flash
  - Claude Code
  - Cursor
description:
  zh: "FIGGO 潮玩盲盒街头群像电商首屏——8 位潮玩手办视差群像、悬停圆形 VIEW 光标、点击触发全屏色斑扩散与撕拉小票、WebGL 实时绿/紫幕抠像 360° 可拖拽转台视频，以及 FIGURES/SETS 交错网格切换"
  en: "FIGGO collectible vinyl-toy street lookbook hero with 8-figure parallax crowd, magnetic VIEW cursor, WAAPI colour flood, drop-in paper receipt, WebGL chroma-keyed 360° draggable turntable videos, and staggered SETS grid"
preview: ""
author: Community
source_url: ""
---

# FIGGO — Vinyl Street Figures

> 为虚构潮流手办品牌 **FIGGO** 打造的高帧率（目标 120fps）单文件全视口街头海报电商首屏。零外部框架与构建步骤，以 1600×900 设计坐标系承载 8 位潮玩角色群像、动态变宽巨型斜体系列词、WebGL 实时色度键控 360° 可拖拽转台视频与撕纸小票交互。

## 效果预览

<!-- 将效果截图放在本目录下，推荐命名为 preview.png，并在 frontmatter 中更新 preview 字段 -->

## 简介

- **8 位潮玩角色群像与相机视差**：基于 `1600×900` 设计舞台等比居中缩放，8 枚透明全身抠图角色按底部纵深分层站位，鼠标移动驱动前后景差异化视差漂移。
- **悬停磁吸 VIEW 光标与底栏联动**：悬停角色命中区将指针变为 72px 黑色圆形 `VIEW` 光标，底部信息栏平滑滚动切换角色名称与 3 枚单品圆形裁切预览胶囊，并空闲预加载对应转台视频。
- **点击聚光、色斑扩散与撕拉小票**：点击角色后其余角色隐退，目标位置以 WAAPI 弹出全屏色斑扩散、巨型系列词逐字母翻牌切换、右上角滑入锯齿撕纸小票（含整套九折一键加购与飞入购物袋抛物线动画）。
- **WebGL 实时绿/紫幕抠像 360° 转台**：两段 2206×946 四分屏同步旋转视频通过 WebGL 着色器实时抠除绿幕与洋红幕（含 2D Canvas 自动回退），播放中抽取 72 槽位 `ImageBitmap` 缓存以支持 360° 丝滑拖拽与惯性滑行。
- **FIGURES / SETS 双模式**：右侧竖排胶囊切换可将群像重排为 4×2（移动端 2×4）错落展示网格。

## 使用说明

- **推荐 AI 工具**：Claude / GPT / Gemini / Cursor
- **使用方式**：
  - 复制 [prompt.md](prompt.md) 中的完整提示词，粘贴至 AI 编程助手即可生成完整单文件代码。
  - 或直接在浏览器打开本目录下的 [index.html](index.html) 预览现成可运行版本。

## 来源

- 来源：社区收录
- 作者：Community
