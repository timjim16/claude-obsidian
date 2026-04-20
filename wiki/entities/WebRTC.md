---
title: "WebRTC"
created: 2026-04-09
updated: 2026-04-09
type: entity
tags: [OpenSource, RealTimeCommunication, C++, Library, Meta]
sources:
  - "[[sources/2026-04-09-meta-webrtc-modernization]]"
---

# WebRTC

> 开源实时通信库，Meta 通过双栈架构解决 fork 陷阱，实现持续升级

## 简介

WebRTC（Web Real-Time Communication）是一个开源的实时通信项目，提供浏览器和移动应用进行音频/视频通信的 API。Google 是主要推动者，但 WebRTC 也被 Meta 等公司内部深度定制使用。

## Meta 的 WebRTC 应用场景

- Messenger / Instagram 视频聊天
- 低延迟云游戏 (Cloud Gaming)
- Meta Quest VR 投射
- 服务全球数十亿用户

## Meta 的 Fork 陷阱与解决

### 问题

内部 fork 随时间与上游分叉，导致：
- 无法获取社区安全更新
- 合并上游新功能成本极高
- 特性积累使维护负担指数增长

### Meta 的解决方案

**双栈架构（Dual-Stack Architecture）**：
- 在同一进程空间同时运行 legacy 和 latest 两个 WebRTC 版本
- Shim Layer 统一 API 层，按配置在运行时分发
- Automated Renamespacing 解决 C++ ODR 符号冲突

**关键数字**：原 duplicating call orchestration library 会增加 38 MB → Shim Layer 只增加 5 MB（-87%）

## 关联

- [[Meta]] — 使用方和工程方案提供方
- [[双栈架构]] — 核心工程模式
- [[Monorepo]] — Meta 的代码管理模式
- [[sources/2026-04-09-meta-webrtc-modernization]] — 原始工程文章

## 标签说明

- 此条目经由 Meta 工程案例引入，符合"2+ 来源或核心主题"阈值
