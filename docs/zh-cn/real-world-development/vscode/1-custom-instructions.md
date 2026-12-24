---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：代理模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 需要了解一些背景信息，就应确保它能够获取这些上下文。你可以通过多种方式向 Copilot 提供特定上下文，其中重要的一种方式是使用[指令文件][instruction-files]来指导代码生成。

在本练习中，你将：

- 了解项目专用上下文、编码准则和文档标准如何通过存储库自定义指令和路径专用指令文件传递给 Copilot。
- 使用现有指令生成筛选功能的第一个数据切片（发行商帮助函数）。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 再次运行相同提示，观察生成代码如何遵循新标准。
- 将指令更新和筛选功能切片提交到 `main`，以便 Copilot 在下一练习中使用更新后的指引。

> [!CAUTION]
> 生成的代码可能不会完全遵循你设置的某些标准。Copilot 的输出具有非确定性。本练习旨在观察更新指令后行为变化的**趋势**，而不是让输出与某个示例逐字一致。

## 指令文件

### 场景

和其他优秀的开发团队一样，Tailspin Toys 也制定了开发实践准则和要求，包括：

- 数据层必须始终有单元测试。
- UI 应采用深色模式并具有现代感。
- 应使用 TSDoc 文档注释记录代码。
- 每个文件开头都应添加一段注释，说明文件的用途。

借助指令文件，你可以确保 Copilot 获得正确的信息，从而按照上述实践完成任务。

### 自定义指令

自定义指令可以向 Copilot 提供上下文和偏好，帮助它更好地理解你的编码风格和需求。你可以指定首选编码约定、库，甚至喜欢添加哪类注释。你可以为整个存储库创建指令，也可以为特定文件类型创建任务级上下文。

指令文件有两类：

- `.github/copilot-instructions.md`：一个存储库级指令文件，会随该存储库的**每个**请求发送给 Copilot。文件中应包含与大多数 Copilot 聊天或 CLI 请求相关的项目级信息，例如所用技术栈、项目概述、最佳实践和全局指引。
- `.github/instructions/*.instructions.md`：可以为特定任务或文件类型创建这些文件，为特定语言（如 TypeScript 或 Astro）或特定任务（如创建 UI 组件或一组新单元测试）提供指引。

