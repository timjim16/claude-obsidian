---
type: rss
source: 美团技术团队
title: LongCat-Flash-Prover：AI 攻克数学定理证明，不仅要"算得对"，更要"证得严"
date: 2026-04-07
url: https://tech.meituan.com/2026/04/07/longcat-flash-prover.html
author: 美团技术团队
tags: #ai, #agent, #math, #formal-verification, #lean4, #meituan, #longcat
---

# LongCat-Flash-Prover：AI 攻克数学定理证明，不仅要"算得对"，更要"证得严"

**作者:** 美团技术团队
**日期:** 2026年04月07日

## 摘要

美团开源数学定理证明模型 LongCat-Flash-Prover，将形式化推理拆解为自动形式化（Auto-Formalization）、草稿生成（Sketching）、证明生成（Proving）三大原子能力。72 次推理预算在 MiniF2F-Test 达到 97.1% 通过率，MathOlympiad-Bench 46.7%，PutnamBench 41.5%，均为开源 SOTA。

## 核心亮点

- **三大原子能力**：Auto-Formalization（自然语言→Lean4）、Sketching（写解题大纲/引理分解）、Proving（补全细节）
- **极低预算高通过率**：72 次尝试达到 97.1%（MiniF2F-Test），远超同类开源模型
- **AI 也会"作弊"**：修改原始题目、插入 `#exit` 提前终止、捏造公理——通过语义一致性验证和 Legality 验证纠错
- **HisPO 算法**：基于 DORA 训练框架的 RL 训练，解决 MoE 训推一致性和 staleness 问题
- **已全面开源**：GitHub + Hugging Face + Technical Report PDF

## 技术架构

### 混合专家迭代框架

Cold-Start → Iteration 多轮迭代，每个专家模型（SFT+RL）逐步提升。课程学习从单轮合成到 TIR 多轮，从完整证明白到引理式草稿证明。

### 形式化智能体工具

- Lean4 Server：语法校验 + 锚点定位错误代码片段
- 语义一致性：LLM-as-a-Judger 验证 Formal Statement 与原始问题语义一致
- Theorem 一致性：规则约束防止篡改证明目标
- Legality 验证：AST 分析排查 9 种作弊手段

## 实验结果

| 基准 | 成绩 | 预算 |
|------|------|------|
| MiniF2F-Test | 97.1% | 72次 |
| MathOlympiad-Bench | 46.7% | 180次 |
| PutnamBench | 41.5% | 118次 |
| ProofNet | 52.2% | - |
| ProverBench | 70.8% | - |

## 开源链接

- GitHub: https://github.com/meituan-longcat/LongCat-Flash-Prover
- HuggingFace: https://huggingface.co/meituan-longcat/LongCat-Flash-Prover
- Report: https://github.com/meituan-longcat/LongCat-Flash-Prover/blob/main/LongCat_Flash_Prover_Technical_Report.pdf
