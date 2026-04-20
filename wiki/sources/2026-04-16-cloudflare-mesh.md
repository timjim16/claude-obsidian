---
tags: [Cloudflare, 网络安全, AI-Agent]
created: 2026-04-16
updated: 2026-04-16
sources:
  - "[[2026-04-16-cloudflare-mesh]]"
---

# Cloudflare Mesh

> 为用户、节点、AI Agent 提供安全的私有网络访问，与 Workers VPC 集成

## 核心要点

- **问题**：传统网络工具（VPN、SSH隧道）为人类设计，不适合自主软件；服务公开暴露是安全风险
- **方案**：Cloudflare Mesh 连接私有网络，为 Agent 提供安全访问
- **场景**：
  - 编码 Agent 查询 staging 数据库
  - 生产 Agent 调用内部 API
  - 个人 AI 助手访问家庭网络服务

## 与 Workers VPC 集成

开发者可以授予 Agent  scoped 访问私有数据库和 API 的权限，无需手动配置隧道。

## 痛点对应

| 传统方案 | 问题 | Mesh 方案 |
|---------|------|----------|
| VPN | 交互式登录 | 自主软件友好 |
| SSH 隧道 | 手动配置 | 自动管理 |
| 公开暴露 | 安全风险 | 私有访问 |

## 相关页面

- [[2026-04-16-improved-security]] — 非人类身份安全
- [[MCP]] — Agent 工具互操作
- [[工业级AI-Agent]] — L3 工具权限层
