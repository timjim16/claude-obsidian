---
title: "使用 Claude Code：会话管理与100万上下文"
created: 2026-04-15
updated: 2026-04-17
type: article-summary
tags:
  - context-window
  - claude-code
  - ai-coding
  - workflow
sources:
  - "/Users/mac/Library/Mobile Documents/iCloud~md~obsidian/Documents/jimmy/raw/articles/claude-code-session-management.md"
---

## 核心观点

Claude Code 的上下文窗口升级至 100 万 Token，核心挑战从"能做什么"转向"如何管理上下文"。

### 五种上下文管理策略

1. **Continue** — 在同一会话继续发送消息，最顺理成章的选择
2. **Rewind** (`/rewind` 或双按 Esc) — 回溯到任意历史消息重新开始，放弃之后的对话
3. **Clear** (`/clear`) — 手动提炼核心要点，开启全新干净会话
4. **Compact** (`/compact`) — 让 Claude 自动压缩对话历史为摘要，有损压缩
5. **Subagents** — 派生独立 AI 智能体处理会产生大量中间结果的任务，只取最终报告

### 关键洞察

- **上下文衰减 (Context Rot)**：对话越长，模型注意力越分散，早期无关内容会干扰当前任务
- **压缩是"有损"的**：模型决定什么重要，遇到无法预测下一步方向时，压缩会丢失关键信息（如正在调试时提到的另一个 bug 可能被丢弃）
- **Rewind > 纠正**：当 Claude 失败时，回溯到失败前的状态重新指令，比在对话框里纠正更有效；可配合"从这总结"功能让 Claude 自己写交接笔记
- **100万上下文让主动压缩成为可能**：在模型"智商最低"时触发压缩效果差，现在可以提前带方向执行 `/compact`

## 实践建议

1. **开始新任务时开新会话** — 但关联任务可保留上下文以省去重复读文件
2. **用 Rewind 代替纠正** — 双按 Esc 回溯，配合理智的重新指令
3. **主动压缩时带方向** — `/compact 将重点放在XXX，丢弃YYY` 掌控压缩内容
4. **用 Clear 换 100% 控制** — 手动写核心要点，适合需要精确保留信息的场景
5. **用 Subagent 处理"阅后即焚"工作** — 问自己：需要详细输出还是只要最终结论？
6. **遇到压缩失败立刻补充上下文** — 模型在压缩时注意力最分散，主动告诉它下一步要做什么

> 原文：Thariq (@trq212) · 2026-04-15
