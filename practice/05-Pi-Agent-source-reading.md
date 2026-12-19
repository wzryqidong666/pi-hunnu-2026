# 实践课 5：Pi Agent 源码阅读

> 小组源码实践记录｜第 4 组｜组员 E（wangmingwei）
>
> - 小组仓库：<https://github.com/wzryqidong666/pi-hunnu-2026>
> - 项目目录：`C:\Users\wangmingwei\WorkBuddy\2026-12-17-14-43-12\pi-hunnu-2026`
> - 基线提交号：`c3cc91632d0a1950fb122605b190233f2aa0006e`
> - 课程环境登记：Node.js `v22.23.4`，npm `10.9.9`
> - 完成日期：2026-12-19

---

## 一、实践目标

1. 查看 `packages/` 的真实目录结构，认识各工作区包的职责。
2. 阅读 `slash-commands.ts`，理解内置斜杠命令表的定义方式。
3. 阅读 `agent-session.ts` 的 `getSessionStats()`，理解统计口径。
4. 阅读 `interactive-mode.ts` 的 `handleSessionCommand()`，理解统计面板如何取得数据并渲染。

## 二、源码目录结构

### S1：列出三层包目录

在 PowerShell 中通过 Git Bash 工具执行：

```bash
find packages -type d -maxdepth 3 | head -40
```

![实践 5 S1 源码目录结构](../screenshots/practice5-s1-source-tree.png)

实际仓库包含 12 个主要工作区包：

| 包 | 主要职责 |
| --- | --- |
| `agent` | Agent 运行、消息循环、工具执行和会话状态 |
| `ai` | 多模型提供商 API、模型目录和认证实现 |
| `chord` | 跨进程对象、存储、链接与插件运行时 |
| `codemode` | 代码模式执行支持 |
| `coding-agent` | Pi CLI、交互模式、核心会话逻辑和内建工具 |
| `durable` | 持久化会话、任务和文档运行时 |
| `env` | 执行环境支持 |
| `evals` | 评测代码与数据 |
| `mcp` | MCP 客户端、工具和服务器集成 |
| `schema` | Schema 定义与校验 |
| `telemetry` | 遥测接口、指标与内存适配器 |
| `tui` | 终端 UI 组件与差分渲染 |

从目录可以看出，项目按“基础库 → Agent/AI 运行时 → Coding Agent 应用”分层，而不是把所有逻辑堆在一个 CLI 包中。

## 三、阅读内置命令表

### S2：`slash-commands.ts` 前 50 行

```bash
cat packages/coding-agent/src/core/slash-commands.ts | head -50
```

![实践 5 S2 内置斜杠命令表](../screenshots/practice5-s2-slash-commands.png)

该文件定义了三种资源来源：

```typescript
export type SlashCommandSource = "extension" | "prompt" | "skill";
```

内置命令的描述结构为：

```typescript
export interface BuiltinSlashCommand {
	name: string;
	description: string;
	argumentHint?: string;
}
```

真正的内置命令表是一个只读数组：

```typescript
export const BUILTIN_SLASH_COMMANDS: ReadonlyArray<BuiltinSlashCommand> = [
	{ name: "settings", description: "Open settings menu" },
	{ name: "session", description: "Show session info and stats" },
	// ...
	{ name: "quit", description: `Quit ${APP_NAME}` },
];
```

阅读结论：

1. `BuiltinSlashCommand` 只保存名称、说明和可选参数提示，不把具体处理函数塞进命令表。
2. 具体命令分发集中在 `interactive-mode.ts`，职责与展示数据分离。
3. 新增内置命令通常需要同时在命令表和交互模式分派处登记；实践 6 规划的 `/session-stats` 即采用这种思路。

## 四、阅读 `getSessionStats()`

文件位置：`packages/coding-agent/src/core/agent-session.ts:4364-4416`。

该函数的核心逻辑可概括为：

