---
title: "Hermes Agent 调研报告"
date: 2026-03-14
type: research
source: raw/articles/Hermes Agent 调研报告.md
tags: [AI-Agent, Hermes, NousResearch, 自学习, TUI, 多平台]
---

# Hermes Agent 调研报告

> 调研者：龙爪 (OpenClaw) | Nous Research

## 摘要

- **自我学习和改进**：唯一具有内置学习循环的 Agent，从经验中创建技能、使用过程中持续改进技能、跨会话构建用户模型
- **多平台集成**：支持 Telegram、Discord、Slack、WhatsApp、Signal，从单一网关支持所有平台
- **灵活部署**：6 种终端后端（本地、Docker、SSH、Daytona、Singularity、Modal），支持 serverless
- **闭环学习系统**：Agent 策划的持久化记忆、FTS5 会话搜索 + LLM 摘要、用户建模
- **无供应商锁定**：支持 40+ 工具、OpenRouter 200+ 模型、Kimi/Moonshot、MiniMax 等

## 关键洞察

1. **进化版 OpenClaw**：Hermes 是 OpenClaw 的直接继承者，增加了自我学习、并行化、定时任务等核心能力
2. **研究级 Agent**：支持批量轨迹生成、Atropos RL 环境、轨迹压缩，可用于训练下一代工具调用模型
3. **社区活跃度高**：6.9k+ Stars，790 Forks，332 Open Issues，显示出强大的社区参与度

## 相关页面

- [[多智能体协作模式]] — 多 Agent 协作
- [[AI-Agent]] — AI Agent 概念
- [[MCP]] — Model Context Protocol 支持
