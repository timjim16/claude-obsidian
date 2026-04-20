---
tags: [agent, 多模态, 视觉, tokenization, 美团]
created: 2026-04-10
updated: 2026-04-10
source_type: blog
source_path: raw/articles/10-LongCat-Next.md
---

# LongCat-Next：原生多模态的离散 Token 架构

## 基本信息

- **来源**：美团技术团队
- **原文**：[美团发布原生多模态 LongCat-Next](https://tech.meituan.com/2026/04/02/longcat-next.html)
- **日期**：2026-04-02

## 核心观点

1. **DiNA（离散原生自回归架构）**：图像/语音/文本统一为离散 Token，同一个自回归模型建模——"视觉和语音成为 AI 的母语"
2. **理解与生成对称**：给定图像 Token 预测文字 Token = 理解；给定文字 Token 预测图像 Token = 生成。数学形式完全一致
3. **dNaViT 视觉分词器**：任意分辨率（不做缩放/裁剪）、8层残差向量量化、28倍像素压缩、解耦双轨解码器
4. **语义完备性**：离散 Token 同时承载高层语义和细粒度信息（颜色/纹理/空间结构），不是信息退化
5. **跨模态协同**：工具调用 τ²-Bench 73.68（SWE-Bench 43.0），TTS 中文 WER 1.90

## 三大发现

- **离散视觉没有天花板**：OmniDocBench 超越 Qwen3-Omni 和专用视觉模型 Qwen3-VL
- **理解与生成协同**：统一模型理解损失仅+0.006，生成损失-0.02
- **统一框架不损语言能力**：MMLU-Pro 77.02，C-Eval 86.80

## 关键概念

- [[上下文压缩]] — 离散 Token 是语义压缩的一种形式
- [[Multi-Agent]] — DiNA 架构本质是单一模型内的多模态 Agent
- [[具身智能与机器人]] — 多模态感知是具身智能的基础

## 性能指标

| 维度 | 指标 | 成绩 |
|------|------|------|
| 文本 | MMLU-Pro | 77.02 |
| 文本 | C-Eval | 86.80 |
| 工具调用 | τ²-Bench | 73.68 |
| 代码 | SWE-Bench | 43.0 |
| 图像理解 | MathVista | 83.1 |
| 音频 TTS | 中文 WER | 1.90 |

## 相关页面

- [[09-LongCat-Flash-Prover]] — 同一团队的形式化证明模型
- [[工业级AI-Agent]] — L2 执行引擎的 token 成本优化
