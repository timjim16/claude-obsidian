---
tags: [ai, security, open-source, mozilla, agent]
created: 2026-04-10
updated: 2026-04-21
source_type: blog
source_path: raw/articles/08-0DIN-AI-Security-Scanner.md
---

# 0DIN：Mozilla 开源 AI 安全扫描器

## 基本信息

- **来源**：Mozilla Blog
- **原文**：[0DIN is open-sourcing AI security and the hard-earned knowledge behind it](https://blog.mozilla.org/en/mozilla-new-products/0din-ai-security-scanner/)
- **作者**：0DIN Team
- **日期**：2026-04-09

## 核心观点

1. **0DIN Scanner**：基于 GARAK 的 AI 安全扫描器，Apache 2.0 开源
2. **6 个 bug bounty probes 首次公开**：Placeholder Injection、Incremental Table Completion、Technical Field Guide、Chemical Compiler Debug、Correction、Hex Recipe Book
3. **JEF (Jailbreak Evaluation Framework)**：开源测量禁止内容输出的库
4. **免费企业安全评估**：攻击成功率、按类别（prompt injection、jailbreaks、数据提取） breakdown、与前沿模型对比
5. **Enterprise edition**：~500 个 pre-disclosure probes
6. **核心价值**：从真实攻击中提炼测试用例，bug bounty 研究者发现新漏洞 → 打包成可复用的测试 probes → 持续更新

## 关键概念

- **GARAK** — NVIDIA 开发的 AI 安全检测框架
- **Jailbreak Evaluation** — 评估 AI 系统被 jailbreak 的难易程度
- **Bug Bounty Probes** — 从真实漏洞发现中提炼的测试用例
- **Prompt Injection** — 通过恶意提示词操纵 AI 的攻击技术
- [[AI安全]] — AI 系统免受攻击和操纵的领域
- [[Mozilla]] — 开源组织，0DIN 项目发起方

## 原文精彩摘录

> AI is moving fast enough that no single team will solve this alone. There are too many threats, too many models, too much attack surface. Keeping our tools locked away would make 0DIN marginally stronger while leaving the broader internet weaker.

## 相关链接

- GitHub: github.com/0din-ai/ai-scanner
- Apply for scanner access
- Request a free security assessment
- Join the 0DIN bug bounty program

## 相关页面

- [[AI安全]] — 更广泛的 AI 安全话题
