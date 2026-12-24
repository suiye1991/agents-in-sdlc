---
title: "练习 1 - 自定义指令（云代理）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云代理 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 需要了解一些背景信息，就应确保它能够获取这些上下文。[指令文件][instruction-files]可以提供指导，让 Copilot 不仅了解你希望它做什么，也了解你希望它如何完成任务。

在本练习中，你将：

- 了解项目专用上下文、编码准则和文档标准如何通过存储库自定义指令和路径专用指令文件传递给 Copilot。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 练习环境不同，这里不会使用前后对比提示。Copilot 云代理会异步处理 GitHub issue，因此很难实时并排展示指令的影响。之后审查云代理创建的拉取请求时，你会看到指令文件发挥的作用。

## 指令文件

### 场景

和其他优秀的开发团队一样，Tailspin Toys 也制定了开发实践准则和要求，包括：

- 数据层必须始终有单元测试。
- UI 应采用深色模式并具有现代感。
- 应使用 TSDoc 文档注释记录代码。
- 每个文件开头都应添加一段注释，说明文件的用途。

借助指令文件，你可以确保 Copilot 获得正确的信息，从而按照上述实践完成任务。

### 自定义指令

自定义指令可以向 Copilot 提供上下文和偏好，帮助它更好地理解你的编码风格和需求。这是一种强大的方式，可用于引导 Copilot 提供更符合需求的建议和代码片段。你可以指定首选编码约定、库，甚至喜欢添加哪类注释。你可以为整个存储库创建指令，也可以为特定文件类型创建任务级上下文。

指令文件有两类：

- `.github/copilot-instructions.md`：一个存储库级指令文件，会随该存储库的**每个**请求发送给 Copilot。文件中应包含项目级信息，也就是与大多数发给 Copilot 的聊天或 CLI 请求相关的上下文，例如所用技术栈、项目概述、最佳实践和全局指引。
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

## 添加新的存储库标准

接下来是本课中唯一需要编辑的部分：添加项目级规则，要求在代码中通过 TSDoc 文档注释记录文档，并在文件级别添加注释标题。稍后在本练习中，你向云代理分配 issue 时，它会遵循这项规则。

编辑前，先创建分支（云代理会读取 issue 目标分支中的指令，不过你仍应将更改整洁地提交）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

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

## 提交、推送并合并指令更新

云代理会读取 issue 目标分支上的指令。下一练习中，将 issue 分配给 Copilot 后，它会从 `main` 创建分支，因此必须先将指令更改合并到 `main`，云代理才能使用这些指令。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。下一练习中，云代理处理分配的 issue 时就会读取这些指令。

> [!TIP]
> 如果你希望直接在 `main` 上完成本研讨会，可以跳过创建分支，直接提交到 `main`。这里保留创建分支的步骤，是为了模拟真实项目中的工作方式。

## 总结和后续步骤

你已经了解 Copilot 如何从本项目中的指令文件获取上下文，并在 `.github/copilot-instructions.md` 中添加了新的存储库级标准。在后续练习中，你会看到云代理创建的拉取请求如何遵循这项标准。

接下来，[将第一个 issue 分配给 Copilot 云代理][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建有效自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 指令文件集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
