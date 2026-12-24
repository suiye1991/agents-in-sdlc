---
title: "第 7 课 - 创建并使用 QA 代理"
description: "创建 QA 自定义代理，将 issue 需求、quality-checks 技能和 Playwright MCP 结合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已经使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中查看筛选体验。现在，将这些能力整合到具有明确 QA 流程的自定义代理中。

在本课中，你将：

- 了解自定义代理如何与指令、技能和 MCP 工具协作。
- 创建并检查可复用的质量保证配置。
- 选择 QA 代理，并根据筛选 issue 审查其发现。

## 场景

在创建拉取请求（PR）前，Tailspin Toys 希望一致地检查需求、代码质量、自动检查、测试覆盖率和浏览器行为。自定义代理可以协调 QA 流程并生成可复用的报告。

## 什么是自定义代理？

自定义代理是在 Markdown 配置文件中定义的 Copilot 专用版本。配置文件会说明代理的用途、指令和可用工具。在本研讨会中，你将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

你使用过的自定义功能各有用途。存储库指令说明团队标准。`quality-checks` 技能封装可重复执行的检查。Playwright MCP 提供浏览器工具。QA 配置文件告诉 Copilot 如何使用这些能力来评估需求并报告发现。它不会替代其他功能，也不需要另开对话。

## 创建 QA 配置

创建功能 PR 前，让 Copilot 创建可复用的 QA 配置。该配置将定义 QA 要执行的检查及其必须遵守的边界。

1. 返回 Codespace，确认筛选对话处于 Interactive 模式。
2. 让默认代理创建新的自定义代理：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置

使用新代理前，先审查其配置，确认 Copilot 设置了预期的 QA 工作流和边界。这样可以避免代理在你只想验证功能时，对功能代码进行不完整或过度宽泛的修改。

1. 输入 `/diff`，打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 是必填项；`name` 是可选项，但添加后会显示清晰的代理名称。
3. 阅读配置中的指令，确认 QA 从需求开始，遵循存储库指令、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会报告支持性证据、修改实现代码前会先询问，而且不会提交更改或创建拉取请求。
5. 如果生成的配置缺少上述职责或边界，让默认代理修改后再继续。

## 根据 issue 运行 QA

Copilot CLI 会在对话开始时加载项目代理。创建配置后，恢复同一筛选对话，再选择 QA，这样它就能使用已在上下文中的 issue 和规划决定。

1. 使用以下提示启用代理：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 由于你刚创建代理，它可能不会出现在可用代理列表中。它确实已创建，上面的命令会启用它。

2. 使用以下提示，让 QA 代理审查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 代理会开始工作！
4. 完成后，阅读它提供的报告！

## 总结和后续步骤

你添加了可复用的专用角色，并审查了它的工作。在本课中，你：

- 了解自定义代理如何与指令、技能和 MCP 工具协作。
- 创建并检查了可复用的质量保证配置。
- 选择了 QA 代理，并根据筛选 issue 审查其发现。

现在，实现、技能更新、QA 配置、测试和验证报告都已准备好，可以审查。接下来，[整合这些内容到功能 PR 中，并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义代理][create-agents]
- [自定义代理配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
