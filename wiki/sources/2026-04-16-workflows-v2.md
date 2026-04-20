---
tags: [Cloudflare, Workflows, Durable Execution, 规模化]
created: 2026-04-16
updated: 2026-04-16
sources:
  - "[[2026-04-16-workflows-v2]]"
---

# Workflows V2：面向 Agent 时代的控制平面重构

> 50,000 并发实例、300 实例/秒创建、200 万排队实例

## 背景

传统 Workflows 面向人类触发（注册、下单），每个用户一个实例。

Agent 时代变化：
- **机器速度创建**：单 Agent 会话可启动数十个 Workflows
- **长期运行**：Agent 代表用户运行数小时或数天
- **Durable Execution**：Workflows 提供独立重试、暂停等待人工批准、故障恢复

## V1 瓶颈

- **单 Account Durable Object**：所有 workflow 和实例元数据集中管理
- **Rate Limits**：4,500 并发、100 实例/10秒
- 高负载下 Account 成为瓶颈

## V2 架构

### 新组件

1. **SousChef**：Account 的"副官"，按 workflow 子集管理元数据和生命周期
   - 实现 per-workflow 隔离
   - 与 Account 高效报告

2. **Gatekeeper**：并发"槽位"分发机制
   - 分布式租赁系统
   - 每秒批量请求（一个 JSRPC 调用）
   - 保护 Account 免受超载
   - 保证公平性（老实例优先）

### 新增容量

| 指标 | V1 | V2 |
|------|-----|-----|
| 并发实例 | 4,500 | 50,000 |
| 创建速率 | 100/10秒 | 300/秒 |
| 排队实例 | 100万/workflow | 200万/workflow |

### 核心原则

- **Instance 的唯一真实来源**：Engine，不依赖其他
- **水平可扩展**：Per-workflow 生命周期和 Liveness
- **最小化 Account 元数据**：不变的最大并发请求数

### 请求路径

1. 检查控制平面版本
2. 检查缓存的 workflow/版本详情
3. 如无，从 Account 获取
4. 仅将元数据存储到自己的 Engine

## V1 → V2 迁移

**零停机迁移**：
1. AccountOld DOs 自动转换为 SousChef 行为
2. 新实例路由到新 SousChefs
3. AccountOld 继续服务老实例直到 retention 过期
4. 平滑下线

## 相关页面

- [[2026-04-16-project-think]] — Project Think 原语支撑 Workflows
- [[工业级AI-Agent]] — L2 执行引擎
