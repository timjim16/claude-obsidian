---
tags: [Cloudflare, Agents SDK, Durable Execution, 基础设施]
created: 2026-04-16
updated: 2026-04-16
sources:
  - "[[sources/2026-04-16-project-think]]"
---

# Project Think

> 下一代 Agents SDK 原语：Durable Execution、Sub-agents、砂箱代码执行、持久会话

## 简介

Project Think 是 Cloudflare Agents SDK 的重大升级，提供了构建长期运行 Agent 所需的新原语，以及一个将它们连接在一起的 opinionated base class。

## 三波 AI 浪潮

| 浪潮 | 代表 | 特点 |
|------|------|------|
| 第一波 | Chatbots | 无状态、响应式、脆弱 |
| 第二波 | Claude Code、Codex | 有状态、工具化、本地运行 |
| 第三波 | Project Think | 持久、分布式、结构安全、Serverless |

## 核心原语

1. **Durable Execution with Fibers**：`runFiber()` 持久函数调用，异常恢复
2. **Sub-agents via Facets**：隔离的子 Agent，独立 SQLite
3. **Persistent Sessions**：树结构消息，Fork/压缩/FTS5
4. **Sandboxed Code Execution**：Dynamic Workers，codemode
5. **Execution Ladder**：Workspace → Dynamic Worker → npm → Browser → Sandbox
6. **Self-authored Extensions**：Agent 动态编写 TypeScript 扩展

## Think Base Class

最小化实现即可获得完整的 Agent 生命周期管理：streaming、persistence、abort/cancel、error handling。

## 相关页面

- [[工业级AI-Agent]] — 5层能力模型
- [[sources/2026-04-16-project-think]] — 原始素材
- [[MCP]] — 工具互操作
