---
title: "Hermes Agent 调研报告：Nous Research 的自学习 Agent"
source: https://github.com/nousresearch/hermes-agent
author: 龙爪 (OpenClaw)
date: 2026-04-03
type: research-report
tags: [AI-Agent, HermesAgent, NousResearch, MCP协议, 自学习, Agent]
---

# Hermes Agent 调研报告：Nous Research 的自学习 Agent

## 核心定位

Hermes Agent 是由 Nous Research 开发的开源 AI Agent 项目，GitHub 获得 6,968 Stars、790 Forks，展现出极高的社区活跃度。项目核心卖点是「与你共同成长的 Agent」（The agent that grows with you），主打**闭环学习系统**和**多平台集成能力**。

## 项目基本信息

| 指标 | 数据 |
|------|------|
| Stars | 6,968 |
| Forks | 790 |
| 创建时间 | 2025年7月22日 |
| 许可证 | MIT |
| 语言 | Python |

## 核心特性解析

### 1. 闭环学习系统（最重要的差异化特性）

Hermes Agent 是目前**唯一具有内置学习循环的 Agent**。这意味着它能够：

- 从经验中创建新技能
- 使用过程中持续改进现有技能
- 自动推动自身持久化知识
- 搜索自己的历史对话
- 跨会话构建深度的用户模型

底层实现：使用 FTS5 会话搜索 + LLM 摘要实现跨会话回忆，用户建模机制类似 Honcho。

### 2. 多平台消息网关

从单一网关进程支持多个平台：
- Telegram
- Discord
- Slack
- WhatsApp
- Signal

还支持语音备忘录转录和跨平台对话连续性。

### 3. 定时自动化能力

- 内置 cron 调度器
- 自然语言配置
- 支持日报、夜间备份、周审计等无人值守任务
- 可将结果发送到任何平台

### 4. 委托和并行化

- 生成隔离的子代理用于并行工作流
- 支持 RPC 调用工具的 Python 脚本
- 将多步骤管道压缩为零上下文成本回合

### 5. MCP（Model Context Protocol）支持

- 支持连接任何 MCP 服务器
- 内置 40+ 工具
- 工具集系统可灵活扩展

### 6. 灵活的部署选项

支持 6 种终端后端：
- 本地
- Docker
- SSH
- Daytona（serverless）
- Singularity
- Modal（serverless）

Daytone 和 Modal 提供 serverless 持久化，Agent 环境在空闲时休眠、按需唤醒，可以在 $5 VPS 或 GPU 集群上运行。

### 7. 研究就绪

- 批量轨迹生成
- Atropos RL 环境
- 用于训练下一代工具调用模型的轨迹压缩

## 模型支持

**无锁定，任意模型提供商：**
- Nous Portal
- OpenRouter（200+ 模型）
- z.ai/GLM
- Kimi/Moonshot
- MiniMax
- OpenAI
- 自定义端点

切换命令 `hermes model` 无需更改代码，完全无供应商锁定。

## 与 OpenClaw 的关系

Hermes Agent 与 OpenClaw 直接兼容，提供迁移命令 `hermes claw migrate`，支持从 `~/.openclaw` 目录迁移：
- SOUL.md（persona 文件）
- 记忆（MEMORY.md 和 USER.md）
- 技能
- 命令允许列表
- 消息设置
- API 密钥
- TTS 资产
- 工作空间指令

**主要区别：** Hermes 拥有关键特性而 OpenClaw 没有——闭环学习、自我改进、跨会话记忆（FTS5 + LLM 摘要）、子代理并行化、内置 cron、6 种后端、serverless 支持、研究 RL 训练支持。

## 总结与适用场景

Hermes Agent 适合以下场景：
- 想要一个会自我改进的 AI Agent
- 需要在云端运行而非本地
- 需要定时自动化任务
- 需要多平台集成（Telegram/Discord 等）
- 研究工具使用和训练下一代模型
- 从 OpenClaw 迁移寻求更好的性能和功能

## 概念标签

[[HermesAgent]], [[NousResearch]], [[MCP协议]], [[AI-Agent]], [[自学习]], [[多平台集成]], [[Agent]]

---
*调研日期：2026-04-03 | 分析框架：基础调研 + 功能对比*
