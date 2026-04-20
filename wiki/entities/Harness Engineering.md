---
tags: [AI工程, 架构设计, Anthropic]
created: 2026-04-09
updated: 2026-04-09
sources: [[sources/2026-04-03-claude-code-deep-analysis]] [[sources/2026-04-03-industrial-agent-deep-dive]]
---

# Harness Engineering

> 模型是插件，harness是基础设施——Anthropic的工程哲学

## 简介

Harness Engineering 是 Anthropic 的核心工程哲学，将AI模型视为可替换的插件，而将 harness（控制系统）视为真正的基础设施。Harness 是在模型之上构建的执行引擎、权限系统和记忆系统的总和。

## 关键信息

- **类型**：工程方法论
- **领域**：AI基础设施
- **相关概念**：[[Multi-Agent]] [[上下文压缩]] [[权限系统]]

## 详细内容

### 核心思想

Anthropic 提出的 Harness Engineering 理念包含几个关键认识：

1. **模型作为插件**：LLM本身是可替换的组件，真正的价值在于围绕它构建的系统
2. **Harness作为基础设施**：执行引擎、权限系统、记忆系统等构成的核心竞争力
3. **分离关注点**：将AI能力与工程基础设施解耦

### 核心组件

Harness 的核心组成部分：

- **执行引擎**：负责任务的调度、执行和状态管理
- **权限系统**：控制Agent的行为边界和安全策略
- **记忆系统**：管理会话上下文、历史信息和知识积累

### 工程价值

这种设计理念使得：
- 可以快速切换不同的模型（GPT、Claude等）
- 系统能力可以独立于模型进化
- 便于构建稳定、可预测的AI应用

## 不同素材中的观点

- sources/2026-04-03-claude-code-deep-analysis：详细阐述了 Anthropic 的工程哲学
- sources/2026-04-03-industrial-agent-deep-dive：从技术实现角度分析了 harness 的具体构建

## 相关页面

- [[Claude Code]] — Harness Engineering 的典型实现
- [[上下文压缩]] — Harness 层的重要机制
- [[权限系统]] — Harness 层的核心安全组件
- [[Multi-Agent]] — Harness 层的协作架构
- [[sources/2026-04-03-claude-code-deep-analysis]] — Harness Engineering 工程哲学深度分析
- [[sources/2026-04-03-industrial-agent-deep-dive]] — 工业级 Agent 的 L1 模型适配层
