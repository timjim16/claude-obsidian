---
type: rss
source: JetBrains Blog
title: Using ACP + Deep Agents to Demystify Modern Software Engineering
date: 2026-04-08
url: https://blog.jetbrains.com/ai/2026/04/using-acp-deep-agents-to-demystify-modern-software-engineering/
author: Jacob Lee (LangChain)
tags: #ai, #agent, #acp, #langchain, #deep-agents, #jetbrains
---

# Using ACP + Deep Agents to Demystify Modern Software Engineering

**Author:** Jacob Lee (Guest Post, LangChain Founding Software Engineer)
**Introduction:** Aleksandra Aganezova
**Published:** April 2026
**Source:** JetBrains AI Blog

## 摘要

LangChain 工程师 Jacob Lee 用 ACP (Agent Client Protocol) + Deep Agents 框架构建了自己的定制 Coding Agent，最终完全替代了 Claude Code。核心发现：Claude Code 不是魔法，只是一堆非常聪明的技巧打包成了简洁的产品；harness 层就是软件，任何开发者都可以按自己需要塑造它。

## 关键观点

- **Claude Code 的替代方案**：LangChain Deep Agents + ACP 协议在 JetBrains IDE 内运行，完全替代 Claude Code
- **IDE 内 Agent 的价值**：`@mention` 文件/代码块、在上下文窗口中指向文件、快速手写小修改
- **ACP 映射**：write_todos → agent plans；permission requests → agent interrupts；session persistence → checkpointers
- **LangSmith 可观测性**：能看到所有 passed context、tool calls、harness 行为
- **多模型切换**：Anthropic 宕机时无缝切换到 OpenAI GPT，发现不同模型的 quirks
- **核心结论**：The harness layer is just software, and software is something any developer can shape to fit how they want to work

## 原文摘要

I've come to accept that I will delegate an ever-increasing amount of my work as a software engineer to LLMs. I was an early Claude Code superfan, and though my ego still tells me I can write better code situationally than Anthropic's proto-geniuses in a data center, these days I'm mostly making point edits and suggestions rather than writing modules by hand.

The shift made Jacob more productive, but he became uncomfortable with blindly turning over such a big part of his job to an opaque third party. While training his own model was out of the question, the agent harness and UX on top of it is just software—and software IS something he understands.

During paternity leave, Jacob built an adapter between LangChain's Deep Agents framework and Agent Client Protocol (ACP). The goal was to build a bespoke coding agent that fit his workflows, but the results exceeded expectations. Over the past few months, it has completely replaced Claude Code as his daily driver.

**Deep Agents 提供的关键能力**：
- Filesystem tools: read/write/edit_file, ls, grep
- Shell access with human-in-the-loop
- write_todos tool: planning step + 进度追踪
- Spawning isolated sub-agents

**What started as a small late-night project worked on around taking care of his newborn daughter turned into a huge success.** It proved that Claude Code isn't magic but a bundle of very clever tricks rolled into a neat package.
