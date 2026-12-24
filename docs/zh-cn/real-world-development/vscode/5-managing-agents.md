---
title: "练习 5 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义代理][previous-lesson] |
|:--|

使用 GitHub Copilot 代理模式时，它会自主工作，包括探索代码库、提出更改、编辑文件和运行命令。由于这些工作会实时在你的计算机上进行，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。你可以直接在聊天中审查每项差异、接受或拒绝单项更改，还可以通过后续提示指导对话，完善或扩展工作，而无需离开编辑器。

在本练习中，你将：

- 实时监控无障碍代理的工作。
- 审查并接受建议的文件编辑。
- 在会话进行期间指导代理，在高对比度模式旁添加浅色模式切换功能。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义代理正在实现高对比度模式。工作进行期间，设计团队提出了额外需求：还希望为觉得默认主题太暗的用户提供浅色模式切换功能。你无需从头开始新对话，而是可以指导现有会话扩展工作范围。

## 监控 Copilot 的进度

Copilot Chat 视图会显示代理执行的每个步骤，包括探索的文件、运行的命令和建议的编辑。每项文件编辑都会在聊天中以内联方式显示，并附带差异及**保留**/**撤销**控件。

1. 返回练习 4 中的 Copilot Chat 视图。
2. 代理工作时，滚动聊天记录查看每次工具调用。你会看到文件读取、文件编辑以及它请求运行的终端命令。
3. 代理建议编辑文件时，差异会以内联方式显示：
    - 选择**保留**，接受更改。
    - 选择**撤销**，还原更改并让代理再次尝试。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看代理在此会话中修改的全部文件。

> [!NOTE]
> 如果工具调用需要权限（例如运行终端命令），代理会暂停并显示**允许**提示。只批准你认可的命令。

5. 等待代理完成高对比度模式的实现。你应该会看到一条总结其更改内容的最终消息。

## 指导代理添加浅色模式

高对比度模式就绪后，可以继续在同一对话中添加浅色模式切换功能。由于延续的是同一聊天会话，代理会保留之前工作的上下文，包括修改过的组件、使用的样式方案和设置的本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 代理会从现有工作继续，探索已完成的更改并提出浅色模式的补充方案。
3. 像审查高对比度模式一样，逐项审查新编辑。对每个差异选择**保留**或**撤销**。
4. 如果代理的实现方向不符合你的预期，例如试图以你不喜欢的方式重构切换 UI，可以选择聊天输入框旁边的**停止**按钮，然后发送澄清后的后续消息。

> [!TIP]
> 在进行中的会话中提供指导，比从头开始更快。可以使用后续提示提出调整要求（“简化 CSS，使用 CSS 变量，不要重复选择器”）、纠正方向（“不要添加第三个切换控件，将浅色模式集成到现有设置面板中”），或扩展范围（“还要为两个切换控件添加键盘快捷键”）。

## 审查工作文件集

提交工作前，快速审查代理修改的所有文件。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 查看所有已更改文件的列表。你应该会看到 Astro 组件、样式和相关测试的更新。
3. 打开几个已更改文件并检查差异。确认自定义代理中的无障碍模式已经应用，例如 ARIA 属性、键盘导航、语义 HTML，以及通过本地存储持久保存设置。
4. 确认满意后，在 Source Control 面板中暂存并提交更改。下一课会发布这些更改。

## 总结和后续步骤

你使用 Copilot Chat 代理模式监控并指导了正在进行的会话，逐项审查文件编辑、接受或拒绝更改，并通过后续提示扩展工作，同时保留上下文。

在本课中，你了解了：

- 实时监控代理工作。
- 接受或拒绝单项文件编辑。
- 在会话进行期间通过后续提示指导代理。

在[下一课][next-lesson]中，你会将无障碍工作发布为拉取请求，并审查本实验期间本地自定义代理生成的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
