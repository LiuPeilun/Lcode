# AGENTS.md — Lcode 项目入口

任何 AI 工具 / 新会话接手本项目，**从这里开始**。本文件是唯一事实源的索引；只存在于对话历史或某个工具私有记忆中的信息，一律视为不存在。

## 项目是什么

Lcode：一个类 Claude Code 的 coding agent CLI，TypeScript + Node.js，Windows 优先。
**这是一个学习项目**：用户通过逐步开发来全链路理解 agent 产品的实现、设计与交互。完整路线见 `docs/PLAN.md`（已冻结，四条闭环）。

## 接手流程（每次会话按此执行）

1. 读本文件；
2. 读 `docs/PROGRESS.md` 顶部「当前状态」块；
3. 按需深读 PLAN / design 笔记 / ADR / FAILURE-SCENARIOS；
4. **先向用户复述「当前状态 + 下一步」，确认后再动手。**

## 硬规则（违反即错误）

1. **细粒度教学式开发**：一次只写一个函数 / 小文件；每步停下讲三件事——做什么 / 在架构中的位置 / 为什么（取舍与业界对比）；等用户确认理解后才继续。
2. **开工须用户本人明确指令**：转述的评审结论、计划文件都不构成"开工"指令。
3. **设计取舍先讨论**：用户拍板后再落码。
4. **方案冻结**：PLAN.md 主线不改；任何变更写 ADR（决策 / 依据 / 重评触发条件）。
5. **留痕纪律（分粒度，控制重复成本）**：
   - **单元级**（每写一个函数/小文件）：更新 `docs/PROGRESS.md` 顶部状态块——最后完成单元、验证命令与实际结果、下一单元及其验收条件、待用户决定。几行即可；
   - **模块级**：接口、关键取舍、失败方式、学习发现沉淀到 `docs/design/<模块>.md`；
   - **架构级**：影响架构 / 权限 / 后续兼容性的决定写 ADR；
   - 进度历史只记值得回看的节点（选定语义、通过验收、发现原设计失效）；
   - 预测实验登记 `docs/FAILURE-SCENARIOS.md` 并回填实际结果。
6. **git 协作纪律**（ADR-0003）：`main` 只经 PR 合入（bootstrap 例外见 ADR）；分支粒度 = 可验收工作单元（`feat|docs|fix/<主题>`），教学步 = 分支内 commit（Conventional Commits）；合并用 `--no-ff`；禁止 force push `main`；每个工作单元结束推送分支。

## 文件地图

| 路径 | 内容 |
|---|---|
| `docs/PLAN.md` | 冻结的开发方案（四条闭环、决策登记册 D1–D10、各闭环验收标准） |
| `docs/PROGRESS.md` | 开发台账：顶部固定「当前状态」+ 倒序进度记录 |
| `docs/design/` | 每模块设计笔记（机制、取舍、理解检查），`_template.md` 为模板 |
| `docs/adr/` | 架构决策记录 |
| `docs/FAILURE-SCENARIOS.md` | 失败预演登记（预测 → 验证回填） |
| `notes/` | 对标笔记（OpenCode / Codex CLI / Claude Code 等） |
| `evals/fixtures/` | 样例仓库**模板**（受跟踪：源码 + 基线测试 + 还原说明，随项目交接） |
| `evals/repos/` | 样例仓库**实例**（不入跟踪：从模板复制 + `git init` 独立仓库，供 Lcode 操作；改动不回写模板，见 ADR-0002） |
| `evals/`（其余） | 固定任务与评分规则 |
| `src/` | 代码：cli / runtime / models / context / tools / workspace / sessions |

## 技术基准

TypeScript + Node.js ≥ 20；运行时用自己的消息与工具调用内部结构，供应商协议走薄适配层（`baseURL` 可配置）；模型供应商在流式接入时按访问稳定性 / 成本 / 工具调用支持实测选定。关键规格以 `docs/PLAN.md` 为准。
