# 为 Pi Agent 增加会话统计命令 `/session-stats`：从原版问题到集成验收

> 小组需求分析与设计记录｜实践课 6
>
> - 组号：第 4 组
> - 小组仓库：<https://github.com/wzryqidong666/pi-hunnu-2026>
> - 基线提交号：`c3cc91632d0a1950fb122605b190233f2aa0006e`
> - 分析基准：课程版 Pi（本地构建入口 `node .\packages\coding-agent\dist\cli.js`，版本 1.5.2）
> - 状态：需求定稿，待实践 07 拆分任务并开发

---

## 摘要（TL;DR）

我们小组希望为课程版 Pi 增加一条**独立的会话统计命令 `/session-stats`**，用一行紧凑输出回答"这次会话我发了多少条消息、模型调用了几次工具"。

需要特别说明的是：原版**已经能统计这些信息**，内置命令 `/session` 会显示消息数、工具调用数、token 与费用。因此本需求**不是"从零造一个统计功能"**，而是针对实测差距——`/session` 是一整块"Session Info"面板，文件、ID、token、cache、cost 混在一起，用户想快速复读"消息数 / 工具调用数"时要在十几行里翻找——提供一个**聚焦、可快速复读、可作为脚本输入的紧凑摘要命令**。这一差距核对过程符合作业任务一"先查是否已有等价能力，再据此定义需求"的要求。

---

## 一、基线提交号与现状分析（任务一）

### 1.1 基线与启动方式

- 基线提交号：`c3cc91632d0a1950fb122605b190233f2aa0006e`（`git rev-parse HEAD`）
- 启动方式（沿用实践 03 的本地构建方法）：

```powershell
cd D:\pi-course\pi-hunnu-2026
node .\packages\coding-agent\dist\cli.js
```

- 模型：`deepseek-v4-pro`（会话终端右下角可见）。

### 1.2 现状分析表

围绕一个具体场景：**"我在一次较长的编码会话后，想快速知道这次到底问了多少次、Pi 动用了多少次工具，用来判断会话是否该收尾或压缩上下文。"**

| 用户想完成什么 | 原版如何操作，实际结果是什么 | 哪些需求还无法完成，遇到了什么问题 |
| --- | --- | --- |
| 快速知道本次会话的用户提问条数 | 输入内置命令 `/session`，在 "Messages" 段看到 `User: N`（`interactive-mode.ts:6909`） | 数字混在 Session Info 面板里，与文件、ID、token、cost 一起输出，无法一条命令直接拿到；不能作为结构化结果给脚本/文档复用 |
| 知道模型调用了多少次工具 | `/session` 的 "Messages" 段显示 `Tools: X calls, Y results`（`interactive-mode.ts:6911`） | 同上，且 "calls/results" 与 token 明细相邻，视觉上不聚焦；无法单独复读工具调用次数 |
| 在空会话（刚 `/new`）里确认计数是否为 0 | 输入 `/session` 也能看到，但需要先识别并跳过 File/ID/Name 等无关字段 | 没有一条命令给出"干净的、只有计数的"输出，空会话与有内容会话的判读成本高 |
| 把统计写进日报错觉/汇报 | 只能手动从面板里抄数字 | 面板是渲染后的主题化文本，带颜色与多行格式，不便复制成一行摘要 |

### 1.3 已有等价能力核对（关键结论）

作业要求"从相关命令、配置或文档中核对是否已有等价能力"。核对结果如下，**照实记录，不隐瞒**：

- 内置命令表 `packages/coding-agent/src/core/slash-commands.ts:31` 明确注册了：
  `{ name: "session", description: "Show session info and stats" }`
- 输入 `/session`（`interactive-mode.ts:3383`）会调用 `handleSessionCommand()`（`interactive-mode.ts:6884`）。
- 统计来源 `AgentSession.getSessionStats()`（`agent-session.ts:4364`）聚合了 `userMessages`、`assistantMessages`、`toolCalls`、`toolResults`、`totalMessages`、token 与 cost。
- "Session Info" 面板逐项打印这些字段（`interactive-mode.ts:6900-6911`）。

**结论：原版已经具备"统计并展示会话消息数与工具调用数"的等价能力。** 因此我们把需求从"新增统计"重新定义为"新增一条聚焦的紧凑摘要命令"，差距落在**呈现形式与可复用性**，而不是"没有数据"。

### 1.4 实测差距 → 需求重新定义

| 维度 | 原版 `/session` | 拟新增 `/session-stats` |
| --- | --- | --- |
| 输出形态 | 多行 Session Info 面板（文件/ID/名称 + 消息 + token + cache + cost） | 一行紧凑摘要：用户消息 / 助手消息 / 工具调用 / 工具结果 |
| 关注点 | 全量会话诊断（含费用与缓存命中） | 只回答"问了多少次、调用了几次工具" |
| 可复用性 | 主题化彩色文本，不便脚本解析 | 纯数字、单行，便于复制进日报/汇报或后续脚本读取 |
| 与现有功能关系 | 保留不变 | 新增独立命令，不改动 `/session` |

