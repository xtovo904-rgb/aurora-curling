# Aurora Curling · 极光冰壶

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/xtovo904-rgb/aurora-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/xtovo904-rgb/aurora-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

原创冰壶小游戏，为 make.fun 悬赏 “Make the best curling game” 准备的参赛作品（尚未提交）。
深蓝夜冰 + 极光反光 + 霓虹营垒，你（珊瑚红）对阵 AI（冰青）。

## 运行方式

直接用桌面 Chrome 打开 `game/index.html` 即可游玩。
单文件、无网络请求、无外部素材，离线可运行（音效由 WebAudio 合成，可静音）。

## 赛制与规则

- 一场比赛 **4 局（ends）**，每局双方各投 **4 壶**，交替投壶。
- **Hammer 🔨** 是后投的先手优势：握 hammer 的一方每局最后投壶。
  得分的一方下一局交出 hammer；空局（营垒内无壶）hammer 保留。开局你握 hammer。
- 每局投完后计分：离营垒圆心最近的壶属于哪一方，哪一方得分；
  得分 = 该方所有比对方最近壶更靠近圆心的壶数。
- 壶滑出冰道两侧、越过后线（back line）或退回发球区即出局移除。
- 壶间有真实碰撞物理：撞击、借力、打飞对方 shot rock 都可以。
- 4 局总分高者胜；平局判平。随时可点「重开」或按 R 重新开始。

## 操作

| 操作 | 作用 |
| --- | --- |
| 移动鼠标 | 瞄准（金色虚线为预计轨迹，含旋转弯曲） |
| 按住鼠标 / 空格 | 蓄力（力度条上涨） |
| 松开 | 投壶 |
| Q / E 或 ← / → | 调旋转 curl（左旋 / 右旋，壶会向旋转方向弯） |
| 壶滑动时按住鼠标 / 空格 | **刷冰**：降低摩擦与弯曲，壶滑得更远、更直（有刷冰轨迹与火花） |
| ↑ / ↓ | 微调瞄准点 |
| R | 重开比赛 |
| M | 静音 / 开声 |

## AI 对手

AI 会判断局面：你占 shot rock 时它倾向打飞（takeout），
它占优时放守卫壶（guard），其余情况投向圆心（draw），
并带合理瞄准与力度误差，不会每壶都完美。

## 文件

- `game/index.html` — 游戏本体（单文件）
- `main.ts` — Node 22 交件程序：复制 `game/` 与 `screenshots/` 到输出目录并写 `dossier.json`
- `vendor/makefun-game.ts` — make.fun 官方 kit 库，原样复制，未修改
- `serve.ts` — 本地静态服务器（可选，`node serve.ts` 后打开 http://localhost:8080）
- `screenshots/` — 真实渲染截图：瞄准、刷冰、计分局面、终局（1280×800 JPEG）
- `shots.json` — 截图场景清单
- `LICENSE` — MIT
- `README.md` — 本文件

本地验证交件输出：

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## 提交前还差（尚未做，等确认）

1. 创建公开 GitHub 仓库并推送，拿到指定 commit（或确认 source bundle 路线）。
2. 准备 Solana 钱包用于签名与领取 USDC 奖金。
3. 打包 AI 会话记录（transcript bundle）并完成正式提交。
