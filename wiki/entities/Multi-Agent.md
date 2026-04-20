---
tags: [AI架构, 多Agent, 协作系统]
created: 2026-04-09
updated: 2026-04-09
sources:
  - "[[sources/2026-04-07-rss-2026-04-07]]"
  - "[[sources/2026-04-03-industrial-agent-deep-dive]]"
  - "[[sources/2026-03-31-rss-2026-03-31]]"
---

# Multi-Agent

> 多Agent协作系统，确定性逻辑用代码调度，语义判断用 prompt 控制

## 简介

Multi-Agent 是一种多个 AI Agent 协同工作的系统架构。Claude Code 内置了两种多 Agent 模式：Coordinator Mode（协调者模式）和 Agent Swarms（Agent蜂群），代表当前工业级 Multi-Agent 系统的最高水平。

## 关键信息

- **类型**：技术架构
- **领域**：AI Agent系统
- **相关概念**：[[Claude Code]]、[[Harness Engineering]]、[[上下文压缩]]、[[权限系统]]

## 详细内容

**Claude Code 的两种模式**：

1. **Coordinator Mode**：
   - 协调者只能用 AgentTool、TaskStopTool、SendMessageTool
   - 不能直接操作文件
   - 调度规则是系统提示词
   - 权限冒泡：子 agent → 父 agent（bubble 模式）

2. **Agent Swarms**：
   - TeamCreateTool / TeamDeleteTool / SendMessageTool 管理团队
   - 内建在工具系统里，不依赖外部编排框架

**核心设计原则**：
- 确定性逻辑（权限、工具限制、任务路由）用代码
- 语义判断（质量评估、任务分解、工作审查）用 LLM prompt
- 两者边界清晰：权限问"能不能"，调度问"做得好不好"

## 不同素材中的观点

- [[sources/2026-04-07-rss-2026-04-07]]：Multi-Agent 系统最新进展，包括自组织 LLM Agent 的新兴范式
- [[sources/2026-04-03-industrial-agent-deep-dive]]：Claude Code 的多 Agent 架构是工业级 L4 的核心体现
- [[sources/2026-03-31-rss-2026-03-31]]：GUI Agent 让 AI 操控电脑界面，是 Multi-Agent 的具体应用场景

## 相关页面

- [[Claude Code]] — Multi-Agent 的典型实现
- [[Harness Engineering]] — Multi-Agent 的架构哲学支撑
- [[上下文压缩]] — Multi-Agent 系统的上下文管理挑战
- [[权限系统]] — Multi-Agent 系统的安全保障机制
- [[具身智能与机器人]] — Multi-Agent 的物理世界应用
- [[sources/2026-04-07-rss-2026-04-07]] — Multi-Agent 最新进展
- [[sources/2026-04-03-industrial-agent-deep-dive]] — Claude Code 多 Agent 架构深度分析
- [[sources/2026-03-31-rss-2026-03-31]] — GUI Agent 与 Multi-Agent 应用
- [[sources/09-LongCat-Flash-Prover]] — LongCat-Flash-Prover 的多专家协作架构对比
