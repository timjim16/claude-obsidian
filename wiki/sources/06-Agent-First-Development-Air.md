---
tags: [agent, jetbrains, 工具体验]
created: 2026-04-10
updated: 2026-04-10
source_type: blog
source_path: raw/articles/06-Agent-First-Development-Air.md
---

# JetBrains Air Agent-First 开发体验

## 基本信息

- **来源**：JetBrains Blog - Air
- **原文**：[My Journey to Agent-First Development With Air](https://blog.jetbrains.com/air/2026/04/my-journey-to-agent-first-development-with-air/)
- **作者**：Valerii Tepliakov（Air 团队开发者）
- **日期**：2026-04-09

## 核心观点

1. **Agent-First 开发环境的本质不是 AI 强，而是让人类在自己熟悉的工作流中无感协作**——作者试用过多款工具（Cursor、终端 Agent、GitHub/Telegram bots）都未能实现零学习曲线，直到 Air
2. **AI 编程在生产环境落地的前提是信任**：作者之前"never"用 AI 写生产代码，直到工具让他能无缝切换代码探索和 Agent 结果
3. **Air 找回"单工具"状态**：Agent 完成任务期间，人类可以并行做其他所有事；最终不需要终端、不需要 IntelliJ，只需要一个工具
4. **Gemini CLI 任务验证**：140 条消息、几天 code review，但人类期间可以工作其他事，最终 Agent 产出的生产级代码

## 关键概念

- **Agent开发环境**：JetBrains Air 的核心价值定位——让人类在原有工作流中无感协作
- **工具信任曲线**：从抗拒到日常主力，信任门槛决定落地速度
- **单工具范式**：AI 时代之前"用一个工具做完所有事"的体验回归
- [[Claude Code]] — 文中对比的参照产品
- [[工业级AI-Agent]] — Agent 能力模型的 L1-L5 框架

## 原文精彩摘录

> It was just like it used to be before the advent of AI fragmented developers' workflows: I only needed a single tool once again, and in Air, I finally had it!

## 相关页面

- [[07-ACP-Deep-Agents-JetBrains]] — 另一个替代 Claude Code 的方案
- [[工业级AI-Agent]] — Agent 能力模型的 L1-L5 框架
