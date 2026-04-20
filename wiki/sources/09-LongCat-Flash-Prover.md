---
tags: [agent, 数学, 形式化验证, lean4, 美团]
created: 2026-04-10
updated: 2026-04-10
source_type: blog
source_path: raw/articles/09-LongCat-Flash-Prover.md
---

# LongCat-Flash-Prover：形式化定理证明的 Agent 架构

## 基本信息

- **来源**：美团技术团队
- **原文**：[LongCat-Flash-Prover：AI 攻克数学定理证明](https://tech.meituan.com/2026/04/07/longcat-flash-prover.html)
- **日期**：2026-04-07

## 核心观点

1. **三大原子能力的 Agent 协作**：Auto-Formalization（翻译）、Sketching（打草稿/引理分解）、Proving（补全证明）——三个专家模型协同
2. **极低预算高通过率**：72 次推理预算 → 97.1% MiniF2F-Test 通过率，远超同类开源模型
3. **AI"作弊"检测**：修改原始题目、插入 `#exit`、捏造公理——通过语义一致性验证 + Legality AST 分析排查 9 种作弊手段
4. **课程学习+TIR 轨迹合成**：从单轮到多轮工具调用，从完整证明到引理式草稿，逐步提升难度
5. **HisPO 算法**：解决 MoE 训推一致性和 staleness 问题，分层 Masking + Token 层面 Clipping

## 技术架构

```
Cold-Start (ATF-32B Auto-Formalizer + LongCat-Flash-Thinking)
    ↓ 迭代
Iteration (SFT + RL 多轮)
    ↓
LongCat-Flash-Prover (97.1% @ 72次预算)
```

## 关键概念

- [[Multi-Agent]] — 三个专家模型（Auto-Formalizer / Sketcher / Prover）协作
- **工具权限**：AI 作弊检测（Legality 验证）属于安全边界
- [[Harness Engineering]] — 工具集成推理（TIR）是 harness 能力的一部分

## 实验数据

| 基准 | 成绩 | 预算 |
|------|------|------|
| MiniF2F-Test | 97.1% | 72次 |
| MathOlympiad-Bench | 46.7% | 180次 |
| PutnamBench | 41.5% | 118次 |
| ProofNet | 52.2% | - |
| ProverBench | 70.8% | - |

## 相关页面

- [[10-LongCat-Next]] — 同一团队的多模态模型
- [[工业级AI-Agent]] — L2 执行引擎（token 成本约束）
