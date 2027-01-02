---
id: skarvo
name: Skarvo
scope: page
category: portfolio-studio
format: source-code
tech_stack:
  - HTML5
  - CSS3
  - Vanilla JS (ES Module)
  - Three.js (Bundled)
  - WebGL2
  - ShaderMaterial
  - MeshPhysicalMaterial
  - Base64 Embedded Fonts
tags:
  - Portfolio
  - Skarvo
  - Snowboard
  - 3D Interactive
  - Three.js
  - WebGL2
  - Scroll Choreography
  - Creative Developer
recommended_ai:
  - Claude Fable 5.1
  - GPT-6 Astra
  - Gemini 3.8 Flash
  - Claude Code
  - Cursor
description:
  zh: "Skarvo 3D 滑雪板穿行作品集源码——内置打包 Three.js 与 WebGL2，滚动驱动滑雪板滑过六个网站项目，支持拖拽甩板做动作、价格与结语多区块"
  en: "Skarvo interactive 3D snowboard portfolio source code bundling Three.js/WebGL2 where scrolling rides a draggable trick board through six web projects, with custom shaders, pricing, and embedded fonts"
preview: ""
author: Community
source_url: ""
---

# Skarvo — 3D Snowboard Portfolio

> 以源码形式收录的单文件 3D 创意开发者作品集（`1,611,797` 字节，内嵌 `Schibsted Grotesk` 与 `DM Mono` Base64 WOFF2 字体及完整打包的 Three.js / WebGL2 渲染管线）。滚动页面即可驱动 3D 滑雪板滑过 6 个网站项目，同时支持拖拽甩板互动。

## 效果预览

<!-- 将效果截图放在本目录下，推荐命名为 preview.png，并在 frontmatter 中更新 preview 字段 -->

## 简介

- **可拖拽 3D 滑雪板物理交互**：`<canvas id="gl">` 搭载自定义 `ShaderMaterial`、`MeshPhysicalMaterial`、`CanvasTexture` 与 `Raycaster`，支持 `Flick the board` 拖拽甩板特技。
- **滚动叙事与多区块结构**：串联 `#hero`、`#labels`（6 条项目雪道）、`#price`、`#close` 及顶部导航与页脚。
- **离线字体与无障碍支持**：字体全部 Base64 内嵌，提供 `#skip` 跳转链接与 `prefers-reduced-motion` 支持。

## 使用说明

- **源码形式**：本条目为直接收录的可运行单文件源码，无独立 `prompt.md`。
- **使用方式**：直接在支持 WebGL2 与 ES Module 的现代浏览器中打开本目录下的 [index.html](index.html) 预览。

## 来源

- 来源：社区收录（本地源码文件导入）
- 作者：Community
