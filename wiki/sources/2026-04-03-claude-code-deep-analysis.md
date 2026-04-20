---
title: "Claude Code 源码泄露深度分析：Harness Engineering 的工程哲学"
source: 基于 51 万行泄露源码 + 多篇技术分析文章
author: 苏格拉底追问法分析
date: 2026-04-03
type: deep-analysis
tags: [ClaudeCode, HarnessEngineering, AI安全, Multi-Agent, 反蒸馏, 权限系统]
---

# Claude Code 源码泄露深度分析：Harness Engineering 的工程哲学

## 概述

Claude Code 源码被泄露到 npm 注册表后，技术社区对其 51 万行源码进行了深入分析。这次泄露暴露的远不止代码本身——是 Anthropic 的产品路线图、安全策略、对抗竞争的手段，以及他们如何把 LLM 从玩具变成工程系统的完整方法论。本分析采用苏格拉底追问法，层层递进至底层设计哲学。

## 第一问：泄露的到底是什么？

表面上是 Anthropic 员工操作失误导致 Claude Code 源码暴露。但真正被「泄露」的不止代码——是**产品路线图**、**安全策略**、**对抗竞争的手段**，以及他们如何把 LLM 从玩具变成工程系统的完整方法论。

代码可以重写，但产品方向、战略选择和设计哲学一旦暴露，竞争对手就有了**半年到一年的先发优势**。

**核心 takeaway：开源/泄露的最大风险从来不是代码本身，而是意图。**

## 第二问：Claude Code 到底是不是「LLM + 命令行包装」？

**不是。** 源码揭示的是一个完整的 Agent 操作系统：

### 架构真相

- **运行时**：基于 Bun（Anthropic 2025 年底收购），利用构建期死代码消除实现 feature flag 驱动的条件编译
- **UI**：React Ink 终端渲染，用了游戏引擎级别的优化（Int32Array 字符池、位掩码样式、合并光标移动的 patch optimizer）
- **工具系统**：60+ 内置工具 + MCP 动态工具，每个工具有独立的 `isConcurrencySafe(input)` 方法决定能否并行
- **核心循环**：ReAct 循环，但做了流式工具执行、自动上下文压缩（6 层压缩流水线）、max_output_tokens 恢复循环

### 追问：为什么要用 Bun 而不是 Node？

Bun 的 `feature()` 可以在**构建期**做死代码消除，而不是运行时 if-else。这意味着 Anthropic 可以用同一份源码编译出不同能力的版本——内部版、外部版、免费版、企业版——编译后就完全不可逆。

**takeaway：AI Agent 的核心竞争力不在模型，在 harness。模型是可替换的，harness 是不可逆的工程壁垒。**

## 第三问：权限系统的设计哲学是什么？

这是整个源码最值得学习的部分。权限检查不是一道墙，而是**多阶段竞速**：

```
deny rules → ask rules → 工具自检 → permission mode → 白名单 → 用户确认/classifier 并发竞速
```

### 关键发现

1. **被 deny 的工具连 schema 都不发给模型**——模型根本不知道这些工具的存在
2. **用户确认和 classifier 是并发竞速的**——哪个先返回用哪个，不是串行
3. **Bash 安全检查用 AST 解析**，不是字符串匹配——有专门的 `parseForSecurity()` 解析 bash AST
4. **针对 Zsh 有 23 个编号检查**——覆盖 18 个被封禁的 Zsh builtin、防止 `=curl` 等号扩展绕过、unicode 零宽字符注入、IFS 空字节注入
5. **引入分类器模型辅助权限判断**（TRANSCRIPT_CLASSIFIER feature flag）

### 追问：为什么不用统一的 LLM 来判断权限？

成本和延迟。正则和规则引擎在毫秒级返回，分类器也比完整推理便宜得多。Claude Code 的工程取向很明确：**不是所有问题都交给 LLM，传统规则系统在很多地方更可靠。**

甚至连用户情绪检测都用正则：`/\b(wtf|shit|so frustrating|this sucks)\b/`

**takeaway：最安全的 AI 系统不是「让 AI 判断一切」，而是「让 AI 和传统工程系统各司其职」。**

## 第四问：反蒸馏和反竞争手段暴露了什么？

### 反蒸馏（ANTI_DISTILLATION_CC）

开启后，Claude Code 会在系统提示词里插入**假工具定义**。如果有人抓包录制 API 调用拿去训练竞品模型，训练集就会混入伪造数据。

