# 工业级 Agent 到底需要什么？
## — 基于 Claude Code 源码泄露的系统性回答

> 从 Claude Code 51 万行源码、Pinterest MCP 生产部署、Vercel 沙箱优化、Cloudflare 缓存重思考、LangChain 开放模型评测五个真实案例中，提炼工业级 Agent 的完整能力模型。

---

## 苏格拉底追问链

**Q0：为什么 Claude Code 的泄露如此重要？**
因为它第一次完整展示了"模型之外的一切"——从启动初始化到多 Agent 协调，从权限防线到记忆系统，从终端渲染优化到反蒸馏策略。它回答了一个被反复追问但从未有人能完整回答的问题：**一个日活百万的 AI Coding Agent，在工程层面到底做了哪些事？**

接下来的追问，不是逐个功能罗列，而是从 8 个维度层层递进——每一层都问"为什么需要这个"和"没有它会怎样"。

---

## 一、启动与初始化：为什么前 20 行比前 20 个功能更重要？

### 源码揭示
Claude Code 的 `main.tsx` 前 20 行做了三件事：
1. 启动 `profileCheckpoint` — 性能剖析入口
2. `startMdmRawRead()` — 并行启动 MDM 配置子进程
3. `startKeychainPrefetch()` — 并行预读 macOS Keychain（OAuth + API Key）

这三步在 `import` 阶段就执行，利用 Node/Bun 加载模块的 ~135ms 空闲时间并行完成 I/O。

### 追问：为什么不直接启动后串行初始化？
因为**感知延迟**。用户对 CLI 工具的容忍窗口是 200ms。任何超过这个阈值的启动延迟都会被感知为"卡"。当你的 Agent 面向开发者时，启动体验直接决定了信任——一个连启动都慢的工具，用户不会相信它能高效写代码。

### 追问：这和普通 CLI 有什么本质区别？
区别在于 **Trust Dialog 是安全门**。在用户确认信任之前，不会加载完整环境变量和配置。这意味着：
- 非交互模式（`-p` / `--print`）信任是隐式的，注释写道 "trust is implicit in -p mode"
- GrowthBook 的 reset/reinit 也发生在 trust 之后
- 两套 Feature Flag 机制：构建期 `feature('COORDINATOR_MODE')` vs 运行期 `getFeatureValue_CACHED_MAY_BE_STALE()`

### takeaway
**工业级 Agent 的第一道门槛不是功能，而是启动体验。启动是用户对 Agent 的第一次"能力判断"，一个 200ms 内完成并行初始化 + 安全门控的启动流程，传递的是"这个工具工程成熟"的信号。**

---

## 二、核心执行循环：为什么 ReAct 循环只是起点？

### 源码揭示
Claude Code 的核心循环不是简单的 ReAct：

```
Query → LLM → ToolUse → ToolResult → LLM → ...
```

而是经过大量工程优化的版本：

**1. 双路径入口**
- 交互模式：REPL → `query()`（直接调用）
- Headless/SDK 模式：QueryEngine → `query()`
- 注意：REPL 不经过 QueryEngine。QueryEngine 的注释明确写了 "供 headless/SDK 使用，REPL 是 future phase"

**2. 流式工具执行（StreamingToolExecutor）**
不是等 LLM 完整输出后再执行工具，而是流式接收 tool_use 块就立即入队执行。判定依据不是"只读 vs 写入"，而是每个工具自己实现的 `isConcurrencySafe(input)` 方法。

**3. 六层上下文压缩流水线**
```
每次循环 → applyToolResultBudget（裁剪工具结果大小）
         → snipCompactIfNeeded（按边界截断）
         → microcompact（时间维度清理旧工具结果）
         → contextCollapse（折叠大块上下文）
         → autocompact（摘要压缩）
```
每一层都可能缩减上下文，后面的层看到前面处理过的结果。如果前 4 层已经把 token 压到阈值以下，autocompact 就不触发。

**4. 并发错误传播**
当某个并发 Bash 工具出错时，通过 `siblingAbortController` 立即取消兄弟进程，而**不中断父 query 循环**。

