---
id: box-set
name: CD Box Set
scope: page
category: creative-motion
format: prompt
tech_stack:
  - HTML5
  - CSS3
  - Vanilla JS
  - Three.js (WebGL)
  - MeshPhysicalMaterial
  - Lenis Smooth Scroll
  - Canvas 2D Particle Text
  - Google Fonts
tags:
  - Music
  - Box Set
  - CD Box Set
  - Three.js
  - WebGL
  - Scroll-Driven Animation
  - Lenis
  - 3D Product
  - Brutalist Editorial
recommended_ai:
  - Claude Fable 5.1
  - GPT-6 Astra
  - Gemini 3.8 Flash
  - Claude Code
  - Cursor
description:
  zh: "Fable — Five Rooms 五碟装 CD 盒装专辑全滚动叙事落地页——Three.js 光盘装盒/合盖停泊/五列微型盘/开盖弹盘与巨型 F 字插槽吞盘、Canvas 等宽粒子背景排斥绿闪动效"
  en: "Fable — Five Rooms 5-CD box set scroll-choreographed landing page with Three.js photoreal discs and clear jewel case, neon-reactive scattered monospace particle field, and slot-loading giant F"
preview: ""
author: Community
source_url: ""
---

# Fable — Five Rooms (CD Box Set)

> 为虚构五碟装电子音乐合辑 **"Fable — Five Rooms"** 打造的单页滚动驱动 3D 专辑落地页。全屏透明 Three.js 视口层随页面滚动全程编排五张实体感 CD 光盘与透明五碟装塑料盒（Jewel Case）的动态调度，搭配桌面端鼠标排斥并闪烁霓虹绿的损坏打印风格等宽文本粒子场与 Lenis 平滑滚动。

## 效果预览

<!-- 将效果截图放在本目录下，推荐命名为 preview.png，并在 frontmatter 中更新 preview 字段 -->

## 简介

- **纯滚动编排的 Three.js 3D 舞台（z-index 20）**：
  - **1:1 CSS 像素坐标系**：35° 垂直视场角投影使世界坐标深度 `0` 处 `1 unit = 1 CSS px`，光盘与盒体精确停靠在 DOM 元素位置上。
  - **Hero 扇形散落 → 逐张入盒 → 停泊底栏**：5 张高光金属/彩虹数据面光盘随滚动依次弧线飞起翻转 `180°` 叠落到烟熏内托轮毂，盒盖合拢后缩小并停靠在底部 `#00ff1f` 霓虹绿 `"↗ Explore the set ↗"` 横条上。
  - **About 五列微型光盘**：随着五列分栏（Foyer / Chamber / Hall / Cellar / Attic）进入视口，五张微型光盘从下方中间盘旋飞入并右对齐落入各栏；`Attic` 栏执行黑色色块左擦高亮。
  - **Booklet 固定段（240vh）**：透明盒体升至页面中左方、自转 `360°` 展示封面与侧脊、再掀开盒盖露出内页曲目表并按从上到下顺序依次弹出 5 张光盘；右上角支持 `Tracks / Notes / Credits` 分段切换与一键复制。
  - **Spec 固定段（450vh）与巨型 "F" 字插槽**：右侧巨型挤出 3D 黑色字母 `"F"` 竖笔自带细长插槽，5 张光盘依次自左下弧线放大掠过并侧立塞入插槽消失。
- **损坏打印机风格等宽字符粒子场（Scattered Text Field）**：
  - 基于确定性种子（Hero `seed = 3`、Booklet `seed = 7`）在 4 列（移动端 2 列）内生成残缺缩进、随机空格与缺字的单倍等宽文本。
  - 桌面端精细指针上由 Canvas 驱动每字符独立弹簧粒子（`spring 0.05`, `damping 0.84`），150px 内受指针径向推力排斥并随位移从 `17%` 粉白渐变闪烁至 `#00ff1f` 霓虹绿，点击释放 `5×` 冲击波并在静止或离屏时自动休眠。
- **系统浅/深色自适应与完整降级**：浅色段在系统深色模式下自动反转为黑底白字；`< 760px` 或 `prefers-reduced-motion` 下关闭固定滚动与 Lenis 平滑，降级为静态 HTML/CSS 与标准文档流。

## 使用说明

- **推荐 AI 工具**：Claude / GPT / Gemini / Cursor
- **使用方式**：
  - 复制 [prompt.md](prompt.md) 中的完整提示词至 AI 编程助手即可生成完整单文件代码。
  - 或直接在浏览器打开本目录下的 [index.html](index.html) 体验完整滚动编排。

## 来源

- 来源：社区收录
- 作者：Community
