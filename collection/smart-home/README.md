---
id: smart-home
name: Smart Home
scope: page
category: ai-tech
format: prompt
tech_stack:
  - HTML5
  - CSS3
  - Vanilla JS
  - Spatial Glassmorphism
  - SVG Rotary Dial
  - 3D Mouse Parallax
  - Google Fonts
tags:
  - Dashboard
  - Smart Home
  - visionOS
  - Spatial UI
  - Glassmorphism
  - Thermostat Dial
  - Interactive Controls
  - Video Background
recommended_ai:
  - Claude Fable 5.1
  - GPT-6 Astra
  - Gemini 3.8 Flash
  - Claude Code
  - Cursor
description:
  zh: "HAVEN visionOS 风格空间智能家居控制面板——全屏北欧日光客厅视频背景实时调光、3D 鼠标视差毛玻璃浮窗、弹簧房间标签栏、可拖拽薄荷绿温控旋钮与音乐播放器"
  en: "HAVEN spatial visionOS-style smart-home dashboard floating over a full-bleed Scandinavian living room video with live room dimming, 3D mouse parallax, spring tab bar, draggable mint thermostat dial, and music player"
preview: ""
author: Community
source_url: ""
---

# HAVEN — Spatial Smart-Home Dashboard

> visionOS 空间计算美学风格的智能家居交互控制台。整块磨砂毛玻璃主窗口、顶部胶囊标签栏与左侧快捷图标轨悬浮于一段 10 秒北欧日光客厅循环视频之前，全套界面随指针产生 3D 空间倾角，并通过亮度滑块与灯光开关实时控制背后客厅光影明暗。

## 效果预览

<!-- 将效果截图放在本目录下，推荐命名为 preview.png，并在 frontmatter 中更新 preview 字段 -->

## 简介

- **空间环境光与 3D 视差（Spatial Room & Parallax）**：
  - 全屏原生循环客厅视频搭配左上角柔光日照光晕、边缘暗角与 `#1b1a14` 实时遮罩层——拖动亮度滑块或关闭主灯，背后真实客厅视频实时变暗/提亮。
  - `lerp 0.05` 双层反向视差：背景与主窗口在 `1600px` 透视中以相反方向平滑位移并产生 `rotateX / rotateY` 倾角。
- **7 大高度可交互空间卡片**：
  - **实时监控瓦片（Live Camera）**：复用客厅视频与厨房/浴室/卧室广角画面，叠加 CRT 扫描线、脉冲 `"Live"` 绿点与每秒递增 `REC` 时钟；点击可丝滑展开铺满整个玻璃窗口。
  - **可拖拽薄荷绿温控旋钮（Thermostat / Oven / Floor Heat）**：270° SVG 圆弧（31 枚自动点亮刻度 + 发光渐变轨迹 + 白色拖拽旋钮），支持全环指针拖拽与居中电源按钮切换。
  - **场景胶囊（Morning / Breakfast / Spa / Wind down）**：点击播放触发青柠波纹扩散与太阳自转，一键将灯光调至 86%、温度调回室温并开启音乐。
  - **扫地机 / 家电状态卡**：开启后图标旋转并以 `2%/s` 推进薄荷绿进度条，100% 自动回充停靠。
  - **吸顶灯渐变卡与亮度条**：开启时呈 `#e3fbb0 → #8ef0d6 → #3cc4b4` 渐变，关闭后退回透明玻璃并置灰亮度滑块。
  - **音乐播放器**：内置 3 首原创曲目，支持 1 秒进度走字、点击跳转、`clip-path` 专辑封面擦除切换、均衡器动效与 5 秒重播逻辑。
- **房间切换、开场入场与响应式降级**：
  - 顶部弹簧白色滑块在 5 个房间标签间跳跃切换，联动摄像头黑幕擦除、卡片标题滚字、数值缓动扫表与底部 Toast 提示；支持 `?rec` 录制模式光标与 `≤ 900px` 两列滚动网格。

## 使用说明

- **推荐 AI 工具**：Claude / GPT / Gemini / Cursor
- **使用方式**：
  - 复制 [prompt.md](prompt.md) 中的完整提示词至 AI 编程助手即可生成完整单文件代码。
  - 或直接在浏览器打开本目录下的 [index.html](index.html) 体验空间控制台交互。

## 来源

- 来源：社区收录
- 作者：Community
