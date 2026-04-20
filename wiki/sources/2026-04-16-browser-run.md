---
tags: [Cloudflare, AI-Agent, 浏览器自动化]
created: 2026-04-16
updated: 2026-04-16
sources:
  - "[[2026-04-16-browser-run]]"
---

# Browser Run

> AI Agent 的浏览器：Live View、Human in the Loop、CDP 访问、会话录制、4倍并发提升

## 核心要点

- **原名**：Browser Rendering → Browser Run
- **定位**：为 AI Agent 提供 Web 交互能力（导航、读取页面、填写表单、提取数据、截图）
- **新增功能**：
  - **Live View**：实时查看 Agent 所见和操作
  - **Human in the Loop**：Agent 遇到登录页或意外边缘情况可转交给人工
  - **CDP Endpoint**：直接暴露 Chrome DevTools Protocol
  - **会话录制和回放**
  - **4倍更高的并发限制**

## 与 Agent Lee 的关系

Browser Run 是底层浏览器能力，Agent Lee 是上层对话界面。Agent Lee 在需要时调用 Browser Run 执行 Web 自动化。

## 相关页面

- [[2026-04-16-agent-lee]] — Agent Lee 使用 Browser Run
- [[MCP]] — 工具互操作协议
- [[工业级AI-Agent]] — L3 工具权限层
