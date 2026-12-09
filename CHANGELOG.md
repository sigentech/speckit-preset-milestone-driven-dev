# Changelog

本项目遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

## [1.6.0] - 2026-11-18

### Added
- 新增可选命令 `speckit.simulate-acceptance` 与模板 `acceptance-simulation-template`：在核心 converge 报告 `Converged` 后，以实际执行证据逐项给出 `AI_PASS`、`AI_FAIL`、`HUMAN_REQUIRED`、`BLOCKED` 状态；无法可靠模拟的项目附完整人工验收指南
- 新增验收模拟 baseline、来源覆盖与判据认证合同：记录 commit、spec/plan/tasks 指纹和工作区清洁状态；每个来源行同时记录稳定来源键与 `判据指纹: sha256:<hex>`，正式验收独立提取当前判据并按 NFC/LF/去首尾空白/折叠内部空白的 UTF-8 SHA-256 算法重算。缺失、替换、不可解析或不匹配时整个模拟退回全人工验收，可见 `AI_FAIL` 即使 baseline 过期也禁止生成正式验收报告
- AGENTS.md 领航提醒块升级至 v1.6.0：加入实现后 converge、可选模拟验收和正式验收顺序，并优先提示模拟失败的唯一根因路由

### Changed
- preset 升级至 `1.6.0`，最低 spec-kit 版本提升至 `>=1.0.9`，确保 converge 的完成性判定语义可用；直接复用核心 `speckit.converge`，不新增或覆盖本地命令
- 分析报告目录统一使用唯一规则：constitution 存在唯一一行 `analysis_report_dir: <path>` 时使用该目录，否则使用默认 `./.auxiliary/docs/specs-analysis-repo/`，文件名固定为 `[spec-dir]-analysis.md`。重复、空或不可解析的登记会停止流程；既有项目若在 constitution 中固定了旧路径，需要同步配置并迁移历史报告
- `speckit.analyze` 升级为四级问题卡合同：每条问题记录稳定问题键、证据、影响、具体修改建议、验证判据与唯一修复入口，跨层问题只路由到最上游的 clarify/plan/tasks
- `speckit.rectify` 升级为 clarify → plan → tasks 三阶段循环；任一阶段重新引入上游问题即回退到最早受影响阶段，同一稳定问题键连续两轮未消则停下请用户裁决
- `speckit.implement` 完成后交接核心 converge；追加任务回到 implement，只有 `Converged` 后才允许可选模拟验收与正式验收
- `speckit.acceptance` 消费当前有效模拟的 `AI_PASS` 与人工指南，同时独立重算来源覆盖与判据指纹并校验 baseline；正式验证前存档 HEAD、工作区状态和 spec/plan/tasks 指纹快照，验证后、报告/里程碑写入前复检，任一差异停止报告并要求重新 converge
- 英文与中文 README 同步更新版本、安装 tag、要求、流程图、十二步里程碑循环、关键规则、配置和文件清单；分支动作保持不编号，十二个命令阶段按 prototype → specify → clarify → plan → tasks → analyze → rectify → implement → converge → 可选 simulate-acceptance → acceptance → release 排列

## [1.5.0] - 2026-10-27

### Added
- **前期探索产出自动吸收机制**：新增约定目录 `docs/explore/` 与新模板 `explore-note-template`。用户在宪法/PRD/里程碑规划之前调用 `/speckit.grill`、`/speckit.brainstorm` 时，产出统一落盘为该目录下带 frontmatter 状态机（`pending-absorb`/`absorbed`）的登记文件；`speckit.prd` 与 `speckit.milestones init` 执行时自动扫描、通读待吸收文件作为愿景素材，吸收后回写状态与吸收去向——前期深挖/头脑风暴的结论不会因换环节而失联，且全程可溯源
- AGENTS.md 领航提醒块升级至 v1.5.0：检测到 `docs/explore/` 有待吸收文件时主动提示数量，并提醒在进入 constitution/prd/milestones 环节时优先参考

### Fixed
- 修正 v1.4.0 中 grill/brainstorm 落点表的两处错误：项目前期阶段原先"不直接写文件"（共识会随对话散失），现统一落 `docs/explore/`；PRD 实际路径由 `docs/prd.md` 更正为 `.specify/memory/prd.md`

## [1.4.0] - 2026-10-27

