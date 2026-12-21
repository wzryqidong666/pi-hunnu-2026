# 实践课7：`/session-stats` 三类验收用例与实测记录

## 基本信息

- 组号：第 4 组
- 测试用例负责人：许俊（GitHub：Juliet977）
- 对应任务 Issue：[wzryqidong666/pi-hunnu-2026#3](https://github.com/wzryqidong666/pi-hunnu-2026/issues/3)
- 关联需求 Issue：[wzryqidong666/pi-hunnu-2026#1](https://github.com/wzryqidong666/pi-hunnu-2026/issues/1)
- 需求分析文档：[practice06-requirement.md](./practice06-requirement.md)
- 课程版基线提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`
- 小组交付提交：`8ca403e76eae9492da86237ac92bb0faf8c90f04`（PR #9 合并提交）
- 测试环境：Windows、PowerShell、Node.js `v24.21.0`、npm `11.19.0`
- 统一启动入口：`node .\packages\coding-agent\dist\cli.js`

## 当前执行状态

Issue #2 的实现已经通过 PR #9 合并，合并提交为 `8ca403e76eae9492da86237ac92bb0faf8c90f04`。本次验收在该合并版本上完成：

- 正常使用、空会话边界和回归验证的固定输入、预期结果均已记录；
- 课程版基线中的 `/session`、`/new`、`-c` 和普通对话已经真实运行并保存截图；
- 小组版的 `/session-stats`、`/session`、`/new`、`-c` 和普通对话已经真实运行并保存截图；
- 本文档中的所有实际输出均来自 Windows Terminal 原始窗口，没有使用示意输出代替运行结果。
- 为隐去私人会话信息，`baseline-empty-session.png`、`baseline-normal-session.png`、`baseline-normal-dialogue.png`、`baseline-restored-session.png` 和 `group-normal-session.png` 中 `Session Info` 的本机 `File` 路径与会话 `ID` 已用纯黑块遮挡；其余界面和统计结果未改动。

## 固定测试数据

正常用例使用仓库中的文件：

```text
practice07-fixtures/normal-message.txt
```

文件内容固定为：

```text
P7-READY-456
```

所有用例都在同一小组仓库根目录执行，模型使用当前配置的同一模型。每次开始用例前先输入 `/new`，确保聊天历史为空。

## 用例 1：正常使用

### 目标

在含 3 条用户消息、1 次工具调用和 1 个工具结果的会话中，检查 `/session-stats` 输出的一行摘要与实际会话统计一致。

### 固定输入

1. 输入 `/new`，新建空会话。
2. 输入：

   ```text
   请用 read 工具读取 practice07-fixtures/normal-message.txt，只回答文件内容。
   ```

3. 等待工具读取和模型回答完成后，输入：

   ```text
   请只回答：第二条
   ```

4. 等待回答完成后，输入：

   ```text
   请只回答：第三条
   ```

5. 等待回答完成后，输入：

   ```text
   /session-stats
   ```

### 预期结果

聊天区出现一行紧凑摘要，四个计数与当前会话一致：

```text
Session stats: user=3, assistant=4, tool calls=1, tool results=1
```

计数依据：

- 用户共提交 3 条消息：`user=3`；
- 第一条消息先产生 1 条带 `read` 工具调用的助手消息，再产生 1 条最终回答；后两条各产生 1 条助手消息，因此 `assistant=4`；
- `read` 调用 1 次：`tool calls=1`；
- `read` 返回 1 个工具结果：`tool results=1`。

### 验收判断

- [x] 输出为单行；
- [x] `user=3`；
- [x] `tool calls=1` 且 `tool results=1`；
- [x] 四个数字与 `/session` 面板中的统计一致；
- [x] 命令不改变当前会话历史。

### 实际结果与证据

- 执行状态：已在小组版 `8ca403e76eae9492da86237ac92bb0faf8c90f04` 上执行。
- 实际输出：

  ```text
  Session stats: user=3, assistant=4, tool calls=1, tool results=1
  ```

- 预期是否一致：一致。输出为一行，`user=3`、`assistant=4`、`tool calls=1`、`tool results=1` 均与预期相同。
- 截图编号：E1、E2。
- 对照结果：随后执行 `/session`，实际显示 `User: 3`、`Assistant: 4`、`Tools: 1 calls, 1 results`，与 `/session-stats` 一致；执行统计命令后会话消息数没有增加。

![E1：小组版正常用例的 /session-stats 实际输出](./practice07-test-evidence/group-normal-stats.png)

![E2：同一会话的 /session 对照结果](./practice07-test-evidence/group-normal-session.png)

## 用例 2：空会话边界

### 目标

确认刚创建的新会话中，统计命令能够正确显示全 0，不报错、不崩溃。

### 固定输入

1. 在 Pi 输入：

   ```text
   /new
   ```

2. 看到 `✓ New session started` 后立即输入：

   ```text
   /session-stats
   ```

### 预期结果

聊天区显示：

```text
Session stats: user=0, assistant=0, tool calls=0, tool results=0
```

### 验收判断

- [x] 输出四个计数全部为 0；
- [x] 不出现异常、堆栈或崩溃；
- [x] 执行该命令不会向会话增加用户、助手或工具消息。

### 实际结果与证据

- 执行状态：已在小组版 `8ca403e76eae9492da86237ac92bb0faf8c90f04` 上执行。
- 实际输出：

  ```text
  Session stats: user=0, assistant=0, tool calls=0, tool results=0
  ```

- 预期是否一致：一致。界面先显示 `✓ New session started`，随后统计四个值全部为 0，没有异常或崩溃。
- 截图编号：E3。

![E3：小组版刚 /new 后空会话的 /session-stats 实际输出](./practice07-test-evidence/group-empty-stats.png)

## 用例 3：相关已有功能回归

### 目标

确认新增 `/session-stats` 后，`/session`、`/new`、`-c` 和普通对话仍可正常使用。

### 固定输入与检查项

#### 3.1 `/session`

在用例 1 的 3 条用户消息会话中输入：

```text
/session
```

预期：

- 仍显示完整 `Session Info` 面板；
- 面板中的用户消息数和工具调用数与 `/session-stats` 输出一致；
- `/session-stats` 不替代、不破坏原 `/session` 输出。

#### 3.2 `/new`

输入：

```text
/new
```

预期：

- 显示 `✓ New session started`；
- 当前聊天视图中没有上一会话的消息；
- 再次执行 `/session-stats` 时四个计数为 0。

#### 3.3 `-c` 恢复会话

1. 退出 Pi；
2. 在仓库根目录执行：

   ```powershell
   node .\packages\coding-agent\dist\cli.js -c
   ```

3. 看到恢复后的历史消息后输入：

   ```text
   /session-stats
   ```

预期：

- 能恢复最近一次会话；
- 恢复历史包含退出前的消息；
- `/session-stats` 显示的统计与退出前一致。

#### 3.4 普通对话

在空会话中输入：

```text
请只回答：回归正常
```

预期：

- 模型正常回复；
- 会话仍可继续输入下一条消息；
- `/session-stats` 显示 `user=1, assistant=1, tool calls=0, tool results=0`。

### 验收判断

- [x] `/session` 完整面板正常；
- [x] `/new` 正常清空历史；
- [x] `-c` 正常恢复会话和统计；
- [x] 普通对话正常；
- [x] `/session-stats` 不改变会话历史和已有命令行为。

### 实际结果与证据

- 执行状态：已在小组版 `8ca403e76eae9492da86237ac92bb0faf8c90f04` 上执行完整回归。
- `/session`：完整 `Session Info` 面板正常，实际显示 `User: 3`、`Assistant: 4`、`Tools: 1 calls, 1 results`，见 E4。
- `/new`：显示 `✓ New session started`，空会话 `/session-stats` 全为 0，见 E3。
- `-c`：真实退出后执行 `node .\packages\coding-agent\dist\cli.js -c`，恢复了上一会话的 `read` 结果和三条消息；恢复后 `/session-stats` 仍输出 `user=3, assistant=4, tool calls=1, tool results=1`，见 E5a、E5b。
- 普通对话：输入“请只回答：回归正常”，模型回答“回归正常”；随后 `/session-stats` 输出 `user=1, assistant=1, tool calls=0, tool results=0`，见 E6。
- 预期是否一致：全部一致。
- 截图编号：E4、E5a、E5b、E6。

![E4：小组版 /session 完整面板回归](./practice07-test-evidence/group-normal-session.png)

![E5a：小组版使用 -c 恢复会话历史](./practice07-test-evidence/group-restored-history.png)

![E5b：小组版恢复会话后的 /session-stats 输出](./practice07-test-evidence/group-restored-stats.png)

![E6：小组版普通对话后的 /session-stats 输出](./practice07-test-evidence/group-normal-dialogue.png)

## 课程版基线实测记录

以下结果均来自基线提交 `c3cc91632d0a1950fb122605b190233f2aa0006e` 上实际运行的小组仓库版本。测试目录为独立检出的 `practice7-baseline`，启动命令为 `node .\packages\coding-agent\dist\cli.js`，模型为 `deepseek-v4-pro`。

### B1：正常会话的 `/session`

按“用例 1”的前三条固定消息创建会话后执行 `/session`。实际结果：

```text
Messages
Total: 9
User: 3
Assistant: 4
Tools: 1 calls, 1 results
```

`User: 3`、`Assistant: 4`、`Tools: 1 calls, 1 results` 与用例 1 的预期计数一致，说明新命令 `/session-stats` 若按需求实现，其目标数字已有现成的统计来源。

![B1：课程版基线正常会话的 /session 实际面板](./practice07-test-evidence/baseline-normal-session.png)

### B2：`-c` 恢复会话

正常退出后执行 `node .\packages\coding-agent\dist\cli.js -c`，终端恢复了上一会话的内容。恢复后的 `/session` 仍显示：

```text
User: 3
Assistant: 4
Tools: 1 calls, 1 results
```

![B2a：课程版基线使用 -c 恢复后的历史内容](./practice07-test-evidence/baseline-restored-history.png)

![B2b：课程版基线恢复会话后的 /session 统计](./practice07-test-evidence/baseline-restored-session.png)

### B3：`/new` 空会话

在恢复的 Pi 进程中执行 `/new`，界面显示 `✓ New session started`，随后执行 `/session`。实际结果：

```text
Total: 0
User: 0
Assistant: 0
Tools: 0 calls, 0 results
```

这证明基线的 `/new` 会创建空历史的新会话，可作为后续 `/session-stats` 空会话边界用例的对照。

![B4：课程版基线 /new 后空会话的 /session 统计](./practice07-test-evidence/baseline-empty-session.png)

### B4：普通对话

在空会话中输入“请只回答：回归正常”，模型正常回答，随后执行 `/session`。实际结果：

```text
Total: 3
User: 1
Assistant: 1
Tools: 0 calls, 0 results
```

普通对话和统计仍正常，可作为后续小组版回归对照。

![B5：课程版基线普通对话及 /session 统计](./practice07-test-evidence/baseline-normal-dialogue.png)

### 基线中尚未实现的新功能

课程版基线提交 `c3cc91632d0a1950fb122605b190233f2aa0006e` 中：

- 已存在 `/session` 和 `AgentSession.getSessionStats()`；
- 内置命令表尚未注册 `/session-stats`；
- 因此 `/session-stats` 的新功能正常用例和空会话用例不能在基线中执行；它们已在 PR #9 合并后的小组版中真实执行并通过；
- 上面 B1—B5 已记录基线中的 `/session`、`/new`、`-c` 和普通对话，用于后续回归对照。

## 证据编号表

| 编号 | 对应用例 | 证据内容 | 当前状态 |
|---|---|---|---|
| B1 | 基线正常会话 | `/session` 显示 User 3、Assistant 4、Tools 1/1 | 已完成 |
| B2 | 基线 `-c` 恢复 | 恢复后的会话内容和 `/session` 统计 | 已完成 |
| B3 | 基线 `/new` 空会话 | `/session` 显示全部为 0 | 已完成 |
| B4 | 基线普通对话 | 普通对话及 `/session` 显示 User 1、Assistant 1 | 已完成 |
| E1 | 用例 1 正常使用 | `group-normal-stats.png`：3 条用户消息及 1 次 `read` 后的 `/session-stats` 输出 | 已完成，通过 |
| E2 | 用例 1 正常使用 | `group-normal-session.png`：同一会话的 `/session` 对照 | 已完成，通过 |
| E3 | 用例 2 空会话边界 | `group-empty-stats.png`：`/new` 后的 `/session-stats` 全 0 | 已完成，通过 |
| E4 | 用例 3 回归 | `group-normal-session.png`：`/session` 完整面板 | 已完成，通过 |
| E5a/E5b | 用例 3 回归 | `group-restored-history.png`、`group-restored-stats.png`：`-c` 恢复及统计 | 已完成，通过 |
| E6 | 用例 3 回归 | `group-normal-dialogue.png`：普通对话及统计 | 已完成，通过 |

## 执行结论

当前结论：**三类验收用例在课程版基线与小组版 `8ca403e76eae9492da86237ac92bb0faf8c90f04` 上均已真实执行。小组版正常使用、空会话边界和回归验证全部符合预期。**
