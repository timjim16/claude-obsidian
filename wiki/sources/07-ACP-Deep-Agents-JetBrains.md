---
tags: [agent, langchain, ACP, jetbrains, 可观测性]
created: 2026-04-10
updated: 2026-04-10
source_type: blog
source_path: raw/articles/07-ACP-Deep-Agents-JetBrains.md
---

# ACP + Deep Agents：从 Claude Code 分离出来的定制 Agent

## 基本信息

- **来源**：JetBrains AI Blog
- **原文**：[Using ACP + Deep Agents to Demystify Modern Software Engineering](https://blog.jetbrains.com/ai/2026/04/using-acp-deep-agents-to-demystify-modern-software-engineering/)
- **作者**：Jacob Lee（LangChain Founding Software Engineer）
- **日期**：2026-04-08

## 核心观点

1. **Claude Code 不是魔法，是工程实现**：harness 层就是软件，任何开发者都可以按需塑造
2. **LangChain Deep Agents + ACP 协议完整替代 Claude Code**：IDE 内运行，无缝切换模型（Anthropic/OpenAI），全程 LangSmith 可观测
3. **IDE 内 Agent 的核心价值**：`@mention` 文件/代码块、在上下文窗口指向文件、快速手写小修改——不是替代 IDE，是融合
4. **ACP 协议映射**：write_todos → agent plans；permission requests → agent interrupts；session persistence → checkpointers
5. **多模型切换的实际意义**：Anthropic 宕机时无缝切 OpenAI，并发现不同模型的 quirks，用于选择最优解法

## 关键概念

- **ACP 协议**：Agent Client Protocol，IDE 与 AI Agent 交互的开放协议（区别于 MCP）
- **Deep Agents**：LangChain 的 Agent 框架，支持 filesystem tools、shell、write_todos、sub-agents
- [[Harness Engineering]] — "模型是插件，harness 是基础设施"的设计哲学
- **可观测性**：LangSmith tracing 揭示 Agent 内部行为

## 原文精彩摘录

> It proved that Claude Code isn't magic but a bundle of very clever tricks rolled into a neat package. The harness layer is just software, and software is something any developer can shape to fit how they want to work.

## 相关页面

- [[06-Agent-First-Development-Air]] — JetBrains 自家 Agent 产品的开发体验
- [[2026-04-03-claude-code-deep-analysis]] — Claude Code 源码揭示的 harness 工程全貌
- [[工业级AI-Agent]] — L1 模型适配层的设计哲学
- [[Claude Code]] — ACP+Deep Agents 方案对比的参照
