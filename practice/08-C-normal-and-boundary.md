# 实践课 8：组员 C 正常用例与空会话边界复验记录

> 小组源码实践记录｜第 4 组｜组员 C（许俊，GitHub：Juliet977）
>
> - 小组仓库：<https://github.com/wzryqidong666/pi-hunnu-2026>
> - 需求 Issue：[实践课 6 #1](https://github.com/wzryqidong666/pi-hunnu-2026/issues/1)
> - 本人任务 Issue：[实践课 7 #3 编写三类验收用例与实测记录](https://github.com/wzryqidong666/pi-hunnu-2026/issues/3)
> - 课程版基线提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`
> - 小组最终交付提交：`2e99db032c78676a4658db1ccfcf0ffb51e42e42`
> - Pi 版本：`1.5.2`
> - 复验日期：2026-12-20
> - 结论：C 负责的正常用例和空会话边界用例均通过

---

## 一、复验范围

组员 C 不是 `/session-stats` 的主要实现者。本记录只包含分工表中 C 负责的两项：

1. 正常使用：用同一操作和输入分别运行课程版和小组版，比较两个版本的实际统计结果。
2. 空会话边界：在小组版执行 `/new` 后运行 `/session-stats`，检查四项计数是否全部为 0。

回归验证由 E 记录，交付页和全新目录复现由 D 记录，本记录不重复这两部分。

## 二、固定版本与环境

### 2.1 版本

| 项目 | 提交 |
| --- | --- |
| 课程版基线 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| 小组最终交付版本 | `2e99db032c78676a4658db1ccfcf0ffb51e42e42` |

最终交付版本包含 `/session-stats` 实现、运行说明、实践 7 验收记录以及截图隐私修复。两个版本在运行前都重新执行了离线构建，均成功退出。

### 2.2 环境与隔离方式

- Windows / PowerShell
- Node.js `v24.21.0`
- npm `11.19.0`
- Git `2.55.0.windows.5`
- 模型：`deepseek-flash`
- 思考级别：`low`
- 启动时关闭扩展，使用 `node .\packages\coding-agent\dist\cli.js` 启动本地源码。

每个用例使用独立会话目录，不复用其他测试或其他成员的会话。课程版和小组版正常用例都从 `/new` 开始，使用同一份固定输入文件：

```text
practice07-fixtures/normal-message.txt
```

文件内容为：

```text
P7-READY-456
```

## 三、正常使用对比

### 3.1 固定操作与输入

两个版本依次执行相同操作：

1. 输入 `/new`，新建空会话。
2. 输入：

   ```text
   请用 read 工具读取 practice07-fixtures/normal-message.txt，只回答文件内容。
   ```

3. 等待 `read` 工具调用和回答结束后，输入：

   ```text
   请只回答：第二条
   ```

4. 等待回答结束后，输入：

   ```text
   请只回答：第三条
   ```

5. 课程版基线运行 `/session`，读取完整统计面板。
6. 小组版运行 `/session-stats`，再运行 `/session` 核对同一会话的统计口径。

### 3.2 课程版基线实际结果

课程版没有 `/session-stats`，使用原有 `/session` 面板记录同一会话的实际统计：

```text
Messages
Total: 9
User: 3
Assistant: 4
Tools: 1 calls, 1 results
```

“Assistant: 4”是实际会话记录：3 条用户消息触发了 3 个最终回答，另有 1 条带工具调用的助手消息，因此助手消息总数为 4。没有为了匹配示例修改计数。

![课程版基线正常用例的 /session 实际结果](../screenshots/practice8-c-baseline-normal-session.png)

### 3.3 小组版实际结果

小组版在同一会话中执行 `/session-stats`，实际输出：

```text
Session stats: user=3, assistant=4, tool calls=1, tool results=1
```

同一会话执行 `/session`，实际显示：

```text
Messages
Total: 9
User: 3
Assistant: 4
Tools: 1 calls, 1 results
```

`/session-stats` 的四个计数与 `/session` 面板一致。

![小组版正常用例的 /session-stats 与 /session 对照](../screenshots/practice8-c-group-normal-stats.png)

### 3.4 正常用例比较结论

| 检查项 | 课程版基线 | 小组版 | 结论 |
| --- | --- | --- | --- |
| User | 3 | `user=3` | 一致 |
| Assistant | 4 | `assistant=4` | 一致 |
| Tool calls | 1 | `tool calls=1` | 一致 |
| Tool results | 1 | `tool results=1` | 一致 |
| 会话消息总数 | 9 | `/session` 显示 9 | 一致 |

正常用例通过。小组版保留了课程版原有统计口径，`/session-stats` 没有改变会话统计结果。

## 四、空会话边界用例

在最终小组交付版本的新会话窗口中依次输入：

```text
/new
/session-stats
```

实际反馈：

```text
✓ New session started
Session stats: user=0, assistant=0, tool calls=0, tool results=0
```

四项计数全部为 0，没有报错、堆栈或异常退出。该结果与预期一致。

![小组版 /new 后空会话的 /session-stats 实际结果](../screenshots/practice8-c-group-empty.png)

## 五、截图隐私处理

- `practice8-c-baseline-normal-session.png` 和 `practice8-c-group-normal-stats.png` 中的 `Session Info` 含有本机 `File` 路径和会话 `ID`，已用纯黑块遮挡这两行。
- 遮挡没有添加说明文字，也没有修改 `Messages`、`Tools`、`Tokens`、`Cost` 等统计结果。
- `practice8-c-group-empty.png` 不含本机路径或会话 ID，未做遮挡。

## 六、复验结论

组员 C 在课程版基线 `c3cc91632d0a1950fb122605b190233f2aa0006e` 和最终小组交付版本 `2e99db032c78676a4658db1ccfcf0ffb51e42e42` 上完成了分工内的复验：

- 正常使用：两个版本对同一输入都得到 3 条用户消息、4 条助手消息、1 次工具调用和 1 个工具结果，结果一致。
- 空会话边界：`/new` 后 `/session-stats` 四项全部为 0，符合预期。

两项均通过。

---

*第 4 组｜组员 C（许俊，Juliet977）｜2026-12-20*
