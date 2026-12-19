# 实践课 2：Pi Agent Fork 与小组协作准备

> 小组源码实践记录｜第 4 组｜组员 E（wangmingwei）
>
> - 小组仓库：<https://github.com/wzryqidong666/pi-hunnu-2026>
> - 项目目录：`C:\Users\wangmingwei\WorkBuddy\2026-12-17-14-43-12\pi-hunnu-2026`
> - 基线提交号：`c3cc91632d0a1950fb122605b190233f2aa0006e`
> - 课程环境登记：Node.js `v22.23.4`，npm `10.9.9`
> - 完成日期：2026-12-19

---

## 一、实践目标

1. 理解 Fork 在课程小组协作中的作用。
2. 将个人工作目录和远端配置到第 4 组源码仓库。
3. 核对分支、提交基线和权限，为后续构建、追踪和开发建立统一基础。

## 二、Fork 与克隆关系

课程先由教师或课程组织提供原始仓库，组长再将其 Fork 到第 4 组使用的 GitHub 仓库：

```text
课程原始仓库
    └── Fork 到第 4 组仓库 wzryqidong666/pi-hunnu-2026
            └── 组员克隆到本地工作目录
```

本组成员不在原仓库直接修改，而是在小组仓库中协作。Fork 的价值是隔离课程原始版本和小组提交，使小组可以独立管理 Issue、分支、Pull Request 和提交记录。

## 三、本地仓库配置

组员 E 的本地目录为：

```text
C:\Users\wangmingwei\WorkBuddy\2026-12-17-14-43-12\pi-hunnu-2026
```

执行 `git remote -v` 后，`origin` 的 fetch 与 push 均指向：

```text
https://github.com/wzryqidong666/pi-hunnu-2026.git
```

本地检出的分支和基线为：

| 项目 | 值 |
| --- | --- |
| 分支 | `main` |
| 基线提交 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| 远端名 | `origin` |
| 协作路径 | 英文 ASCII 路径 |

按小组通知，组员在开始作业前需确认已加入组织并具有仓库访问和写权限。本次本地核验确认远端地址配置正确，仓库可以读取、拉取和构建。

## 四、协作约定

1. 每个实践以小组基线为基础，提交前用 `git diff` 和 `git status` 核对改动。
2. 功能开发使用清晰分支或小组约定的工作流，通过 Issue 记录任务、通过 Pull Request 合并代码。
3. 不在仓库中提交 `node_modules/`、构建缓存或包含密钥的本地配置文件。
4. 旧的 `git-team-homework` 只作为 Git 基础练习，课程源码统一使用新的 `pi-hunnu-2026`。

## 五、截图记录

### S1：Fork 后本地 Git 状态

![实践 2 S1 Git 状态核验](../screenshots/practice1-2-git-status.png)

截图中的 `origin`、`main` 和提交号共同说明：本地目录已经正确关联到第 4 组仓库，并停留在统一基线提交上。

## 六、实践结论

1. 已理解课程原始仓库、小组 Fork 仓库和成员本地仓库之间的层次关系。
2. 已确认本地仓库的远端、分支和基线提交正确。
3. 已整理路径、分支、提交和 Issue/PR 等协作约定，为实践 3–5 及后续小组开发提供统一环境。

---

*第 4 组｜组员 E（wangmingwei）｜2026-12-19*
