---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前面几项练习中，你让 Copilot 云智能体处理了三项独立任务，用于改进用户体验并添加功能。云智能体可以异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，你可以查看所有创建了未关闭拉取请求（PR）的智能体任务，查看它们执行的操作，甚至可以引导正在运行的会话。

本课将学习如何：

- 浏览智能体页面，监控云智能体任务。
- 引导正在进行的会话，让智能体添加新功能。

## 场景

将实现高对比度模式的任务分配给智能体后，团队意识到也应该添加浅色模式。由于智能体已经在更新网站样式并添加切换功能，顺便实现浅色模式很合理。现在需要引导智能体的工作，让它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

现在查看分配给 Copilot 云智能体的所有任务的状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到已分配给 Copilot 的任务，包括：
    - 为代码库补充文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 当前的工作状态和采用的方法而有所不同。

4. 同时留意右侧显示的拉取请求面板。在此可以查看 PR 和已更改文件，进一步监控任务。

## 引导云智能体

现在已了解当前正在执行的任务。接下来，在智能体处理高对比度模式的同时，要求它添加浅色模式切换开关。

1. 选择与添加高对比度模式相关的会话。具体标题会因 Copilot 选择的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 监视会话几分钟，直到会话显示已完成设置并开始工作。看到类似下方的消息时，就表示已开始处理。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务截图，其中突出显示了 Steer active session while copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务！完成发送消息时正在进行的具体步骤后，它就会把新要求纳入工作流程。

与之前一样，这需要几分钟。你可以趁此暂停片刻，回顾迄今为止学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。你可以通过这个任务控制中心跟踪所有正在进行和已完成的任务、审查智能体执行的工作，甚至可以在会话进行中调整任务方向、改变范围或提供更多指导。

你探索了以下内容：

- 使用任务控制中心和智能体页面监控云智能体任务。
- 调整正在进行的会话，让智能体添加更多功能。

Copilot 正在完成功能更新。接下来，我们将[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
