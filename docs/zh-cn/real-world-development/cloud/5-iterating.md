---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理代理][previous-lesson] |
|:--|

## 审查工作

在整个实验中，你使用 GitHub Copilot 完成了多个改善用户体验和添加功能的任务。你让 Copilot 为代码添加文档、为设计团队构建相关游戏功能以便他们进行迭代，以及实现包括高对比度和浅色模式切换在内的无障碍功能。现在查看代码更改，并在需要时向 Copilot 提供反馈，改进其工作。

### 场景

如前所述，引入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要审查生成的代码，并遵循正常的 DevOps 流程。因此，在让团队其他成员参与审查前，先检查 GitHub Copilot 为代码文档、相关游戏功能和无障碍功能提供的建议。

## 安全和 GitHub Copilot 云代理

Copilot 云代理会异步且无人监督地执行任务，因此设置了一些安全限制以确保操作安全，包括：

- Copilot 只能读取存储库，并且**只能**写入它用于生成代码的分支。
- 云代理在 GitHub Actions 中运行，并会创建独立的临时环境来完成工作。
- 任何 GitHub Actions 工作流都必须由人工批准后才能运行。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也不例外。

## 审查生成的文档

先查看 GitHub Copilot 云代理创建的第一个拉取请求（PR），其中为代码添加了文档。你将使用 GitHub.com 的标准 PR 界面完成审查。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器调用。你也可以[自定义或禁用 Copilot 云代理防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开 PR 列表。
3. 打开标题类似于 **Add missing documentation** 的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求标题中会包含 **[WIP]** 标记。此时请等待 Copilot 完成工作。这可能需要几分钟，可以休息片刻或回顾已学内容。

4. PR 准备就绪后，选择 **Files changed** 选项卡并审查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看已更新的代码，其中包括新增的 TSDoc 文档注释等。具体更改会有所不同。

    查看更改时，留意 TSDoc 文档注释、TypeScript 约定和文件注释标题。这些内容来自你在练习 2 开始时查看的自定义指令文件。

6. 完成审查并确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
7. 你应该会看到某些工作流正在等待批准的提示。
8. 如果有工作流等待批准，请选择**批准并运行工作流**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)
9. 你应该会看到工作流进入拉取请求的检查队列。如果一切顺利，针对单个 Astro 应用的项目检查会通过。完成检查可能需要几分钟。

## 请求 GitHub Copilot 更改

与 Copilot 协作处理拉取请求不是单向的。你可以像提及团队成员一样，在 PR 评论或代码内联评论中提及 Copilot。Copilot 会看到这些评论，并启动另一个会话来处理它们。由于结果具有非确定性，我们无法提供必须使用的固定提示。可以考虑要求 Copilot：

- 在每个代码文件顶部添加简短说明文件用途的注释标题。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用结构。

1. 添加评论请求修改生成的文档，并像提及其他用户一样提及 **@copilot**。可以使用上面的某个建议，也可以提出其他你希望 Copilot 在代码库文档中体现的要求。
2. 选择**查看会话**，观察 Copilot 完成工作。Copilot 会启动新会话来进行更新。
3. 选择**返回拉取请求**，即可回到 PR。

    ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，PR 中应该会出现新的提交。
5. 选择 **Files changed** 选项卡，审查更改。

你可以继续迭代，直到满意为止。确认结果符合预期后，可以将 PR 从草稿转换为准备审查状态，然后合并到 main 分支。

![将 PR 转换为准备审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在返回 Copilot 为解决游戏详情页显示相关游戏 issue 而创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡，审查 Copilot 生成的代码。
5. 完成审查并确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
6. 你应该会看到某些工作流正在等待批准的提示。
7. 如果有工作流等待批准，请选择**批准并运行工作流**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)
8. 你应该会看到工作流进入拉取请求的检查队列。如果一切顺利，针对单个 Astro 应用的项目检查会通过。完成检查可能需要几分钟。
9. **可选：**你还可以在 Codespace 中检出此分支，手动测试相关游戏功能。打开 Codespace 中的终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！与之前一样，你可以通过迭代方式要求 Copilot 云代理进行更新。例如，可以要求 Copilot 调整显示的相关游戏数量，或添加文件注释标题和 TSDoc 文档注释（请记住，这项任务是在更新自定义指令**之前**分配的！）。与之前一样，可以在 **Conversation** 选项卡中添加新评论，Copilot 会看到评论并启动新会话。

## 审查无障碍功能

最后，审查使用无障碍自定义代理实现的功能。此 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 在任务控制中心中要求添加的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求标题中会包含 **[WIP]** 标记。此时请等待 Copilot 完成工作，这可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查 Copilot 生成的代码。
5. 检查实现，尤其留意以下方面：
   - 用于切换模式的 UI 组件。
   - 用于持久保存用户偏好的本地存储。
   - 高对比度和浅色模式对应的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 用于管理模式切换的 JavaScript/TypeScript 代码。

6. 完成审查并确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
7. 你应该会看到某些工作流正在等待批准的提示。
8. 如果有工作流等待批准，请选择**批准并运行工作流**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)
9. 你应该会看到工作流进入拉取请求的检查队列。如果一切顺利，针对单个 Astro 应用的项目检查会通过。完成检查可能需要几分钟。
10. **可选：**你可以在 Codespace 中检出此分支，手动测试无障碍功能。在 Codespace 中打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换功能，确认它们正常工作，并且在重新加载页面后仍保留设置。

留意无障碍自定义代理如何引导 Copilot 按照无障碍最佳实践实现这些功能。如果发现无障碍方面的问题或改进机会，可以像之前审查的 PR 一样，在评论中提及 **@copilot** 并要求更新。

## 可选练习 — 继续委派任务

云代理最适合处理真实的待办工作，让你腾出时间处理其他任务。可以多练习几次：在存储库中创建其他 issue 并分配给 Copilot。以下是一些建议：

- 在游戏详情页中创建支持者兴趣表单。
- 为游戏列表页添加分页。
- 为数据访问帮助函数添加输入验证和错误处理。

## 总结

你已完成云代理练习环境。在这些课程中，你：

- **检查了此存储库中已有的自定义指令文件**，以便稍后观察这些文件对云代理输出的影响。
- **将 issue 分配给 Copilot 云代理**，并观察它设置环境、规划和异步执行任务。
- **创建并使用了无障碍自定义代理**，添加高对比度和浅色模式切换功能。
- **使用 Copilot 代理页面作为任务控制中心**，监控并在会话进行期间指导无障碍任务。
- **审查并迭代改进了云代理创建的拉取请求**，通过提及 `@copilot` 请求更改并批准工作流。

## 回顾和后续步骤

你已完成云代理练习环境。如果想继续探索，其他练习环境可以补充你刚才学到的内容：

- 🖥️ **[VS Code 练习环境](../../vscode/)** — 在 IDE 中探索 Copilot Chat 代理模式和 MCP 集成。
- 💻 **[CLI 练习环境](../../cli/)** — 在终端中交付两个经过审查的更改，使用 Plan 和 Autopilot 模式、代理技能、自定义 QA 代理、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云代理桥接。

在自己的存储库中，还可以尝试以下后续任务：

- 将重构或测试覆盖率 issue 分配给云代理。
- 为其他领域创建自定义代理。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 代理][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云代理设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云代理防火墙][agent-firewall]

---

| [← 上一课：管理代理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
