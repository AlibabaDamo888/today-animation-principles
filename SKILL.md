---
name: animation-principles
description: "动画十二原则实操版：让动画不僵硬、不飘、不廉价——缓动曲线怎么选、时值多久、回弹/过冲加多少、遮罩与跟随怎么做；带可查的参考表。用户说「动画看着僵硬」时用。"
metadata:
  version: "today.1"
  today:
    category: video
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash"
---

# animation-principles（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「这段动画看着很僵」「缓动选哪个」「要多快才不拖」
- **用**：写 CSS/JS 动画前定参数
- **不用**：视频剪辑软件的具体操作教学
- **不用**：只要成片不要方法

## 怎么做

1. 明确对象：入场/出场/位移/缩放/形变，以及场景（UI 微交互 / 视频 / 图表）。
2. 查 references 里的缓动与时值表，给具体数值（如 cubic-bezier(0.2, 0.8, 0.2, 1)、180–240ms）。
3. 指出最该改的 1–2 处，并给修改前后对比。

## 规则

- 参数要具体到数值，不说「自然一点」。
- 原则服务于意图：强调/告知/装饰不同，时长不同。
