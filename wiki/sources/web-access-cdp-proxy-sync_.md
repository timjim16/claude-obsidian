---
title: "Web-Access CDP Proxy 脚本同步记录"
date: 2026-03-30
type: devlog
source: raw/articles/web-access-cdp-proxy-sync_.md
tags: [CDP, Chrome, proxy, web-access, OpenClaw]
---

# Web-Access CDP Proxy 脚本同步记录

## 摘要

- **背景**：旧版 CDP proxy 脚本存在并发连接导致 Chrome 授权弹窗异常的问题
- **核心修复**：新增 `connectingPromise` 单例锁，防止多个请求同时触发 `connectChrome()` 并发抢占 CDP 连接
- **改动文件**：`check-deps.sh`（改用 `/targets` 判断、用 `connect-timeout 5` + `max-time 8` 替代 `sleep 1` 轮询）、`cdp-proxy.mjs`（连接复用机制）
- **验证结果**：node ok (v24.14.0)、chrome ok (port 9222)、proxy ready

## 关键洞察

1. **并发连接是 CDP proxy 的常见陷阱**：多个请求同时触发连接会抢占授权弹窗，导致异常或反复断连重连
2. **单例锁模式解决并发问题**：用 `connectingPromise` 复用连接流程，确保同一时刻只有一个连接在运行

## 相关页面

- [[web-access]] — Web 访问 skill
- [[Chrome-DevTools]] — CDP 相关
