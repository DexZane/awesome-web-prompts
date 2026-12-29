---
id: book-archive
name: Book Archive
scope: page
category: portfolio-studio
format: source-code
tech_stack:
  - HTML5
  - CSS3
  - Vanilla JS (ES Module)
  - Three.js (0.160.0)
  - WebGL
  - CanvasTexture
  - Raycaster
  - Base64 Embedded Fonts
tags:
  - Books
  - Book Archive
  - Folio
  - 3D Books
  - Three.js
  - Interactive Shelf
  - Readable Page
  - Archive
recommended_ai:
  - Claude Fable 5.1
  - GPT-6 Astra
  - Gemini 3.8 Flash
  - Claude Code
  - Cursor
description:
  zh: "Folio™ Archive 3D 书籍档案库源码——12 本原创 3D 书籍，支持横向滚轮浏览、切换书架视图、取出翻转查看封底、翻开封面阅读内页，内建 Index 目录与进度加载"
  en: "Folio™ Archive 3D book archive source code featuring 12 invented books rendered in Three.js with row/shelf views, pull-out inspection, cover opening, readable pages, Raycaster interaction, and embedded fonts"
preview: ""
author: Community
source_url: ""
---

# Folio™ Archive — Book Archive

> 以源码形式收录的单文件 3D 书籍档案库页面（`378,356` 字节，内嵌 `Caveat`、`Inter Tight` 与 `JetBrains Mono` Base64 WOFF2 字体，通过 `importmap` 引入 `three@0.160.0`）。展示 12 本原创书籍，支持滚动浏览、切换书架、取出翻转及翻开阅读内页。

## 效果预览

<!-- 将效果截图放在本目录下，推荐命名为 preview.png，并在 frontmatter 中更新 preview 字段 -->

## 简介

- **12 本 3D 实体书建模**：基于 `Three.js`、`MeshPhysicalMaterial`、`MeshStandardMaterial` 与 `CanvasTexture` 构建封面、书脊、封底与内页材质，贴图源自 12 组云端 PNG 封面资源（通过 `images.higgs.ai` WebP 代理加载）。
- **双视图与完整取阅交互**：支持横向长列滚动与书架切换，配合 `Raycaster` 点选与键盘导航（方向键、`Enter`）将书籍抽出、翻转、开合封面并阅读内页。
- **档案 UI 控件**：内置 `0–100%` 预加载指示、`Index` 索引面板、`Disclaimer` 说明、全屏切换按钮与 `prefers-reduced-motion` 支持。

## 使用说明

- **源码形式**：本条目为直接收录的可运行单文件源码，无独立 `prompt.md`。
- **使用方式**：直接在支持 WebGL 与 ES Module 的现代浏览器中打开本目录下的 [index.html](index.html) 预览。

## 来源

- 来源：社区收录（本地源码文件导入）
- 作者：Community
