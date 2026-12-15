# 🐍 贪吃蛇 · 手机单机版 (snake-mobile)

单人贪吃蛇手机版，触屏优先，纯 HTML/JS 单文件，无依赖、无构建。

## 功能

- 📱 触屏滑动控制方向（在游戏区域滑动）
- 🎮 屏幕虚拟方向键（拇指可及的大按钮）
- ⌨️ 电脑上也能玩（WASD / 方向键，空格暂停）
- 🏆 最高纪录本地保存（localStorage）
- 🔊 音效（WebAudio 合成，可静音）
- ⏸️ 自动暂停（切后台时）
- 📈 难度递增：每吃一个食物蛇变快

## 玩法

- 20×20 网格，初始速度 160ms/步，每吃 1 个食物加快 3ms（最快 70ms/步）
- 撞墙 / 撞到自己 → 游戏结束
- 食物位置避开蛇身随机生成

## 如何本地跑

```bash
python3 -m http.server 8000   # 在 snake-mobile/ 目录下
# 手机浏览器访问 http://<电脑IP>:8000
```

## 部署

公网：随 `htmlapp` 仓库 GitHub Pages 自动部署（`/snake-mobile/`）。
生产路径为 `htmlapp/snake-mobile/index.html`（与 `ss-ai-tools/snake-mobile/` 双份同步，以 htmlapp 为准）。

## 技术栈

纯 HTML + CSS + Canvas + 原生 JS，零依赖。