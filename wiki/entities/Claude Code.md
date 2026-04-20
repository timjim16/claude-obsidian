---
tags: [AI编程, Coding Agent, Anthropic]
created: 2026-04-09
updated: 2026-04-17
sources:
  - "[[sources/2026-04-03-industrial-agent-deep-dive]]"
  - "[[sources/2026-04-03-claude-code-deep-analysis]]"
  - "[[sources/2026-04-02-rss-2026-04-02]]"
  - "[[sources/2026-04-03-rss-2026-04-03]]"
  - "[[sources/2026-04-15-claude-code-session-management]]"
  - "[[sources/2026-04-06-claude-code-token-optimization]]"
---

# Claude Code

> Anthropic 开发的 AI 编程工具，51万行源码泄露揭示工业级 Agent 工程全貌

## 简介

Claude Code 是 Anthropic 推出的 AI 编程助手，其源码在2026年4月被泄露至 Hugging Face，完整展示了从启动初始化到多Agent协调、从权限防线到记忆系统的工程全貌。

## 关键信息

- **类型**：AI Coding Agent
- **领域**：AI编程工具
- **相关概念**：[[Harness Engineering]]、[[Multi-Agent]]、[[上下文压缩]]、[[权限系统]]、[[MCP]]

## 详细内容

Claude Code 的核心工程特征：

1. **启动优化**：main.tsx 前20行做三件事（profileCheckpoint、MDM配置预读、Keychain预读），利用 Node 加载模块的135ms空闲时间并行完成I/O
2. **流式执行引擎**：StreamingToolExecutor 接收 tool_use 块立即入队执行，不是等 LLM 完整输出
3. **6道权限防线**：Deny Rules → Ask Rules → checkPermissions → Permission Mode → 白名单 → 用户确认
4. **6层上下文压缩**：applyToolResultBudget → snipCompact → microcompact → contextCollapse → autocompact → 摘要压缩
5. **多Agent协作**：Coordinator Mode（不能用AgentTool以外工具）+ Agent Swarms

## Token 优化策略（来源：2026-04-06）

Claude Code 基于提示缓存工作——缓存命中只付1/10价格，但必须从头匹配、按模型隔离。

**关键配置**：
- `CLAUDE_CODE_AUTO_COMPACT_WINDOW: "200000"` — 触发自动压缩的阈值
- `CLAUDE_CODE_DISABLE_1M_CONTEXT: "1"` — 禁用1M上下文（大多数日常会话80-120K就触发压缩）

**操作规则**：
- Sonnet 做日常工作，Opus 留给复杂架构决策（Opus 消耗速度是 Sonnet 两倍）
- 不要在会话中间换模型（缓存按模型隔离，切模型要从零建立缓存）
- 精简 CLAUDE.md（200行以内），技能放项目目录而非全局
- 命令行优先 MCP 其次
- 先花 Token 做计划
- 用 `permissions.deny` 限制阅读范围

## 不同素材中的观点

- [[sources/2026-04-03-industrial-agent-deep-dive]]：Claude Code 是工业级 Agent 的完整参考实现，揭示了"模型之外的一切"
- [[sources/2026-04-03-claude-code-deep-analysis]]：源码泄露暴露了 Harness Engineering 的工程哲学——权限系统设计、反蒸馏考量、多Agent协作模式

## 相关页面

- [[Harness Engineering]] — Claude Code 背后的工程哲学支撑
- [[Multi-Agent]] — Claude Code 内置的 Coordinator Mode 和 Agent Swarms
- [[上下文压缩]] — Claude Code 的 token 成本优化机制
- [[权限系统]] — Claude Code 的 6 道防线纵深
- [[MCP]] — Claude Code 使用的工具互操作协议
- [[topics/AI编程工具生态]] — Claude Code 引领的 Coding Agent 潮流
- [[sources/2026-04-03-claude-code-deep-analysis]] — 源码泄露深度分析
- [[sources/2026-04-02-rss-2026-04-02]] — Claude Code 源码泄露相关动态
- [[sources/06-Agent-First-Development-Air]] — JetBrains Air 开发者体验对比
- [[sources/07-ACP-Deep-Agents-JetBrains]] — ACP+Deep Agents 替代方案
- [[sources/11-Ruan-Yifeng-Weekly-391]] — Claude Code 动手教程资源
