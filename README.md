# 提问引导（每轮判断版）· dsh-HelpMe-To-Ask Every Turn

[简体中文](#简体中文) · [English](#english)

> 这是 [DoreiHime/dsh-help-me-to-ask](https://github.com/DoreiHime/dsh-help-me-to-ask) 1.0.5 的 MIT 修改版（fork），针对“只问首轮”的行为做了改动。
>
> 仓库：[github.com/abab641/dsh-help-me-to-ask-everyturn](https://github.com/abab641/dsh-help-me-to-ask-everyturn)

---

## 简体中文

### 它和原版有什么不同

原版每个聊天窗口只处理首段工作内容。**这一版会让每一轮真正的工作消息都重新接受判断**：

- 需求模糊，或缺少会影响结果的目标 / 交付物 / 限制 / 验收标准时，会先弹出澄清卡；
- 在默认的“复杂任务也问”模式下，即使目标清楚，只要本轮任务复杂度为高，也会先确认关键细节；
- 需求清楚且简单的消息不会打扰；纯寒暄（你好、谢谢等）不触发。
- 已有任务说明会作为分析上下文传入，避免把“继续 / 好的，开始吧”误判成新的模糊需求；后续出现新的模糊或复杂任务时，会重新提问并更新任务说明。
- 追问仍受“最多追问轮数”限制（默认 3 轮）；没有新信息可问时自动提前停止。

其它原有能力保留：本地澄清卡、一键明确目标、任务说明确认、跳过这个窗口、帮我一下（只接管一次）、设置页与输入框快捷开关。修复了原版在后续“改口更新任务说明”路径中去重集合类型用错、导致报错跳过的问题。

### 怎么装

插件市场收录后可在市场里搜索 **提问引导（每轮判断版）** 或 `dsh-help-me-to-ask-everyturn` 一键安装。

也可以直接在 DSH 的插件安装输入框填仓库地址：

```
https://github.com/abab641/dsh-help-me-to-ask-everyturn
```

或在命令行指定 GitHub 源（具体以你的 DSH 版本支持为准）：

```bash
dsh plugin add github:abab641/dsh-help-me-to-ask-everyturn
```

这一版使用独立的包名、设置命名空间和状态文件，不会改动原版数据；但**不建议和原版同时启用**，否则可能同时出现两张提问卡。

### 设置

设置 → 提问引导：

- **总开关**、**提问时机**：默认“复杂任务也问”，每一轮工作消息都按此判断；
- **最多追问轮数**：1–10，默认 3；
- **开始前先看任务说明**、**后续目标变化时提示更新简报**、**提示音**、**大脑模型**。

状态文件在本机：

- `$DSH_HOME/dsh-help-me-to-ask-everyturn-sessions.json`
- `$DSH_HOME/dsh-help-me-to-ask-everyturn-once.json`
- 诊断日志：`$DSH_HOME/dsh-help-me-to-ask-everyturn.log`

### 致谢与许可

原版作者：Dorei Hime，原仓库与许可证见上方链接。本项目沿用 MIT License，保留原版权声明；修改部分由 abab641 维护。原版的设计、文案和图标均来自上游。

---

## English

### What is different from upstream

Upstream only handles the first work message of each chat window. **This fork re-evaluates every real work message**:

- It shows a clarification card when the request is vague or is missing goal / deliverable / constraints / acceptance criteria that affect the result.
- In the default "Also for complex tasks" mode, it also confirms key details when the current turn's task has high complexity, even if the goal is clear.
- Clear, simple messages pass through; pure greetings (hi, thanks, etc.) do not trigger it.
- An existing task sheet is passed as analysis context, so "continue" or "ok, start" is not mistaken for a new vague request. A later vague or complex task is clarified again and the task sheet is updated.
- Follow-up rounds are still capped by Max follow-up rounds (default 3) and stop early when there is no new information to ask.

Existing features stay: local clarification cards, one-click brief, task-sheet confirmation, skip this window, Help me out once, settings page and input-box controls. Also fixes the upstream drift-update deduplication bug (`WeakSet` with string keys) that could make later change-of-mind updates fail.

### Install

After it is listed, search the plugin market for **Ask Guide (Every Turn)** / `dsh-help-me-to-ask-everyturn` and install it.

Or enter the repository URL in DSH's plugin install field:

```
https://github.com/abab641/dsh-help-me-to-ask-everyturn
```

Or from the CLI (depending on your DSH version's GitHub source support):

```bash
dsh plugin add github:abab641/dsh-help-me-to-ask-everyturn
```

This fork uses its own package name, settings namespace, and state files and does not touch upstream data. **Do not enable both the original and this fork at the same time** — two clarification cards may appear.

### State and logs

- `$DSH_HOME/dsh-help-me-to-ask-everyturn-sessions.json`
- `$DSH_HOME/dsh-help-me-to-ask-everyturn-once.json`
- Diagnostics: `$DSH_HOME/dsh-help-me-to-ask-everyturn.log`

### Credits and license

Original author: Dorei Hime; original repository and license are linked above. This project keeps the MIT License and original copyright notice. The fork modifications are maintained by abab641. The original design, copy, and icon come from upstream.

