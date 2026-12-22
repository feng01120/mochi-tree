# MochiTree

> **维护状态（2026-12-22）：已冻结（maintenance mode）。** 本仓库仅保留源码与历史记录，不再新增功能，也不处理 issue / PR。

一棵挂着 64 只麻薯青蛙的 three.js 3D 网页，单文件 HTML，浏览器打开即可看到。

- 原项目：https://github.com/xjsbx8/mochi-tree（MIT，Copyright (c) 2026 MochiServe Studio）
- 本仓库做了本地化处理：three.js r128 与 canvas-confetti 随仓库提供，不依赖 cdnjs / jsDelivr
- 在线预览：https://feng01120.github.io/mochi-tree/

## 本地运行

```bash
python3 -m http.server 8080   # 打开 http://localhost:8080
```

## 自定义（改这几处就够了）

代码里所有可以自己改的地方都标了 `★ 可改`，在 `index.html` 里搜这四个字即可跳转。

| 想改什么 | 位置 |
| --- | --- |
| 题词 "TO 某某某" | 主脚本开头 `const DEDICATION = { to: '某某某', ... }`，或在链接后加参数 `?to=小美&from=阿沣` |
| 树上默认贺卡文案 | `const CARD_TEMPLATES`（to / body / from / paper） |
| 主题配色 | `const HAUTE_PALETTES`（6 套色板，第一套为默认；也可改 `initPal` 的索引） |
| 青蛙数量 / 疏密 | `const MOCHI_TIERS`（各层 count 之和 = 总数，默认 64 只） |
| 树的高矮胖瘦 | `TREE_HEIGHT` / `TREE_BASE_RADIUS` / `SPIRAL_TURNS` |
| 最多能挂几只 | `MAX_MOCHIS`（默认 108） |
| 镜头机位 | `const CAMERA_LENSES`（dist / camY / lookY） |
| 渲染精度 / 性能 | `renderer.setPixelRatio(...)` 上限 2，卡顿改 1 或 1.5 |
| 音效音量 | 搜索 `gain.gain.setValueAtTime(0.`，数值越大越响 |

题词牌的样式（字体、字号、金色、底部位置）在 CSS 里搜 `#dedicationPlaque`。
