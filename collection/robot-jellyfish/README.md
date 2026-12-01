---
id: robot-jellyfish
name: Robot Jellyfish
scope: page
category: creative-motion
format: prompt
tech_stack:
  - HTML5
  - CSS3
  - Vanilla JS
  - Three.js (0.170.0)
  - InstancedMesh
  - Custom Physical Fresnel Glass
  - Procedural Kinematics
  - Google Fonts
tags:
  - 3D
  - Robot Jellyfish
  - Medusa JF-4
  - Three.js
  - Procedural 3D
  - Field Simulator
  - Telemetry HUD
  - Exploded View
recommended_ai:
  - Claude Fable 5.1
  - GPT-6 Astra
  - Gemini 3.8 Flash
  - Claude Code
  - Cursor
description:
  zh: "Medusa JF-4 仿生水母机器人 3D 现场工程拆解模拟器——零图片零模型文件纯 Three.js 程序化建模、224 节机械触手链条、25 秒循环拆解装配巡检与实时水声仪表 HUD"
  en: "Medusa JF-4 robotic jellyfish 3D field simulator built purely with procedural Three.js (zero images/models), 224 instanced tentacle links, a 25s scrubbable disassembly tour, and live telemetry HUD"
preview: ""
author: Community
source_url: ""
---

# Medusa JF-4 — Robotic Jellyfish 3D Field Simulator

> 仿生海洋探索水母机器人 **Medusa JF-4** 的单文件实时 3D 拆解与遥测仿真控制台。全站不依赖任何图片、视频或外部三维模型文件，所有 8 片钟罩花瓣、齿轮组、224 节机械臂链条、伸缩虹吸管与尾迹气泡均由 Three.js `0.170.0` 纯代码程序化生成，与浅青白工业仪器级 HUD 实现双向时间轴同步。

## 效果预览

<!-- 将效果截图放在本目录下，推荐命名为 preview.png，并在 frontmatter 中更新 preview 字段 -->

## 简介

- **单时间轴驱动的机械结构工程（0–25s 可双向拖拽）**：
  - 全机姿态、相机机位、局部展开与全部遥测仪表均严格作为统一时间变量 `t` 的纯函数导出，支持任意拖动进度条、暂停或按 `Space` 双向回放。
  - **25 秒循环巡检路线**：涵盖推进上浮（`JETTING`）→ 悬停盘卷（`HOLDING`）→ 光学组件旋出（`OPTICS OPEN`）→ 8 瓣钟罩外翻（`BELL OPEN`）→ 泵芯升起自转（`PUMP OUT`）→ R2 臂链节分离（`ARM R2 APART`）→ 3 级虹吸管与 6 瓣喷口展开（`SIPHON OPEN`）→ 330° 全机爆炸拆解（`TEARDOWN`）→ 复原离场（`REASSEMBLY / DEPARTING`）。
- **程序化 Three.js 精密建模**：
  - **Fresnel 物理玻璃钟罩**：8 扇围绕缘边铰链的组合模块，结合 `onBeforeCompile` 注入菲涅耳透明度与水青边缘流光，搭配陶瓷加强肋、铆钉与高亮标签。
  - **224 节触手链条**：8 条触手各由 28 节 7 组件 `InstancedMesh`（陶瓷套筒、暗金轴环、水青圈、钢制撑杆、铆钉、玻璃视窗、珊瑚色标记）组成，逐帧沿链累积弯曲度与尾迹波动。
  - **内部核心机构**：20 齿珊瑚色齿轮 + 7 活塞泵芯 + 16 鳍片 + 8 叶片光圈镜头 + 90 颗实例化尾迹气泡 + 5 道漂浮工程参考圆环。
- **实时联动工业遥测 HUD**：
  - 左右分布 8 块毛玻璃卡片实时呈现钟罩压力波形图（含滞后灰影曲线）、50 格推进负载条、电池电量/温度、8 臂卷曲度、姿态仪地平线、子系统状态标签及 3D 锚点投影指引线。
  - 支持直接拖拽画布环绕观察，点击 `ASSEMBLIES` 跳转对应拆解段，或通过 `DISPLAY` 开关切换 `LABELS / EXPLODED / JET WAKE / TURNTABLE`。

## 使用说明

- **推荐 AI 工具**：Claude / GPT / Gemini / Cursor
- **使用方式**：
  - 复制 [prompt.md](prompt.md) 中的完整提示词（含原样 CSS/HTML/ES Module 脚本规范）即可生成完整单文件实现。
  - 或直接在浏览器打开本目录下的 [index.html](index.html) 体验完整 3D 拆解仿真器。

## 来源

- 来源：社区收录
- 作者：Community
