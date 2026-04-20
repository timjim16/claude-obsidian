---
tags: [Cloudflare, OAuth, Agent, RFC9728]
created: 2026-04-16
updated: 2026-04-16
sources:
  - "[[2026-04-16-managed-oauth]]"
---

# Managed OAuth for Access

> 一键让内部应用支持 Agent 访问，RFC 9728 OAuth 标准

## 核心要点

### 问题

Access 保护内部应用，但 Agent 无法处理登录页面重定向。

### 解决方案

**Managed OAuth**：为 Access 应用一键启用，Agent 可发现认证方式（RFC 9728）。

### 工作流程

1. Agent 发现：`/.well-known/oauth-authorization-server`
2. 动态客户端注册（RFC 7591）
3. PKCE 授权流程（RFC 7636）
4. 人类授权，Agent 获取 JWT

### 核心价值

- **用户归属**：Agent 行为归属到触发的人类用户
- **最小权限**：Token 范围限定用户权限
- **审计追溯**：操作正确归属到最终用户
- **反模式警示**：Service Account 方案会丢失归属和审计

### RFC 9728 的意义

标准化 Agent 发现 OAuth 授权服务器位置的结构，不仅适用于 MCP，也适用于 Web Fetch 和 REST API。

## 相关页面

- [[MCP]] — MCP 协议
- [[2026-04-16-improved-security]] — 非人类身份安全
- [[2026-04-16-enterprise-mcp]] — 企业 MCP 部署
- [[工业级AI-Agent]] — L3 工具权限层
