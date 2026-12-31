---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在 Tailspin Toys 的完整工作流中使用了 GitHub Copilot CLI。你：

- 准备了 Codespace、安装 Copilot CLI、探索项目，并找到预置的筛选议题。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求（PR）。
- 从筛选议题开始，在 Plan 模式下确定实现方案，在 Autopilot 模式下构建功能，并在 Interactive 模式下审查。
- 使用自定义指令引导智能体，自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加了 Playwright Model Context Protocol (MCP) 服务器，并通过真实浏览器探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，以评估需求、测试覆盖率、技能结果和浏览器证据。
- 审查了完整的筛选更改，并授权 Agent Merge 合并筛选 PR。
- 探索了用于管理上下文、选择模型、共享会话和可选委派至云端的斜杠命令。

## 你发布的内容

本研讨会有两个 PR 里程碑，每个里程碑都从更新后的 `main` 分支创建了独立分支：

1. **星级评分**：在游戏卡片上显示现有的 `starRating`，并明确显示未评分状态。
2. **筛选和质量工作流**：实现筛选功能、更新指令并应用于功能、自定义 `quality-checks` 报告、创建 QA 配置文件，并添加相关测试。

从规划筛选功能到打开 PR，你一直使用同一对话和分支。为了简化研讨会流程，我们将这些工作合并在一个 PR 中。

## 不同类型的验证

你通过多种方式检查了代码：自动化测试、亲自在浏览器中检查，以及让 Copilot 通过 MCP 在浏览器中探索。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按新格式报告结果。QA 将这些结果与需求和测试覆盖率审查汇总到一起，供 PR 使用。

新增测试应弥补实际存在的不足；如果 QA 检查发现无需添加测试，这也可能是正确的结果。授权合并前，请审查代码和证据。更改后，应重新生成受影响的验证证据。

## 最佳做法

提供给 Copilot 的上下文和工具会影响其工作。本研讨会中，你更新了指令、自定义了技能、创建了 QA 配置文件并配置了 MCP 服务器。可在不同对话中重复使用这些自定义项，并根据团队需求调整。指令用于设置规范，技能用于描述可重复执行的任务，自定义智能体用于定义专业角色，MCP 服务器则用于连接外部工具。应审查实际更改和工具结果，而不只是智能体的摘要。

应根据任务选择合适的**模式和模型**。使用 **Plan** 在构建前思考实现方案，使用 **Interactive** 处理需要持续参与的目标明确的更改，使用 **Autopilot** 处理范围清晰的任务。日常编辑可选择速度较快的模型，复杂工作则可选择能力更强的模型。

上下文与基础设施同样重要。清楚说明要构建的内容、原因和方式，会显著影响结果。

## 继续探索

你已完成核心工作流。以下 CLI 功能也值得了解：

- `/review`：让代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获取另一种思路。
- `/fleet`：并行协调相互独立的子任务。
- `/worktree`：隔离单独的任务。
- `/delegate`：将任务发送给 Copilot cloud agent。

## 后续步骤

提升任何工具使用能力的最佳方式就是持续实践。可将它用于生产代码、个人项目，或那个多年来一直想构建却还没着手的小应用。与团队分享经验，也向团队成员学习。别忘了继续查阅文档。

如果要从终端扩展 Tailspin Toys，可继续学习可选的 [Foundry Backer Concierge 系列][foundry]。如需比较其他环境，可探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot cloud agent 研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
