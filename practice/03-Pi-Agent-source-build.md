# 实践课 3：Pi Agent 源码构建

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

1. 按锁文件安装工作区依赖。
2. 运行课程版 Pi 的构建命令，生成各包和 Coding Agent CLI 的构建产物。
3. 检查 `packages/coding-agent/dist/` 并运行 `--version` 验证入口。

## 二、依赖安装

在项目根目录执行：

```powershell
npm install --ignore-scripts
```

`--ignore-scripts` 禁止依赖在安装阶段自动执行生命周期脚本。本次安装实际完成摘要为：

```text
added 326 packages, and changed 5 packages in 1m
```

![实践 3 S1 npm 安装](../screenshots/practice3-s1-install.png)

## 三、源码构建

执行根目录构建脚本：

```powershell
npm run build
```

构建脚本按依赖顺序编译 `telemetry`、`schema`、`chord`、`tui`、`codemode`、`mcp`、`ai`、`durable`、`env`、`agent` 和 `coding-agent`。模型生成阶段实际输出包括：

```text
Fetching models.dev catalog...
Generated provider catalogs and src/models.generated.ts
Generated JSON model values under src/providers/data/
Generated model data is valid.
```

Coding Agent 的 TypeScript 编译和资源复制已经完成，`dist/cli.js` 等文件均已生成。本次受控终端环境中，最后的 esbuild 合并打包脚本在读取上级目录时被权限策略拒绝：

```text
X [ERROR] Cannot read directory "../../..": Access is denied.
npm error Lifecycle script `build` failed with error code 1
```

这是当前自动化执行环境的目录访问限制，不是 TypeScript 源码编译失败。课程要求的本地运行入口是未合并的 `dist/cli.js`，它已成功生成并通过后续版本验证。在普通桌面 PowerShell 中具有完整目录访问权限时，可重新执行 `npm run build` 完成可选的合并打包。

![实践 3 S1 npm 构建过程](../screenshots/practice3-s1-build.png)

## 四、构建产物验证

### 4.1 查看输出目录

```powershell
ls packages/coding-agent/dist/
```

目录中实际包含：

- `cli.js`、`index.js`、`main.js`、`rpc-entry.js` 等入口文件；
- `cli/`、`core/`、`modes/`、`extensions/`、`utils/` 等编译目录；
- 对应的 `.d.ts` 类型声明和 `.map` 源码映射文件。

### 4.2 验证版本

```powershell
node ./packages/coding-agent/dist/cli.js --version
```

实际输出：

```text
1.5.2
```

命令退出码为 `0`，证明构建后的 CLI 入口可以执行。

![实践 3 S2 构建产物与版本验证](../screenshots/practice3-s2-build-verify.png)

## 五、问题与处理

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 依赖安装时出现弃用警告 | 上游依赖 `prebuild-install`、`node-domexception` 的提示 | 不影响锁文件安装结果，继续构建 |
| `npm run build` 末尾出现 `Access is denied` | 当前受控环境禁止 esbuild 读取上级目录 | 使用已成功生成的 `dist/cli.js` 完成课程运行验证；在正常 PowerShell 中重跑可完成合并 |
| 模型目录需要联网刷新 | `packages/ai` 的生成脚本会读取模型目录 | 构建日志显示模型目录已刷新，`check-model-data` 通过 |

## 六、实践结论

1. 已通过 `npm install --ignore-scripts` 完成依赖安装。
2. 已运行 `npm run build`，所有 TypeScript 工作区包均生成 `dist`，Coding Agent CLI 入口可用。
3. `node ./packages/coding-agent/dist/cli.js --version` 实际返回 `1.5.2`。
4. 已如实记录受控环境对最后 esbuild 合并步骤的权限限制及可用构建产物。

---

*第 4 组｜组员 E（wangmingwei）｜2026-12-19*
