# 提问引导（长任务确认版）· dsh-HelpMe-To-Ask Every Turn

[简体中文](#简体中文) · [English](#english)

> 这是 [DoreiHime/dsh-help-me-to-ask](https://github.com/DoreiHime/dsh-help-me-to-ask) 1.0.5 的 MIT 修改版（fork）。
>
> 仓库：[github.com/abab641/dsh-help-me-to-ask-everyturn](https://github.com/abab641/dsh-help-me-to-ask-everyturn)
>
> 包名和仓库名沿用了 `everyturn`：插件仍会在每轮工作消息上做一次轻量判断，但**从 1.2.0 起默认低频，只有新的长任务才会弹出确认卡**。如果觉得问得太少或太多，可以在 **设置 → 提问引导 → 询问频率** 里自己切换四档频率。

---

## 简体中文

### 什么时候才会确认

只有同时满足下面两个条件，才会弹出澄清卡 / 任务说明：

1. **这是一个新任务**：当前消息开启了一件新的工作，而不是同一任务的继续、补充、确认或进度反馈；
2. **这是长任务**：分析判断本轮需要较长时间、多步骤执行，例如多步工具调用、多个文件或系统联动、深入调研/调试、构建验证循环、较大的实现或迁移、批量处理等。

默认的低频模式下，即使长任务的目标已经清楚，也会先确认关键细节。最多追问轮数默认 3 轮；没有新信息可问时自动提前停止。

这些情况**不会**弹卡：

- 普通问答、解释、给建议、翻译或润色、一句话文案；
- 单步小改动、单文件小改、单条命令、几分钟内能完成的小任务；
- 同一长任务的后续消息、补充、确认、执行反馈，以及“继续 / 开始吧 / 好的，继续”这类短回复；
- 纯寒暄（你好、谢谢等）。

每轮工作消息仍会做一次轻量分析，用来判断“这是不是一个新的长任务”；没有新的长任务就不会打扰。同一个聊天窗口里以后开启另一件独立的长任务时，会再确认一次。已有任务说明只作为判断上下文，不会让插件在每个后续轮次重复确认。

其它原有能力保留：本地澄清卡、一键明确目标、任务说明确认、跳过这个窗口、帮我一下（手动强制接管一次）、设置页与输入框快捷开关。

“长任务改口时提示更新任务说明”也只对**已经确认过的长任务**生效，并且只响应明确改口词（换个 / 改成 / 重新…）；短任务不会触发。

### 自己调节询问频率

打开 **设置 → 提问引导**（或输入框旁的「提问引导」快捷面板），在 **询问频率** 里可以随时切换：

| 档位 | 配置值 | 什么时候会确认 |
| --- | --- | --- |
| 低频（默认） | `long` | 只在新的长任务开始时确认一次；短任务、普通问答、单步小改动和同一任务的后续消息不打扰 |
| 中低 | `vague` | 每轮工作消息重新判断，缺少关键信息时问 |
| 中 | `complex` | 每轮工作消息重新判断，需求模糊或任务复杂时问 |
| 高 | `always` | 每条非寒暄工作消息都先确认；只跳过纯寒暄和“继续 / 好的”等短回复 |

调高后插件会更频繁地确认；调回“低频”即可恢复长任务确认。所有档位都会跳过纯寒暄，以及已有任务说明时的“继续 / 好的”等短回复。旧的配置值 `complex` / `vague` 仍然有效，含义对应上表；新安装默认 `long`。

### 怎么装

插件市场收录后可在市场里搜索 **提问引导（长任务确认版）** 或 `dsh-help-me-to-ask-everyturn` 一键安装。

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

- **总开关**；
- **询问频率**：低频（默认，`long`）、中低（`vague`）、中（`complex`）、高（`always`）；
- **最多追问轮数**：1–10，默认 3；
- **开始前先看任务说明**、**长任务改口时提示更新任务说明**、**提示音**、**大脑模型**。

状态文件在本机：

- `$DSH_HOME/dsh-help-me-to-ask-everyturn-sessions.json`
- `$DSH_HOME/dsh-help-me-to-ask-everyturn-once.json`
- 诊断日志：`$DSH_HOME/dsh-help-me-to-ask-everyturn.log`

### 致谢与许可

原版作者：Dorei Hime，原仓库与许可证见上方链接。本项目沿用 MIT License，保留原版权声明；修改部分由 abab641 维护。原版的设计、文案和图标均来自上游。

---

## English

### When it confirms

A clarification card / task sheet appears only when both are true:

1. **This starts a new task** — not a continuation, follow-up, confirmation, or progress report for the same task;
2. **It is a long-running task** — the analysis expects extended, multi-step execution: many tool calls, several files or systems, deep research/debugging, build-and-test loops, a large implementation or migration, batch processing, and similar work.

In the default Low frequency mode, it confirms key details even when a long task is already clear. Follow-up rounds are capped by Max follow-up rounds (default 3) and stop early when there is no new information to ask.

It stays quiet for:

- ordinary Q&A, explanations, advice, translation or polishing, a single piece of copy;
- single-step small edits, one-file tweaks, a single command, or anything that takes only a few minutes;
- later messages, additions, confirmations, progress reports for the same long task, and short replies such as "continue / go ahead / ok, continue";
- pure greetings (hi, thanks, etc.).

Every work message still gets a lightweight analysis to detect whether it starts a new long task; with no new long task, nothing pops up. Starting a different, independent long task later in the same chat window can trigger one new confirmation. An existing task sheet is only context and does not make the plugin re-confirm on every follow-up.

Existing features stay: local clarification cards, one-click brief, task-sheet confirmation, skip this window, Help me out once (manual one-shot override), settings page and input-box controls.

"Offer task-sheet updates when a long task changes direction" is limited to **already confirmed long-running tasks** and explicit change words (换个 / 改成 / 重新…); short tasks never trigger it.

### Adjust the ask frequency

Open **Settings → Ask Guide** (or the Ask Guide quick panel next to the input box) and choose **Ask frequency**:

| Level | Config value | When it confirms |
| --- | --- | --- |
| Low (default) | `long` | Once at the start of a new long-running task; short tasks, ordinary Q&A, single-step edits and same-task follow-ups stay quiet |
| Medium-low | `vague` | Re-checks every work message and asks when key information is missing |
| Medium | `complex` | Re-checks every work message and asks when the request is vague or the task is complex |
| High | `always` | Confirms before every non-greeting work message; only pure greetings and short replies like “continue” or “ok” are skipped |

Raise the level if you want more confirmation; set it back to Low to return to long-task-only confirmation. Every level skips pure greetings and, when a task sheet already exists, short replies such as “continue / ok”. Legacy values `complex` and `vague` still work as shown above; fresh installs default to `long`.

### Install

After it is listed, search the plugin market for **Ask Guide (Long Tasks)** / `dsh-help-me-to-ask-everyturn` and install it.

Or enter the repository URL in DSH's plugin install field:

```
https://github.com/abab641/dsh-help-me-to-ask-everyturn
```

Or from the CLI (depending on your DSH version's GitHub source support):

```bash
dsh plugin add github:abab641/dsh-help-me-to-ask-everyturn
```

This fork uses its own package name, settings namespace, and state files and does not touch upstream data. **Do not enable both the original and this fork at the same time** — two confirmation cards may appear.

### State and logs

- `$DSH_HOME/dsh-help-me-to-ask-everyturn-sessions.json`
- `$DSH_HOME/dsh-help-me-to-ask-everyturn-once.json`
- Diagnostics: `$DSH_HOME/dsh-help-me-to-ask-everyturn.log`

### Credits and license

Original author: Dorei Hime; original repository and license are linked above. This project keeps the MIT License and original copyright notice. The fork modifications are maintained by abab641. The original design, copy, and icon come from upstream.
