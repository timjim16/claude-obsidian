---
title: "Claude Code省Token指南：慎用1M上下文"
created: 2026-04-06
updated: 2026-04-06
type: article
tags:
  - claude-code
  - token-optimization
  - cost-optimization
  - ai-coding
sources:
  - "/Users/mac/Library/Mobile Documents/iCloud~md~obsidian/Documents/jimmy/raw/articles/claude-code-token-optimization.md"
---

## 核心原理：提示缓存机制

Claude Code 基于提示缓存工作——首次计算后缓存"阅读笔记"，后续相同前缀的请求只付十分之一价格。缓存有两个关键限制：必须从头匹配、缓存按模型隔离。

**继续聊 vs 开新会话决策表：**

继续当前会话的条件：
- 任务没换，仍在同一模块/bug
- 距离上一条消息不超过1小时
- 上下文内容对当前工作仍有用

开新会话的条件：
- 任务切换（新功能/模块）
- 闲置超过1小时（缓存过期）
- 上下文被噪音塞满

## 1M上下文：什么时候不用

1M 上下文是配额的隐形杀手。缓存过期后，1M Token 的全量重建代价极高。大多数日常会话在 80-120K 时就触发压缩，根本用不到 200K。

**禁用或设阈值：**
```json
// 禁用1M
{ "env": { "CLAUDE_CODE_DISABLE_1M_CONTEXT": "1" } }

// 设置自动压缩阈值
{ "env": { "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "200000" } }
```

适合用 1M：一次性加载大型代码库全局重构、长时间多轮对话不想被压缩打断。

## 六条操作规则

1. **用 Sonnet 做日常工作**：Opus 消耗速度是 Sonnet 两倍，日常编码 Sonnet 足够，Opus 留给复杂架构决策
2. **别在会话中间换模型**：缓存按模型隔离，切到 Sonnet 要从零建立缓存，不如让 Opus 直接答
3. **精简 CLAUDE.md**：控制在 200 行以内，HTML 注释写维护备注不花 Token；技能放项目目录而非全局
4. **命令行优先，MCP 其次**：MCP 注入完整结构定义，能用 `gh` 命令解决的事别装 MCP
5. **先花一点 Token 做计划**：复杂任务先探索-方案-实施，总成本低于方向错了重扫代码
6. **用 permissions.deny 限制阅读范围**：排除 node_modules、.env、build 等，减少模型陷入文件搜索循环

## 委派策略

- **子智能体**：隔离上下文，详细输出不留主会话，但缓存窗口只有5分钟
- **智能体团队**：Token 消耗约标准会话 7 倍，慎用
- **Codex 插件**：完成同等任务约用三分之一 Token，适合 bug 修复、代码审查；架构设计留给 Claude Code

## 一句话总结

让缓存尽可能多命中，让上下文尽可能少装无关内容。开新会话是条件触发的优化操作，而非默认习惯。
