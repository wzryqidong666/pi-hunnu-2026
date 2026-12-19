# 实践课 4：Pi Agent 运行时追踪

> 小组源码实践记录｜第 4 组｜组员 E（wangmingwei）
>
> - 小组仓库：<https://github.com/wzryqidong666/pi-hunnu-2026>
> - 项目目录：`C:\Users\wangmingwei\WorkBuddy\2026-12-17-14-43-12\pi-hunnu-2026`
> - 基线提交号：`c3cc91632d0a1950fb122605b190233f2aa0006e`
> - 课程环境登记：Node.js `v22.23.4`，npm `10.9.9`
> - 本地 Pi 版本：`1.5.2`
> - 完成日期：2026-12-19

---

## 一、实践目标

1. 启动构建后的 Pi 交互界面并观察初始化信息。
2. 执行 `/session`，核对会话统计面板的真实字段与输出。
3. 执行内置 `/debug` 命令，查看调试日志的生成位置和内容。

## 二、启动交互模式

在项目根目录执行：

```powershell
node ./packages/coding-agent/dist/cli.js
```

为避免本次自动化核验改动用户默认配置目录，运行时将 `PI_CODING_AGENT_DIR` 指向工作区的隔离目录 `work\pi-agent-home`。这只改变本次会话数据的保存位置，不修改 Pi 源码。

### S1：启动界面

![实践 4 S1 Pi 启动界面](../screenshots/practice4-s1-cli-start.png)

启动界面实际显示：

- Pi 版本为 `v1.5.2`；
- 页面提示 `escape interrupt`、`ctrl+c/ctrl+d clear/exit`、`/ commands`；
- 已加载 `AGENTS.md`、内置技能、提示模板和项目扩展；
- 因隔离目录未配置模型凭据，界面提示 `No models available`；
- 底部状态栏显示当前目录与 `(main)` 分支。

## 三、追踪 `/session` 命令

在 Pi 交互输入区输入：

```text
/session
```

### S2：会话统计面板

![实践 4 S2 /session 输出](../screenshots/practice4-s2-session-command.png)

本次是尚未发送消息的新会话，因此真实输出为：

```text
Session Info

Messages
  Total: 0
  User: 0
  Assistant: 0
  Tools: 0 calls, 0 results

Tokens
  Input: 0
  Output: 0
  Total: 0

Cache Warming
  Mode: idle
  Status: Inactive (waiting for first request)
```

面板还显示会话文件路径和唯一会话 ID。该结果说明 `/session` 在空会话中也能安全执行，统计数据来自当前 `AgentSession`，而不是固定示例。

## 四、追踪 `/debug` 命令

课程版 Pi 的实际调试入口是交互命令 `/debug`。它会抓取当前终端渲染结果并写入 `pi-debug.log`，然后显示“Debug log written”和日志路径。

### S3：调试输出与日志片段

![实践 4 S3 /debug 调试输出](../screenshots/practice4-s3-debug-output.png)

本次写入的日志开头为：

```text
Debug output at 2026-12-19T12:27:11.832Z
Terminal: 80x24
Total lines: 7

=== All rendered lines with visible widths ===
...
=== Agent messages (JSONL) ===
```

日志记录了终端尺寸、渲染总行数、每一行可见宽度、带 ANSI 控制序列的原文以及会话消息。该功能可用于定位 TUI 截断、换行、ANSI 序列和界面刷新问题。

## 五、运行时调用链

通过源码核对，本次运行的命令路径如下：

1. `packages/coding-agent/src/core/slash-commands.ts` 定义 `BUILTIN_SLASH_COMMANDS`；交互模式据此提供命令补全，并在输入提交后匹配命令文本。
2. 基线版本在 `interactive-mode.ts:3383` 处理 `/session`，调用 `handleSessionCommand()`（约 6884 行）。
3. `handleSessionCommand()` 调用 `this.session.getSessionStats()`，组合会话名称、缓存信息、费用和 token 明细后，通过 `ThemedText` 加入聊天容器并请求重绘。
4. `getSessionStats()` 位于 `packages/coding-agent/src/core/agent-session.ts:4364`，遍历 `SessionManager` 的全部历史条目并汇总消息、工具调用、工具结果、token 和费用。
5. `/debug` 在 `interactive-mode.ts` 中调用 `handleDebugCommand()`，最终写入 `getDebugLogPath()` 返回的日志文件。

## 六、实践结论

1. 已实际启动 Pi `v1.5.2` 并记录初始化界面。
2. 已实际执行 `/session`，验证空会话下消息、工具、token 统计均为 `0`。
3. 已实际执行 `/debug`，观察命令反馈并查看生成的调试日志。
4. 已将界面观察与源码调用链对应起来，明确了会话统计和调试日志的来源。

---

*第 4 组｜组员 E（wangmingwei）｜2026-12-19*
