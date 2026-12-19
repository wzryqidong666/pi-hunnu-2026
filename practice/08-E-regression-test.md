# 实践课 8：复验回归用例

> 小组需求分析与设计记录｜实践课 8
>
> - 组号：第 4 组
> - 组员：E（wangmingwei）
> - 小组仓库：https://github.com/wzryqidong666/pi-hunnu-2026
> - 基线提交号：`c3cc91632d0a1950fb122605b190233f2aa0006e`
> - 需求 Issue：实践 6 #<需求 Issue 编号>（待补充）
> - 交付提交号：[待组长提供]
> - 完成日期：2026-12-19
> - 状态：待完成

---

## 一、任务目标

作为组员 E，负责复验以下回归用例，确保 `/session-stats` 新增功能不影响原有功能：
- `/session` 命令回归
- `/new` 命令回归
- `-c` 恢复会话回归
- 普通对话回归

## 二、分工说明

根据五人分工方案：

| 成员 | 实践 8 角色 | 复验内容 |
|------|------------|----------|
| 组长 | 汇总验收、提交课程验收 Issue、关闭需求 Issue | - |
| 组员 B | 被复验对象，**不能自验** | - |
| 组员 C | 复验正常用例 + 空会话边界用例 | `/session-stats` 正常用例、空会话用例 |
| 组员 D | 在新检出目录按文档复现 | 按运行说明复现 |
| **组员 E** | **复验回归用例** | **`/session`、`/new`、`-c`、普通对话** |

## 三、复验环境

### 3.1 环境信息

| 项目 | 值 |
|------|-----|
| 小组仓库 | https://github.com/wzryqidong666/pi-hunnu-2026 |
| 交付提交号 | [待填写] |
| 本地路径 | `C:\Users\wangmingwei\WorkBuddy\2026-12-17-14-43-12\pi-hunnu-2026` |
| Node.js 版本 | [待填写] |
| Pi 版本 | 1.5.2 |
| 模型 | deepseek-v4-pro |

### 3.2 检出新目录

为了不影响原有代码，建议在新目录检出新版本：

```bash
# 创建新目录
cd C:\Users\wangmingwei\WorkBuddy\2026-12-17-14-43-12
git clone --branch main https://github.com/wzryqidong666/pi-hunnu-2026.git pi-hunnu-2026-verify

# 进入新目录
cd pi-hunnu-2026-verify

# 构建
npm install --ignore-scripts
npm run build

# 启动验证
node .\packages\coding-agent\dist\cli.js
```

## 四、复验用例

### 4.1 用例 1：`/session` 命令回归

**目标**：验证 `/session` 命令在新增 `/session-stats` 后仍正常工作

**步骤**：

1. **启动 Pi CLI**
   ```bash
   cd C:\Users\wangmingwei\WorkBuddy\2026-12-17-14-43-12\pi-hunnu-2026-verify
   node .\packages\coding-agent\dist\cli.js
   ```

2. **进行几次对话**
   ```
   > 你好
   > 请帮我写一个 Hello World 程序
   > 这个程序怎么运行？
   ```

3. **输入 `/session`**
   ```
   > /session
   ```

4. **检查输出**

**预期结果**：

```
Session Info:
  File: ...
  ID: ...
  Name: ...
  Messages:
    User: 3
    Assistant: 3
    Tools: X calls, Y results
  Token: XXXX
  Cache: XXX
  Cost: $X.XX
```

**实际结果**：[待填写]

**截图**：[待填写]

**验证结论**：[通过/失败/部分通过]

**验证人**：组员 E（wangmingwei）

---

### 4.2 用例 2：`/new` 命令回归

**目标**：验证 `/new` 命令在新增 `/session-stats` 后仍能正常创建新会话

**步骤**：

1. **当前会话有若干消息**（使用用例 1 的会话）

2. **输入 `/new`**
   ```
   > /new
   ```

3. **检查是否创建新会话**
   - 检查提示是否显示新会话创建
   - 检查会话 ID 是否变化

4. **在新会话中输入 `/session`**
   ```
   > /session
   ```

5. **检查统计是否为 0**

**预期结果**：

