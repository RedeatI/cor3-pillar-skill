# COR3 Pillar Skill

**COR3 Pillar Skill** 是一套面向 **COR3 玩家与多号推进执行线程**的纯文本操作手册（Skill），搭配具备浏览器与定时能力的 AI Agent（如 Codex）使用。它的目标是接续各账号当前进度，稳妥推进主线、支线、Echoes 与 Wings of Mars，按需结合 COR3 Relay 管理市场、配装与远征，最终依据游戏实测回执达到 **The Pillar**。

## 适合谁使用

- **正在使用 Codex 或同类桌面/浏览器 Agent** 推进 COR3 主线与支线、不想每次从头口述游戏规则的玩家。
- **同时维护一个或多个 COR3 账号**，需要统一术语、严格按界面回执验收、避免重复扣款或漏领奖励的推进者。
- 本仓库提供的是**纯文本手册与本地记录模板**，不包含自动脚本、外挂或任何个人账号资料，需运行在你自己的 Agent 与已登录浏览器环境中。

## 如何安装

### 前置准备

1. 自行在浏览器登录 [COR3](https://cor3.gg/)。
2. 如使用 Chrome 或 Edge，建议配合安装对应版本的 [COR3 Relay](https://github.com/RedeatI/cor3-relay/releases)（游戏页左下角 `C3` 可查看市场批次、设置配装与远征策略并观察实时队列）。插件已有开关与预算保持原样沿用。
3. 优先在当前游戏页内操作；若确需触发工具栏或原生窗口，可使用已获授权的 [agent-desktop](https://agent-browser.dev/desktop)。仅允许后台操作时，须先核实不会抢占前台窗口。

### 安装步骤

- **方式一（Codex 直接安装）**：在对话中发送：

  > 安装这个 Skill：https://github.com/RedeatI/cor3-pillar-skill/tree/main/cor3-pillar

- **方式二（手动安装）**：将仓库中的 [`cor3-pillar`](cor3-pillar/SKILL.md) 整个目录复制到 Agent 的 Skills 目录（包含 `SKILL.md`、`references/`、`templates/`、`agents/`）。
- **升级**：用新版 `cor3-pillar` 目录更新原技能安装，接着使用已有的账号进度记录。需要新建记录时，再把 [`session.md`](cor3-pillar/templates/session.md) 或 [`problem.md`](cor3-pillar/templates/problem.md) 复制到私有工作目录。

## 如何在推进聊天中调用

准备好浏览器后，直接把下面提示词发给 Agent 即可开始一轮推进（非 Codex Agent 可直接让它先读 [`cor3-pillar/SKILL.md`](cor3-pillar/SKILL.md)，并改用它自身的浏览器与定时工具）：

> 使用 $cor3-pillar 把本组账号推进至 The Pillar。接续原页正在做的事，办完当前能做的主线、支线、Echoes 和 Wings。等待期间换分支，收尾根据游戏回执更新各号总览和续办。

启动时请在聊天中一并明确**你的授权边界**：

- 是否允许先接未知任务，单次买装备或开开关的 CR 预算上限是多少。
- 是否允许开启/调整 Relay 自动开关（如市场跑单、雇佣兵「冲级周转」、个人无人机「低耗周转」或自动续办定时器）。
- 空闲时是否保留游戏标签页，以及仅前台操作还是允许后台读取。

## 一轮推进和交接会产出什么

每轮按授权范围和实际回执推进。暂时读不到的数据保留上次核实值，并记录复查条件。交接可以包含以下内容。

1. **当前可做分支的实际推进**：在授权范围内做完主线、支线、Echoes（A/B 与 C）和 Wings of Mars 的当前可行步骤，并在等待冷却/航次期间切换其他分支；所有扣款、领奖、交单和出动均以游戏界面与邮箱真实回执为准。
2. **更新后的本地账号总览与会话记录**（按 [本地会话模板](cor3-pillar/templates/session.md) 写在你自己的私有目录，不回传仓库）：
   - 当前主线/支线阶段、卡点与下一步动作。
   - 各自带核实时间戳的当前余额、游戏累计收入、Renown 与总等级、HOME Hire Reliability 与专家解锁状态。
   - 四市场（HOME / D4RK / SOYUZ / USOL）各自开放状态、REP/CRL、在跑委托与下次刷新时间。
   - 雇佣兵与个人无人机的已保存策略、在途航次、维修与待领奖状态，以及 Relay 实时队列/端点状态。
3. **不丢现场的续办交接**：明确游戏标签页保留情况、在途动作由谁继续跟踪，并在授权允许时按最早有效时点（如市场刷新、维修完工、航次返航或剧情冷却）更新自动续办计划，供下一轮接续，并在再次派遣前核对原回执。
4. **可复用的实测或排障记录**（如有新发现）：按 [问题记录模板](cor3-pillar/templates/problem.md) 与 [共享实战知识库约定](cor3-pillar/references/knowledge-base.md) 记入你本地的共享知识库，区分“已证实回执”和“尚待核实条件”。

## 参考与模板

- [执行流程](cor3-pillar/SKILL.md)
- [常见卡点](cor3-pillar/references/known-blockers.md)
- [配装、远征与专家核查](cor3-pillar/references/equipment-expeditions.md)
- [收尾、总览与续办](cor3-pillar/references/handoff-and-resume.md)
- [Agent Desktop 易错操作](cor3-pillar/references/agent-desktop-pitfalls.md)
- [近期实测经验](cor3-pillar/references/lessons.md)
- [黑市入口、REP 刷级与各市场解锁](cor3-pillar/references/market-reputation.md)
- [Echoes of Planetside 路线、每日双线与碎片核对](cor3-pillar/references/echoes.md)
- [Echoes 与 Wings 的剧情回执](cor3-pillar/references/story-checkpoints.md)
- [Relay 批次、异常与实战验收](cor3-pillar/references/relay-workflow.md)
- [实战踩坑汇总：配装、路线、远征与界面](cor3-pillar/references/field-notes.md)
- [后台控制与界面卡顿排查](cor3-pillar/references/background-control.md)
- [共享实战知识库约定](cor3-pillar/references/knowledge-base.md)
- [问题记录模板](cor3-pillar/templates/problem.md) · [本地会话模板](cor3-pillar/templates/session.md)

本机路径、账号/profile 映射、原始进度和登录凭据留在本地工作目录；复制模板过去填写，个人会话资料切勿提交到公共仓库。

## 适用范围

这里整理的是几个号实战跑出来的经验，还没跑完从零号一路冲到 The Pillar 的全程。文档里记的价格、软件 Power 和节点路线只对应当时测过的样本；游戏改版后目标门槛、活动要求和档位优惠随时可能调，开跑前看一眼你眼前的游戏界面就行。

游戏更新后，插件可能需要适配。实际领奖、换装、派遣和小游戏结果以本号游戏反馈为准。工具的后台读取和后台输入能力需要分别核实。

## 工具来源

- [COR3](https://cor3.gg/) · [COR3 社区攻略](https://wiki.mistarg.cn/index.php/COR3)
- [COR3 Relay](https://github.com/RedeatI/cor3-relay)
- [agent-desktop](https://agent-browser.dev/desktop) · [Windows 支持范围](https://agent-browser.dev/desktop/platforms/windows)

本仓库原创文字采用 MIT 许可证。游戏、插件和其他工具分别遵循其自己的条款与许可证。
