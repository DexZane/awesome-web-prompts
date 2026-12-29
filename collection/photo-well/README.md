---
id: photo-well
name: Photo Well
scope: page
category: portfolio-studio
format: source-code
tech_stack:
  - HTML5
  - CSS3
  - Vanilla JS (ES Module)
  - Three.js (0.160.0)
  - WebGL Custom Shaders
  - Web Audio API
  - Raycaster
  - Base64 Embedded Fonts
tags:
  - Photography
  - Photo Well
  - Stillwater
  - Three.js
  - Interactive Pond
  - Rain Toggle
  - Time of Day
  - Generative Audio
recommended_ai:
  - Claude Fable 5.1
  - GPT-6 Astra
  - Gemini 3.8 Flash
  - Claude Code
  - Cursor
description:
  zh: "Stillwater 井底摄影池源码——9 张静谧摄影浮于 WebGL 自定义着色器水面，支持滚动下潜井底打捞照片、Rain 雨幕开关、时间滑块调光与 Web Audio 环境声"
  en: "Stillwater interactive 3D photo well source code featuring nine quiet photographs floating in a custom-shader pond at the bottom of a well, scroll descent, rain toggle, time-of-day slider, and procedural Web Audio ambience"
preview: ""
author: Community
source_url: ""
---

# Stillwater — Photo Well

> 以源码形式收录的单文件 3D 摄影池体验页面（`282,196` 字节，内嵌 `Geist` 与 `Geist Mono` Base64 WOFF2 字体，通过 `importmap` 引入 `three@0.160.0`）。九张摄影作品漂浮在井底池塘的水面上，随着滚动下潜即可点选打捞查看。

## 效果预览

<!-- 将效果截图放在本目录下，推荐命名为 preview.png，并在 frontmatter 中更新 preview 字段 -->

## 简介

- **自定义着色器水面与光影井壁**：基于 `Three.js` `ShaderMaterial`、`CanvasTexture` 与 `Raycaster` 实现水面波纹、倒影与照片漂浮拾取，涵盖 9 组摄影作品（如 *First tea*、*Rain, indoors*、*The good chair*、*One red leaf*、*Nobody's bicycle*、*After breakfast*、*Hardly any wind*、*Valley, not up yet*）。
- **环境氛围控制**：顶部工具栏提供 `Rain` 雨幕开关、`Sound` 环境音开关（基于 `AudioContext` 合成）以及 `Time of day` 时间滑块（`0–1`，联动色温光影与时段标签如 `Morning`）。
- **无障碍与性能兼容**：支持触控、滚轮与 `prefers-reduced-motion`，预留 `#load` 加载状态提示与 `aria-pressed` 语义。

## 使用说明

- **源码形式**：本条目为直接收录的可运行单文件源码，无独立 `prompt.md`。
- **使用方式**：直接在支持 WebGL 与 ES Module 的现代浏览器中打开本目录下的 [index.html](index.html) 预览。

## 来源

- 来源：社区收录（本地源码文件导入）
- 作者：Community
