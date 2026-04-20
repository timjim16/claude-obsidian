---
tags: [Cloudflare, 安全, 非人类身份, OAuth]
created: 2026-04-16
updated: 2026-04-16
sources:
  - "[[2026-04-16-improved-security]]"
---

# 非人类身份安全

> 自动化 Token 撤销、OAuth 可视化、细粒度 RBAC 权限

## 核心要点

### 身份三要素
- **Principal（旅行者）**：身份本身——人、Agent、脚本
- **Credential（护照）**：身份证明——API Token
- **Policy（签证）**：允许的操作——RBAC 权限

### 泄露 Token 检测

**问题**：GitHub 去年有 2800 万 secret 泄露到公开仓库，AI 导致泄露速度快 5 倍

**解决方案**：
- **GitHub Secret Scanning**：公仓自动撤销，私仓通知
- **Cloudflare One DLP**：网络流量、邮件、数据存储全覆盖
- **AI Gateway DLP**：实时扫描 AI 流量

**新 Token 格式**（便于扫描）：
| 类型 | 格式 |
|------|------|
| User API Key | `cfk_[40字符][checksum]` |
| User API Token | `cfut_[40字符][checksum]` |
| Account API Token | `cfat_[40字符][checksum]` |

### OAuth 可视化

- 第三方应用请求时显示：应用名称/Logo/发布者、请求的权限范围、授权的账户
- Connected Applications 体验：查看已授权应用、撤销访问

### 细粒度资源级 RBAC

支持资源作用域的产品：
- Access Applications
- Access Identity Providers
- Access Policies
- Access Service Tokens
- Access Targets

新增角色（Account 级别）：CDN Management、MCP Portals、Radar、Request Tracer、SSL/TLS Management

## 与 Agent 安全的关系

Agent 是新的"客户端"，需要与人类相同的身份管理和最小权限原则。

## 相关页面

- [[MCP]] — 工具权限
- [[2026-04-16-managed-oauth]] — Managed OAuth
- [[2026-04-16-enterprise-mcp]] — 企业 MCP 安全
- [[工业级AI-Agent]] — L3 工具权限层
