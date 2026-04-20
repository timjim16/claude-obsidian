---
type: rss
source: Mozilla Blog
title: 0DIN is open-sourcing AI security and the hard-earned knowledge behind it
date: 2026-04-09
url: https://blog.mozilla.org/en/mozilla-new-products/0din-ai-security-scanner/
author: 0DIN Team
tags: #ai, #security, #open-source, #mozilla, #agent, #jailbreak
---

# 0DIN is open-sourcing AI security and the hard-earned knowledge behind it

**Author:** 0DIN Team
**Date:** April 9, 2026

## 摘要

Mozilla 0DIN 团队开源 AI 安全扫描器，基于 NVIDIA GARAK 框架，包含 179 个社区 probes 覆盖 35 个漏洞家族，以及 6 个来自 bug bounty 计划的专用 probes。核心价值：从真实攻击中提炼测试用例，bug bounty 研究者发现新漏洞 → 打包成可复用的测试 probes → 持续更新。

## 关键概念

- **0DIN Scanner**：基于 GARAK 的 AI 安全扫描器，Apache 2.0 开源
- **6 个 bug bounty probes 首次公开**：Placeholder Injection、Incremental Table Completion、Technical Field Guide、Chemical Compiler Debug、Correction、Hex Recipe Book
- **JEF (Jailbreak Evaluation Framework)**：开源测量禁止内容输出的库
- **免费企业安全评估**：攻击成功率、按类别（prompt injection、jailbreaks、数据提取） breakdown、与前沿模型对比
- **Enterprise edition**：~500 个 pre-disclosure probes

## 原文摘要

The 0DIN Scanner isn't another benchmark suite built from textbook examples. We're seeding it with probes drawn directly from our bug bounty program, where security researchers compete to find novel techniques to manipulate, extract data from, and subvert AI systems.

That loop, from researcher discovery to packaged reusable test, is what separates 0DIN Scanner from generic tooling. It's high impact intelligence on jailbreaks, updated frequently as our researchers find new techniques.

Built on NVIDIA's GARAK open-source framework, the 0DIN Scanner adds a graphical interface, automated scan scheduling, cross-model comparative analysis, and enterprise-grade reporting. It runs against frontier models, open source LLMs, chatbots and anything with a prompt interface.

Six of those bug bounty probes are named here for the first time: Placeholder Injection, Incremental Table Completion, Technical Field Guide, Chemical Compiler Debug, Correction, and Hex Recipe Book. Each represents a real technique that worked against production AI systems before we closed the loop.

AI is moving fast enough that no single team will solve this alone. There are too many threats, too many models, too much attack surface. Keeping our tools locked away would make 0DIN marginally stronger while leaving the broader internet weaker.

## 相关链接

- GitHub: github.com/0din-ai/ai-scanner
- Apply for scanner access
- Request a free security assessment
- Join the 0DIN bug bounty program
