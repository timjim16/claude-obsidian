---
title: "Making Turborepo 96% faster - 摘要"
date: 2026-03-21
type: summary
source: raw/articles/Turborepo-96%-Faster-Summary_.md
tags: [turborepo, performance, ai-agent, rust, monorepo]
---

# Making Turborepo 96% faster - 摘要

> 作者：Anthony Shew | Vercel Blog

## 摘要

- **核心成果**：8 天时间，通过 AI Agent + Vercel Sandbox + 人类判断的协作模式，将 Turborepo 任务图计算速度提升 81-96%
- **关键技术**：LLM 友好的 Profile 格式（turborepo-profile-md crate）、迭代优化循环、源代码作为反馈机制
- **性能数据**：~1000 包仓库优化前 8.1s → 优化后 0.716s（91% 提升）；Time to First Task 提升 11 倍
- **Agent 协作模式**：Agent 规划 → 生成 profile → 人类审核 → Agent 实现 → hyperfine 基准验证 → 提 PR → 重复
- **核心发现**：Agent 没有独立完成工作，人类主导了方向、决策和策略调整，源码是最强纠错机制

## 关键洞察

1. **数据格式决定优化质量**：将 Chrome Tracing JSON 转为 Markdown 格式后，Agent 优化建议质量大幅提升——好的数据格式是人机协作的关键
2. **人机协作范式**：Sandbox 做精确测量、源代码做反馈、人类做决策、AI Agent 执行——各司其职的协作流程
3. **估计无 Agent 需 2 个月**：这个案例证明了 AI Agent 在性能优化领域的巨大潜力

## 相关页面

- [[Turborepo]] — 构建工具
- [[多智能体协作模式]] — 协作模式
- [[AI-Agent]] — AI Agent 应用
