---
title: "第 4 课 - 使用自定义指令指导 Copilot"
description: "了解存储库指令，添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，就应让 Copilot 能够获取相关指导。[指令文件][instruction-files]不仅描述你希望编写什么代码，还会说明代码应如何组织。现在你已经构建了筛选功能，接下来将了解 Copilot 使用的指令、添加文档标准，并将其应用到代码中。

在本课中，你将：

- 了解存储库指令和路径专用指令文件如何传递给代理。
- 更新指令文件，确保遵循编码标准。
- 查看指令文件对代码的影响。

## 场景

和其他优秀的开发团队一样，Tailspin Toys 也制定了开发实践准则和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明其用途、参数和返回值；如果有可注入的 `db` 参数，也应记录。
- 可复用的 Astro 组件应说明其 `Props` 约定；相关代码更改时，注释也应保持更新。
- 应保留现有格式和 lint 指引。

借助指令文件，你可以确保 Copilot 获得正确的信息，从而按照上述实践完成任务。

## 指令文件

自定义指令可以向 Copilot 提供上下文和偏好，帮助它更好地理解你的编码风格和需求。你可以指定首选编码约定、库，甚至喜欢添加哪类注释。你可以为整个存储库创建指令，也可以为特定文件类型创建任务级上下文。

指令文件有两类：

- `.github/copilot-instructions.md`：一个存储库级指令文件，会随该存储库的**每个**请求发送给 Copilot。文件中应包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指引的文件。

> [!NOTE]
> 其他指令格式及其支持情况因环境而异。依赖某种格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 查看此项目中的自定义指令文件

项目模板中已包含一组指令文件。先了解现有内容，再进行更改，以便查看其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而非终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，留意其中对项目的简要介绍和编码指引。这些指令适用于你在此存储库中与 Copilot 的每次交互。
4. 打开 `.github/instructions` 文件夹并查看其中的文件。你会看到针对 Astro 文件、Drizzle 数据层、测试等内容的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它会设置一个 glob 模式，决定这些指令适用于哪些文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，留意它指向其他指令文件和现有项目文件的链接。这样可以将较大的指令集拆分为更小、可复用的文件，并指向可供 Copilot 遵循的示例。

## 更新指令文件以符合团队准则

现有文件已经打下了良好基础，但仍有遗漏。现在修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 代码带有 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，该部分大约位于第 35 行。
2. 将以下内容添加为最后一条项目符号：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指引

Copilot CLI 会在对话开始时加载存储库指令。保存指令后，退出并恢复筛选对话，以便 Copilot 在保留功能上下文的同时加载新指引。

1. 如果筛选对话仍处于打开状态，输入 `/exit` 将其关闭。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支上恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 让 Copilot 应用更新后的指引：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`，查看已更改的 TypeScript 文件。留意新生成的 TSDoc 注释，并确认其准确说明了代码。

## 总结和后续步骤

你已经了解 Copilot CLI 如何选择指令，并应用了新的功能标准。具体来说，你：

- 了解存储库指令和路径专用指令文件如何传递给代理。
- 更新指令文件，确保遵循编码标准。
- 查看指令文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建有效自定义指令的最佳做法][instructions-best-practices]
- [Awesome Copilot — 指令文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
