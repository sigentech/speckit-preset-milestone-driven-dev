---
description: 项目初始化收尾——向项目根 AGENTS.md 幂等注入"工作流领航提醒块"（inject 默认 / remove / status）。注入后 Agent 每次回复末尾自动提示当前环节与主线/可选操作。preset add 之后、constitution 之前执行一次。
handoffs:
  - label: 立项目宪法
    agent: speckit.constitution
    prompt: AGENTS.md 提醒块已注入，接下来制定项目宪法
    send: true
---

## 目的

preset 安装（`specify preset add`）只复制命令与模板，无法自动改写项目文件。本命令完成初始化的最后一步：把"工作流领航提醒块"注入项目根 `AGENTS.md`，使 Agent 在每次回复末尾主动提醒用户当前可执行的操作（主线必选 + 旁路可选）。

**流程定位**：`specify init → preset add → speckit.setup（本命令）→ constitution → milestones init`

## 用户输入与模式

~~~text
$ARGUMENTS
~~~

| 模式 | 用途 | 写文件？ |
| --- | --- | --- |
| `inject` 或无参 | 注入/更新提醒块（幂等） | 是（AGENTS.md 标记块） |
| `remove` | 移除提醒块 | 是 |
| `status` | 报告注入状态 | 否 |

## 跨开发环境重新初始化（Windows ↔ macOS）

当项目切换到另一台开发机或另一种操作系统时，先提交/备份工作区并安装/更新 spec-kit CLI。macOS 重新初始化时运行 `specify init --here --integration <agent> --script sh`（按当前 Agent 选择 integration；`--script sh` 让 spec-kit 生成 `.specify/scripts/bash/` 脚本），Windows 使用其适配的脚本类型。然后运行 `specify preset add` 安装本 preset，最后运行 `/speckit.setup`。初始化后检查 `.specify/scripts/bash/check-prerequisites.sh` 是否存在；迁移工具若未生成该文件，先按 spec-kit 初始化流程补齐 Bash 脚本，不要继续调用 `.ps1`，也不要跳过前置检查。`inject` 是幂等升级：仅替换 AGENTS.md 中本 preset 标记块，已有项目规则、里程碑、spec、报告和 Git 分支均保留。不要重新执行 milestones init 来“迁移”项目；继续使用仓库中已提交的 `.specify/` 产物和当前里程碑状态。

在 macOS 上使用 Bash/Zsh 与 Node.js；Clarify、Plan、Tasks、Analyze 等核心命令的前置脚本必须选择 `.specify/scripts/bash/*.sh` 并使用对应参数调用，不得在 macOS 上调用 `.ps1`。若 Bash 版本脚本缺失，停止并提示补齐；不得静默跳过检查。Preset 的 brainstorm 可视化伴侣通过 Bash 脚本启动，确保 Node.js 可从 PATH 访问。Windows 可继续使用 Git Bash。两端均应提交并同步 `.specify/`、`AGENTS.md` 及项目源码；忽略机器本地缓存、依赖目录与临时服务状态。

## 模式：inject（默认）

1. 读取提醒块内容：用 `specify preset resolve agents-reminder-template` 定位（通常为 `.specify/presets/milestone-driven-dev/templates/agents-reminder-template.md`）
2. 定位目标文件：项目根 `AGENTS.md`（大小写不敏感匹配已存在的 `agents.md`/`Agents.md` 等变体；均无则新建 `AGENTS.md`）
3. 幂等注入：
   - 文件中已存在 `<!-- BEGIN speckit-preset:milestone-driven-dev` 与 `<!-- END speckit-preset:milestone-driven-dev -->` 标记 → 用模板内容整体替换两标记之间（含标记）的块（preset 升级后重跑本命令即完成提醒块升级）
   - 不存在标记 → 在文件末尾追加提醒块（与前文空一行）
   - 文件不存在 → 创建，内容为提醒块
4. 除标记块外，不得改动 AGENTS.md 的任何既有内容
5. 完成后输出 status 信息（见下）

## 模式：remove

1. 找到 BEGIN/END 标记块并整块删除；清理因此产生的连续空行
2. 若删除后文件仅剩空白 → 询问用户后删除该文件
3. 无标记块 → 提示未注入，不做改动

## 模式：status

报告：是否已注入；注入块版本（BEGIN 标记中的 vX.Y.Z）；目标文件路径；preset 当前版本与注入块版本是否一致（不一致则提示重跑 `/speckit.setup` 升级）。

## 约束

- 提醒块内容由模板单一维护，注入时不得改写其内容
- 本命令只触碰 AGENTS.md 的标记块，不修改其他任何文件