### Added
- 新命令 `speckit.grill`：移植 grill-me / grilling 技能——设计树 + 逐轮前沿提问的拷问式深挖，可在流程任何环节调用；查事实由 Agent（或子代理）完成，决策留给用户；达成共识后按"环节落点表"沉淀到当前环节正式产物，不另起游离文件
- 新命令 `speckit.brainstorm`：移植 brainstorming 技能——先对话搞清楚要什么/为什么 → 摆出做法 → 设计文档（完整版含子代理建造者检查）→ 用户批准（HARD-GATE）→ 路由回当前环节主线命令；设计文档落点随环节（当前 spec 内 `design/` 或项目级 `docs/design/`）
- 新模板 `brainstorm-builder-check-prompt`、`brainstorm-visual-companion`：头脑风暴的建造者盲审提示词与浏览器可视化伴侣指南；可视化伴侣全套运行脚本（server.cjs/helper.js/frame-template.html/start-server.sh/stop-server.sh）随 preset 一并安装于 `templates/brainstorming/scripts/`
- AGENTS.md 领航提醒块升级至 v1.4.0：任意状态下"可选项"追加 `/speckit.grill` / `/speckit.brainstorm` 提示（已注入的项目重跑 `/speckit.setup` 即可升级）

## [1.3.1] - 2026-10-13

### Documentation
- README 双语化：`README.md` 改为英文（默认），中文内容移至 `README.zh-CN.md`，两版互链（English | 简体中文）
- 两版 README 增加徽章行（版本/spec-kit 要求/许可证）与一句话标语

## [1.3.0] - 2026-10-12

### Added
- 新命令 `speckit.setup`：向项目根 `AGENTS.md` 幂等注入"工作流领航提醒块"（inject/remove/status 三模式，BEGIN/END 标记包裹支持升级替换）；注入后 Agent 每次回复末尾自动提示当前环节与主线必选/旁路可选操作
- 新模板 `agents-reminder-template`：提醒块内容（13 态状态检测表 + 输出格式约束），单一维护源
- README 快速开始新增 `/speckit.setup` 步骤，流程图 INIT 子图同步

### Fixed
- **修复自 v1.0 起的潜在缺陷**：preset.yml 中命令原置于 `provides.commands` 独立键下，而 spec-kit CLI 仅识别 `provides.templates` 内的条目（type: command），导致全部命令从未注册到 Agent（安装不报错、静默忽略）。已将 12 个命令并入 `provides.templates` 列表，经 CLI v0.14.4 沙箱验证：8 个新命令注册为新技能、4 个覆盖命令正确接管

## [1.2.0] - 2026-10-11

### Changed
- 改写为独立自洽的 speckit-preset 项目：解除与源项目（Research-reports-writing-guru）的耦合，可在任意新项目中初始化使用
- UX 基线改为可配置（milestones §一 `ux_baseline` 路径），新增 `ux-baseline-template` 供新项目建立设计基线
- 功能愿景来源改为显式输入（`--vision` 或询问），不再默认指向特定项目的规范文档
- 分析报告输出目录沿用当时的默认位置，文档注明可在 constitution 中改配；该默认目录已在 1.6.0 统一迁移至 `.auxiliary`
- README 全面重写为 preset 使用文档（含安装命令与快速开始）

### Added
- LICENSE（MIT）、CHANGELOG.md

## [1.1.0] - 2026-10-11

### Added
- speckit.prototype（UI Demo 先行：gen/freeze/skip，UX 基线继承、变更分级协议、归档同步）
- speckit.prd（可选命令，愿景缺失的新项目才启用）
- speckit.plan 轻量覆盖（Demo 屏 → 真实组件映射表）
- milestones 模板新增优先级（MoSCoW）与用户旅程字段

## [1.0.0] - 2026-10-11

### Added
- 初版：里程碑驱动开发工作流（milestones/specify/analyze/rectify/implement/acceptance/release/hotfix 八命令 + 三模板）

## [1.8.0] - 2026-12-09

- Clarify 等核心 spec-kit 命令在 macOS 使用 Bash prerequisite 脚本；迁移初始化显式选择 `--script sh`，脚本缺失时停止而不跳过检查。

## [1.7.0] - 2026-12-08

- 增加 macOS 支持，并明确 Windows 与 macOS 间切换开发机后的 preset 重新初始化流程；保留项目已有里程碑与阶段产物。
- 重整 README 的安装与平台迁移说明。
