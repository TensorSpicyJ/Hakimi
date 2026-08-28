# 研究模式

研究模式（Research Mode）是一项同时支持终端界面（TUI）和 Web 的实验性功能，让 Hakimi 成为以 [AITP](https://github.com/bhjia-phys/AITP-Research-Protocol) 证据账本为支撑的联合研究伙伴。Agent 会维护实时研究问题组合、通过有界行动推进，并将持久检查点写入 AITP；你可以通过 `/research`、Research Board 和 Research Manager 掌控方向。

::: warning 实验性
研究模式由 `aitp_research_mode` 实验性标志控制，**默认开启**。其界面、行为和工具名称可能在版本间变化。关于实验性标志的工作方式，参见 [环境变量](../configuration/env-vars.md#runtime-switches)。
:::

## 前置条件

研究模式有三个硬性前置条件。任何一项不满足时，模式会进入降级状态（见下文），持久化操作将被阻止。

- **Python 3.11 或更高版本** — AITP 适配器通过 Python 启动 AITP CLI。进入模式时适配器会探测可用的 Python；如果未找到兼容版本，模式将降级。
- **已安装 AITP 插件** — 会话技能目录中必须能发现 `aitp-research-protocol` 插件。适配器会解析插件根目录，读取其 `aitp.contract.json` 和 `kimi.plugin.json`，并验证合约版本。插件缺失或版本不兼容将导致降级。
- **已初始化的 AITP workspace** — 当前工作目录必须已经是已初始化的 AITP workspace。适配器**不会**自动初始化、领养或运行 `init` / `init --adopt` / `inventory` / `backfill --apply`。未初始化的 workspace 将导致降级。

当三项条件全部满足时，适配器进入 `ready` 阶段，完整的 AITP 工具面对 Agent 可用。

## 启用研究模式

`aitp_research_mode` 标志默认开启，普通启动即可让 TUI 和 Web 使用 `/research`、在 Web composer 的 **Modes** 菜单中显示 **Research**，并让 `EnterAITPMode` 能力对 Agent 可用。这些入口都使用同一份服务端权威快照。该标志只开放入口——它**不会**进入研究模式、探测 AITP、显示 Research Board 或开放 AITP plugin skill 和研究工具。inactive 状态下零 AITP I/O，绝不自动运行 `init`、`init --adopt`、`inventory` 或 `backfill --apply`。你仍需通过 Web **Modes** 菜单、`/research on` 或模型 `EnterAITPMode` 入口路径显式进入，后续研究轮次才能使用适配器。

```sh
hakimi
```

如需完全隐藏 Research 入口，启动前设置 `KIMI_CODE_EXPERIMENTAL_AITP_RESEARCH_MODE=0`。TUI 用户也可以通过 `/experiments` 交互式关闭；Web 遵循 server 当前的 flag 状态，关闭时隐藏命令和面板。两个 surface 在 flag off 时都会对模型隐藏 AITP 工具与 skill，并保持零 AITP I/O。

## 启动与停止

在 Web 中，打开 composer 的 **Modes** 菜单并选择 **Research**。共享快照处于 inactive 时，该入口会激活 capability 并显示 Research Board；快照进入 `probing`、`ready` 或 `degraded` 后，同一行会保持 active，并打开 Research Manager，而不是作为可再次点击关闭的开关。该按钮只激活 capability 与 Board——它不会创建问题，也不会调度模型轮次。Web 会在两种手动切换前检查 Plan 模式冲突：启动 Research 前先关闭 Plan 模式，启用 Plan 模式前则先退出 Research。

你也可以在 TUI 或 Web composer 中使用 `/research on`。Web 会把手工输入的 `/research` 路由到 Research command endpoint，而不是作为模型提示词发送。Hakimi 激活 AITP adapter 后会在检查 workspace 时进入 `probing`，随后通过 live Research Board 显示 `ready` 或 `degraded` 结果。进入后请提交研究问题、继续已有 Goal，或者让模型在处理科研请求时调用 `EnterAITPMode`。你也可以在进入时选择特定研究线：

```text
/research on
/research on -- boundary-zero-mode
```

仅 TUI 在从 `manual` 或 `yolo` 权限模式进入时显示键盘提示，询问是否切换到 `auto` 或 `yolo`。Web 使用 session 当前的权限模式；如需更改，请先通过 Web 控件设置。两个 surface 都不会启动独立后台循环，在 `manual` 下研究轮次仍可能等待审批；跨轮次的自主 continuation 只由已有 Goal 负责。

### Web 手动检查

1. 保持 flag 开启且 session 空闲，打开 **Modes** 并选择 **Research**。确认 Board 出现并先进入 `probing`，随后进入 `ready` 或 `degraded`，且没有调度模型响应。
2. 再次打开 **Modes**，点击 active 的 **Research** 行或 **管理**。确认打开 Research Manager，而不是退出研究模式。
3. 运行 `/research off`。确认 Board 和 **Research** tag 消失，**Modes** 中的 Research 行恢复为启动操作。
4. 从 inactive session 发送一条使模型调用 `EnterAITPMode` 的科研请求。确认同一个 Board 和 active **Research** 入口自动出现。
5. 使用 `KIMI_CODE_EXPERIMENTAL_AITP_RESEARCH_MODE=0` 重启。确认 **Research** 行和 `/research` 斜杠菜单入口都被隐藏。

退出研究模式：

```text
/research off
```

退出时会撤销 AITP 工具授权，并在两个 surface 中隐藏 Research Board。已保存的 AITP 记录**不会**被删除——它们持久保留在账本中。

## 查看状态

随时查看当前研究快照：

```
/research status
```

在 TUI 中，该命令会在终端显示模式阶段、循环状态、当前研究线、焦点问题和 AITP adapter 健康状态；在 Web 中，它会刷新 authoritative session snapshot，并展开 live Board。

## 暂停与恢复

暂停 Research Loop 但不退出 AITP 模式：

```
/research pause
```

暂停状态会进入后续模型步骤所读取的研究快照，因此恢复前 Agent 不应继续推进研究循环：

```
/research resume
```

## 研究面板

研究模式激活后，**研究面板**（Research Board）会同时出现在 TUI 和 Web 的输入区上方。它展示精选的研究状态，而不是原始活动日志：

- 当前研究线、焦点问题及下一个有界行动
- open、active 和 blocked 问题计数
- contradiction、blocked、reopened、checkpoint failure、degraded 和 stale alerts
- pending 与最新 committed checkpoint，以及 AITP adapter 健康状态

adapter 转换状态时，phase badge 会显示 `probing`、`ready` 或 `degraded`。模式、循环、问题、焦点和检查点变化会向两个 surface 发布一个完整快照。TUI 会拒绝 stale cold hydration；Web 会串行处理同一 session 的 mutation，并阻止较旧的 HTTP response 覆盖更新的 live WebSocket update。

Board 跟踪语义化科研状态。普通工具调用和 AITP `list` / `show` / `check` 读取本身不会改变它。研究模式激活后，Agent 会在实质性工作前创建 Question，用 `SetResearchFocus` 声明有界行动，并且只在新证据、失败或持续无进展改变判断或下一动作时调用 `UpdateResearchQuestion`。如果没有发生语义转换，Board 保持不变是预期行为。

TUI 还会把当前 session 的 `TodoList` 投影为 Board 中的 **Actions**。Todo 状态仍与 Research Question 和 AITP ledger 分离：完成一个 action 不会改变 epistemic 状态，也不会创建 AITP Entry。在 TUI 中按 `Ctrl-O` 可展开或折叠研究线摘要、assessment、证据计数、checkpoint、alerts 和 Actions；`Ctrl-T` 仍是非研究模式下的 Todo 快捷键。在 Web 中点击 Board 上的 **Expand** 或 **Collapse**；Web 使用按钮和表单，不使用这些 TUI 键盘快捷键。

Agent 提出候选问题供你确认时，可以先把它们登记为开放 working state，使其出现在 Board 上；但在你确认之前，不得把某个候选设为 Focus，也不得持久化为 AITP decision。Hakimi Research Line 与 AITP workstream 属于不同命名空间：如果两者 slug 不同，Agent 可以读取已有 workstream，但不得静默创建 alias，也不得直接用 Research Line slug 进行持久化。

Board 为只读。变更请使用 `/research manage` 或直接 `/research` 子命令。两个 Manager 都以研究线为第一层，但控件不同：TUI 先选择研究线，再用键盘命令打开该线的问题；Web 在可点击研究线列表旁提供 Line、Question 和 Checkpoint 表单。

## 研究方向引导

研究模式使用乐观并发：每条 mutation command 都携带最新 snapshot 的 `revision` 作为 `expectedRevision`。stale revision 会失败且不应用变更。TUI 会刷新 Board 以供重试；Web 会重新读取同一 session 的 authoritative snapshot。若 Web 表单处于 dirty 状态时收到更新的 live revision，Manager 会保留草稿、显示 stale warning，并要求刷新后重试，不会静默覆盖表单。

### 研究管理器

在任一 surface 中打开 Manager：

```
/research manage
```

在 TUI 中用 `↑` / `↓` 和 `Enter` 进行 line-first 导航；用 `F` 设置焦点，`E` 编辑措辞，`D` 延后，`B` 阻塞，`C` 关闭，`R` 重新打开，`Esc` 返回或取消。在 Web 中点击选择研究线和问题，通过表单编辑字段，并使用带标签的按钮设置焦点、执行 workflow transition、暂停/恢复和保存。

### 直接引导命令

无需打开管理器即可精确控制：

| 命令 | 说明 |
| --- | --- |
| `/research edit <questionId> -- <新措辞>` | 替换问题的措辞 |
| `/research focus <questionId> -- <有界行动>` | 设置焦点问题及其下一个有界行动 |
| `/research defer <questionId> [-- <原因>]` | 延后一个问题（原因可选） |
| `/research block <questionId> [-- <原因>]` | 阻塞一个问题 |
| `/research close <questionId> [-- <原因>]` | 关闭一个问题 |
| `/research reopen <questionId> [-- <原因>]` | 重新打开已关闭的问题 |
| `/research line <slug>` | 切换当前研究线 |

示例：

```
/research focus q-17 -- 用小晶格扫描探测边界零模
```

## 保存、查看与检查屏障

Agent 可用的 AITP 工具面按适配器健康状态分为两层：

- **读工具**（`aitp_enter`、`aitp_list`、`aitp_show`、`aitp_check`）— 适配器为 `ready` **或** `degraded` 时可用。降级模式下 Agent 仍可浏览账本和运行健康检查。
- **写工具**（`aitp_record_prepare`、`aitp_record_save`、`aitp_note_prepare`、`aitp_note_save`）— **仅**在适配器为 `ready` 时可用。写操作使用单飞保护：当前变更未完成前，并发的变更请求会被拒绝。

这一屏障意味着 AITP 不健康时 Agent 无法静默持久化证据。适配器会按照已安装的 AITP 契约，校验每个有版本的读响应和未版本化的 prepare/save 响应；未知 schema、未知 status 或额外 transport 字段都会 fail closed，不会被接纳为科研状态。`aitp_record_prepare` 只接受 `observation`、`result`、`failure`、`decision`、`source`、`code_change`、`run` 或 `closeout`；Note prepare 使用 `working` 或 `theory` 模式，save 只接受 prepare 返回的 draft path。

Web Manager 的 Checkpoint 表单保留这一边界。**Propose** 只创建 pending Research working state。只有存在 pending checkpoint 且你显式填写已有 AITP ledger `entryId` 时，**Commit** 才可用；该 ID 必须来自 Agent 或官方 AITP CLI 完成 canonical save flow 后的 Entry。Web 只把该 ID 发送给 Research command endpoint 以关联 checkpoint；它不会调用 `record`/`note`、写 `.aitp` 文件或创建 canonical Entry。填写 ID 也不能绕过 save → show → check 屏障。

`aitp_check` 把退出码 0 视为 clean，把退出码 1 视为成功返回 findings。只有 warning 的 findings 会保留展示，但不会使适配器降级，也不会阻止 checkpoint cursor；error finding 会让该 checkpoint 保持 pending。退出码 2 表示命令失败：有效的 AITP JSON 错误或无效的 check transport 会使适配器降级，参数解析错误则只报告为工具错误，不会污染整个会话。全文 `Grep` 可以定位候选记录，但完整的 canonical Entry 必须通过 `aitp_show` 读取；`aitp_show` 失败后，绝不能改用直接解析 Markdown 来模拟成功。

## 降级模式

以下任一条件满足时，适配器进入 `degraded`：

- 未找到 Python 3.11+
- AITP 插件缺失或合约版本不兼容
- workspace 未初始化（`not_initialized`）
- `aitp_check` 无法运行并返回有效的 AITP 错误，或其成功 payload 未通过契约校验

降级模式下：

- **读工具**仍可用——Agent 仍可列出和查看 AITP 条目。
- **写工具和 checkpoint commit** 被阻止——`record_save`、`note_save` 和 pending checkpoint commit 均无法执行。
- **仅 degraded 状态不会阻止问题关闭、Goal 完成或 session closeout。** 只要仍有 pending checkpoint，`UpdateGoal(status=complete)` 就会被拒绝，这与 adapter 健康状态无关。
- 研究模式**不会**自动运行 `init`、`init --adopt`、`inventory` 或 `backfill --apply`。用户必须手动初始化 workspace 或解决 AITP 健康问题。

## 排除与限制

研究模式有以下硬性排除：

- **Plan 模式冲突**：Plan 模式与研究模式互斥。进入一个前必须退出另一个。
- **仅限主 Agent**：AITP 和 Research 变更工具仅在主 Agent 上可用。subagent 无法使用——必须通过类型化数据包将结果返回给主 Agent。
- **会话撤销**：研究工作状态（问题、焦点、研究线）通过检查点模型跟随会话撤销。已提交的 AITP 游标**不**跟随——一旦检查点提交到 AITP，会话撤销无法撤回这一外部事实。

## 下一步

- [斜杠命令参考](../reference/slash-commands.md#experimental-research-mode) — 完整的 `/research` 命令语法
- [会话与上下文](./sessions.md) — 会话撤销如何与研究状态交互
- [使用目标模式](./goals.md) — 另一种特殊模式；存在 pending Research checkpoint 时，Goal 完成会被阻止
