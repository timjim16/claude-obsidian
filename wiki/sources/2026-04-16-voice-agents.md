---
tags: [Cloudflare, Agents SDK, Voice, 多模态]
created: 2026-04-16
updated: 2026-04-16
sources:
  - "[[2026-04-16-voice-agents]]"
---

# Voice Agents

> @cloudflare/voice：为 Agents SDK 添加实时语音能力

## 核心要点

### 设计原则

Voice 不应是独立的语音框架，而应是 Agent 架构的自然扩展。

### 主要组件

- `withVoice(Agent)`：完整对话语音 Agent
- `withVoiceInput(Agent)`：仅语音转文本（听写、语音搜索）
- React hooks：`useVoiceAgent`、`useVoiceInput`
- `VoiceClient`：框架无关客户端

### 内置 Providers

- **STT**：WorkersAIFluxSTT（对话流式）、WorkersAINova3STS（听写）
- **TTS**：WorkersAITTS

### 管道流程

```
Audio → STT Session → Turn Detection → LLM/onTurn() → TTS → Audio
                                    ↓
                              SQLite（持久化）
```

### 关键特性

1. **Voice 和 Text 共享同一状态**：SQLite-backed 对话历史
2. **低延迟**：Agent 运行在 Cloudflare 网络，内置 Providers 使用 Workers AI binding
3. **流式 TTS**：onTurn() 返回 stream 时，句子完成即开始合成
4. **运行时模型切换**：可按连接动态选择 STT 模型

### 电话集成

Twilio Adapter：同一 Agent 处理 Web Voice、Text Input、电话呼叫。

## 与 Project Think 的关系

Voice 是 Think/Agent 的修饰器（decorator），共享 Durable Object 基础设施。

## 相关页面

- [[2026-04-16-project-think]] — Project Think 和 Think base class
- [[MCP]] — 工具协议
- [[工业级AI-Agent]] — 5层能力模型
