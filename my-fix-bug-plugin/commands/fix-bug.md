---
description: "修复Bug的工作流命令，通过多Agent协作分析、实现、审查代码"
---

# /fix-bug

请严格遵循以下工作流修复bug：

1.  **需求分析**：调用 `@my-fix-bug-plugin:android-architect`，分析bug “[用户输入的bug描述]” 的根本原因，并给出修复方案。如无必要，可跳过详细架构设计。
2.  **代码实现**：调用 `@my-fix-bug-plugin:android-code-implementer`，严格按照 `@my-fix-bug-plugin:android-architect` 的方案进行代码修复。
3.  **代码审查**：修复完成后，询问用户是否执行 `@my-fix-bug-plugin:android-code-reviewer` 进行代码审查，确保代码质量和架构合规。
4.  **提交代码**：审查通过后，询问用户是否执行 `git commit` 和 `git push` 完成最终提交。
