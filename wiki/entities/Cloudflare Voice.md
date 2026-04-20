---
tags: [Cloudflare, Voice, 多模态, Agents SDK]
created: 2026-04-16
updated: 2026-04-16
sources:
  - "[[sources/2026-04-16-voice-agents]]"
---

# @cloudflare/voice

> 为 Agents SDK 添加实时语音能力

## 简介

`@cloudflare/voice` 是 Cloudflare Agents SDK 的语音包，提供实时语音交互能力，同时保持 Agent 的所有特性（状态、工具、持久化）。

## 核心组件

- `withVoice(Agent)`：完整对话语音 Agent
- `withVoiceInput(Agent)`：仅语音转文本
- `useVoiceAgent` / `useVoiceInput`：React hooks
- `VoiceClient`：框架无关客户端

## 管道流程

```
Audio → STT Session → Turn Detection → LLM/onTurn() → TTS → Audio
                                    ↓
                              SQLite（持久化）
```

## 内置 Providers

- **STT**：WorkersAIFluxSTT（对话流式）、WorkersAINova3STT（听写）
- **TTS**：WorkersAITTS

## 设计原则

Voice 不应是独立框架，而应是 Agent 架构的扩展。Voice 和 Text 共享同一状态（SQLite-backed）。

## 相关页面

- [[Project Think]] — Think base class
- [[sources/2026-04-16-voice-agents]] — 原始素材
