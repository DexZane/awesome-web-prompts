---
id: glass-ornaments
name: Glass Ornaments
scope: page
category: brand-lifestyle
format: source-code
tech_stack:
  - HTML5
  - CSS3
  - Vanilla JS (ES Module)
  - Three.js (0.188.0)
  - WebGL2
  - FullScreenQuad Post-Processing
  - MeshPhysicalMaterial
  - Base64 Embedded Fonts
tags:
  - Holiday
  - Glass Ornaments
  - The Wishing Tree
  - Christmas
  - Three.js
  - WebGL2
  - Depth of Field
  - Scroll Choreography
  - E-commerce
recommended_ai:
  - Claude Fable 5.1
  - GPT-6 Astra
  - Gemini 3.8 Flash
  - Claude Code
  - Cursor
description:
  zh: "The Wishing Tree 玻璃圣诞挂饰电商源码——WebGL2 实时玻璃圣诞树与景深散景后处理、随滚动飞离并逐一呈现红宝石雪花/糖果拐杖/玻璃橘子 3D 挂饰、目录货架与演示订单表单"
  en: "The Wishing Tree glass Christmas ornaments shop source code featuring a WebGL2 glass tree turning in snow with depth-of-field post-processing, scroll-driven 3D Ruby Snowflake/Candy Cane/Glass Mandarin showcases, catalogue shelf, and demo order form"
preview: ""
author: Community
source_url: ""
---

# The Wishing Tree — Glass Ornaments

> 以源码形式收录的单文件圣诞玻璃挂饰商店页面（`229,977` 字节，内嵌 `Manrope Variable` 与 `Great Vibes` Base64 WOFF2 字体，通过 `importmap` 引入 `three@0.188.0` 与 `FullScreenQuad`）。首屏呈现雪中旋转的 3D 玻璃圣诞树，滚动后依次展开三款玻璃挂饰、目录货架与演示订单表单。

## 效果预览

<!-- 将效果截图放在本目录下，推荐命名为 preview.png，并在 frontmatter 中更新 preview 字段 -->

## 简介

- **WebGL2 玻璃圣诞树与景深后处理**：基于 `CatmullRomCurve3` 与自定义扇贝曲面生成玻璃树几何体，配合 `PMREM`、`MeshPhysicalMaterial` 及 `FullScreenQuad` 实现景深散景渲染，并在非 WebGL2 或 `?flat` 模式下自动降级为视频/静帧与 2D 飘雪。
- **三款玻璃挂饰滚动展台**：
  - **Ruby Snowflake（`snowflake`，`28`）**：深红玻璃六角雪花（载入 `wishing-tree-snowflake.bin` 网格）。
  - **Candy Cane（`cane`，`24`）**：红白螺旋玻璃糖果拐杖。
  - **Glass Mandarin（`mandarin`，`32`）**：可剥离瓣片玻璃橘子（载入 `wishing-tree-segment.bin` 网格）。
- **目录货架与演示下单流**：包含 `#shelf` 产品目录、顶部/悬浮购物袋 `#bag` 以及 `#checkout` 演示订单表单（姓名、邮箱、城市、地址与提交反馈）。
- **自适应画质与调试面板**：内置 `webglcontextlost` 分级降质保护（`localStorage` 键 `graphics-falls-2`）、`prefers-reduced-motion` 支持与 `?info` 帧率诊断叠层。

## 使用说明

- **源码形式**：本条目为直接收录的可运行单文件源码，无独立 `prompt.md`。
- **使用方式**：
  - 直接在支持 WebGL2 与 ES Module 的现代浏览器中打开本目录下的 [index.html](index.html) 预览。
  - 可在 URL 后附加 `?flat` 强制切换视频/静帧降级模式，或附加 `?info` 查看实时帧率与环境信息。

## 来源

- 来源：社区收录（本地源码文件导入）
- 作者：Community