```typescript
getSessionStats(): SessionStats {
	let userMessages = 0;
	let assistantMessages = 0;
	let toolResults = 0;
	let totalMessages = 0;
	let toolCalls = 0;
	const usageTotals = createUsageTotals();

	for (const entry of this.sessionManager.getEntries()) {
		if (entry.type === "usage") {
			addUsageToTotals(usageTotals, entry.usage);
		} else if ((entry.type === "branch_summary" || entry.type === "compaction") && entry.usage) {
			addUsageToTotals(usageTotals, entry.usage);
		}

		if (entry.type !== "message") continue;
		totalMessages++;
		const message = entry.message;

		if (message.role === "user") {
			userMessages++;
		} else if (message.role === "toolResult") {
			toolResults++;
			if (message.usage) addUsageToTotals(usageTotals, message.usage);
		} else if (message.role === "assistant") {
			assistantMessages++;
			const assistantMsg = message as AssistantMessage;
			if (Array.isArray(assistantMsg.content)) {
				toolCalls += assistantMsg.content.filter((c) => c.type === "toolCall").length;
			}
			addUsageToTotals(usageTotals, assistantMsg.usage);
		}
	}

	return {
		sessionFile: this.sessionFile,
		sessionId: this.sessionId,
		userMessages,
		assistantMessages,
		toolCalls,
		toolResults,
		totalMessages,
		tokens: {
			input: usageTotals.input,
			output: usageTotals.output,
			cacheRead: usageTotals.cacheRead,
			cacheWrite: usageTotals.cacheWrite,
			total:
				usageTotals.input +
				usageTotals.output +
				usageTotals.cacheRead +
				usageTotals.cacheWrite,
		},
		cost: usageTotals.cost,
		contextUsage: this.getContextUsage(),
	};
}
```

阅读结论：

1. 统计遍历 `sessionManager.getEntries()` 返回的全部会话条目，包含已压缩掉的历史，因此 token 和费用反映整个会话的实际累计。
2. 用户消息、助手消息、工具结果按消息角色计数；工具调用数从助手消息的 `toolCall` 内容块中累加。
3. 普通用量、工具用量、分支摘要、压缩摘要和缓存预热用量都进入同一套 token/cost 汇总。
4. 统计口径集中在 `AgentSession`，CLI 展示层只消费 `SessionStats`，避免不同命令算出不同结果。

## 五、阅读 `handleSessionCommand()`

文件位置：`packages/coding-agent/src/modes/interactive/interactive-mode.ts:6884-6963`。

其处理步骤如下：

1. 调用 `this.session.getSessionStats()` 取得统一统计数据。
2. 读取会话名称、全部条目、缓存浪费与按模型划分的费用明细。
3. 在 `renderInfo` 回调中按主题拼接多行 Session Info：

- `Messages`：Total、User、Assistant、Tools；
- `Tokens`：Input、cache、Output、Total；
- `Cache Warming`：模式、状态与决策费用；
- `Cost`：总费用、模型明细和缓存重计费。

4. 将 `Spacer` 和 `ThemedText(renderInfo, 1, 0)` 加入 `chatContainer`，再调用 `this.ui.requestRender()` 触发终端重绘。

关键结构可以简化为：

```typescript
private handleSessionCommand(): void {
	const stats = this.session.getSessionStats();
	const sessionName = this.sessionManager.getSessionName();
	const entries = this.sessionManager.getEntries();
	const cacheWaste = computeCacheWaste(entries, this.session.modelRuntime);
	const usageBreakdown = getUsageCostBreakdown(entries);

	const renderInfo = (): string => {
		let info = `${theme.bold("Session Info")}\n\n`;
		// 拼接 File、ID、Messages、Tokens、Cache Warming、Cost
		return info;
	};

	this.chatContainer.addChild(new Spacer(1));
	this.chatContainer.addChild(new ThemedText(renderInfo, 1, 0));
	this.ui.requestRender();
}
```

阅读结论：

1. `handleSessionCommand()` 是展示层编排函数，核心数字全部来自 `getSessionStats()`。
2. `ThemedText` 使用延迟构建回调 `renderInfo`，主题切换后会重新生成颜色，而统计值在命令执行时已经快照。
3. `/session` 偏向完整诊断，内容包括文件、ID、缓存、token 和费用；这也是实践 6 发现“缺少紧凑摘要命令”的代码依据。

## 六、与后续实践的联系

实践 6 的需求文档提出 `/session-stats`，其目标不是重新实现统计，而是复用 `getSessionStats()` 的四个字段：

```text
userMessages
assistantMessages
toolCalls
toolResults
```

通过本次源码阅读可以看到，合理的扩展方式是：

1. 在 `BUILTIN_SLASH_COMMANDS` 中登记命令；
2. 在交互模式分发 `/session-stats`；
3. 调用同一个 `getSessionStats()`；
4. 只格式化一行紧凑摘要，不改变原有 `/session` 的统计口径和面板。

## 七、实践结论

1. 已通过真实目录输出确认 12 个工作区包及其分层。
2. 已阅读 `slash-commands.ts`，掌握内置命令的数据结构和注册位置。
3. 已阅读 `getSessionStats()`，理解消息、工具、token、费用与上下文的聚合口径。
4. 已阅读 `handleSessionCommand()`，理解统计快照、主题化文本和终端重绘流程。
5. 源码阅读结果可以直接支撑实践 6 的需求分析和后续 `/session-stats` 开发。

---

*第 4 组｜组员 E（wangmingwei）｜2026-12-19*
