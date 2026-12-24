---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几节练习中，你让 Copilot 云代理分别处理了三个任务，以改善用户体验并添加功能。云代理可以异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云代理的任务，包括 GitHub.com 上的[代理页面][agents-page]。在这个任务控制中心中，你可以查看所有已创建开放拉取请求（PR）的代理任务，探索它执行的操作，甚至可以在会话进行期间指导它。

在本课中，你将：

- 探索代理页面，监控云代理任务。
- 在会话进行期间指导代理，要求添加其他功能。

## 场景

将高对比度模式任务分配给代理后，团队意识到现在也是添加浅色模式的好时机。既然已经在更新网站样式并添加切换功能，不妨同时实现浅色模式。你将指导代理，确保它除了高对比度模式之外，也添加浅色模式。

## 查看 Copilot 云代理任务

先查看当前分配给 Copilot 云代理的所有任务状态。

1. 打开 [Copilot 代理页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。你应该会看到自己分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，包括：
    - 从存储库检出代码。
    - 创建 Copilot 的工作环境。
    - 设置 MCP 服务器。
    - 执行完成指定任务的各个步骤。

> [!NOTE]
> 显示的具体步骤会因 Copilot 的工作状态和采用的方法而异。

4. 还可以查看右侧显示的拉取请求（PR）窗格，其中会列出 PR 和已更改文件，便于进一步监控。

## 指导云代理

了解当前活动任务后，要求 Copilot 在处理高对比度模式时也添加浅色模式。

1. 选择与添加高对比度模式有关的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成设置并开始工作。出现类似下方的消息时，就表示已开始工作。
3. 在**Copilot 工作期间指导活动会话**对话框中添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![代理页面上的云代理任务截图，其中突出显示了 Copilot 工作期间指导活动会话的对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 完成工作

和之前一样，Copilot 会继续处理更新后的任务！收到消息时，它可能正在执行某一步骤；该步骤完成后，它会将新请求纳入工作流程。

这和之前一样需要几分钟。你可以利用这段时间暂停一下，回顾到目前为止学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 代理页面，这是监控和指导 GitHub Copilot 云代理任务的中心位置。你可以通过任务控制中心跟踪所有进行中和已完成的任务、查看代理正在执行的工作，甚至可以重定向正在进行的任务以调整范围或补充指引。

你了解了以下概念：

- 使用任务控制中心和代理页面监控云代理任务。
- 重定向正在进行的会话，要求添加其他功能。

Copilot 正在完成无障碍功能。接下来，[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 代理页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
