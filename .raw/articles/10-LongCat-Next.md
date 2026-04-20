---
type: rss
source: 美团技术团队
title: 美团发布原生多模态 LongCat-Next：当视觉和语音成为AI的母语
date: 2026-04-02
url: https://tech.meituan.com/2026/04/02/longcat-next.html
author: 美团技术团队
tags: #ai, #multimodal, #vision, #meituan, #longcat, #tokenizer, #agent
---

# 美团发布原生多模态 LongCat-Next：当视觉和语音成为AI的母语

**作者：** 美团技术团队
**日期：** 2026年04月02日

## 摘要

LongCat-Next 是美团开源的原生多模态大模型，核心创新：DiNA（离散原生自回归架构）+ dNaViT（离散原生分辨率视觉分词器）。将图像、语音、文本统一映射为同源离散 Token，用同一个自回归模型建模，实现"视觉和语音成为 AI 的母语"。

## 核心创新

### DiNA：离散原生自回归架构

所有模态统一为离散 Token，同一个自回归模型建模。理解与生成是同一数学问题的两端：
- 图像 Token → 文字 Token = 理解
- 文字 Token → 图像 Token = 生成

### dNaViT：离散原生分辨率视觉分词器

相当于语言模型的 tokenizer，把图像拆成"视觉词汇"：
- 原生任意分辨率（不做缩放/裁剪/填充）
- 8 层残差向量量化（RVQ），28 倍像素压缩
- 解耦双轨生成解码器：结构像素解码器 + 扩散像素细化器

### 语义对齐完备编码器（SAE）

解决"离散化必然损失信息"难题，多级 RVQ 逼近连续表示，离散 Token 同时支撑细粒度理解和高质量图像重建。

## 关键发现

1. **离散视觉没有天花板**：OmniDocBench 超越 Qwen3-Omni 和专用视觉模型 Qwen3-VL
2. **理解与生成协同**：统一模型理解损失仅+0.006，生成损失-0.02
3. **跨模态协同**：工具调用 τ²-Bench 73.68（SWE-Bench 43.0），音频 TTS 中文 WER 1.90

## 性能指标

| 维度 | 指标 | 成绩 |
|------|------|------|
| 文本理解 | MMLU-Pro | 77.02 |
| 文本理解 | C-Eval | 86.80 |
| 工具调用 | τ²-Bench 零售 | 73.68 |
| 代码 | SWE-Bench | 43.0 |
| 图像理解 | MathVista | 83.1 |
| 音频 TTS 中文 | WER | 1.90 |
| 音频 TTS 英文 | WER | 1.89 |
| 音频理解 | MMAU | 76.40 |

## 开源链接

- Paper: https://github.com/meituan-longcat/LongCat-Next/blob/main/tech_report.pdf
- GitHub: https://github.com/meituan-longcat/LongCat-Next
- HuggingFace: https://huggingface.co/meituan-longcat/LongCat-Next
- Demo: https://longcat.chat/longcat-next
