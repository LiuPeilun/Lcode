# ADR-0003: git 协作规范（本地审核直推）

- **状态**：已接受（2026-11-30）；**2026-12-01 修订**——PR 流程取消，改为本地审核 + 用户确认后直推
- **重评触发条件**：引入第二开发者或 CI 时重审，届时可能恢复 PR 流程

## 修订原因

单人仓库中 PR 作者无法批准自己的 PR（GitHub 明确禁止），"Require a pull request before merging" 规则在单人场景下永远无法满足。PR 的价值（评审留痕）在本项目已由三样东西承担：细粒度教学式的每步确认、`docs/PROGRESS.md` 台账、对话中的 diff 讲解。PR 成为纯开销。

## 决策（修订后）

- **分支**：仍按工作单元开功能分支（`feat/<模块>-<简述>` / `docs/<主题>` / `fix/<主题>`）；分支粒度 = 一个可验收的工作单元，教学步（函数级）= 分支内 commit。
- **提交**：Conventional Commits（`feat:` / `fix:` / `docs:` / `test:` / `chore:` / `refactor:`），一个教学步一个 commit。
- **合入 main**：工作单元完成后，**本地审核**（助手给出 diff 摘要与讲解）→ **用户明确确认** → `git merge --no-ff` 合入 main → 直接推送。
- **推送纪律**：任何推送到 main 的操作前，必须有用户本人在对话中的明确确认。**禁止 force push `main`**。
- **tag**：里程碑打 tag（如 `loop1-fixture`）。
- **GitHub 侧**：`main` 的 "Require a pull request before merging" 规则由用户在网页关闭；保留 "Do not allow force pushes" 与 "Do not allow deletions"。

## 什么没变

- 每个教学步仍停下来等用户确认理解；
- 每个工作单元结束更新台账；
- 设计决策仍写 ADR；
- 评审仍可转述其他 AI 的意见——只是载体从 PR 评论变成对话与文档。

## 被否决的替代方案

- **Git Flow**（main/develop/release 多分支）：为多版本并行发布设计，对单人学习项目是纯开销。
- **纯 trunk 直推、不开分支**：半成品会污染 main，丢失回滚粒度。
- **保留 PR 但用第二个账号批准**：为流程而流程，无实际评审价值。
- **原 PR 流程**（2026-11-30 版）：单人仓库下不可行，见修订原因。