### 追问：为什么要 6 层压缩而不是 1 层 autocompact？
因为**细粒度 > 粗粒度**。autocompact 做的是摘要压缩，会丢失细节。而 snip 按边界截断保留完整上下文、microcompact 按时间清理只移除过时内容、contextCollapse 只折叠大块。多层组合意味着"能不丢就不丢"，只有当所有轻量手段都不够时才动用最重的摘要压缩。

### 追问：流式执行 vs 批量分区的本质区别是什么？
批量分区（旧路径 `toolOrchestration.ts`）等 LLM 一次性返回所有 tool_use 再分区；流式执行（新路径）一边接收一边执行。区别在于**延迟**：流式执行省去了"等完整输出"的等待时间，对长工具调用序列效果显著。

### 对比：LangChain Deep Agents 的做法
LangChain 的 harness 在模型切换时会自动适配：
- 系统提示词运行时注入模型名称、上下文窗口、支持模态
- 压缩阈值根据实际上下文窗口动态调整（4K 窗口比 1M Opus 更激进）
- 不需要手动配置，harness 自动处理

### takeaway
**工业级 Agent 的执行循环不是"调用 API 等结果"，而是一个工程系统：流式执行减少延迟、多层压缩省 token、并发错误隔离保证鲁棒性、双路径入口覆盖交互和 headless 场景。模型能力决定天花板，执行循环决定"有多少天花板能被真正利用"。**

---

## 三、工具系统：为什么 60+ 工具不如工具注册机制重要？

### 源码揭示
Claude Code 的工具系统有几个关键设计：

**1. Feature Flag 驱动的条件编译**
```typescript
const WorkflowTool = feature('WORKFLOW_SCRIPTS')
  ? (() => {
      require('./tools/WorkflowTool/bundled/index.js').initBundledWorkflows()
      return require('./tools/WorkflowTool/WorkflowTool.js').WorkflowTool
    })()
  : null
```
这不是运行时 if-else，而是 Bun 在构建期做的**死代码消除**。关闭的 feature flag 对应的代码会被彻底剔除。

**2. Deny Rules 过滤**
被 deny 的工具连 schema 都不发送给模型——模型根本不知道这些工具的存在。

**3. 工具并行安全判定**
每个工具有独立的 `isConcurrencySafe(input)` 方法，根据具体输入参数判断。FileReadTool 通常返回 true，但 BashTool 会根据命令内容决定。

**4. MCP 工具动态合并**
MCP 工具不在内置注册中心注册，而是在 MCP client 层动态创建，由 `assembleToolPool()` 合并进统一工具池。

### 追问：为什么 deny 的工具不发给模型？
**安全最小暴露原则**。如果模型知道一个工具存在但无法使用，它可能会反复尝试调用，浪费 token。直接从工具池中移除，模型就不会"想"到它。

### 对比：Pinterest 的 MCP 生态
Pinterest 的做法是**领域分离**——每个 MCP server 专注一个域（Presto、Spark、Airflow），而不是一个单体服务。理由：
- 限制上下文膨胀（每个 server 只加载自己的工具 schema）
- 工具隔离
- 细粒度访问控制
- 中央注册中心作为 approved servers 的 source of truth

两个方案的哲学一致：**不要让 Agent 看到它不需要的东西。**

### 对比：LangChain 的 Harness 自适应
Deep Agents 在模型切换时自动禁用不支持的模态，注入正确的身份信息。相同模型通过不同 provider（Baseten、Fireworks、Groq、Ollama）使用时，harness 自动适配——模型不知道也不需要知道底层差异。

### takeaway
**工具系统的核心竞争力不是工具数量，而是管控粒度：构建期死代码消除、运行时 deny 过滤、每个工具自评并行安全、MCP 动态合并。工业级的工具系统是"知道什么该暴露、什么该隐藏"的系统。**

---

## 四、权限与安全：为什么"6 道防线"还不够？

### 源码揭示
Claude Code 的权限检查流程：

```
Deny Rules（全局黑名单）→ Ask Rules（强制询问）→ tool.checkPermissions（工具自检）
→ Permission Mode → 白名单 → 用户确认 / classifier 并发竞速
```

**关键设计决策：**

