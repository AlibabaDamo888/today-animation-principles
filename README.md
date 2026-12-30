# today-animation-principles

```yaml
skill: animation-principles
repo: https://github.com/AlibabaDamo888/today-animation-principles
for: Today (todayai.cn) local skill
category: video
what: "动画十二原则实操版：让动画不僵硬、不飘、不廉价——缓动曲线怎么选、时值多久、回弹/过冲加多少、遮罩与跟随怎么做；带可查的参考表。"
use_when:
  - "「这段动画看着很僵」「缓动选哪个」「要多快才不拖」"
  - "写 CSS/JS 动画前定参数"
not_for:
  - "视频剪辑软件的具体操作教学"
  - "只要成片不要方法"
triggers:
  - "动画看着僵硬"
  - "缓动曲线怎么选"
  - "时长多少合适"
  - "太飘了怎么改"
skill_path: ~/.today/skills/user/animation-principles/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-animation-principles.git ~/.today/skills/user/animation-principles
commands:
  - "读 references/upstream-skill.md 的完整流程（iart-ai/motion-skills）"
input: "一个动画需求（主题、时长、比例、素材"
output: "具体的曲线、时值、回弹量建议"
runtime: "纯提示词 + HTML/CSS/JS 模板；scripts/ 为 ffmpeg 校验工具（contact-sheet.sh、probe-mp4.sh 可跑；seek-shot.sh 要 Playwright）"
upstream: https://github.com/iart-ai/motion-skills
upstream_stars: "3,832"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [iart-ai/motion-skills](https://github.com/iart-ai/motion-skills)（2026-12-28：3,832 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-animation-principles.git ~/.today/skills/user/animation-principles
```

说「这个按钮的入场动画太僵，帮我调参数」+ 贴现状。

## 实测（2026-12-28，Today Linux 沙箱）

`scripts/contact-sheet.sh`（两张图拼一张）与 `scripts/probe-mp4.sh`（读 MP4 规格并断言 1080x1920@30）本机实测通过；seek-shot.sh 需 Playwright，未测。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/easing-curves.md
references/easing-graph-editor.md
references/twelve-principles.md
references/upstream-skill.md
scripts/README.md
scripts/contact-sheet.sh
scripts/probe-mp4.sh
scripts/seek-shot.sh
```

## 致谢

- 上游：[iart-ai/motion-skills](https://github.com/iart-ai/motion-skills)

## 许可证

MIT，见 `LICENSE`。
