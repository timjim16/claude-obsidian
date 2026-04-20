---
tags: [Cloudflare, MCP, 企业部署, 安全]
created: 2026-04-16
updated: 2026-04-16
sources:
  - "[[2026-04-16-enterprise-mcp]]"
---

# 企业级 MCP 部署参考架构

> Cloudflare 自己的 MCP 大规模部署经验：Code Mode 减少 99.9% token 使用，Shadow MCP 检测

## 核心要点

### MCP 部署的安全挑战
- **授权 sprawl**：MCP 服务器数量增长后难以追踪
- **Prompt injection**：恶意输入注入
- **供应链风险**：未审核的 MCP 软件来源

### Cloudflare 的解决架构

1. **Remote MCP Servers**：集中化团队管理，企业内 MCP 服务器部署在 Cloudflare 开发者平台
2. **Cloudflare Access**：OAuth 认证，聚合身份提供商（SSO、MFA、上下文属性）
3. **MCP Server Portals**：统一发现和治理，支持 DLP、审计日志
4. **Code Mode**：两个工具（search + execute）替代全部静态工具定义，节省 94% token
5. **AI Gateway**：多 LLM 提供商切换、成本控制
6. **Cloudflare Gateway**：Shadow MCP 检测，发现未授权的远程 MCP 服务器

### Code Mode 原理

```
// portal_codemode_search
const tools = await codemode.tools();
tools.filter(t => t.name.includes("jira") || t.name.includes("drive"));

// portal_codemode_execute  
const tickets = await codemode.jira_search_jira_with_jql({...});
const doc = await codemode.google_workspace_drive_get_content({...});
await codemode.jira_update_jira_ticket({...});
```

**Token 节省**：52 工具从 ~9,400 tokens → ~600 tokens（94% 减少）

### Shadow MCP 检测

通过 Cloudflare Gateway 的 DLP 正则表达式检测 MCP 流量：
- `"method"\s{0,5}:\s{0,5}"initialize"`
- `"method"\s{0,5}:\s{0,5}"tools/call"`
- 等等

## 相关页面

- [[MCP]] — 协议详解
- [[2026-04-16-agent-lee]] — Agent Lee 的 MCP 应用
- [[2026-04-16-improved-security]] — 非人类身份安全
- [[工业级AI-Agent]] — L3 工具权限层
