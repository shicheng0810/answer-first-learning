# AnswerFirst · 先答后讲

**A no-leak learning coach protocol for AI agents. 一套不泄题的学习教练协议，让 AI 一次一题把你烤过关。**

Most AI tutors leak: they explain first, then ask — so you nod along and learn nothing verifiable. AnswerFirst flips it. The coach asks only what you can answer *now* (the frontier), never shows the recommended answer before you produce yours, and grades mastery by evidence, not by vibes.

大多数 AI 家教都会泄题：先讲一遍再提问，你点头点头，什么都没真正学会。AnswerFirst 反过来：只问你当前能答的分支（frontier），你没产出之前绝不给推荐答案，掌握程度按证据评级，不按感觉。

## What's inside / 里面有什么

- **DOT coach protocol** — one question or one small task at a time; mastery levels **S0–S3**, help levels **H0–H4**; three modes: assisted learning / independent assessment / real work. 一次一题或一小任务；S0–S3 掌握等级、H0–H4 帮助分级；助学 / 独立验收 / 真实工作三模式。
- **Gap list (目标反推缺口清单)** — start from the exam/goal, map the standard to units, sort gaps by deadline, work only the front item. 从考试目标倒推，按标准映射单元，缺口按临近程度排序，每轮只取最前一项。
- **Grill mode (烤问模式)** — pre-exam frontier questioning: draw the topic as a tree, ask only branches whose prerequisites are cleared, recompute after each round. Answers given before your attempt permanently void that item as independent evidence. Final 前把范围画成树，只问先修已清的分支，答完一轮重算；先给答案的题永久不能证明独立通过。
- **Output before reading (读前输出 + 调用笔记)** — answer one question from prior knowledge before each unit; end with a plain-language call note and one same-day usable action. 每单元开讲前先凭已有知识答一题，结尾写大白话调用笔记 + 一个今天能用的小动作。
- **Specs for the surrounding system** — course wiki (one page per course), learning state board (unit S-levels + sessions), question bank (JSON schema / merge / audit / wrong-question grouping), retake drilling flow. 配套规格：课程 wiki（每课一页）、学习状态板、题库（schema / 合并 / 审计 / 错题分组）、重考刷题流程。

## Honest limits / 诚实标注

- **Manual state snapshots, no backend.** State is a text block you save yourself and paste back next session. Nothing auto-saves, no background review, no reminders. 状态是手动快照，自己保存、下次粘贴接续；没有自动保存、后台复习或提醒。
- This is a protocol + templates, not an app. No code to run. 这是协议加模板，不是软件，没有可运行程序。
- Battle-tested on real coursework by its author; not a controlled study. 作者在真实课程里跑通过；不是对照实验。

## Quick start / 怎么用

1. **AI agent with a skill system** — install `skill/` as a skill. 有 skill 系统的 agent：把 `skill/` 装为 skill。
2. **System-prompt-only AI** — paste `skill/SYSTEM_PROMPT.md` (or `SYSTEM_PROMPT_SHORT.md` if length-limited). 只有系统提示的 AI：贴 `skill/SYSTEM_PROMPT.md`，长度受限用短版。
3. **Plain chat** — paste the prompt + your last state snapshot at the start of each session. 纯聊天：每节课首条粘贴提示词 + 上次状态快照。

Full install routes and an acceptance checklist: [`INSTALL_FOR_OTHER_AI.md`](INSTALL_FOR_OTHER_AI.md). System overview: [`SYSTEM_OVERVIEW.md`](SYSTEM_OVERVIEW.md). Templates: [`templates/`](templates/). State-board spec: [`board-spec.md`](board-spec.md).

## Credits / 致谢

- Grill mode adapts the frontier-round questioning from Matt Pocock's grill-me (MIT), with one deliberate change: never reveal the recommended answer before the learner responds. 烤问模式改编自 Matt Pocock 的 grill-me（MIT），关键改动是答前绝不给推荐答案。
- Output-before-reading and call notes were prompted by 张龙's “先输出再阅读” video; the method itself is older than the video. 读前输出与调用笔记受张龙「先输出再阅读」启发，方法本身并不新。

## License

MIT © 2026 Chris0810. See [`LICENSE`](LICENSE).
