---
title: "Making Turborepo 96% faster - 摘要"
source: https://vercel.com/blog/making-turborepo-ninety-six-percent-faster-with-agents-sandboxes-and-humans
author: Anthony Shew
date: 2026-03-21
type: summary
tags: [turborepo, performance, ai-agent, rust, monorepo]
---

# Making Turborepo 96% faster - 摘要

## 核心观点

作者用 8 天时间，通过 AI 编码 Agent + Vercel Sandbox + 人类判断的协作模式，将 Turborepo 任务图计算速度提升 81–96%。这不是某一次大优化，而是一个可复制的迭代流程。

## 背景

每次 `turbo run` 都需要先构建任务图（分析依赖、决定执行顺序、启用缓存），这是纯开销。在 Vercel 1000+ 包的 monorepo 上，这个开销约 10 秒（M4 Pro Max），作者认为不可接受。

## 关键技术点

### Agent 的初步贡献
睡前启动 8 个后台 Agent，各自瞄准 Rust 代码库不同模块。第二天 3 个产出了可用 PR：
- **引用哈希替代克隆 HashMap**：~25% 减少
- **替换 twox-hash 为 xxhash-rust**：~6% 提升
- **用多源 DFS 替换不必要的 Floyd-Warshall 算法**

Agent 的典型失败模式：不会自 benchmark、过度聚焦第一个想法、追求微基准而非实际收益、不写回归测试。

### LLM 友好的 Profile 格式
受 Bun 启发，新增 `turborepo-profile-md` crate，将 Chrome Tracing JSON 转为 Markdown 格式的性能剖析——热点函数按 self-time 排序，调用树按 total-time 排序，单行可 grep。**同样的模型和数据，换了格式后 Agent 优化建议质量大幅提升。**

### 迭代循环
1. Agent 规划模式 → 生成 profile，定位热点
2. 人类审核优化方案
3. Agent 实现
4. hyperfine 基准验证
5. 提 PR
6. 重复

4 天产出 20+ 性能 PR，分三类：**并行化**（git index、glob、lockfile 解析）、**消除分配**（引用哈希、预编译 glob）、**减少系统调用**（批量 git 子进程 → gix-index）。

### 源代码即最佳反馈
代码库本身成为 Agent 最强的纠错机制——修正一次错误模式后，Agent 后续自动遵循；合并的改进直接提升未来对话质量。

### Vercel Sandbox 突破瓶颈
优化到 85% 后，MacBook 基准噪声过大。用 Vercel 临时 Linux 容器（无后台噪声）+ Zig 交叉编译，实现精确对比。在此基础上完成：
- 栈分配 git OID（OidHash），替代堆分配
- 移除 2021 年遗留的 .tar 回退逻辑，3 次系统调用 → 1 次
- HashMap::remove() 替代深拷贝

## 重要数据

| 仓库规模 | 优化前 | 优化后 | 提升 |
|---------|--------|--------|------|
| ~1,000 包 | 8.1s | 0.716s | **91%** |
| 132 包 | 1.9s | 0.361s | 81% |
| 6 包 | 0.676s | 0.132s | 80% |

- Time to First Task 提升 **11 倍**
- 估计无 Agent 至少需 **2 个月**

## 结论

Agent 没有独立完成工作——作者主导了 profiling 方向、优化选择、工具切换和策略调整。关键在于**流程设计**：让 Agent 消化友好的数据格式，人类做决策，源代码做反馈，Sandbox 做精确测量。这是一个人机协作的性能优化范式。
