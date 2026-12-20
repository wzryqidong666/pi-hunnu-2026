# 实践课 8：组员 E 回归用例复验记录

> 小组源码实践记录｜第 4 组｜组员 E（wangmingwei）
>
> - 小组仓库：<https://github.com/wzryqidong666/pi-hunnu-2026>
> - 需求 Issue：[实践课 6 #1](https://github.com/wzryqidong666/pi-hunnu-2026/issues/1)
> - 本人任务 Issue：[实践课 7 #5 评审命令实现并验证回归](https://github.com/wzryqidong666/pi-hunnu-2026/issues/5)
> - 交付提交：`8ca403e76eae9492da86237ac92bb0faf8c90f04`
> - Pi 版本：`1.5.2`
> - 本地核验日期：2026-12-20
> - 总体结论：四项回归用例全部通过

---

## 一、复验目标与范围

组员 E 作为非主要实现者，在 `/session-stats` 合并后的交付版本上复验原有功能是否回归。复验范围严格对应分工：

1. `/session` 完整统计面板仍正常；
2. `/new` 能创建新会话并重置统计；
3. `-c` 能恢复已保存会话及原统计；
4. 普通对话输入仍能获得模型响应并更新会话统计。

本记录不替代 C 对 `/session-stats` 正常用例和空会话边界的专门验收，也不由实现者 B 自验。

## 二、复验环境与可重复方法

### 2.1 交付版本

在独立工作树中检出远端 `main` 的合并提交：

```text
8ca403e76eae9492da86237ac92bb0faf8c90f04
```

`node ./packages/coding-agent/dist/cli.js --version` 实际返回：

```text
1.5.2
```

### 2.2 模型与数据隔离

为避免使用个人账号凭据和外部计费模型，回归会话使用本地 OpenAI-compatible mock 服务：

```text
defaultProvider: localmock
model: mock-model
baseUrl: http://127.0.0.1:18080/v1
```

每次验证使用独立 `PI_CODING_AGENT_DIR`。该方式真实经过 Pi 的交互输入、模型请求、流式响应、消息存储和统计聚合链路，但只验证协议与 Pi 行为，不代表第三方模型服务质量。

### 2.3 启动命令

```powershell
node ./packages/coding-agent/dist/cli.js --approve --offline
node ./packages/coding-agent/dist/cli.js -c --approve --offline
```

## 三、用例 1：`/session` 完整面板回归

| 项目 | 内容 |
| --- | --- |
| 前置输入 | `你好`、`请记住第一点：苹果`、`请记住第二点：香蕉` |
| 模型响应 | `Mock response 1/2/3` 均成功显示 |
| 测试命令 | `/session` |
| 实际会话 ID | `01a2921c-1b7d-773d-be04-57a518e361e9` |
| Messages | `Total: 7`，`User: 3`，`Assistant: 3`，`Tools: 0 calls, 0 results` |
| Tokens | `Input: 36`，`Output: 24`，`Total: 60` |
| Cache Warming | `Mode: idle`，`Status: Inactive (cache lifetime unavailable)` |
| 结论 | **通过** |

实际效果：`/session` 仍输出完整 Session Info 面板，包含文件、ID、消息、工具调用、Token 和缓存状态，没有被紧凑命令替换或破坏。

![实践 8 用例 1 /session 回归](../screenshots/practice8-session-regression.png)

## 四、用例 2：`/new` 新会话回归

| 项目 | 内容 |
| --- | --- |
| 前置状态 | 已恢复会话 A，统计为 User 3、Assistant 3 |
| 输入命令 | `/new` |
| 实际反馈 | `New session started` |
| 新会话 ID | `01a29222-c74a-70bf-b1dc-fbd31f9778e4` |
| 新会话 `/session` | Total 0，User 0，Assistant 0，Tools 0 calls / 0 results，Tokens 全 0 |
| 新会话 `/session-stats` | `Session stats: user=0, assistant=0, tool calls=0, tool results=0` |
| 结论 | **通过** |

会话 ID 与原会话 A 不同；消息、工具和 Token 计数全部归零，说明 `/new` 能创建独立空会话，新增命令没有污染新会话状态。

![实践 8 用例 2 /new 回归](../screenshots/practice8-new-regression.png)

## 五、用例 3：`-c` 恢复会话回归

| 项目 | 内容 |
| --- | --- |
| 前置状态 | 会话 A 已退出并写入本地会话文件 |
| 启动命令 | `node ./packages/coding-agent/dist/cli.js -c --approve --offline` |
| 实际恢复内容 | 三轮用户输入与 `Mock response 1/2/3` 全部重新显示 |
| 恢复后 `/session-stats` | `Session stats: user=3, assistant=3, tool calls=0, tool results=0` |
| 恢复后 `/session` | ID 与会话 A 相同；Total 7、User 3、Assistant 3、Tools 0/0；Tokens 36/24/60 |
| 结论 | **通过** |

`-c` 实际按 CLI 定义恢复当前目录最近的持久化会话；恢复后的会话 ID、消息内容与统计均与会话 A 一致。

![实践 8 用例 3 -c 恢复回归](../screenshots/practice8-continue-regression.png)

## 六、用例 4：普通对话回归

| 序号 | 用户输入 | 实际助手响应 | 结果 |
| --- | --- | --- | --- |
| 1 | `你好` | `Mock response 1: 你好` | 正常 |
| 2 | `请记住第一点：苹果` | `Mock response 2: 请记住第一点：苹果` | 正常 |
| 3 | `请记住第二点：香蕉` | `Mock response 3: 请记住第二点：香蕉` | 正常 |

三轮完成后执行 `/session-stats`：

```text
Session stats: user=3, assistant=3, tool calls=0, tool results=0
```

结论：**通过**。普通文本没有被误识别为命令，模型响应正常渲染到会话，用户和助手计数均从 0 更新到 3。

![实践 8 用例 4 普通对话回归](../screenshots/practice8-dialog-regression.png)

## 七、回归验证汇总

| 用例 | 验证人 | 实际结果摘要 | 结论 | 证据 |
| --- | --- | --- | --- | --- |
| `/session` 回归 | 组员 E（wangmingwei） | 完整面板，User 3、Assistant 3、Tools 0/0，Tokens 36/24/60 | 通过 | `practice8-session-regression.png` |
| `/new` 回归 | 组员 E（wangmingwei） | 新 ID，`New session started`，所有统计为 0 | 通过 | `practice8-new-regression.png` |
| `-c` 恢复回归 | 组员 E（wangmingwei） | 恢复会话 A：ID 相同，User 3、Assistant 3、Tools 0/0 | 通过 | `practice8-continue-regression.png` |
| 普通对话回归 | 组员 E（wangmingwei） | 三轮输入均收到响应，统计更新为 3/3 | 通过 | `practice8-dialog-regression.png` |

## 八、问题与建议

1. 本次四项回归均未发现功能缺陷。
2. 本地 mock 模型只返回文本，因此这组用例的 `tool calls` 和 `tool results` 为 0；非零工具调用统计由 C 的专门验收用例覆盖，不把 mock 结果冒充真实模型工具调用。
3. PR #9 未新增自动化测试文件，建议后续把命令注册、空会话输出和普通会话统计对比固化为单元测试或端到端测试。
4. PR #10 是对已合并 PR #9 的 Revert，若没有明确故障依据，应由作者或组长确认是否为误操作并及时关闭。

## 九、复验结论

组员 E 在交付提交 `8ca403e76eae9492da86237ac92bb0faf8c90f04` 上完成 `/session`、`/new`、`-c` 和普通对话四项回归复验，结果全部为**通过**。未观察到 `/session-stats` 对原有会话展示、新会话创建、会话恢复或普通对话流程造成回归。

---

*第 4 组｜组员 E（wangmingwei）｜2026-12-20*
