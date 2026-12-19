# 实践课 1：Pi Agent 启动与了解

> 小组源码实践记录｜第 4 组｜组员 E（wangmingwei）
>
> - 小组仓库：<https://github.com/wzryqidong666/pi-hunnu-2026>
> - 项目目录：`C:\Users\wangmingwei\WorkBuddy\2026-12-17-14-43-12\pi-hunnu-2026`
> - 基线提交号：`c3cc91632d0a1950fb122605b190233f2aa0006e`
> - 课程环境登记：Node.js `v22.23.4`，npm `10.9.9`
> - 完成日期：2026-12-19

---

## 一、实践目标

1. 明确课程版 Pi Agent 的源码位置和 Git 基线。
2. 核对当前目录、远端仓库、分支、完整提交号和工作区状态。
3. 了解仓库的包结构，并掌握本地构建后的启动入口。

## 二、仓库与环境核验

本次在 `C:\Users\wangmingwei\WorkBuddy\2026-12-17-14-43-12\pi-hunnu-2026` 目录中依次执行：

```powershell
pwd
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

核验结果如下：

| 项目 | 实际结果 |
| --- | --- |
| 当前目录 | `C:\Users\wangmingwei\WorkBuddy\2026-12-17-14-43-12\pi-hunnu-2026` |
| 路径类型 | 纯英文 ASCII 路径 |
| 远端 fetch 地址 | `https://github.com/wzryqidong666/pi-hunnu-2026.git` |
| 远端 push 地址 | `https://github.com/wzryqidong666/pi-hunnu-2026.git` |
| 当前分支 | `main` |
| 完整基线提交号 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| 工作区状态 | `git status --short` 显示 `practice/`、`screenshot.bat`、`screenshots/` 为未跟踪的课程作业材料 |

这三个未跟踪项目是准备实践文档和截图时产生的材料，不是对课程源码的修改。后续完成文档后统一加入 Git。

## 三、项目结构认识

仓库是一个 TypeScript monorepo，`packages/` 下的实际包包括：

| 包目录 | 作用 |
| --- | --- |
| `packages/agent` | Agent 核心运行时，负责会话、工具调用和状态管理 |
| `packages/ai` | 多提供商模型 API、模型目录与鉴权 |
| `packages/chord` | 跨进程对象运行时 |
| `packages/codemode` | 代码模式执行支持 |
| `packages/coding-agent` | 课程版 Pi 命令行应用，包含交互模式和内置斜杠命令 |
| `packages/durable` | 持久化对话、任务和文档运行时 |
| `packages/env` | 运行环境支持 |
| `packages/evals` | 评测相关代码 |
| `packages/mcp` | MCP 工具与服务器支持 |
| `packages/schema` | 模式定义与数据校验 |
| `packages/telemetry` | 遥测接口和内存适配器 |
| `packages/tui` | 终端界面渲染组件 |

课程使用的主要本地构建入口是：

```powershell
node .\packages\coding-agent\dist\cli.js
```

## 四、截图记录

### S1：Git 仓库状态

![实践 1 S1 Git 状态核验](../screenshots/practice1-2-git-status.png)

截图保留了当前目录、远端地址、当前分支、完整提交号和工作区状态，对应本实践的全部 Git 核验命令。

## 五、实践结论

1. 已确认小组仓库位于全英文路径，远端 `origin` 指向第 4 组仓库。
2. 当前位于 `main` 分支，基线为 `c3cc91632d0a1950fb122605b190233f2aa0006e`。
3. 已了解课程版 Pi 的主要包划分和本地构建入口。
4. `screenshots/` 中使用 PNG 记录真实输出，后续文档直接引用这些图片。

---

*第 4 组｜组员 E（wangmingwei）｜2026-12-19*
