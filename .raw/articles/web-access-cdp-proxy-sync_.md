# Web-Access CDP Proxy 脚本同步记录

> 日期：2026-03-30

## 背景

`.openclaw/workspace/skills/web-access/` 下的 CDP proxy 脚本是旧版，存在并发连接导致 Chrome 授权弹窗异常的问题。已从 `.claude/skills/web-access/` 同步新版修复。

## 改动文件

### 1. `scripts/check-deps.sh`

| 旧版 | 新版 |
|------|------|
| 用 `/health` 判断 `connected:true` | 用 `/targets` 判断是否返回 JSON 数组 |
| 先检查 `/health` 再启动 proxy | 直接启动，已运行会自动跳过 |
| `sleep 1` 轮询，第 3 次才提示授权弹窗 | `connect-timeout 5` + `max-time 8`，给授权弹窗留够时间 |
| 第 2 次才提示授权 | 第 1 次就提示授权，用户更早感知 |

### 2. `scripts/cdp-proxy.mjs`

| 旧版 | 新版 |
|------|------|
| 每次 `connectChrome()` 都创建新连接 | 加了 `connectingPromise` 复用，防并发重复连接 |
| 无 | 连接失败时 `connectingPromise = null` 清理状态 |

## 核心修复

旧版 proxy 缺少**连接去重**，多个请求同时触发 `connectChrome()` 会并发抢占 CDP 连接，导致 Chrome 授权弹窗异常或反复断连重连。新版用 `connectingPromise` 做单例锁，确保同一时刻只有一个连接流程在运行。

## 验证结果

```
node: ok (v24.14.0)
chrome: ok (port 9222)
proxy: ready
```