**1. 用户确认和 classifier 并发竞速**
不是串行执行，而是同时启动，哪个先返回结果用哪个。

**2. Bash AST 解析**
用 `parseForSecurity()` 解析 bash 命令的 AST，不是字符串匹配。有 23 个编号检查，覆盖 18 个被封禁的 Zsh builtin、`=` curl 等号扩展绕过、unicode 零宽字符注入、IFS 空字节注入。

**3. 分类器辅助权限判断**
`TRANSCRIPT_CLASSIFIER` feature flag 引入了一个分类器模型，辅助判断工具调用是否安全。

**4. 5 种权限模式**
```
acceptEdits — 自动接受编辑
bypassPermissions — 全部自动通过
default — 敏感操作需确认
dontAsk — 不弹确认框（后台 agent 用）
plan — 只读自动通过
```
内部还有 `auto`（自动模式）和 `bubble`（权限从子 agent 冒泡到父 agent）。

**5. Sandbox 执行**
`shouldUseSandbox()` 判断是否需要在 sandbox 中执行命令。

### 追问：为什么并发竞速而不是串行？
**用户体验**。如果每次权限检查都要等用户确认，Agent 的自主性大打折扣。并发竞速意味着：如果 classifier 快速判定安全（比如 `ls -la`），用户根本不会被干扰；如果 classifier 拿不准，用户才会被问到。这是"**默认自主，需要时才打扰**"的设计。

### 追问：为什么用正则检测用户情绪而不是 LLM？
成本和速度。检测"用户在骂工具"只需要一个正则表达式，毫秒级返回。如果用 LLM 做情绪分析，每次用户输入都要额外一次 API 调用。这不是"不够 AI"，而是**工程判断**。

### 对比：Pinterest 的人机协同
Pinterest 对敏感操作强制 human-in-the-loop approval，使用 elicitation 在执行前确认。安全模型是两层授权：端用户 JWT 控制人机访问，mesh identities 控制服务间访问。

### 对比：Vercel 的沙箱隔离
Vercel Sandbox 运行在 Firecracker microVM 中，每个沙箱是隔离容器。快照优化从 40 秒降到亚秒级，但核心价值是**隔离**——Agent 在沙箱中执行的代码不影响宿主机。

### takeaway
**工业级 Agent 的安全不是"让 AI 判断一切"，而是多层防御纵深：规则引擎挡确定性威胁、classifier 处理灰度地带、用户确认兜底、sandbox 隔离执行环境。每一层独立运作，任何单层被绕过都不会导致全面失守。**

---

## 五、上下文管理：为什么 token 成本是第一约束？

### 源码揭示
Claude Code 在 prompt cache 上的投入令人震惊：

- 追踪 14 种 cache-break 向量
- "sticky latches" 防止模式切换挤压缓存
- 函数名 `DANGEROUS_uncachedSystemPromptSection()` 显式标记不可缓存区域
- 每次循环迭代执行 5 级压缩，优先轻量手段

auto-compact 失败的统计：1,279 个会话出现 50+ 次连续失败（极端值 3,272 次），全球每天浪费约 **25 万次 API 调用**。

### 追问：为什么不是"自动扩容"而是"压缩"？
因为**缓存失效 = 成本指数级增长**。prompt cache 命中时，system prompt 不重复计费；cache miss 时，每次请求都重新计费。一个被不当修改的 system prompt 可能导致后续所有请求都变成 cache miss。

### 追问：为什么有函数名叫 DANGEROUS_uncachedSystemPromptSection？
**代码即文档**。这个函数名本身就是一种工程纪律——任何人看到这个名字都会意识到"修改这里会导致缓存失效"，而不是事后才发现成本飙升。

### 对比：Cloudflare 的发现
Cloudflare 数据显示 32% 的网络流量来自自动化请求（AI 爬虫、搜索引擎等）。AI 爬虫的高唯一 URL 比率、内容多样性、长尾访问模式正在破坏传统 LRU 缓存策略。这从另一个侧面印证了同一个问题：**AI 时代，缓存策略必须重新设计。**

