---
title: "练习 2 - GitHub Copilot 云代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎所有组织都会面临技术债务，例如未解决的安全问题、需要更新的旧代码，或因没有时间实现而长期搁置的功能请求。GitHub Copilot 云代理可以自主执行更新代码和添加功能等任务。完成工作后，代理会创建草稿 PR，供开发人员审查。这样可以将繁琐的任务交给代理，加快开发流程，让开发人员专注于更重要的工作。

你将通过 Copilot 云代理了解以下内容：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 明确限定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些需要处理的技术债务。最初承包网站开发的团队没有留下完善的文档，实际上几乎没有文档。首先，他们希望为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队准备改进游戏发现体验。他们希望每款游戏的详情页都显示相关游戏，也就是同一类别中的其他游戏，以便访客继续浏览。他们暂时不需要完善的实现，只希望有可供验收测试 UX 的功能。目前这项工作会阻塞其他任务，但优先级更高的 issue 还在等待处理。

这两项任务都可能被推迟，非常适合交给 Copilot 云代理。云代理可以在后台处理它们，让开发人员继续其他工作；之后再回来审查 Copilot 的成果并确认一切符合预期。

## 介绍 GitHub Copilot 云代理

[GitHub Copilot 云代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以在后台执行任务，工作方式与人工开发人员类似。与人工开发人员协作一样，你可以通过多种方式安排工作，例如[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求跟踪进度、设置环境并开始处理任务。你可以在 Copilot 会话进行期间或完成后查看详情。解决方案准备好供你审查时，Copilot 会在拉取请求中提及你！

## 明确限定指令范围的重要性

GitHub Copilot 并非无所不能的魔法工具，你仍需要思考。即使看似简单的操作，深入分析后也会发现其复杂性，因此[要谨慎限定分配给 Copilot 云代理的任务范围][cloud-agent-best-practices]。请将它视为 AI 结对程序员：分阶段完成工作、学习、试验并逐步调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 此存储库中的自定义指令

之前的练习介绍了自定义指令及其对 Copilot 的指导作用。如果你已完成自定义指令实践，就已经了解 `.github/copilot-instructions.md` 的用途；否则，现在可以快速查看一下。将工作分配给 Copilot 云代理前，先只读查看存储库中已有的指令文件，以便之后观察它们产生的影响。

在 GitHub 网页界面中打开存储库，或在已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它将这些指令限定为适用于 `**/*.test.ts` 文件。

下一部分将 `Code lacks documentation` issue 分配给云代理时，留意生成的拉取请求是否遵循这些指令中的 TSDoc 文档注释、TypeScript 约定和文件注释标题。之后的练习会再次提醒你检查这些内容。

## 设置 Copilot 云代理的开发环境

无论谁来编写代码，通常都需要专用环境和一些设置脚本，确保一切就绪。将任务分配给 Copilot 时也是如此，因为它会像软件工程师一样处理任务。

云代理使用 [GitHub Actions][github-actions] 作为工作环境。你可以创建专用设置工作流来自定义环境，将其配置在 `.github/workflows/copilot-setup-steps.yml` 文件中，并让它在代理开始工作前运行。这样代理就能访问所需的开发工具和依赖项。为简化实验流程并提供学习机会，我们已提前配置该文件。它会为单个 Astro 应用准备 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及已迁移并填充种子数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的“Actions”选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 设置权限时，只授予步骤所需的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 例如，如果设置步骤需要克隆存储库来安装依赖项，就需要 `contents: read` 权限。如果设置步骤不克隆存储库，Copilot 会在这些步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现已迁移为 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，为构建和测试准备数据。
      - name: Set up the database
        run: npm run db:setup
```

这看起来与其他 GitHub 工作流文件类似，但有几点值得注意：

- 其中包含一个名为 `copilot-setup-steps` 的作业。在 Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- 留意 `workflow_dispatch` 触发器。它允许你从存储库的 **Actions** 选项卡手动运行工作流，便于测试工作流是否成功，而不必等待 Copilot 启动它。

## 添加文档

大家都知道文档的重要性，但大多数项目的信息要么已经过时，要么完全缺失。这类技术债务经常得不到处理，降低了工作效率，也增加了维护代码库和引入新开发人员的难度。幸运的是，Copilot 很擅长生成文档，因此这正是分配给 Copilot 云代理的理想任务。它会在后台生成所需文档。之后的练习中，你会回来审查这些工作。

1. 在新的浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择**新建 issue**，打开新 issue 对话框。
4. 选择**空白 issue**，创建新 issue。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择**创建**，创建 issue。
8. 在右侧选择**分配给 Copilot**，打开分配对话框。

    ![将 Copilot 分配给 issue](../../../_images/shared-assign-copilot.png)

9. 选择**分配**。

    ![Copilot 分配详细信息](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests** 选项卡。
11. 打开刚创建的拉取请求（PR），其标题类似于 `[WIP]: Code lacks documentation`。如果列表中没有新 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，Copilot 应会创建待办事项列表。

> [!NOTE]
> Copilot 生成待办事项列表可能需要几分钟。它正在创建工作环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方式。

13. 查看待办事项列表和 Copilot 准备完成的任务。
14. 向下滚动 PR 时间线，你应该会看到 Copilot 已开始处理 issue 的更新。
15. 选择**查看会话**按钮。

    ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 你可能需要刷新窗口，才能看到更新后的指示器。

16. 留意你可以滚动查看实时会话，以及 Copilot 如何解决问题，包括探索代码并了解当前状态、暂停思考并确定合适计划，以及编写代码。

这可能需要几分钟。Copilot 云代理的主要优势之一是可以异步执行任务，让你腾出时间处理其他工作。我们将利用这一优势：再给 Copilot 云代理分配一项任务，然后转而编写代码，为应用添加功能。

## 在游戏详情页中添加相关游戏

如前所述，GitHub Copilot 云代理的一大优势是可以拆分工作：你处理一组任务的同时，它处理另一组。为设计团队添加相关游戏部分可能不需要很长时间，但这段时间仍可以用来完成其他任务。现在将此任务分配给 Copilot 云代理！

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择**新建 issue**，打开新 issue 对话框。
4. 选择**空白 issue**，使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择**创建**，创建 issue。
8. 在右侧选择**分配给 Copilot**，打开分配对话框。

    ![将 Copilot 分配给 issue](../../../_images/shared-assign-copilot.png)

9. 选择**分配**。

很快，你应该会在 issue 的首条评论上看到一组 👀，表示 Copilot 已开始处理任务！

![Copilot 使用眼睛表情符号表示正在处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理你的第二个请求！Copilot 云代理以类似软件工程师的方式工作，因此你无需主动监控，等它完成后再审查即可。现在可以开始创建并使用自定义代理。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云代理][copilot-agents]。你可以将 issue 分配给云代理，让它异步完成任务。Copilot 可用于处理技术债务、创建新功能，或帮助将代码从一种框架迁移到另一种框架。

你了解了以下概念：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 明确限定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

云代理正在后台处理任务。接下来，我们将创建并使用自定义代理。[Copilot 云代理还可以使用 MCP 服务器][cloud-agent-mcp]，并支持自定义指令；你已在之前的模块中了解了自定义指令。

## 资源

- [关于 Copilot 云代理][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
