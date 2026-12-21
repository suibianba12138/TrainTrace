<div align="center">

# 训迹 TrainTrace

### A Component-Level Diagnostic Console for Robot Reinforcement Learning Logs

**Total reward lies. TrainTrace opens it up — which component fell first, which run is truly stable, and which checkpoint is worth deploying, all in one glance.**

<br>

![Single File](https://img.shields.io/badge/Single%20File-HTML-2F5D50)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-None-527D90)
![Local Only](https://img.shields.io/badge/Logs-Never%20Uploaded-31866F)
![Diagnostics](https://img.shields.io/badge/Diagnosis-Component--Level-A85C1A)
![License](https://img.shields.io/badge/License-MIT-385847)

<br>

**[Live Demo](https://suibianba12138.github.io/TrainTrace/)** &nbsp;·&nbsp;
**[中文说明](#中文说明)** &nbsp;·&nbsp;
**[How It Works](#how-it-works)**

</div>

---

<div align="center">

<img src="docs/screenshot-overview.png" alt="TrainTrace overview: verdict banner and reward curves with behavior stage bands" width="880">

*Verdict first: champion, fastest to target, and the collapse — with its culprit named.*

</div>

## Overview

**TrainTrace** is a single-file web app for analyzing robot reinforcement learning training logs. Drop in a CSV, and it gives you a verdict first, then the evidence — no installation, no server, no upload. Your logs never leave the browser.

Reward went up. But did the robot walk faster, or did it just learn to stand still and farm reward? In locomotion training, total reward mixes velocity tracking, posture, energy cost, and fall penalties into one number. When a run collapses at 3 a.m. on a cloud GPU billed by the hour, a single curve cannot tell you why. TrainTrace decomposes the total back into its components and points at the culprit.

| Question you actually ask | How TrainTrace answers |
| :-- | :-- |
| Why did this run collapse? | Component-level diagnosis names the first component to fall, with numbers |
| Is this configuration really better? | Multi-seed aggregation (mean ± std) separates signal from seed luck |
| Which checkpoint should I deploy? | Stability-aware checkup, not just peak reward |
| Can I use this curve in my paper? | One-click journal-style PNG/SVG export at 300 dpi |

## Highlights

- **Verdict banner first** — one human sentence plus three key numbers (champion final value, fastest to target, collapse status), all computed live from your data and clickable to the exact iteration.
- **Reward component decomposition** — six built-in example runs with full metric columns (`reward`, `rew_track_lin_vel`, `rew_orientation`, `rew_energy`, `rew_fall`, `episode_length`, `entropy`, `value_loss`, `policy_loss`). Sparklines and contribution bars show what each component adds — or drags.
- **Component-level checkup** — not just "it collapsed", but why: in the built-in example, the high-learning-rate run collapses around iteration 1330 because the orientation component drops ~89% first, fall penalties spike, velocity tracking stays normal, and entropy rebounds — a contact-force anomaly signature. Every conclusion carries real numbers and links back to the curve.
- **Multi-seed aggregation** — same-configuration runs are detected automatically and merged into mean ± std bands.
- **Experiment duel replay** — runs race side by side with live commentary events (overtakes, target reached, collapse) and a settlement card, built for demos and lab meetings.
- **Growth report card & paper figures** — shareable report cards, plus journal white/dark PNG and vector SVG export (single-column 88 mm / double-column 180 mm) with an auto-drafted English caption.
- **Tolerant import, honest anomalies** — multi-CSV drag-and-drop, automatic axis/metric detection, BOM/quote/whitespace tolerance; NaN/Inf, reward collapse, plateaus, and violent oscillation are flagged and explained one by one. Logs without `rew_*` columns still work — component diagnosis is skipped with a clear note.

<div align="center">

<img src="docs/screenshot-components.png" alt="Component decomposition panel showing orientation collapse and fall penalty spike" width="880">

*Component decomposition: orientation falls first, fall penalty spikes, velocity tracking stays normal.*

<br>

<img src="docs/screenshot-duel.png" alt="Experiment duel replay on the dark stage with live rankings" width="880">

*Experiment duel: runs race on a dark stage with commentary events and a settlement card.*

</div>

## How It Works

```text
CSV logs ──► local parse ──► verdict banner ──► component decomposition
                                            ├─► checkup diagnosis (clickable evidence)
                                            ├─► multi-seed aggregation
                                            ├─► duel replay
                                            └─► report card / paper figure export
```

Everything runs client-side in one HTML file. Open `index.html` offline, or use the [live demo](https://suibianba12138.github.io/TrainTrace/). The demo loads six example runs by default: read the verdict, open the high-learning-rate run's decomposition to see the collapse culprit, then drop in your own log.

> **Design boundary:** TrainTrace diagnoses and visualizes; it does not tune your hyperparameters for you. Conclusions are generated from your numbers and always traceable to a specific iteration — if the data does not support a claim, the tool says so instead of guessing.

## 中文说明

**训迹 TrainTrace** 是机器人强化学习实验日志分析台。把训练日志 CSV 拖进页面，它先给一句结论，再给证据——多组实验同图对比、reward 分量拆解、体检式诊断、实验对决回放、成长报告卡和论文图导出，全在一个 HTML 文件里，日志不上传、本地解析、离线双击就能打开。

跑训练的人最怕两件事：一是半夜崩了没人发现，云端 GPU 按小时计费，钱烧了结果没有；二是 reward 曲线看着涨了，部署上去机器人却站不稳——因为总分里速度跟踪、姿态、能耗、摔倒惩罚混在一起，涨的是哪一项、掉的是哪一项，单看一条曲线根本说不清。

核心功能：

- **首屏结论横幅**：一句人话总结加三个关键数字，点击定位到对应 iteration
- **分量拆解**：6 组内置示例带完整指标列，正分量显示贡献百分比，负分量标红「拖累」
- **分量级诊断**：例如学习率过大组约 1330 步崩塌，姿态分量先骤降约 89%，摔倒惩罚激增，速度跟踪基本正常——疑似接触力异常
- **多 seed 聚合**：mean±std 阴影带，判断真稳还是运气
- **实验对决回放**：竞速回放加解说事件和结算卡，演示一分钟讲清谁赢、为什么赢
- **论文图导出**：期刊白底 PNG/SVG，单栏 88mm / 双栏 180mm，300dpi，附英文 caption 草稿
- **阶段行为化命名**：反复摔倒 → 学会站稳 → 走得更稳 → 基本定型 → 突然不会走了

## License

MIT