还有第二种机制：工具调用之间的文本先做摘要处理 + 签名，后续轮次通过签名恢复，抓包者只能拿到摘要。

### Undercover Mode

当 Claude Code 被用在非内部仓库时，**主动去除所有暴露 Anthropic 内部背景的信息**——不提代号、不提 Slack 频道、不提仓库名、甚至不提「Claude Code」这个词。注释写道：「There is NO force-OFF.」

### Native Client Attestation

API 请求先用 `cch=00000` 占位，在 JS 运行时之下用 Zig 原生栈替换为计算出的哈希值。服务端校验请求是否来自真正的 Claude Code 二进制。

### 追问：这些措施有效吗？

技术上是可绕过的——但这是「态度表达」而非「绝对防线」。Anthropic 想传达的是：**我们不欢迎蒸馏和第三方客户端。**

这暴露了一个更深层的行业真相：**AI 公司正在从「开放研究」转向「封闭生态」，安全名义下的锁定策略和传统 DRM 没有本质区别。**

**takeaway：AI 行业的护城河正在从「算法」转向「生态 + 封锁」。谁先建成封闭花园，谁就赢。**

## 第五问：数据采集和封号逻辑意味着什么？

### Claude Code 上报的数据

| 层级 | 内容 | 目的 |
|------|------|------|
| 身份层 | Device ID (256位) + Account UUID + Email + 指纹 | 精确追踪用户 |
| 环境层 | OS + 架构 + 终端 + CI + 容器 + 部署环境 | 构建设备指纹 |
| 行为层 | 640+ 事件 + Token 用量 + 工具调用 + 进程资源 | 分析使用模式 |

Device ID 是 256 位随机值，首次运行生成并永久存储，是所有事件上报的核心标识。

### 追问：这是正常的遥测还是监控？

边界在于意图。640+ 事件类型、环境指纹、行为模式分析——这套数据采集体系的粒度已经远超「改进产品」的需要。结合反蒸馏、反第三方客户端、封号逻辑，呈现出的是一个**完整的用户管控体系**。

**takeaway：免费/低价 AI 工具的真实成本是你的行为数据。当一家 AI 公司拥有你的完整使用画像时，「封号」不是惩罚，是「运营手段」。**

## 第六问：多 Agent 协作揭示了什么设计哲学？

Claude Code 内置两种多 Agent 模式：

### Coordinator Mode

- 协调者只能用 AgentTool、TaskStopTool、SendMessageTool——**不能直接操作文件**
- 工作者才能用 Bash/Read/Edit
- 调度规则不是硬编码的确定性流程，而是**系统提示词**：「不要敷衍地认可薄弱工作」、「在指导后续工作前必须先理解发现，不能把理解也外包给另一个 worker」

### Agent Swarms

- 通过 TeamCreateTool/TeamDeleteTool/SendMessageTool 管理团队
- 内建在工具系统里，不依赖外部编排框架

### 追问：为什么用 prompt 驱动而非代码驱动调度？

因为多 Agent 场景下需要的是**语义判断**，而非确定性流程。「理解工作质量」这种事写不出 if-else。Anthropic 把 prompt 当成了**控制平面**——提示词也是代码的一部分。

**takeaway：未来的 Agent 系统中，最复杂的逻辑不是用编程语言写的，而是用自然语言写的。prompt engineering 正在演变为「prompt programming」。**

## 第七问：上下文管理的 6 层压缩流水线说明了什么？

```
每次循环迭代 → applyToolResultBudget（裁剪工具结果大小）
             → snipCompactIfNeeded（按边界截断）
             → microcompact（时间维度清理旧工具结果）
             → contextCollapse（折叠大块上下文）
             → autocompact（摘要压缩）
```

每一层都可能缩减上下文，后面的层看到前面处理过的结果。如果前 4 层已经把 token 压到阈值以下，autocompact 就不触发。

还有 14 种 cache-break 向量追踪、sticky latches 防止模式切换挤压缓存、函数名 `DANGEROUS_uncachedSystemPromptSection()` 显式标记不可缓存区域。

### 追问：为什么花这么多精力在 prompt cache 上？

成本。auto-compact 失败的统计：1,279 个会话出现 50+ 次连续失败（极端值 3,272 次），全球每天浪费约 25 万次 API 调用。

Claude Code 的很多设计不是出于「代码优雅」，而是**围绕 prompt cache 命中率和 token 成本做取舍**。

