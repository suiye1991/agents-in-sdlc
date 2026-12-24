---
title: "练习 2 - 使用 Copilot 代理模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是对应用的简单更新，通常也需要修改多个文件，并执行测试等操作。作为开发人员，你的工作流程通常包括：找到所有相关文件、进行修改、运行测试、调试、发现遗漏文件、再次更新……事情往往会不断重复。

这时可以使用 Copilot 代理模式。

Copilot 代理模式旨在让 Copilot 在 IDE 中更加自主地工作。它的行为类似开发人员：先探索现有项目结构，再执行必要更新、运行测试等任务，并自动修复发现的问题。接下来了解如何使用代理模式为网站添加新功能。

> [!NOTE]
> 尽管名称相似，代理模式和云代理服务于两种不同体验。代理模式在 IDE 中执行任务，可快速反馈并与你交互。云代理则像团队成员一样异步工作，通过 issue 和拉取请求与你协作。

在本练习中，你将了解：

- Copilot 代理模式如何探索项目、识别相关文件并协调修改。
- GitHub Copilot 代理模式如何跨 UI 和数据层实现新功能。
- 合并到代码库前，如何审查 Copilot 代理模式生成的更改和测试。

## 场景

随着游戏列表不断增长，你希望用户能够按类别和发行商筛选。上一练习中已创建发行商帮助函数，现在将使用 Copilot 代理模式完成其余数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

开始更改前，先探索 Tailspin Toys 网站，了解其当前功能。

该网站是一个带有开发者主题的棋盘游戏众筹平台，用户可以浏览游戏列表并查看游戏详情。这是一个单体 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库，不存在独立后端 API 或客户端 UI 框架。可复用的数据访问帮助函数位于 `src/lib/`，交互功能则通过使用标准 DOM API 的少量作用域 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单个 Astro 开发服务器。在 GitHub Codespace 中按以下步骤运行：

1. 返回 Codespace。上一练习结束后，你应该已切回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux），在 Codespace 中打开新终端。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，会显示类似以下内容的横幅，其中包含 URL：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现提示框，询问是否打开 `http://localhost:4321` 的浏览器窗口，请选择 **x** 将其关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后在终端中选择 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 Codespace 中选择终端里的 localhost URL 链接时，系统会自动将其重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是通往 Codespace 的专用隧道，网站服务器现在就在其中运行！

### 探索网站

网站运行后，可以探索其功能。主要功能包括：

- **主页**：显示棋盘游戏列表，包括标题、图片和描述。
- **游戏详情页**：选择游戏后会打开详情页，其中包含标题、描述、发行商和类别等信息。

## 与 Copilot 一起探索待办列表

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择**新聊天**，开始全新对话。不同练习的模式和模型选择可能不同，相关步骤会在需要时说明。

网站初始实现已经可以运行，但我们希望添加新功能。先查看待办列表。根据模板设置项目时，系统已自动创建一组 issue；让 GitHub Copilot 显示这些 issue。

1. 在 Chat 视图的代理下拉列表中选择 **Agent**。**Agent** 代理可以自主规划并跨文件实现更改、运行终端命令和调用工具。

   ![Chat 视图中的代理选择器截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并未推荐特定模型。编写本研讨会时使用的是 Claude Sonnet 4.5，因此教程中包含了该模型，希望获得较一致的代码建议和较好的体验。但由于 LLM 具有概率性，你收到的建议可能与教程示例不同。这完全正常，也在预期之中。

> [!NOTE]
> 由于 LLM 具有概率性，Copilot 可能会使用不同的 MCP 命令，但仍应能够完成任务。

3. 向 Copilot 发送以下提示，询问 issue 待办列表：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择**继续**，运行列出所有 issue 的命令。
5. 查看生成的 issue 列表。

留意 Copilot 还会根据它认为对用户最有用的程度为这些项目排序。

## 审查指令文件

让代理开始生成代码前，先审查将用于向 Copilot 提供工作上下文的指令文件。你将使用包含网站功能扩展指引的[用户界面 (UI)][ui-instructions]文件。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 留意其中关于如何添加功能的整体指引，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 指向多种文件类型专用指令的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指令文件可以引用其他指令文件和项目中的文件。路径相对于指令文件所在位置。这样可以复用指令、将复杂内容拆分为更易管理的部分，并提供示例和模板。

## 实现筛选功能

至少需要对应用进行三项不同的更新才能完成筛选功能：

- 在数据层（`src/lib/`）添加或改进其余筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页，添加筛选 UI。

此外，合并到代码库前必须运行并通过测试。Copilot 代理模式可以代你完成这些任务！现在开始添加功能。

1. 可以继续当前 Copilot 对话，也可以选择**新聊天**开始新对话。
2. 选择**添加上下文**、**指令**，然后选择 `ui` 指令文件。

   ![选择 UI 指令文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图代理下拉列表中仍然选择了 **Agent**。

   ![Chat 视图中的代理选择器截图](../../../_images/shared-chat-mode-selector.png)

4. 确认模型仍为 **Claude Sonnet 4.5**。
5. 使用以下提示，让 Copilot 根据待办列表中的相关 issue 实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何先探索项目并查找与目标功能相关的文件。你应该会看到它找到数据层帮助函数、UI 和测试，然后开始修改文件并运行测试。

   ![Copilot 探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个任务，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂程度，这可能需要几分钟。在此过程中，代码编辑器中可能会出现**保留**和**撤销**按钮。Copilot 完成后，所有更改都会显示**保留**或**撤销**选项，因此无需在工作进行期间选择它们。

7. Copilot 提示时，选择**继续**运行测试。

   ![Copilot Chat 窗格中要求用户确认是否运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，也可能看到一些测试失败，这都没问题！Copilot 会在代码生成和测试之间反复迭代，直到任务完成且未发现错误。

   ![Copilot 代理模式完整 Chat 会话截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码是否存在潜在问题。

> [!CAUTION]
> 请记住，始终都应审查 Copilot 或任何 AI 工具生成的代码。

10. 返回正在运行的网站，在浏览器中探索新功能！
11. 确认一切正常并审查代码后，在 Copilot Chat 窗口中选择**保留**。

## 总结和后续步骤

恭喜！在本练习中，你了解了如何使用 GitHub Copilot 代理模式为 Tailspin Toys 网站添加新功能。你学会了：

- GitHub Copilot 代理模式如何跨 UI 和数据层实现新功能。
- Copilot 代理模式如何探索项目、识别相关文件并协调修改。
- 合并到代码库前，如何审查 Copilot 代理模式生成的更改和测试。

接下来，[使用 Playwright MCP 服务器测试功能][next-lesson]，并为该功能创建拉取请求。

### 加分探索练习 — 实现分页

游戏列表不断增长后，就需要添加分页。使用本练习中学到的技能，让 Copilot 更新网站以实现分页。编写提示时可以考虑：

- 遵循现有最佳实践，包括使用现有指令文件。
- 考虑要如何实现分页：是否允许用户选择每页大小，还是使用固定值。
- 编写提示时提供必要指引，让 Copilot 按照你的期望实现功能。
- 你可能需要与 GitHub Copilot 多轮迭代、请求更改并提供上下文。这是使用 Copilot 的正常方式！

## 资源

- [Copilot 的 ask、edit 和 agent 模式：功能及使用时机][choose-mode]
- [VS Code 中的代理模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
