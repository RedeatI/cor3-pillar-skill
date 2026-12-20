# COR3 Pillar Skill

[English](README.md) · **简体中文**

让 Codex 接着你上次玩到的地方，继续推进 [COR3](https://cor3.gg/) 的主线、支线、Echoes 和 Wings of Mars，目标是 **The Pillar**。

比如，Chris 还没回信，今天的 Echoes 还有一条线没看，雇佣兵刚好带回了战利品。用这个技能，Codex 会先把能办的事办完，再记下去哪儿接下一步。你有多个账号时，每个号各自记进度。

## 安装

把这句话发给 Codex 就可以了。

> 安装这个技能 https://github.com/RedeatI/cor3-pillar-skill/tree/main/cor3-pillar

手动安装时，把整个 [cor3-pillar](cor3-pillar/) 文件夹放进工具的技能目录。更新时换掉这个文件夹即可。账号进度单独保存在自己的工作目录里，升级后可以接着用。

## 开始第一轮

先在浏览器里登录游戏，再告诉 Codex 这次负责哪个账号。下面这段可以直接用。

> 用 $cor3-pillar 接着推进当前账号，目标是 The Pillar。先看正在跑的任务和快到期的事，再查主线、支线、Echoes 和 Wings。遇到卡点先找原因，等回信或倒计时时去做别的。最后告诉我推进到了哪一步，下次从哪里接着做。

有特别安排时补一句就行，比如“只在后台操作”“游戏币由你分配，给剧情留够尾款”或“今天只核对进度”。已经说过的安排，会沿用到你更改为止。

## 搭配 COR3 Relay

用 Chrome 或 Edge 时，可以装上 [COR3 Relay](https://github.com/RedeatI/cor3-relay/releases/latest)。Relay 负责按设置跑市场、日常和远征。这个技能帮助 Codex 判断下一步做什么，以及游戏里有没有真的完成。

| 遇到的情况 | 从哪里查 |
| --- | --- |
| 市场有六条委托，却看不到有人在跑 | 在 C3 的本轮明细里选「执行中」，再看「连接与队列」。[看懂任务状态](cor3-pillar/references/relay-workflow.md#看懂-c3-的任务和日志) |
| 已经开了自动远征，雇佣兵还在原地 | 查空位、报价和最低余额，再看有没有待处理的事件。[检查远征](cor3-pillar/references/equipment-expeditions.md#自动远征没出发或没收到奖励) |
| Echoes 数字好几天没变 | 分开查 A/B 和 C 两条线，回到 MR-7 看新增章节。[章节和碎片](cor3-pillar/references/echoes.md) |
| November 或 Wings 停在同一阶段 | 找最近一条对白、邮件或交付记录，对照下一处入口。[剧情节点](cor3-pillar/references/story-checkpoints.md) |

## 查攻略和接手记录

Codex 会沿用你的对话语言，按钮名按游戏画面显示。已有的进度表继续用原来的格式。需要和英文使用者交接时，可以参考[英文上手指南](cor3-pillar/references/quick-start.en.md)、[英文会话模板](cor3-pillar/templates/session.en.md)和[英文问题模板](cor3-pillar/templates/problem.en.md)。

- **接着玩** · [推进流程](cor3-pillar/SKILL.md) · [市场解锁和声望](cor3-pillar/references/market-reputation.md) · [配装与远征](cor3-pillar/references/equipment-expeditions.md) · [ACT 3](cor3-pillar/references/act3-troubleshooting.md)
- **排查卡点** · [常见问题](cor3-pillar/references/known-blockers.md) · [后台控制](cor3-pillar/references/background-control.md) · [桌面操作](cor3-pillar/references/agent-desktop-pitfalls.md) · [实测案例](cor3-pillar/references/lessons.md) · [现场笔记](cor3-pillar/references/field-notes.md)
- **交接进度** · [交接与续办](cor3-pillar/references/handoff-and-resume.md) · [共享经验](cor3-pillar/references/knowledge-base.md) · [会话模板](cor3-pillar/templates/session.md) · [问题模板](cor3-pillar/templates/problem.md)

第一次记录时，把模板复制到自己的工作目录。记下最后完成的动作、游戏里看到的变化和下一步。账号信息留在本地，分享经验时只写别人能复用的条件和做法。

## 工具来源

- [COR3](https://cor3.gg/) · [COR3 社区攻略](https://wiki.mistarg.cn/index.php/COR3)
- [COR3 Relay](https://github.com/RedeatI/cor3-relay)
- [agent-desktop](https://agent-browser.dev/desktop) · [Windows 支持范围](https://agent-browser.dev/desktop/platforms/windows)

原创文字采用 [MITNC-1.0](LICENSE)。
