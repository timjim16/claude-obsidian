---
tags: [Cloudflare, Registrar, API, 域名, Agent]
created: 2026-04-15
updated: 2026-04-16
sources:
  - "[[2026-04-15-registrar-api]]"
---

# Registrar API Beta

> 编程方式搜索域名、检查可用性、注册域名——让 Agent 工作流不中断

## 核心要点

### API 三个操作

1. **Search**：`GET /accounts/{accountId}/registrar/domain-search`
2. **Check**：`POST /accounts/{accountId}/registrar/domain-check`
3. **Register**：`POST /accounts/{accountId}/registrar/registrations`

### Agent 友好设计

- **无需单独集成**：通过 Cloudflare MCP 的 search() + execute() 已可用
- **Workflow-shaped 响应**：立即完成或轮询 202 Accepted
- **默认隐私保护**：WHOIS 隐私默认启用
- **默认支付方式**：使用账户默认支付方式

### 典型流程

```
用户：帮我找个 .dev 域名并注册
Agent：搜索候选名称 → 检查实时价格 → 用户确认 → 注册
结果：几秒内域名注册完成，隐私开启
```

### 重要安全设计

- **非退款**：注册完成不可退款
- **Agent 应确认**：API docs 明确要求 Agent 在注册前获得用户批准
- **Check 步骤存在原因**：使确认步骤明确无歧义

## 与 Cloudflare 平台的关系

- **同一平台**：构建、部署、注册域名一体化
- **无 Markup**：at-cost 定价

## 未来路线

- Transfer、Renewals、Contact Updates
- Registrar-as-a-Service：平台集成域名注册

## 相关页面

- [[MCP]] — Cloudflare MCP Server
- [[2026-04-16-managed-oauth]] — Agent 访问内部应用
- [[工业级AI-Agent]] — L4 多 Agent 协作
