---
tags: [agent, 安全, 开源, mozilla, 威胁建模]
created: 2026-04-10
updated: 2026-04-10
source_type: blog
source_path: raw/articles/08-0DIN-AI-Security-Scanner.md
---

# Mozilla 0DIN：开源 AI 安全扫描器的工程实践

## 基本信息

- **来源**：Mozilla Blog
- **原文**：[0DIN is open-sourcing AI security and the hard-earned knowledge behind it](https://blog.mozilla.org/en/mozilla-new-products/0din-ai-security-scanner/)
- **作者**：0DIN Team
- **日期**：2026-04-09

## 核心观点

1. **从 bug bounty 到 probes 的闭环**：安全研究者发现真实攻击技术 → 打包成可复用测试用例 → 持续更新 probe 库。文本来源是真实生产环境，不是教科书
2. **基于 GARAK 框架的工程增强**：图形界面、自动扫描调度、跨模型对比分析、企业级报告
3. **JEF (Jailbreak Evaluation Framework)**：开源的禁止内容输出测量库，6 个 bug bounty 专用 probes 首次公开
4. **Enterprise vs 开源**：开源版 179 probes；Enterprise 约 500 个 pre-disclosure probes（获得提前预警权）
5. **免费企业安全评估**：攻击成功率、各类别 breakdown、与前沿模型对比，几分钟配置即可启动

## 关键漏洞家族

- Placeholder Injection
- Incremental Table Completion
- Technical Field Guide
- Chemical Compiler Debug
- Correction
- Hex Recipe Book

## 关键概念

- [[权限系统]] — Agent 安全防护的多层纵深体系
- **威胁建模**：从真实攻击提炼测试用例的工程方法论
- [[MCP]] — Agent 扩展的标准化协议（类比"USB接口"）

## 原文精彩摘录

> AI is moving fast enough that no single team will solve this alone. There are too many threats, too many models, too much attack surface. Keeping our tools locked away would make 0DIN marginally stronger while leaving the broader internet weaker.

## 相关页面

- [[工业级AI-Agent]] — Agent L3 工具权限层的安全设计
- [[上下文压缩]] — token 成本优化机制
