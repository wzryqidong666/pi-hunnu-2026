# Pi Agent `/session-stats` 运行说明与交付页

> 适用仓库：<https://github.com/wzryqidong666/pi-hunnu-2026>
> 所属小组：第 4 组
> 对应需求：[实践课6：Pi Agent已有功能分析与需求设计（#1）](https://github.com/wzryqidong666/pi-hunnu-2026/issues/1)
> 对应任务：[实践课7：编写运行说明与交付页（#4）](https://github.com/wzryqidong666/pi-hunnu-2026/issues/4)

本文档说明如何在一个**全新的目录**中检出、安装、构建并启动小组版 Pi，以及如何验证会话统计命令 `/session-stats`。

## 1. 功能范围

`/session-stats` 是内置的交互式斜杠命令，复用 `AgentSession.getSessionStats()` 的统计结果，用一行紧凑文本显示：

```text
Session stats: user=<用户消息数>, assistant=<助手消息数>, tool calls=<工具调用数>, tool results=<工具结果数>
```

该功能直接修改 `packages/coding-agent/src/core/slash-commands.ts` 和 `packages/coding-agent/src/modes/interactive/interactive-mode.ts`，属于内置命令，**不需要安装或加载扩展**。原有 `/session` 面板保持不变。

> 状态说明：任务 [#2](https://github.com/wzryqidong666/pi-hunnu-2026/issues/2) 的实现已通过 PR #9 合入主线（实现合并提交 `8ca403e76eae9492da86237ac92bb0faf8c90f04`）；验收用例与实测记录已通过 PR #8 合并，主线代码状态为 `d32945bd4e036cdb0009344e83d8fff84d7514dd`。组员 D 已在一个全新的目录检出该主线状态并按本页完成安装、构建和 `/session-stats` 复验；实测记录与原始截图见第 8 节。

## 2. 环境要求

| 项目 | 要求 | 本次实测 |
| --- | --- | --- |
| 操作系统 | Windows、Linux 或 macOS | Windows，PowerShell 7 |
| Git | 可访问 GitHub 的任意较新版本 | 2.55.0.windows.3 |
| Node.js | `>=22.19.0`，来自根目录 `package.json` 的 `engines.node` | v24.18.0 |
| npm | 随 Node.js 安装，根配置未固定版本 | 11.16.0 |
| 网络 | 安装依赖需要访问 npm；刷新模型目录需要访问上游模型数据源 | 可用 |

请把仓库克隆到**不含中文和空格的全英文路径**，例如 Windows 下的 `C:\CodexWork`。本文命令以 Windows PowerShell 为例。

## 3. 在新目录检出

```powershell
New-Item -ItemType Directory -Path C:\CodexWork -Force
Set-Location C:\CodexWork
git clone --branch main https://github.com/wzryqidong666/pi-hunnu-2026.git
Set-Location .\pi-hunnu-2026
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

核对要点：

- `origin` 指向 `https://github.com/wzryqidong666/pi-hunnu-2026.git`；
- 当前分支为 `main`；
- `git status --short` 没有输出；
- 记录 `git rev-parse HEAD` 的完整 40 位提交号，作为复现版本。

## 4. 安装依赖

在仓库根目录执行：

```powershell
npm ci --ignore-scripts
```

该命令按 `package-lock.json` 安装依赖，不运行依赖的生命周期脚本。本次干净安装新增 333 个包，耗时约 2 分钟。npm 可能提示 `min-release-age-exclude` 配置警告及依赖审计告警，不影响课程构建；不要为消除提示执行 `npm audit fix --force`，也不要把 `node_modules` 提交到仓库。

## 5. 构建

### 5.1 标准流程

```powershell
npm run build
```

该命令依次构建工作区包，并在构建 `pi-ai` 前刷新模型目录。首次构建通常需要 1 至 3 分钟；看到 `Built packages\coding-agent\dist\bundle (...)` 且命令以退出码 0 结束即成功。

### 5.2 常见问题：全新目录无法直接离线构建

`packages/ai/src/providers/data/` 被 `.gitignore` 忽略，全新检出的仓库没有这批模型数据。因此：

- 直接执行 `npm run build:offline` 可能报 `Model data is missing or stale`；
- `npm run build` 若访问 `models.dev` 超时，也会停在 `generate-models`。

本次在 Windows 环境复现时 `npm run build` 访问 `models.dev` 超时，但 npm registry 可访问。可将**同版本官方发布的模型数据**还原到被忽略的目录，再执行离线构建。下面的步骤不修改任何受 Git 跟踪的源文件：

```powershell
$tgz = Join-Path $env:TEMP 'earendil-works-pi-ai-1.5.2.tgz'
$extract = Join-Path $env:TEMP 'pi-ai-1.5.2-data'
npm pack @earendil-works/pi-ai@1.5.2 --pack-destination $env:TEMP
New-Item -ItemType Directory -Path $extract -Force | Out-Null
tar -xf $tgz -C $extract
New-Item -ItemType Directory -Path .\packages\ai\src\providers\data -Force | Out-Null
Copy-Item "$extract\package\dist\providers\data\*" .\packages\ai\src\providers\data -Force
npm run build:offline
```

预期日志包含：

```text
Generated model data is valid.
Built packages\coding-agent\dist\bundle (84 files, 9.3 MiB)
```

Linux/macOS 可把上述步骤改写为 `npm pack`、`mkdir -p`、`tar -xf` 和 `cp`。若 `npm run build` 已成功，则无需执行本节补救步骤。

## 6. 启动与冒烟检查

先确认运行的是刚构建的源码版本：

```powershell
node .\packages\coding-agent\dist\cli.js --version
```

预期输出：

```text
1.5.2
```

再启动交互模式：

```powershell
node .\packages\coding-agent\dist\cli.js
```

首次启动会询问是否信任当前项目目录。确认源码可信后选择 `Trust`；若只想本次会话信任，可选 `Trust (this session only)`。如果只是做离线冒烟检查，也可执行 `node .\packages\coding-agent\dist\cli.js --offline --no-session`，进入界面后输入 `/quit` 退出。

首次使用还需要按 Pi 提示通过 `/login` 选择自己可用的模型提供方并完成登录，或在终端设置相应的 API Key 环境变量。不要把 API Key、登录 token 或私人会话内容写入仓库、文档或截图。启动成功后，终端进入 Pi 对话界面并显示版本 `v1.5.2`；输入 `/` 可查看当前内置斜杠命令。

不需要为 `/session-stats` 额外执行 `pi install`、`pi -e` 或配置 `PI_*_EXTENSION`。请使用上面的 `node ...\dist\cli.js` 启动本地源码，避免误用全局安装的旧版 `pi`。

## 7. 功能验证

以下步骤已在包含 #2 实现的合并主线上由 D 实测。其他成员复验时应重新检出最新 `main`，并重新安装/构建或至少重新执行 `npm run build`，再按相同输入核对输出。

### 7.1 边界用例：空会话

在 Pi 交互界面依次输入：

```text
/new
/session-stats
```

预期只新增一行紧凑摘要，四项计数全部为 0：

```text
Session stats: user=0, assistant=0, tool calls=0, tool results=0
```

预期不报错、不退出程序，也不影响之后继续输入普通对话。

### 7.2 正常用例：含用户消息和工具调用

在一个可正常工作且允许读取文件的测试项目中启动 Pi，连续发送三条会得到回复的用户消息，并至少触发一次工具调用。例如：

```text
请列出当前目录的文件。
请读取 README.md 并告诉我第一行标题。
请把前两次结果用一句话总结。
```

待第三次回复结束后输入：

```text
/session-stats
```

输出应是一行摘要。至少满足：

- `user=3`；
- `assistant` 的数量与 `/session` 面板中的助手消息数一致；
- `tool calls>=1`、`tool results>=1`，且分别与 `/session` 面板中的 `Tools` 统计一致。

按需求文档的样例，若三条用户消息对应三条助手消息且恰好发生一次工具调用及一次结果返回，预期输出为：

```text
Session stats: user=3, assistant=3, tool calls=1, tool results=1
```

模型选择、工具是否被调用以及助手回复条数取决于实际会话，不能为了匹配样例伪造工具调用；复验时应以同一会话中的 `/session` 实际统计为准，并记录真实输出。

### 7.3 回归用例

在小组版 Pi 中依次确认：

```text
/session
/new
/session-stats
```

预期：

- `/session` 仍展示完整的 `Session Info` 面板，包括 Messages、Tools、token 和 cost 等原有信息；
- `/new` 能创建新的空会话；
- 在普通对话中退出后，可用 `node .\packages\coding-agent\dist\cli.js -c` 恢复该目录最近的会话；
- 普通对话及工具调用不受 `/session-stats` 影响；
- `/session-stats` 只读取统计，不写入会话历史，也不改变上下文。

## 8. D 的全新检出复现记录

### 8.1 环境、安装与构建

| 项目 | 实际结果 |
| --- | --- |
| 复现日期 | 2026-12-20（Asia/Shanghai） |
| 全新检出目录 | `C:\CodexWork\pi-hunnu-final-d` |
| 检出方式与分支 | 重新执行 `git clone --branch main https://github.com/wzryqidong666/pi-hunnu-2026.git`；分支 `main`，工作区初始干净 |
| 被复验的主线状态 | `d32945bd4e036cdb0009344e83d8fff84d7514dd`（已包含 PR #9 的 `/session-stats` 实现和 PR #8 的验收用例，不含任何本地构建产物） |
| 环境 | Windows / PowerShell / Git 2.55.0.windows.3 / Node.js v24.18.0 / npm 11.16.0 |
| 干净安装 | `npm ci --ignore-scripts` 退出码 0：`added 333 packages, and audited 356 packages in 2m`；仅有 npm 配置/弃用警告与审计提示 |
| 标准构建尝试 | `npm run build` 进入 `pi-ai` 的 `generate-models` 后因访问 `models.dev` 超时退出 1；这是本机外网连接问题，不是 TypeScript 编译失败 |
| 还原模型数据后的构建 | 按第 5.2 节从官方 `@earendil-works/pi-ai@1.5.2` npm 包还原被 Git 忽略的模型数据后，`npm run build:offline` 退出码 0：`Generated model data is valid.`，`Built packages\coding-agent\dist\bundle (84 files, 9.3 MiB)` |
| 版本与入口 | `node .\packages\coding-agent\dist\cli.js --version` 输出 `1.5.2`；`dist/cli.js` 存在且可以启动 |
| 本地构建启动 | 从全新检出目录用 `node .\packages\coding-agent\dist\cli.js --offline --no-extensions --no-session --tui-mode regular --model deepseek-flash --thinking low` 启动，界面显示 `v1.5.2`、`C:\CodexWork\pi-hunnu-final-d (main)`；首次项目信任询问仅选择 `Trust (this session only)` |

### 8.2 空会话边界实测

在全新检出目录启动的界面中依次输入 `/new`、`/session-stats`。界面先显示 `✓ New session started`，随后实际输出：

```text
Session stats: user=0, assistant=0, tool calls=0, tool results=0
```

没有出现异常、堆栈或退出。原始截图：

![D 在全新目录复验空会话边界](screenshots/practice8-d-final-empty.png)

### 8.3 普通对话与 `/session` 对照

D 在包含 PR #9 的 `main`（`7ad57d10d1829505447156a8bf442b7138c39c99`，功能代码与最终检出的 `d32945b` 相同）重建本地源码后另做独立实测：

1. 在空会话输入 `/session-stats`，实际输出 `user=0, assistant=0, tool calls=0, tool results=0`。
2. 输入 `请只回答：评审正常`，模型实际回答 `评审正常`；再输入 `/session-stats`，实际输出 `Session stats: user=1, assistant=1, tool calls=0, tool results=0`。
3. 同一会话输入 `/session`，完整面板实际显示 `Total: 3`、`User: 1`、`Assistant: 1`、`Tools: 0 calls, 0 results`，与单行摘要一致。

![D 独立复验普通对话后的统计](screenshots/practice8-d-review-normal.png)

![D 独立复验同一会话的 /session 完整面板](screenshots/practice8-d-review-session.png)

上图已脱敏：`Session Info` 中的本机 `File` 路径和私有会话 `ID` 已遮蔽，只保留证明对照结果的 `Messages`、`User`、`Assistant`、`Tools` 等统计。

含 3 条用户消息、1 次 `read` 工具调用和 1 个工具结果的完整正常用例、`-c` 恢复及 `/new` 回归的原始截图与记录，见同仓库 [practice07-test-cases.md](practice07-test-cases.md)（PR #8，合并提交 `d32945b`）。D 在正式评审 PR #8 前已逐张核对其中 11 张截图，并独立运行上述用例确认主线的 `/session-stats` 与 `/session` 统计一致。

### 8.4 复验结论

- 在全新目录中严格按本页可以完成检出、依赖安装、模型数据还原、构建、版本检查和交互启动；
- 全新目录中 `/new` 后 `/session-stats` 输出全 0，符合边界预期；
- 普通对话后四项统计与 `/session` 面板一致，原 `/session` 功能未被破坏；
- 正常、边界、回归三类证据齐全，D 负责的文档交付与全新目录复现完成。

复验截图与日志不包含 API Key、登录凭据或私人会话；基线提交仍为 `c3cc91632d0a1950fb122605b190233f2aa0006e`。