---

## 二、需求分析（任务二）

### 2.1 谁在什么场景下需要什么结果

- **谁**：使用课程版 Pi 做日常编码的学生 / 开发者（本组每位成员）。
- **场景**：一次较长的交互会话结束后，或在撰写实验日报、小组汇报时，需要快速回答"这次会话的交互规模是多少"——具体是用户提问条数与工具调用次数。
- **需要的结果**：一条命令，直接给出 `User / Assistant / Tool calls / Tool results` 四个数字的紧凑摘要，无需在完整面板里翻找。
- **如何触发**：在交互模式输入 `/session-stats` 并回车（与 `/session`、`/new` 触发方式一致）。
- **用户会看到什么**：聊天区出现一行统计摘要，例如：

```text
Session stats: user=3, assistant=3, tool calls=1, tool results=1
```

- **本次交付范围**：
  1. 在内置斜杠命令表注册 `/session-stats`；
  2. 在交互模式增加对应处理分支与输出函数，复用现有 `getSessionStats()`；
  3. 补充运行说明与验证用例。
- **不在本次范围**：不修改统计口径、不改动 `/session` 面板、不引入新的配置项、不改动模型或非交互模式。

### 2.2 初步实现思路

采用**小范围修改现有功能**的方式（而非从零写 Pi 扩展包），理由是改动集中、可评审、风险低，且与课程版源码版本一致：

1. **命令注册**：在 `packages/coding-agent/src/core/slash-commands.ts` 的 `BUILTIN_SLASH_COMMANDS` 中新增一项，例如
   `{ name: "session-stats", description: "Show compact session message/tool stats" }`（参照现有 `session` 项，`:31`）。
2. **处理分支**：在 `packages/coding-agent/src/modes/interactive/interactive-mode.ts` 的命令分发处（现有 `/session` 分支在 `:3383`）增加 `if (text === "/session-stats")` 分支，调用新的 `handleSessionStatsCommand()`。
3. **统计取值**：新函数调用 `this.session.getSessionStats()`（`agent-session.ts:4364`），读取 `userMessages`、`assistantMessages`、`toolCalls`、`toolResults` 四个字段。
4. **输出**：沿用 `chatContainer.addChild(new ThemedText(...))` + `ui.requestRender()` 的现有显示方式（参照 `handleSessionCommand()` 与 `interactive-mode.ts:6908-6911`），但只输出一行紧凑摘要。
5. **备选路径（可扩展接口）**：若希望不改核心命令表，也可做成 Pi 扩展命令（`extensionCommands`，`interactive-mode.ts:823`），由扩展读取会话统计后输出；本组倾向方案一，便于在实践 07 里分工与验收。

### 2.3 三条可操作的验收条件

覆盖正常使用、边界情况、已有功能回归：

1. **正常使用**：打开一条含 3 条用户消息、且其中至少 1 次工具调用的会话，输入 `/session-stats`，输出一行摘要，其中 `user=3`、`tool calls>=1`，且数字与 `/session` 面板里的 User / Tools 一致。
2. **边界情况**：在刚 `/new` 创建的空会话里输入 `/session-stats`，输出 `user=0, assistant=0, tool calls=0, tool results=0`，不报错、不崩溃。
3. **回归**：在装有本改动的版本里，原有 `/session` 仍显示完整 Session Info 面板；`/new` 新建会话、`-c` 恢复会话与普通对话输入均正常，统计命令不影响会话历史与上下文。

### 2.4 分工设想（衔接实践 07）

实践 07 要求把需求拆成每人至少一项可追溯任务。本需求可拆为：

| 任务 | 交付物 | 建议验收 |
| --- | --- | --- |
| 实现 `/session-stats` 命令 | 功能实现 PR | 满足 2.3 三条验收条件 |
| 编写验证用例与实测记录 | 含输入/输出的验证记录 | 正常 + 空会话 + 回归三类均有记录 |
| 编写运行说明 | README 章节或独立文档 | 能按步骤复现启动与命令使用 |

任务 Issue 标题按实践 07 规范：`实践课7：[任务] 具体工作`，并在正文中 `关联需求 #<本 Issue 编号>`。

---

## 三、结论

本记录完成了实践 06 的两项任务：任务一在基线提交 `c3cc91632d0a1950fb122605b190233f2aa0006e` 上围绕"快速复读会话交互规模"场景做出现状分析，并**如实核对到原版已有 `/session` 统计能力**；任务二据此把需求定位为"紧凑摘要命令 `/session-stats`"，给出实现思路、三条验收条件与实践 07 的分工建议。后续开发、评审与合并以本需求 Issue 为基准展开。
