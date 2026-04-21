---
tags: [hacker-news]
created: 2026-03-26
updated: 2026-04-21
source_type: Hacker News RSS
source_path: raw/articles/09-LightfeedExtractor.md
---

# LightfeedExtractor：LLM驱动的网页数据提取工具

## 基本信息

- **来源类型**: Hacker News
- **原文位置**: raw/articles/09-LightfeedExtractor.md
- **消化日期**: 2026-03-26
- **GitHub**: https://github.com/lightfeed/extractor

## 核心观点

- TypeScript实现的LLM数据提取工具
- 完整的数据提取流程：HTML清理 → markdown转换 → LLM调用 → JSON解析 → 错误恢复 → 模式验证
- 支持LangChain集成（OpenAI、Gemini、Claude、Ollama等）
- 内置浏览器自动化（Playwright）
- 通过 GitHub Actions 和 GitHub Pages 开源

## 关键概念

- [[LLM应用]] — 基于大语言模型构建的应用程序，利用 AI 能力处理和生成内容
- [[数据管道]] — 将数据从源头输送到目的地的自动化处理流程
- [[LangChain]] — 用于构建 LLM 应用的开发框架，提供工具和抽象层
- [[TypeScript开发工具]] — 使用 TypeScript 编写的开发者工具，提升类型安全性和开发体验
- [[网页抓取]] — 从网站提取结构化数据的技术

## 原文精彩摘录

> We got tired of rebuilding this stack for every project, so we extracted it into a library.

## 相关页面