> [!NOTE]
> 在 IDE 中工作时，指令文件只用于 Copilot Chat 生成代码，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云代理在生成代码时都会使用存储库级指令和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> 此外，Copilot [还支持其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

全面讨论如何创建指令文件超出了本研讨会的范围。不过，示例项目中的文件展示了具有代表性的方法。概括来说：

- 将 `copilot-instructions.md` 中的内容限定为项目级指引，例如项目构建内容、项目结构和全局编码标准。
- 使用 `*.instructions.md` 文件为文件类型（单元测试、Astro 组件、数据层）或特定任务提供指令。
- 使用自然语言。指引应清晰明了，并提供代码应如何编写（以及不应如何编写）的示例。

指令文件没有唯一的编写方式，正如使用 AI 也没有唯一的方式。通过尝试，你会找到适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应有完善的指令文件集合。查看本项目中的文件时，你可能会注意到其中包含 UI 更新和 [Astro][astro-instructions] 等多种任务的指令。
>
> Copilot 也可以帮助生成指令文件。不同产品界面提供的方式有所不同，例如 VS Code 中的**配置聊天 → 生成代理指令**，或 Copilot CLI 中的 `/init`。当前练习环境的课程会在相关位置介绍这些方式。
>
> 需要模板或起点？可以浏览 [awesome-copilot][awesome-copilot]，其中包含大量指令文件、自定义代理和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看此项目中的自定义指令文件

花些时间阅读存储库中已有的指令文件：其中有一个核心 `copilot-instructions.md` 文件，另外还有针对不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网页界面中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，留意其中的项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。查看 **Code standards** 中的 **GitHub Actions Workflows** 子部分。这些内容适用于你与 Copilot 的任何交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的文件。你会看到针对 Astro 文件、Drizzle 数据层、测试等内容的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它会设置一个相对于存储库根目录的 glob 模式，决定这些指令适用于哪些文件。此处，任何 TypeScript 测试文件（例如匹配 `**/*.test.ts` 的文件）都符合条件。
5. 留意其中针对本项目单元测试创建方式的具体说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到文件末尾。留意其中指向其他指令文件（如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将较大的指令集拆分为更小、可复用的文件，并指向可供 Copilot 遵循的示例。（这些路径相对于指令文件，而非存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求代码中包含文档注释。接下来的步骤会添加 TSDoc 文档注释和文件注释标题的规则。

## 为更改创建分支

遵循最佳实践，为更改创建分支。

1. 返回上一练习中使用的 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前，先使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板并选择**新聊天**，开始全新对话。不同练习的模式和模型选择可能不同，相关步骤会在需要时说明。

要观察自定义指令的影响，先在现有指令文件下发送提示。稍后更新指令后，再发送相同提示进行比较。

1. 关闭之前练习中打开的编辑器选项卡，让 Copilot 只获取需要的上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道帮助函数应该放在哪里。
3. 在 Chat 视图的代理下拉列表中选择 **Agent**，以便 Copilot 能够应用文件更改。

   ![Chat 视图中的代理选择器截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时修改帮助函数文件和测试文件。
6. 留意建议的帮助函数是一个类型化函数，它将 `db` 客户端作为第一个参数，并返回类型化的发行商数组。这来自 `.github/instructions/drizzle.instructions.md` 中适用于 `src/lib/*.ts` 的数据层约定。
7. 留意建议的代码**没有** TSDoc 文档注释和文件级注释标题。

> [!CAUTION]
> Copilot 的输出具有概率性，即使没有明确要求，它也可能会添加文档注释。如果发生这种情况也没关系；本练习的重点仍是观察更新指令后行为的一致性变化。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在将存储库编码标准记录到文件中，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，该部分大约位于第 27 行。留意其中记录的项目编码标准，但目前尚无代码文档规则，这就是生成的帮助函数没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 内容，要求 Copilot 添加文件注释标题和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如上一课所述，可以在存储库级文件（`.github/copilot-instructions.md`）中提供全局指引，也可以使用 `*.instructions.md` 文件为特定语言、文件类型或任务提供指令。存储库级文件适合放置刚添加的 TSDoc 注释等项目级标准。

## 再次运行提示并观察变化

1. 返回 Copilot Chat 并选择**新聊天**，清除对话内容。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 聚焦于正确的文件。
3. 发送与之前**相同的提示**：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 留意现在建议的文件开头会出现类似以下注释块：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 留意建议的函数现在包含类似以下 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你刚才指导 Copilot 遵循新的项目标准，并将其应用到真实代码中。下一练习会以这些代码为基础。

## 提交指令并推送分支

指令文件和存储库中的其他文件一样，需要使用相同的版本控制流程进行管理。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
2. 在终端中运行以下命令，确认指令更新和帮助函数更改均已存在：

   ```bash
   git status
   ```

3. 暂存并提交指令更新，以及 Copilot 为帮助函数基础所更改的每个文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示还有其他支持文件更新（例如测试），也请将这些文件添加到暂存区。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送完成后，创建拉取请求，并将其关联到待办列表中的文档标准 issue。你可以手动完成，也可以使用已经连接到项目的 GitHub 工具让 Copilot 代劳。现在提示 Copilot 查找 issue、创建用于关闭该 issue 的 PR，然后合并它。

> [!NOTE]
> 这是第一次让 Copilot 代表你在 GitHub 上执行操作。项目模板已将 GitHub 工具连接到工作区，因此无需额外设置。Copilot 首次使用工具时，VS Code 可能会提示你登录 GitHub。按照提示完成授权。后续练习会介绍这种连接的工作方式，即 Model Context Protocol。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确认在代理选择器中选择了 **Agent**。
3. 让 Copilot 查找与更新指令文件相关的 issue，并根据当前分支创建 PR，同时说明指令更新和新建的发行商帮助函数基础：

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会开始查找 issue 并创建 PR。
5. 当 Copilot 提示**允许**它代表你执行 GitHub 操作时，审查命令并酌情选择**允许**。
6. 创建 PR 后，使用以下提示让 Copilot 合并 PR 并将分支切回 `main`：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 当 Copilot 提示**允许**它代表你执行 GitHub 操作和 shell 命令时，审查命令并酌情选择**允许**。

你已使用 GitHub Copilot 创建并合并拉取请求！

## 总结和后续步骤

你已经了解 Copilot 如何从本项目中的指令文件获取上下文，并使用 VS Code 中的 Copilot Chat 完成以下工作：

- 发送代码生成提示，观察 Copilot 在**现有**指令下生成的内容。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 再次运行相同提示，观察建议代码如何遵循新标准。
- 将指令更新和帮助函数基础提交到 `main`，供下一练习使用。

接下来，在[代理模式][next-lesson]中应用这些指令，让 Copilot 跨代码库添加新功能。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建有效自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义指令][personal-instructions]
- [Awesome Copilot — 指令文件集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
