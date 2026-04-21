---
tags: [ai, multimodal, vision, meituan, longcat, tokenizer]
created: 2026-04-10
updated: 2026-04-21
source_type: blog
source_path: raw/articles/10-LongCat-Next.md
---

# LongCat-Next：美团原生多模态大模型

## 基本信息

- **来源**：美团技术团队
- **原文**：[美团发布原生多模态 LongCat-Next：当视觉和语音成为AI的母语](https://tech.meituan.com/2026/04/02/longcat-next.html)
- **作者**：美团技术团队
- **日期**：2026-04-02

## 核心观点

1. **DiNA（离散原生自回归架构）**：所有模态统一为离散 Token，同一个自回归模型建模
2. **dNaViT（离散原生分辨率视觉分词器）**：原生任意分辨率，8 层残差向量量化，28 倍像素压缩
3. **语义对齐完备编码器（SAE）**：解决"离散化必然损失信息"难题
4. **理解与生成协同**：统一模型理解损失仅+0.006，生成损失-0.02

## 性能指标

| 维度 | 指标 | 成绩 |
|------|------|------|
| 文本理解 MMLU-Pro | 77.02 | |
| 文本理解 C-Eval | 86.80 | |
| 工具调用 τ²-Bench 零售 | 73.68 | |
| 代码 SWE-Bench | 43.0 | |
| 图像理解 MathVista | 83.1 | |
| 音频 TTS 中文 WER | 1.90 | |
| 音频 TTS 英文 WER | 1.89 | |
| 音频理解 MMAU | 76.40 | |

## 关键概念

- **DiNA** — 离散原生自回归架构，统一建模所有模态
- **dNaViT** — 离散原生分辨率视觉分词器
- **原生多模态** — 图像、语音、文本统一映射为同源离散 Token
- **RVQ (残差向量量化)** — 用于压缩视觉表示的技术
- [[多模态模型]] — 能处理多种模态（文本、图像、音频）的 AI 模型
- [[视觉分词器]] — 将图像转换为 token 的技术

## 开源链接

- Paper: https://github.com/meituan-longcat/LongCat-Next/blob/main/tech_report.pdf
- GitHub: https://github.com/meituan-longcat/LongCat-Next
- HuggingFace: https://huggingface.co/meituan-longcat/LongCat-Next
- Demo: https://longcat.chat/longcat-next

## 相关页面

- [[09-LongCat-Flash-Prover]] — 美团另一个数学定理证明模型
- [[多模态模型]] — 相关技术领域
