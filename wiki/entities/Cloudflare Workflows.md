---
tags: [Cloudflare, Workflows, Durable Execution]
created: 2026-04-16
updated: 2026-04-16
sources:
  - "[[sources/2026-04-16-workflows-v2]]"
---

# Cloudflare Workflows V2

> 面向 Agent 时代的 Durable Execution Engine，50,000 并发实例

## 简介

Workflows 是 Cloudflare 的 durable execution engine，支持多步骤应用的独立重试、暂停等待、故障恢复。V2 重构了控制平面以支撑 Agent 时代的大规模并发需求。

## V1 → V2 提升

| 指标 | V1 | V2 |
|------|-----|-----|
| 并发实例 | 4,500 | 50,000 |
| 创建速率 | 100/10秒 | 300/秒 |
| 排队实例 | 100万 | 200万 |

## V2 架构

**新组件**：
- **SousChef**：按 workflow 子集管理，per-workflow 隔离
- **Gatekeeper**：并发槽位分布式租赁，保护 Account

**核心原则**：
- Instance 的唯一真实来源是 Engine
- 水平可扩展的 lifecycle
- Account 只存最小元数据

## 与 Project Think 的关系

Project Think 的 Durable Objects 基础设施支撑 Workflows，Workflows 为 Agent 提供 durable execution harness。

## 相关页面

- [[Project Think]] — 底层原语
- [[sources/2026-04-16-workflows-v2]] — 原始素材
