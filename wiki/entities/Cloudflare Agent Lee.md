---
tags: [Cloudflare, AI-Agent, 仪表盘助手]
created: 2026-04-16
updated: 2026-04-16
sources:
  - "[[sources/2026-04-16-agent-lee]]"
---

# Cloudflare Agent Lee

> 仪表盘内的 AI 助手，基于自然语言理解账户上下文，可排查问题并直接修复

## 简介

Agent Lee 是 Cloudflare 仪表盘内的 AI 助手，理解用户的 Cloudflare 账户资源（Workers、Zones、DNS、错误率等），通过自然语言帮助用户完成问题排查、配置变更、资源部署等操作。

**规模**：18,000 日活用户，每日 250,000 次工具调用

## 关键信息

- **类型**：AI 助手 / 平台界面
- **领域**：Cloudflare 平台管理
- **相关概念**：[[MCP]]、Codemode、Durable Objects

## 详细内容

**核心能力**：
- 回答账户问题（"Show me the top 5 error messages on my Worker"）
- 调试问题（"I can't access my site with the www prefix"）
- 应用变更（"Enable Access for my domain"）
- 部署资源（"Create a new R2 bucket for my photos"）

**技术架构**：
- **Codemode**：将 MCP 工具转换为 TypeScript API，模型编写代码调用，减少往返
- **Durable Object 凭证代理**：分离读写操作，写操作必须经过 elicitation gate
- **生成式 UI**：动态生成图表、表格、架构图

**安全模型**：
- Elicitation 系统：写操作必须用户显式批准
- API keys 存储在 DO 内，不出现在生成代码中
- Eval + 用户反馈监控质量

## 相关页面

- [[MCP]] — 工具协议基础
- [[sources/2026-04-16-agent-lee]] — 原始素材
- [[工业级AI-Agent]] — 5层能力模型背景
