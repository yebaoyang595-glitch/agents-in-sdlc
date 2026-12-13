---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "浏览存储库指令，添加文档标准，并将其应用到筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，就应确保 Copilot 能获取相应指导。[指令文件][instruction-files]不仅描述你希望编写什么代码，也说明代码应该如何组织。现在已经实现了筛选功能，接下来将查看 Copilot 使用的指令、添加一项文档标准，并将其应用到代码中。

本课将学习如何：

- 了解存储库指令和按路径限定的指令文件如何传递给智能体。
- 更新指令文件，确保遵循编码标准。
- 观察指令文件对代码的影响。

## 场景

Tailspin Toys 有一套开发实践指南和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值（如有可注入的 `db` 参数也应说明）。
- 可复用 Astro 组件应说明其 `Props` 接口；相关代码更改时，注释应保持最新。
- 应保留现有格式和 lint 指南。

通过指令文件，可以确保 Copilot 了解这些实践要求，并据此完成任务。

## 指令文件

自定义指令可向 Copilot 提供上下文和偏好，帮助它理解你的编码风格和要求。你可以通过自定义指令引导 Copilot 提供更符合需求的建议和代码片段，也可以指定首选编码规范、库以及注释风格。指令既可以应用于整个存储库，也可以针对特定类型的文件提供任务级上下文。

指令文件有两种：

- `.github/copilot-instructions.md` 是一个适用于存储库中**每个**请求的指令文件。它应包含与大多数请求相关的项目级信息。
- `.github/instructions/*.instructions.md` 文件可针对特定任务或文件类型提供指南。

> [!NOTE]
> 不同环境支持的其他指令格式可能有所不同。依赖特定格式前，请查看[自定义指令支持参考][custom-instructions-support]。

## 浏览本项目中的自定义指令文件

入门项目已包含一组指令文件。先查看已有内容，之后再修改，以便观察更改的效果。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，留意项目简介和编码指南。这些指令适用于此存储库中的每次 Copilot 交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意其中有针对 Astro、Drizzle 数据层、测试等内容的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它设置了用于匹配适用文件的 glob。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看它对其他指令文件和项目现有文件的引用。这种方式便于将大型指令集拆分成较小、可复用的文件，并提供可供 Copilot 参考的示例。

## 更新指令文件以符合团队标准

现有文件已经提供了很好的基础，但还缺少一项要求。现在更新核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，通常在第 35 行附近。
2. 在该部分末尾添加以下项目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 会在新对话开始时载入存储库指令。保存更新后，退出并恢复筛选功能对话，这样 Copilot 就能在保留功能上下文的同时使用新指导。

1. 如果筛选功能对话仍处于打开状态，输入 `/exit` 关闭。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的存储库根目录中，恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选功能对话，并确认当前检出了 `game-filters-cli` 分支。
3. 要求 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并查看已更改的 TypeScript 文件。留意新添加的 TSDoc 注释，并确认它们准确说明了代码。

## 总结和后续步骤

你已了解 Copilot CLI 如何读取指令文件，并应用新标准。本课中，你：

- 了解了存储库指令和按路径限定的指令文件如何传递给智能体。
- 更新了指令文件，确保遵循编码标准。
- 观察了指令文件对代码的影响。

接下来，定制并运行可复用的 `quality-checks` 技能，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot — 指令文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
