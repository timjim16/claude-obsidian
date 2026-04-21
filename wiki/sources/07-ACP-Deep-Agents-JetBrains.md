---
tags: [agent, jetbrains, acp, langchain]
created: 2026-04-10
updated: 2026-04-21
source_type: blog
source_path: raw/articles/07-ACP-Deep-Agents-JetBrains.md
---

# ACP + Deep Agents：LangChain 替代 Claude Code 的 JetBrains 方案

## 基本信息

- **来源**：JetBrains AI Blog
- **原文**：[Using ACP + Deep Agents to Demystify Modern Software Engineering](https://blog.jetbrains.com/ai/2026/04/using-acp-deep-agents-to-demystify-modern-software-engineering/)
- **作者**：Jacob Lee（LangChain Founding Software Engineer）
- **日期**：2026-04-08

## 核心观点

1. **Claude Code 的替代方案**：LangChain Deep Agents + ACP 协议在 JetBrains IDE 内运行，完全替代 Claude Code
2. **IDE 内 Agent 的价值**：`@mention` 文件/代码块、在上下文窗口中指向文件、快速手写小修改
3. **ACP 映射**：write_todos → agent plans；permission requests → agent interrupts；session persistence → checkpointers
4. **LangSmith 可观测性**：能看到所有 passed context、tool calls、harness 行为
5. **多模型切换**：Anthropic 宕机时无缝切换到 OpenAI GPT，发现不同模型的 quirks
6. **核心结论**：The harness layer is just software, and software is something any developer can shape to fit how they want to work

## 关键概念

- **ACP (Agent Client Protocol)** — Deep Agents 的通信协议
- **Deep Agents** — LangChain 的 Agent 框架
- **Harness Layer** — Agent 运行的底层 harness，本质是软件，任何开发者都可以塑造
- **IDE 内 Agent** — 在 IDE 内直接与代码库交互的 Agent
- [[Claude Code]] — 被替代的参照产品
- [[LangChain]] — LLM 应用开发框架

## 原文精彩摘录

> What started as a small late-night project worked on around taking care of his newborn daughter turned into a huge success. It proved that Claude Code isn't magic but a bundle of very clever tricks rolled into a neat package.

## 相关页面

- [[06-Agent-First-Development-Air]] — 另一个 JetBrains Agent 方案
- [[Claude Code]] — 被替代的产品
- [[工业级AI-Agent]] — Agent 能力模型
