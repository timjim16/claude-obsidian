---
tags: [AI协议, 工具互操作, Anthropic]
created: 2026-04-09
updated: 2026-04-09
sources:
  - "[[sources/2026-04-03-hermes-agent-research]]"
  - "[[sources/2026-03-26-agnet-skill-harbor]]"
  - "[[sources/2026-04-03-industrial-agent-deep-dive]]"
---

# MCP (Model Context Protocol)

> Anthropic 提出的 AI 工具互操作协议，Agent 的"USB接口"，标准化工具发现、调用、认证和资源读取

## 简介

MCP（Model Context Protocol）由 Anthropic 提出，旨在解决 AI Agent 与外部工具之间的互操作问题。它不是简单的 HTTP API 连接，而是定义了统一的协议层，让 Agent 能以标准化方式发现和使用工具。

## 关键信息

- **类型**：协议/标准
- **领域**：AI工具互操作
- **相关概念**：[[Claude Code]]、[[Hermes Agent]]、[[MCP]]

## 详细内容

**核心价值**：
- 统一工具发现和调用协议
- 支持工具认证和资源读取
- 每个 MCP server 只暴露自己的工具 schema，避免上下文膨胀
- Pinterest 月 66,000 次调用，省 7,000 小时

**Claude Code 的实践**：
- MCP 工具通过 client 层动态创建
- `assembleToolPool()` 合并内置 + MCP 工具
- 支持 MCP 资源读取（ListMcpResourcesTool / ReadMcpResourceTool）
- MCP skill builders 允许 MCP server 定义可安装的 skill

**瓶颈**：上下文膨胀——每个 MCP server 的工具 schema 都会占用 token

## 不同素材中的观点

- [[sources/2026-04-03-hermes-agent-research]]：Hermes Agent 通过 MCP 协议实现多平台集成和工具调用
- [[sources/2026-03-26-agnet-skill-harbor]]：Agent Skill Harbor 使用 MCP 作为团队技能共享的协议基础
- [[sources/2026-04-03-industrial-agent-deep-dive]]：MCP 是 Agent 扩展体系的标准化协议，是 Agent 的"USB接口"

## 相关页面

- [[Claude Code]] — 已在生产环境使用 MCP 协议
- [[Hermes Agent]] — 通过 MCP 实现工具调用和多平台集成
- [[工业级AI-Agent]] — MCP 是 L3 工具权限层的重要组成部分
- [[sources/2026-04-03-hermes-agent-research]] — Hermes Agent MCP 多平台集成
- [[sources/2026-03-26-agnet-skill-harbor]] — Agent Skill Harbor 使用 MCP 作为协议基础
- [[sources/2026-04-03-industrial-agent-deep-dive]] — MCP 是 Agent 的"USB接口"
- [[sources/07-ACP-Deep-Agents-JetBrains]] — ACP 协议与 MCP 对比