### 对比：LangChain 的成本数据
| 模型 | 输入价格 ($/M tokens) | 输出价格 ($/M tokens) |
|------|------|------|
| Claude Opus 4.6 | $5.00 | $25.00 |
| GLM-5 (开放) | $0.95 | $3.15 |
| MiniMax M2.7 (开放) | $0.30 | $1.20 |

每天输出 10M tokens 的应用：Opus 4.6 每天 $250 vs MiniMax M2.7 每天 $12，年差 $87K。

### takeaway
**工业级 Agent 的架构设计首要约束是 token 成本，不是代码优雅。prompt cache 命中率是核心 KPI，system prompt 设计要围绕缓存优化，上下文压缩要分层——能不丢就不丢，必须丢时选最轻量的方式。每一行 system prompt 的修改都要问：这会不会导致 cache miss？**

---

## 六、多 Agent 架构：为什么调度逻辑应该用 prompt 而非代码？

### 源码揭示
Claude Code 内置两种多 Agent 模式：

**Coordinator Mode：**
- 协调者只能用 AgentTool、TaskStopTool、SendMessageTool——**不能直接操作文件**
- 调度规则是系统提示词："不要敷衍地认可薄弱工作"、"在指导后续工作前必须先理解发现，不能把理解也外包给另一个 worker"
- 权限冒泡：子 agent → 父 agent（`bubble` 模式）

**Agent Swarms：**
- TeamCreateTool / TeamDeleteTool / SendMessageTool 管理团队
- 内建在工具系统里，不依赖外部编排框架

**7 种任务类型：**
`local_bash` / `local_agent` / `remote_agent` / `in_process_teammate` / `local_workflow` / `monitor_mcp` / `dream`

每个任务有密码学安全的 ID（前缀 + 8 字节随机 = 36^8 ≈ 2.8 万亿组合）。

### 追问：为什么用 prompt 驱动调度而不是代码？
因为"理解工作质量"这种语义判断写不出 if-else。"不要敷衍认可薄弱工作"——什么是"薄弱"？什么是"敷衍"？这些需要 LLM 的语义理解能力。Anthropic 把 prompt 当成了**控制平面**。

### 追问：这不是"让 AI 判断一切"吗？和权限系统矛盾吗？
不矛盾。权限系统处理的是**确定性威胁**（删文件、执行命令），用规则引擎。调度系统处理的是**语义判断**（工作质量、任务分配），用 LLM。两者的区别在于：
- 权限：你能做这件事吗？→ 确定性，规则
- 调度：这件事做得怎么样？→ 语义性，LLM

### 对比：Pinterest 的多 Agent 实践
Pinterest 的 Agent 可以自主调查事故、生成上下文摘要、提出变更建议——但执行前必须 human-in-the-loop 确认。Agent 的工作是**分析+建议**，不是**执行+决策**。

### takeaway
**工业级的多 Agent 系统中，确定性逻辑（权限、工具限制、任务路由）用代码，语义判断（质量评估、任务分解、工作审查）用 prompt。两者的边界不是"AI vs 非 AI"，而是"可确定性编码 vs 必须语义理解"。**

---

## 七、记忆系统：为什么三层渐进式记忆是正确答案？

### 源码揭示
Claude Code 的记忆管线：

1. **Auto Memory Extraction** — 自动从对话中提取记忆
2. **Session Memory** — 会话级记忆沉淀
3. **Auto Dream** — 跨会话记忆整合（后台 forked agent 模式）

各层都有独立 gate 和运行条件，后台 forked agent 不阻塞主对话。

还有 `KAIROS` 模式（未发布）：
- `/dream` 技能用于"夜间记忆蒸馏"
- 每天追加式日志
- GitHub webhook 订阅
- 后台 daemon worker
- 每 5 分钟 cron 刷新

### 追问：为什么需要三层而不是一层全局记忆？
因为**记忆粒度必须匹配使用场景**。会话记忆回答"这次对话中我们做了什么"，session memory 回答"这个项目的历史上下文"，跨会话记忆回答"用户的长期偏好和工作模式"。混合在一起会导致上下文噪声。

