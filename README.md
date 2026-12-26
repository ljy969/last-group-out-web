<div align="center">

# Last Group Out — Web Edition

**A 2D tactical extraction shooter that runs entirely in your browser.**
** Loot. Fight. Survive. Extract. **

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Built with React](https://img.shields.io/badge/React-19-61dafb.svg)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8.svg)](https://tailwindcss.com/)
[![Single File](https://img.shields.io/badge/Build-Single--File-orange.svg)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)]()

[English](#english) · [中文](#中文)

</div>

---

<a name="english"></a>

## Overview

**Last Group Out** drops you into a hostile combat zone with one objective: get in, grab what you can, and get out alive. Inspired by hardcore extraction shooters, every raid is a gamble — whatever you carry is only yours once you reach the extraction point. Die, and you lose it all.

The entire game is bundled into a **single `index.html` file** — no install, no build step, no server required. Open it in any modern browser and play.

## Play

▶ **Live Demo:** `https://YOUR-USERNAME.github.io/last-group-out/`

Or play locally:

```bash
# Clone the repository
git clone https://github.com/YOUR-USERNAME/last-group-out.git
cd last-group-out

# Option 1: just open index.html in your browser
# Option 2: serve it (recommended)
npx serve .
```

## Features

- **Tactical extraction gameplay** — deploy into the raid, scavenge loot, and reach the extraction point before it's too late
- **High-stakes loot loop** — everything you find is only yours if you make it out alive
- **Loadout & stash management** — gear up before each raid and manage your hard-earned equipment
- **Military-style HUD** — tactical panels, scanline CRT aesthetics, and a gritty combat-zone atmosphere
- **Zero-install web build** — the whole game ships as one portable HTML file
- **Keyboard + mouse controls** with responsive, pick-up-and-play design

## How to Play

1. **Gear up** — choose your loadout before deploying
2. **Deploy** — enter the raid and watch your surroundings
3. **Loot** — search the area for valuable equipment and supplies
4. **Survive** — engage or avoid hostiles; every bullet counts
5. **Extract** — reach the extraction point in time to keep everything you found

> Controls: **WASD** to move, **mouse** to aim and shoot — check the in-game help panel for the full key list.

## Tech Stack

| Layer     | Technology                                  |
| --------- | ------------------------------------------- |
| UI        | React 19                                    |
| Styling   | Tailwind CSS 4                              |
| Rendering | Canvas-based 2D game view                   |
| Build     | Vite (bundled to a single `index.html`)     |
| Icons     | Lucide                                      |

## Project Structure

```
last-group-out/
├── index.html   # The entire game (self-contained)
├── README.md    # This file
└── LICENSE      # MIT License
```

## Deployment (GitHub Pages)

1. Push this repository to GitHub
2. Go to **Settings → Pages**
3. Under **Source**, choose **Deploy from a branch**
4. Select branch `main` and folder `/ (root)`, then save
5. Your game goes live at `https://YOUR-USERNAME.github.io/last-group-out/`

## Roadmap

- [ ] More maps and raid locations
- [ ] Expanded weapon & attachment roster
- [ ] Persistent stash between sessions
- [ ] Sound design & ambient audio
- [ ] Mobile / touch controls

## Contributing

Issues and pull requests are welcome. If you have ideas for new mechanics, maps, or balance tweaks, feel free to open an issue first to discuss.

## License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<a name="中文"></a>

## 简介

**Last Group Out（最后撤离小队）** 是一款运行在浏览器里的 2D 战术撤离射击游戏。深入战区、搜刮物资、活着抵达撤离点——带出来的东西才真正属于你；阵亡，则一无所有。玩法致敬硬核撤离类射击游戏。

整个游戏打包在**一个 `index.html` 文件**中：无需安装、无需构建、无需服务器，用现代浏览器打开即可游玩。

## 在线试玩

▶ **在线 Demo：** `https://YOUR-USERNAME.github.io/last-group-out/`

本地运行：

```bash
git clone https://github.com/YOUR-USERNAME/last-group-out.git
cd last-group-out

# 方式一：直接用浏览器打开 index.html
# 方式二（推荐）：本地起个服务
npx serve .
```

## 游戏特色

- **战术撤离玩法** —— 进入战局、搜集战利品，并在限定时间内抵达撤离点
- **高风险搜刮循环** —— 只有活着带出来的装备才真正属于你
- **配装与仓库管理** —— 每次行动前精心搭配装备，经营你的战利品仓库
- **军事风格界面** —— 战术面板 + 扫描线 CRT 质感，营造冷峻的战场氛围
- **零安装单文件** —— 整个游戏就是一个可移植的 HTML 文件

## 操作方式

1. **配装** —— 出击前选择装备
2. **部署** —— 进入战局，保持警惕
3. **搜刮** —— 搜索地图中的物资与装备
4. **求生** —— 交战或避战，每一发子弹都很珍贵
5. **撤离** —— 在时限内抵达撤离点，保住全部收获

> 基本操作：**WASD** 移动，**鼠标** 瞄准射击，完整键位以游戏内帮助为准。

## 开源协议

基于 **MIT License** 发布，详见 `LICENSE` 文件。

---

<div align="center">
Made with ❤️ and too much caffeine · <strong>Last Group Out</strong>
</div>