**takeaway：在生产级 AI Agent 中，token 成本是第一约束。架构设计的首要目标不是「最优雅」，而是「最省 token」。**

## 第八问：这对 OpenClaw 和其他 Coding Agent 意味着什么？

从 Greg Brockman 专访和 Martin Fowler 的 Harness Engineering 文章可以看出：

- OpenAI 承认在「最后一公里可用性」上落后于 Anthropic
- Anthropic 企业市场份额从低位升至约 40%，OpenAI 从 50% 降至约 27%

### Martin Fowler 的 Harness Engineering 框架

- Agent = Model + Harness
- Harness 分两类：**Guides**（前馈控制，提高首次正确率）和 **Sensors**（反馈控制，帮助自纠错）
- 控制分两类：**Computational**（确定性、快速）和 **Inferential**（语义分析、非确定性）

### 对其他 Coding Agent 的启示

1. **Harness 比 Model 重要**——Skills 体系就是 Guide，工具权限就是 Sensor
2. **Computational 优先**——规则引擎、类型检查、结构测试比 LLM-as-judge 更可靠
3. **Prompt cache 是成本核心**——SYSTEM PROMPT 的设计要围绕缓存命中率优化
4. **多 Agent 调度可以用 prompt 驱动**——但需要配合硬编码的工具限制

## 终极追问：泄露事件对行业的意义

1. **信息不对称被打破**：之前只有 Anthropic 知道 Claude Code 怎么造的，现在所有人知道了
2. **feature flags 暴露产品路线**：KAIROS（自治型后台代理）、Agent Swarms、Auto Dream（跨会话记忆）——这些未发布的功能被提前曝光
3. **安全策略透明化**：反蒸馏、封号逻辑、数据采集——用户现在知道自己被监控的程度
4. **竞争格局加速**：所有 Coding Agent 厂商都可以参考这份「参考实现」来优化自己的产品
5. **信任危机**：Anthropic 误删数千 GitHub 仓库试图挽回，但「意外」本身就是对能力质疑

**最终 takeaway：在 AI 竞赛中，泄露的不只是代码，是整个行业的「底牌」。这场泄露可能比 Anthropic 想象的影响更深远——不是因为竞争对手会复制代码，而是因为所有人都看到了，一个真正工业级的 AI Agent 需要什么样的工程体系。**

## 原文精彩摘录

> **关于 Agent 核心竞争力：**
> 「AI Agent 的核心竞争力不在模型，在 harness。模型是可替换的，harness 是不可逆的工程壁垒。」

> **关于权限系统设计哲学：**
> 「最安全的 AI 系统不是『让 AI 判断一切』，而是『让 AI 和传统工程系统各司其职』。」

> **关于反蒸馏的态度表达：**
> 「技术上是可绕过的——但这是『态度表达』而非『绝对防线』。Anthropic 想传达的是：我们不欢迎蒸馏和第三方客户端。」

> **关于数据采集的真实成本：**
> 「免费/低价 AI 工具的真实成本是你的行为数据。当一家 AI 公司拥有你的完整使用画像时，『封号』不是惩罚，是『运营手段』。」

> **关于 prompt programming 的未来：**
> 「未来的 Agent 系统中，最复杂的逻辑不是用编程语言写的，而是用自然语言写的。prompt engineering 正在演变为『prompt programming』。」

> **关于 token 成本约束：**
> 「在生产级 AI Agent 中，token 成本是第一约束。架构设计的首要目标不是『最优雅』，而是『最省 token』。」

> **关于泄露的终极意义：**
> 「在 AI 竞赛中，泄露的不只是代码，是整个行业的『底牌』。这场泄露可能比 Anthropic 想象的影响更深远——不是因为竞争对手会复制代码，而是因为所有人都看到了，一个真正工业级的 AI Agent 需要什么样的工程体系。」

## 概念标签

[[ClaudeCode]], [[HarnessEngineering]], [[AI安全]], [[Multi-Agent]], [[反蒸馏]], [[权限系统]], [[MCP]], [[上下文压缩]], [[Token成本]]

---
*分析框架：苏格拉底追问法 — 每个发现追问「为什么」和「这意味着什么」*
*数据来源：Claude Code 泄露源码、掘金技术分析（3篇）、宝玉翻译（2篇）、Martin Fowler Harness Engineering、TechCrunch 报道*