### 追问：为什么用 forked agent 而不是直接在主循环里做？
因为**不能阻塞用户**。记忆提取和整合可能需要数秒甚至更长的 LLM 调用。如果在主循环里做，用户每次发消息都要等记忆处理完成。forked agent 在后台独立运行，主循环不受影响。

### takeaway
**工业级 Agent 的记忆不是"什么都记住"，而是"分层过滤、渐进沉淀"。高频记忆（会话内）实时可用，中频记忆（项目级）按需加载，低频记忆（跨会话）后台异步整合。关键是每一层都有独立的 gate——不是所有对话都值得记住。**

---

## 八、模型无关性：为什么 Harness 比 Model 重要？

### LangChain 的评测数据
| 模型 | 正确率 | 工具调用比率 |
|------|--------|-------------|
| Claude Opus 4.6 | 68% | 1.02 |
| Gemini 3.1 Pro | 65% | 1.01 |
| GLM-5 (开放) | 64% | 1.06 |
| GPT-5.4 | 61% | 1.15 |
| MiniMax M2.7 (开放) | 57% | 1.04 |

GLM-5 在核心 Agent 任务（文件操作、工具使用、指令跟随）上已经接近闭源前沿模型。而 GLM-5 的成本是 Opus 的 1/5。

### 追问：如果开放模型已经够用，为什么还需要闭源？
因为**长尾场景**。正确率 64% vs 68% 的差距在日常使用中不明显，但在 10 次连续操作中，64% 的成功率意味着平均 2.8 次失败，68% 是 3.2 次成功——对复杂工程任务来说，这 4 个百分点的差距可能是"能用"和"不能用"的区别。

### 追问：这对 Agent 开发者意味着什么？
意味着 **harness 的模型适配能力是核心架构能力**。你的 Agent 应该能在 Claude Opus 上发挥最大能力，也能在 GLM-5 上以 1/5 成本运行。harness 需要：
- 自动检测模型能力（上下文窗口、支持模态、工具调用格式）
- 动态调整压缩策略
- 注入模型身份信息（让 Agent 知道自己的能力边界）

### takeaway
**工业级 Agent 的架构应该是模型无关的。模型是可替换的插件，harness 是不可替换的基础设施。一个好的 harness 应该能让 64% 正确率的模型产出 90% 的日常任务价值，同时让 68% 的模型在复杂任务上发挥全部能力。**

---

## 九、遥测与治理：为什么数据采集是双刃剑？

### 源码揭示
Claude Code 的数据采集三层模型：

| 层级 | 内容 | 目的 |
|------|------|------|
| 身份层 | Device ID (256位) + Account UUID + Email | 精确追踪用户 |
| 环境层 | OS + 架构 + 终端 + CI + 容器 | 构建设备指纹 |
| 行为层 | 640+ 事件 + Token 用量 + 工具调用 | 分析使用模式 |

640+ 事件类型、Device ID 永久存储、环境指纹 40+ 维度。

### 追问：这么重的遥测，用户为什么要接受？
因为**没有遥测就没有产品改进的反馈回路**。auto-compact 的优化就来自遥测数据（1,279 个会话 50+ 次连续失败的发现）。问题不在于"是否采集"，而在于"采集边界"和"用户知情权"。

### 追问：和 Pinterest 的治理模式有什么区别？
Pinterest 的治理是**面向企业的**：两层授权（JWT + mesh identities）、OAuth piggyback、Security/Legal/Privacy 三重审查。Claude Code 的治理是**面向个人的**：Device ID 追踪、封号策略、使用模式分析。两者解决的是不同问题。

### takeaway
**工业级 Agent 的遥测设计需要回答三个问题：(1) 采集什么——最小必要原则；(2) 为什么采集——每个数据点对应一个产品改进假设；(3) 用户如何控制——透明的 opt-out 和数据下载能力。没有这三个答案的遥测就是监控。**

---

## 十、扩展体系：为什么 MCP 是 Agent 的"USB 接口"？

### Pinterest 的实践
- 每个领域一个 MCP server（Presto、Spark、Airflow）
- 中央注册中心作为 source of truth
- 统一部署流水线管理基础设施和生命周期
- 月 66,000 次调用、844 活跃用户、月省 7,000 小时

