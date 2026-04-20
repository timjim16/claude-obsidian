---
title: "Meta"
created: 2026-04-09
updated: 2026-04-09
type: entity
tags: [Company, SocialMedia, WebRTC, OpenSource, Monorepo]
sources:
  - "[[sources/2026-04-09-meta-webrtc-modernization]]"
---

# Meta

> Facebook 母公司，跨越 50+ 用例完成 WebRTC 大规模现代化，开源工程实践典范

## 简介

Meta（NASDAQ: META）是 Facebook、Instagram、Messenger、WhatsApp 的母公司。其工程团队在 2026年4月9日 Engineering at Meta 博客发布了 WebRTC 现代化详细方案，是大规模开源项目维护的工程实践典范。

## 关键事件：WebRTC 现代化

### 背景

Meta 在 WebRTC 上运行的服务：
- Messenger / Instagram 视频聊天
- 低延迟云游戏 (Cloud Gaming)
- Meta Quest VR 投射

### 挑战：fork 陷阱

内部 fork 长期积累的问题：
- 上游社区更新无法合并
- 内部特性与上游分叉越来越远
- 维护成本随时间指数增长

### 解决方案：双栈架构

Meta 成功将 50+ 用例从分歧的 WebRTC fork 迁移到模块化架构：

1. **Shim Layer（垫片层）**：应用代码与 WebRTC 实现之间的代理 API，统一、版本无关
2. **Dual-Stack**：同时构建 legacy 和 latest 两个 WebRTC 版本
3. **Automated Renamespacing**：脚本系统重写每个 C++ namespace（`webrtc::` → `webrtc_latest::` / `webrtc_legacy::`）
4. **Runtime Flavor Dispatch**：基于全局配置标志在运行时分发到正确版本

### 工程成果

- **38 MB** → **5 MB**：重复导致的二进制大小增加减少 87%
- 成功 A/B 测试每个上游新版本后再推送
- 持续与上游保持同步

## 开源策略

Meta 通过双栈架构解决了 monorepo 环境下的开源维护难题：
- 不再需要一次性大版本升级
- 可以在同一进程空间运行两个版本
- 保持了与社区上游的持续同步

## 关联

- [[WebRTC]] — 核心开源项目
- [[双栈架构]] — 工程架构模式
- [[Monorepo]] — 开发环境
- [[开源社区]] — 参与方式
- [[sources/2026-04-09-meta-webrtc-modernization]] — 原始工程文章
