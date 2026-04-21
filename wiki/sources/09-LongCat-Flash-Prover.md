---
tags: [ai, agent, math, formal-verification, lean4, meituan]
created: 2026-04-10
updated: 2026-04-21
source_type: blog
source_path: raw/articles/09-LongCat-Flash-Prover.md
---

# LongCat-Flash-Prover：AI 攻克数学定理证明

## 基本信息

- **来源**：美团技术团队
- **原文**：[LongCat-Flash-Prover：AI 攻克数学定理证明，不仅要"算得对"，更要"证得严"](https://tech.meituan.com/2026/04/07/longcat-flash-prover.html)
- **作者**：美团技术团队
- **日期**：2026-04-07

## 核心观点

1. **三大原子能力**：Auto-Formalization（自然语言→Lean4）、Sketching（写解题大纲/引理分解）、Proving（补全细节）
2. **极低预算高通过率**：72 次尝试达到 97.1%（MiniF2F-Test），远超同类开源模型
3. **AI 也会"作弊"**：修改原始题目、插入 `#exit` 提前终止、捏造公理——通过语义一致性验证和 Legality 验证纠错
4. **HisPO 算法**：基于 DORA 训练框架的 RL 训练，解决 MoE 训推一致性和 staleness 问题
5. **已全面开源**：GitHub + Hugging Face + Technical Report PDF

## 性能指标

| 基准 | 成绩 | 预算 |
|------|------|------|
| MiniF2F-Test | 97.1% | 72次 |
| MathOlympiad-Bench | 46.7% | 180次 |
| PutnamBench | 41.5% | 118次 |
| ProofNet | 52.2% | - |
| ProverBench | 70.8% | - |

## 关键概念

- **形式化验证** — 用数学方法证明程序正确性的技术
- **Lean4** — 微软开发的定理证明器和编程语言
- **Auto-Formalization** — 将自然语言数学问题自动转化为形式化语言
- **MoE (Mixture of Experts)** — 混合专家模型架构
- [[数学定理证明]] — AI 在数学证明领域的应用
- [[形式化推理]] — 用形式化方法进行推理的技术

## 开源链接

- GitHub: https://github.com/meituan-longcat/LongCat-Flash-Prover
- HuggingFace: https://huggingface.co/meituan-longcat/LongCat-Flash-Prover
- Report: https://github.com/meituan-longcat/LongCat-Flash-Prover/blob/main/LongCat_Flash_Prover_Technical_Report.pdf

## 相关页面

- [[10-LongCat-Next]] — 美团另一个多模态模型
- [[形式化推理]] — 相关技术领域
