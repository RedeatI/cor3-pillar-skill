# COR3 Pillar Skill

**English** · [简体中文](README.zh-CN.md)

Pick up where you left off in [COR3](https://cor3.gg/). This skill helps Codex work through the main story, side quests, Echoes and Wings of Mars on your way to **The Pillar**.

Say you're waiting for a reply from Chris. You still have an Echoes branch to explore today, and a mercenary just returned with loot. Codex can collect the loot, check the other branch and leave a note about where to resume when Chris replies. If you play on several accounts, it tracks each one separately.

## Install

Send this to Codex.

> Install this skill from https://github.com/RedeatI/cor3-pillar-skill/tree/main/cor3-pillar

To install manually, copy the entire [cor3-pillar](cor3-pillar/) folder into your tool's skills directory. Keep your progress notes in a separate workspace so you can replace the skill folder when you update.

## Start your first session

Sign in to the game in your browser and tell Codex which account to work on. Try this prompt.

> Use $cor3-pillar to help my current account reach The Pillar. Check what's already running and what's about to expire. Then work through the main story, side quests, Echoes and Wings. If you get stuck, find out why. While waiting for a reply or a timer, move on to another task. When you finish, tell me what changed and where to pick up next.

Add any preferences that matter to you, such as “Keep the browser in the background,” “Spend credits as needed, but save enough for the final story payment,” or “Just check my progress today.” Codex follows the instructions you've already given until you change them.

## Use it with COR3 Relay

If you play in Chrome or Edge, you can install [COR3 Relay](https://github.com/RedeatI/cor3-relay/releases/latest). Relay runs market jobs, Daily Ops and expeditions according to your settings. The skill helps Codex decide what to do next and check the result in the game.

| What you see | Where to look |
| --- | --- |
| The market lists six jobs, but none seem to be running | In C3, select **In progress** under **Batch results**, then check **Connection and queue**. [Read task status](cor3-pillar/references/relay-workflow.md#看懂-c3-的任务和日志) |
| Automatic expeditions are on, but your mercenary hasn't left | Check open slots, the quoted price, your balance floor and any pending decisions. [Check expeditions](cor3-pillar/references/equipment-expeditions.md#自动远征没出发或没收到奖励) |
| Your Echoes count hasn't changed in days | Check the A/B and C branches separately, then look for new chapters in MR-7. [Chapters and fragments](cor3-pillar/references/echoes.md) |
| November or Wings seems stuck | Find the latest dialogue, email or delivery and use it to locate the next step. [Story checkpoints](cor3-pillar/references/story-checkpoints.md) |

## Guides and progress notes

Start with the [English field guide](cor3-pillar/references/quick-start.en.md). The detailed guides below are in Simplified Chinese. Codex can explain the relevant steps in your language and keep the button names as they appear in your game.

- **Progression** · [Session workflow](cor3-pillar/SKILL.md) · [Market access and reputation](cor3-pillar/references/market-reputation.md) · [Loadouts and expeditions](cor3-pillar/references/equipment-expeditions.md) · [Act 3](cor3-pillar/references/act3-troubleshooting.md)
- **Troubleshooting** · [Common blockers](cor3-pillar/references/known-blockers.md) · [Background controls](cor3-pillar/references/background-control.md) · [Desktop controls](cor3-pillar/references/agent-desktop-pitfalls.md) · [Worked examples](cor3-pillar/references/lessons.md) · [Field notes](cor3-pillar/references/field-notes.md)
- **Handoffs** · [Resume a session](cor3-pillar/references/handoff-and-resume.md) · [Share findings](cor3-pillar/references/knowledge-base.md) · [Session template](cor3-pillar/templates/session.en.md) · [Issue template](cor3-pillar/templates/problem.en.md)

Copy the templates into your workspace. Record the last action you completed, what changed in the game and what to try next. Keep account details local. When sharing a solution, include the conditions and steps another player can reproduce.

## Tools and resources

- [COR3](https://cor3.gg/) · [COR3 community guide](https://wiki.mistarg.cn/index.php/COR3)
- [COR3 Relay](https://github.com/RedeatI/cor3-relay)
- [agent-desktop](https://agent-browser.dev/desktop) · [Windows support](https://agent-browser.dev/desktop/platforms/windows)

The original text is available under the [MIT license](LICENSE).