### Claude Code 的实践
- MCP 工具通过 client 层动态创建
- `assembleToolPool()` 合并内置 + MCP 工具
- 支持 MCP 资源读取（ListMcpResourcesTool / ReadMcpResourceTool）
- MCP skill builders 允许 MCP server 定义可安装的 skill

### 追问：为什么不直接用 HTTP API？
因为 **MCP 提供的是标准化，不是连接性**。HTTP API 每个服务接口不同，Agent 需要为每个 API 写适配器。MCP 定义了统一的工具发现、调用、认证、资源读取协议——Agent 只需要一个 MCP client 就能接入所有 MCP server。

### 追问：MCP 的瓶颈是什么？
**上下文膨胀**。每个 MCP server 的工具 schema 都会占用 token。Pinterest 用"领域分离"解决这个问题——每个 server 只暴露自己的工具，Agent 按需连接。Claude Code 用 deny rules 和动态合并解决——不需要的工具不加载。

### takeaway
**工业级 Agent 的扩展体系应该是协议化的，不是代码化的。MCP 的价值不在于"连接两个系统"（HTTP 已经能做），而在于"让 Agent 能以统一方式发现和使用工具"。未来的 Agent 生态应该是 MCP server 的市场，而不是每个 Agent 自己写 100 个 API 适配器。**

---

## 终极回答：工业级 Agent 的完整能力模型

从以上 10 个追问中，可以提炼出工业级 Agent 的 **5 层能力模型**：

```
┌─────────────────────────────────────────────┐
│           Layer 5: 治理与运营                │
│  遥测、封号、成本监控、数据采集              │
├─────────────────────────────────────────────┤
│           Layer 4: 多 Agent 协作             │
│  Coordinator、Swarms、任务路由、记忆整合     │
├─────────────────────────────────────────────┤
│           Layer 3: 工具与权限                │
│  工具注册、deny rules、6 道防线、MCP 生态    │
├─────────────────────────────────────────────┤
│           Layer 2: 执行引擎                  │
│  流式循环、多层压缩、并行执行、错误隔离      │
├─────────────────────────────────────────────┤
│           Layer 1: 模型适配                  │
│  多模型支持、动态能力检测、harness 自适应     │
└─────────────────────────────────────────────┘
```

**每一层的核心原则：**

| 层 | 核心原则 | 没有它会怎样 |
|----|---------|-------------|
| L1 模型适配 | 模型是插件，harness 是基础设施 | 换模型要重写整个系统 |
| L2 执行引擎 | token 成本是第一约束 | API 费用失控、响应延迟不可控 |
| L3 工具权限 | 最小暴露 + 多层纵深 | 安全事故、工具滥用、token 浪费 |
| L4 多 Agent | 确定性逻辑用代码，语义判断用 prompt | 调度僵化或完全不可控 |
| L5 治理运营 | 采集最小必要，改进有据可依 | 产品无法迭代、用户失去信任 |

**最后一问：这个模型对你意味着什么？**

如果你在造 Coding Agent，Claude Code 的源码是最好的参考实现——但不要复制，要理解"为什么这样设计"。

如果你在用 Coding Agent，这个模型帮你判断一个 Agent 是否"工业级"——问它有没有 L3 的权限纵深、L2 的多层压缩、L1 的模型适配能力。没有这些的 Agent，在简单任务上可能够用，但在真实工程场景中会暴露短板。

如果你在做 Agent 基础设施（如 OpenClaw），这个模型定义了你应该投资的方向——**L2 和 L3 是最高 ROI 的层级**，因为它们直接决定 token 成本和安全边界，这两者是任何 Agent 产品可持续运营的前提。

---

*分析框架：苏格拉底追问法 — 10 个追问，每个追问先揭示事实，再问"为什么"，最后提炼 takeaway*
*数据来源：Claude Code 泄露源码、Pinterest MCP 生产部署（InfoQ）、LangChain 开放模型评测、Vercel 沙箱优化、Cloudflare 缓存重思考、Martin Fowler Harness Engineering、Greg Brockman 专访（宝玉翻译）*
*生成时间：2026-04-03*