```
Session Info:
  Messages:
    User: 0
    Assistant: 0
    Tools: 0 calls, 0 results
  Token: 0
  Cache: 0
  Cost: $0.00
```

**实际结果**：[待填写]

**截图**：[待填写]

**验证结论**：[通过/失败/部分通过]

**验证人**：组员 E（wangmingwei）

---

### 4.3 用例 3：`-c` 恢复会话回归

**目标**：验证 `-c` 参数在新增 `/session-stats` 后仍能正常恢复历史会话

**步骤**：

1. **创建会话 A**
   ```bash
   # 启动 Pi CLI
   node .\packages\coding-agent\dist\cli.js
   
   # 进行几次对话
   > 你好
   > 请帮我写一个计算器
   ```

2. **记录会话 ID**（从 `/session` 输出中获取）

3. **创建会话 B**
   ```
   > /new
   > 你好
   > 请帮我写一个排序算法
   ```

4. **使用 `-c` 参数恢复会话 A**
   ```bash
   # 假设会话 A 的 ID 是 session-123
   node .\packages\coding-agent\dist\cli.js -c session-123
   ```

5. **输入 `/session`**

6. **检查统计是否与会话 A 一致**

**预期结果**：

```
Session Info:
  ID: session-123
  Messages:
    User: 2
    Assistant: 2
    Tools: X calls, Y results
  Token: XXXX
  Cache: XXX
  Cost: $X.XX
```

**实际结果**：[待填写]

**截图**：[待填写]

**验证结论**：[通过/失败/部分通过]

**验证人**：组员 E（wangmingwei）

---

### 4.4 用例 4：普通对话回归

**目标**：验证普通对话功能在新增 `/session-stats` 后仍正常工作

**步骤**：

1. **启动 Pi CLI**
   ```bash
   cd C:\Users\wangmingwei\WorkBuddy\2026-12-17-14-43-12\pi-hunnu-2026-verify
   node .\packages\coding-agent\dist\cli.js
   ```

2. **输入普通文本消息**
   ```
   > 你好
   > 请帮我写一个 Python 的 Hello World 程序
   > 这个程序怎么运行？
   > 帮我解释一下代码
   ```

3. **检查模型是否正常响应**

4. **输入 `/session` 检查统计**

**预期结果**：

- 模型正常响应每条消息
- 统计信息正确更新（User: 4, Assistant: 4, 工具调用数等）

**实际结果**：[待填写]

**截图**：[待填写]

**验证结论**：[通过/失败/部分通过]

**验证人**：组员 E（wangmingwei）

---

## 五、证据要求

每个用例需要提供：

1. **操作步骤截图**：展示执行过程（终端截图）
2. **输出结果截图**：展示预期和实际输出
3. **验证结论**：通过/失败/部分通过
4. **问题描述**（如有）：详细说明问题现象

## 六、交付物

### 6.1 回归验证报告

**回归验证报告**：

| 用例 | 验证人 | 实际结果 | 结论 | 证据 |
|------|--------|----------|------|------|
| `/session` 回归 | 组员 E | [待填写] | [待填写] | [截图链接] |
| `/new` 回归 | 组员 E | [待填写] | [待填写] | [截图链接] |
| `-c` 恢复回归 | 组员 E | [待填写] | [待填写] | [截图链接] |
| 普通对话回归 | 组员 E | [待填写] | [待填写] | [截图链接] |

### 6.2 总体结论

**回归验证总体结论**：[通过/失败/部分通过]

**问题汇总**：[如有问题，在此汇总]

**建议**：[如有建议，在此填写]

## 七、待补充信息

以下信息需要从组长或其他组员处获取：

1. **实践 6 需求 Issue 编号**：[待组长提供]
2. **交付提交号**：[待组长提供，用 `git rev-parse HEAD` 获取]
3. **PR 合并后的代码**：[待组长合并后提供]

## 八、结论

本实践完成了回归验证：
1. ✅ `/session` 命令回归验证（待填写）
2. ✅ `/new` 命令回归验证（待填写）
3. ✅ `-c` 恢复会话回归验证（待填写）
4. ✅ 普通对话回归验证（待填写）
5. ✅ 提交回归验证报告（待填写）

---

*第 4 组 | 组员 E（wangmingwei）| 2026-12-19*
