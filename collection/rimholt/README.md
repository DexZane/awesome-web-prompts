---
id: rimholt
name: Rimholt
scope: page
category: portfolio-studio
format: source-code
tech_stack:
  - HTML5
  - CSS3
  - Vanilla JS (ES Module)
  - Three.js (0.170.0)
  - WebGL
  - ShaderMaterial
  - Raycaster
  - Base64 Embedded Fonts
tags:
  - Portfolio
  - Rimholt
  - CGI Studio
  - VFX
  - Glass Spiral
  - Three.js
  - Multi-View SPA
  - Creative Agency
recommended_ai:
  - Claude Fable 5.1
  - GPT-6 Astra
  - Gemini 3.8 Flash
  - Claude Code
  - Cursor
description:
  zh: "Rimholt CGI 与视效工作室玻璃螺旋作品集源码——Three.js 0.170.0 自定义着色器与 SVG 引导线、Work/Project/About 三视图切换及内嵌 Geist 字体"
  en: "Rimholt CGI and VFX studio glass-spiral portfolio source code powered by Three.js 0.170.0 custom shaders, SVG leader lines, Work/Project/About multi-view navigation, and embedded Geist fonts"
preview: ""
author: Community
source_url: ""
---

# Rimholt — Glass Spiral VFX Portfolio

> 以源码形式收录的单文件 CGI 与视效工作室作品集（`116,234` 字节，内嵌 `Geist` 与 `Geist Mono` Base64 WOFF2 字体，ES Module 直接引入 `three@0.170.0`）。以 3D 玻璃螺旋画廊与 SVG 渐变引导线展示影视与沉浸式体验项目。

## 效果预览

<!-- 将效果截图放在本目录下，推荐命名为 preview.png，并在 frontmatter 中更新 preview 字段 -->

## 简介

- **Three.js 玻璃螺旋与引导线系统**：使用 `ShaderMaterial`、`CanvasTexture` 与 `Raycaster` 渲染 9 组高清 WebP 视觉作品，并叠加 SVG `#lines` 渐隐引导线与光点。
- **三视图单页切换**：包含 `#work`（作品螺旋展示）、`#project`（项目详情视图）与 `#about`（工作室介绍视图），通过顶部 `#nav` 切换。
- **性能与无障碍**：支持 `prefers-reduced-motion` 并具备完整 `aria-label` 与 `hidden` 视图状态管理。

## 使用说明

- **源码形式**：本条目为直接收录的可运行单文件源码，无独立 `prompt.md`。
- **使用方式**：直接在支持 WebGL 与 ES Module 的现代浏览器中打开本目录下的 [index.html](index.html) 预览。

## 来源

- 来源：社区收录（本地源码文件导入）
- 作者：Community
