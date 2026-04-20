---
tags: [Cloudflare, Agents SDK, Project Think, 基础设施]
created: 2026-04-16
updated: 2026-04-16
sources:
  - "[[2026-04-16-project-think]]"
---

# Project Think：下一代 Agents SDK

> 长期运行 Agent 的新原语：Durable Execution、Sub-agents、砂箱代码执行、持久会话

## 三波 AI 浪潮

1. **第一波**：Chatbots——无状态、响应式、脆弱
2. **第二波**：Coding Agents（Pi、Claude Code、Codex）——有状态、工具化，但运行在本地、为单一用户
3. **第三波（现在）**：Agents as Infrastructure——持久、分布式、结构安全、Serverless

## 核心原语

### 1. Durable Execution with Fibers
- `runFiber()`：持久函数调用，SQLite 注册，可通过 `stash()` 检查点，异常后恢复
- `keepAlive()` / `keepAliveWhile()`：防止主动驱逐
- 长任务：持久 job ID，休眠后回调唤醒

### 2. Sub-agents via Facets
- Child Durable Objects，与父 Agent 共置
- 各自独立的 SQLite 和执行上下文
- TypeScript 编译时类型安全

### 3. Persistent Sessions（Session API）
- 树结构消息，每条消息有 parent_id
- 支持 Fork（探索替代方案）、非破坏性压缩（摘要旧消息）、FTS5 全文搜索

### 4. Sandboxed Code Execution
- **Dynamic Workers**：V8 隔离，每请求新建，~100x 更快、~100x 更高效
- **Capability Model**：从"如何阻止"变为"应该允许什么"
- **@cloudflare/codemode**：替代顺序工具调用，代码替代工具调用，节省 99.9% tokens

### 5. 执行阶梯（Execution Ladder）

| Tier | 环境 | 能力 |
|------|------|------|
| 0 | Workspace | SQLite + R2 文件系统 |
| 1 | Dynamic Worker | 砂箱 JS，无网络 |
| 2 | +npm | 运行时包解析 |
| 3 | Browser | Headless 浏览器 |
| 4 | Sandbox | 完整 OS（git、编译器、测试） |

### 6. Self-authored Extensions
- Agent 动态编写 TypeScript 扩展
- 声明权限（网络、workspace）
- 扩展持久化在 DO 存储，休眠后存活

## Think Base Class

```typescript
class MyAgent extends Think<Env> {
  getModel() {
    return createWorkersAI({ binding: this.env.AI })("@cf/moonshotai/kimi-k2.5");
  }
}
```

完整生命周期：streaming、persistence、abort/cancel、error handling、resumable streams、workspace filesystem

## 生命周期钩子

```
beforeTurn() → streamText() → beforeToolCall() → afterToolCall() → onStepFinish() → onChatResponse()
```

## 与 Workflows 的关系

Project Think 原语支撑 Workflows V2，Workflows 提供 durable execution engine 供 Agent 调用。

## 相关页面

- [[MCP]] — 工具协议
- [[2026-04-16-workflows-v2]] — Workflows V2
- [[2026-04-16-voice-agents]] — Voice pipeline
- [[工业级AI-Agent]] — 5层能力模型
