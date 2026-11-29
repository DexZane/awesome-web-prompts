---
id: experiments-gallery
name: Experiments Gallery
scope: page
category: portfolio-studio
format: prompt
tech_stack:
  - HTML5
  - CSS3
  - Vanilla JS
  - Three.js (r128)
  - Custom GLSL Shaders
  - WebGLRenderTarget
  - Web Audio API
  - Google Fonts
tags:
  - Portfolio
  - Experiments Gallery
  - WebGL
  - GLSL
  - Glass Refraction
  - RGB Dispersion
  - Curved Gallery
  - Block Reveal
  - Scramble Title
recommended_ai:
  - Claude Fable 5.1
  - GPT-6 Astra
  - Gemini 3.8 Flash
  - Claude Code
  - Cursor
description:
  zh: "VEKTOR LAB 创意编码工作室 WebGL 弧形实验画廊——10 张海报微笑曲线排布、5×7 方块故障揭示、随机乱码标题定格、玻璃边缘折射色散后处理与三通道边缘游走流光"
  en: "VEKTOR LAB WebGL curved-gallery experiments hub featuring a 10-card smile-warped strip, 5x7 block-reveal shaders, scrambling monospace title, glass-rim refraction/dispersion post-process, and RGB drifting border lights"
preview: ""
author: Community
source_url: ""
---

# VEKTOR LAB — WebGL Experiments Gallery

> 为虚构创意编程工作室 **VEKTOR LAB** 打造的 100vh 固定视口 WebGL 实验作品画廊。单文件实现（Three.js r128 + 自定义 GLSL 顶点/片元着色器 + Web Audio API），将 10 个视觉实验呈现在“微笑弧线”与“5×2 网格”之间无缝切换的沉浸玻璃透镜舞台上。

## 效果预览

<!-- 将效果截图放在本目录下，推荐命名为 preview.png，并在 frontmatter 中更新 preview 字段 -->

## 简介

- **微笑弧线卡片长廊（Smile-Warped Infinite Strip）**：
  - 由 10 个实验复制为 3 组共 30 个 `PlaneGeometry(1, 1, 48, 1)` 网格无限循环排布，完全在顶点着色器中按视口中心距离形变——中央卡片最高（约 `44% H`），向两侧逐级收矮（`38%` → `33%`）并略微扬起外缘顶边。
  - 每张卡片对应的 DOM 标签通过 CPU 同源数学函数 `cardPt(card, u, v)` 实时同步位置与顶边倾斜角。
- **5×7 方块故障揭示与乱码标题（Block-Reveal & Scrambling Title）**：
  - 卡片入场或进入可视范围时，5×7 方格以随机阈值在 750ms 内揭开（临近开启方格采样中心像素色块过渡）；支持一键 `LIST/GRID` 平滑变形为居中的 `5×2` 网格并重播方块揭示。
  - 滚动或拖拽惯性未停稳前（`|target - pos| > 0.004`），底部 4.5vw 标题每隔 3 帧闪烁随机代码组合（如 `X5 F6A`），停稳后定格为中心卡片代号。
- **玻璃边缘折射色散与 RGB 游走流光后处理（Glass-Rim Post-Process）**：
  - 第一遍将渐变背景与 30 张卡片渲染至 `WebGLRenderTarget`；第二遍通过视口圆角矩形 SDF 法线向外采样，实现四周圆角玻璃透镜的边缘折射放大与 5-tap 切向 RGB 色散分离。
  - 三组独立的红/绿/蓝谐波通道沿屏幕周界游走并抑制黄色分量，叠加熏衣草底色在边框与底部边缘混出薄荷绿、青、蓝、粉紫流光；右侧调色板（BLACK/RED/GREEN/YELLOW/BLUE）可平滑过渡底色。
- **细节与音效交互**：
  - 点击卡片以 `clip-path` 幕布展开详情浮层（左侧 1100px 大图带 5×7 随机消隐黑块遮罩，右侧编号、标题与描述）；点击底部 3D 旋转十字视频（`mix-blend-mode: screen`）向前跳跃 3–6 张；左下角 `SFX` 开启 WebAudio 方波音效反馈。

## 使用说明

- **推荐 AI 工具**：Claude / GPT / Gemini / Cursor
- **使用方式**：
  - 复制 [prompt.md](prompt.md) 中的完整提示词至 AI 编程助手即可生成完整单文件实现。
  - 或直接在浏览器打开本目录下的 [index.html](index.html) 体验完整 WebGL 效果。

## 来源

- 来源：社区收录
- 作者：Community
