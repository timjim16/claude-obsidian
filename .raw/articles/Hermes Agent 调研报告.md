# Hermes Agent 调研报告

> 调研日期：2026-03-14  
> 调研者：龙爪 (OpenClaw)

## 项目基本信息

- **项目名称：** Hermes Agent
- **GitHub：** https://github.com/nousresearch/hermes-agent
- **开发者：** [Nous Research](https://nousresearch.com)
- **描述：** The agent that grows with you（与你共同成长的 Agent）
- **语言：** Python
- **许可证：** MIT

## 项目活跃度

- ⭐ **Stars：** 6,968
- 🍴 **Forks：** 790
- 🐛 **Open Issues：** 332
- 📅 **创建时间：** 2025年7月22日
- 🔄 **最后更新：** 2026年3月14日
- 🔥 **最近提交：** 非常活跃（今天有多位开发者提交）

**结论：** 项目非常活跃，社区参与度高

## 核心特性

### 1. 🧠 自我学习和改进
- **唯一具有内置学习循环的 Agent**
- 从经验中创建技能
- 使用过程中持续改进技能
- 自动推动自身持久化知识
- 搜索自己的历史对话
- 跨会话构建深度的用户模型

### 2. 🖥️ 真正的终端界面
- 完整的 TUI（终端用户界面）
- 多行编辑
- 斜杠命令自动补全
- 对话历史
- 中断和重定向
- 流式工具输出

### 3. 🌐 多平台集成
- **Telegram**、**Discord**、**Slack**、**WhatsApp**、**Signal**
- 从单一网关进程支持所有平台
- 语音备忘录转录
- 跨平台对话连续性

### 4. 🔒 闭环学习系统
- Agent 策划的持久化记忆
- 定期推动改进
- 复杂任务后自动创建技能
- 技能在使用中自我改进
- FTS5 会话搜索 + LLM 摘要（跨会话回忆）
- 用户建模（类似 Honcho）
- 兼容 [agentskills.io](https://agentskills.io)

### 5. ⏰ 定时自动化
- 内置 cron 调度器
- 可将结果发送到任何平台
- 自然语言配置
- 无人值守运行（日报、夜间备份、周审计）

### 6. 🚀 委托和并行化
- 生成隔离的子代理用于并行工作流
- 编写通过 RPC 调用工具的 Python 脚本
- 将多步骤管道压缩为零上下文成本回合

### 7. ☁️ 灵活部署
- **6 种终端后端：**
  - 本地
  - Docker
  - SSH
  - Daytona（serverless）
  - Singularity
  - Modal（serverless）
- Daytona 和 Modal 提供 serverless 持久化
- Agent 环境在空闲时休眠，按需唤醒
- 在 $5 VPS 或 GPU 集群上运行

### 8. 🔬 研究就绪
- 批量轨迹生成
- Atropos RL 环境
- 用于训练下一代工具调用模型的轨迹压缩

### 9. 🤖 模型灵活性
- **40+ 工具**
- 工具集系统
- 多终端后端
- 支持 [MCP (Model Context Protocol)](https://modelcontextprotocol.io/)
- 可连接任何 MCP 服务器

## 模型支持

**无锁定，任意模型：**
- [Nous Portal](https://portal.nousresearch.com)
- [OpenRouter](https://openrouter.ai)（200+ 模型）
- [z.ai/GLM](https://z.ai)
- [Kimi/Moonshot](https://platform.moonshot.ai)
- [MiniMax](https://www.minimax.io)
- OpenAI
- 自定义端点

**切换命令：** `hermes model`（无需更改代码，无供应商锁定）

## 快速安装

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
source ~/.bashrc    # 或 source ~/.zshrc
hermes              # 开始聊天！
```

**支持平台：**
- ✅ Linux
- ✅ macOS
- ✅ WSL2
- ❌ Windows（仅 WSL2）

## 核心命令

```bash
hermes              # 交互式 CLI — 开始对话
hermes model        # 选择 LLM 提供商和模型
hermes tools        # 配置启用的工具
hermes config set   # 设置单个配置值
hermes gateway      # 启动消息网关
hermes setup        # 运行完整设置向导
hermes claw migrate # 从 OpenClaw 迁移
hermes update       # 更新到最新版本
hermes doctor       # 诊断任何问题
```

## 与 OpenClaw 的关系

**直接兼容：**
- ✅ Hermes 支持从 OpenClaw 迁移
- ✅ 迁移命令：`hermes claw migrate`
- ✅ 自动检测 `~/.openclaw` 目录
- ✅ 迁移内容包括：
  - SOUL.md（persona 文件）
  - 记忆（MEMORY.md 和 USER.md）
  - 技能（用户创建的技能）
  - 命令允许列表
  - 消息设置
  - API 密钥
  - TTS 资产
  - 工作空间指令

**主要区别：**

| 特性 | OpenClaw | Hermes |
|------|----------|---------|
| 学习循环 | 无 | ✅ 闭环学习 |
| 自我改进 | 无 | ✅ 技能自动改进 |
| 跨会话记忆 | 文件系统 | ✅ FTS5 + LLM 摘要 |
| 并行化 | 无 | ✅ 子代理并行 |
| 定时任务 | 无 | ✅ 内置 cron |
| 部署灵活性 | 本地为主 | ✅ 6 种后端 |
| Serverless | 无 | ✅ Daytona/Modal |
| 研究就绪 | 无 | ✅ RL 训练支持 |

## 文档

**完整文档：** https://hermes-agent.nousresearch.com/docs

## 社区

- 💬 **Discord：** https://discord.gg/NousResearch
- 📚 **Skills Hub：** https://agentskills.io
- 🐛 **Issues：** https://github.com/Nousresearch/hermes-agent/issues
- 💡 **Discussions：** https://github.com/NousResearch/hermes-agent/discussions

## 总结与建议

### Hermes Agent 是：

1. **进化版的 OpenClaw** - 包含所有 OpenClaw 功能 + 自我学习和改进
2. **研究级 Agent** - 支持训练下一代工具调用模型
3. **生产级部署** - 支持 serverless、多平台、定时任务
4. **社区驱动** - 高活跃度，6.9k+ Stars
5. **无锁定** - 可使用任何模型提供商

### 适用场景：

- ✅ 想要一个会自我改进的 AI Agent
- ✅ 需要在云端运行而非本地
- ✅ 需要定时自动化任务
- ✅ 需要多平台集成（Telegram/Discord 等）
- ✅ 研究工具使用和训练下一代模型
- ✅ 从 OpenClaw 迁移寻求更好的性能

### 迁移建议：

如果考虑从 OpenClaw 迁移到 Hermes：

1. **先在测试环境尝试** - 使用 `hermes claw migrate --dry-run` 预览迁移内容
2. **逐步迁移** - 可以选择性地迁移技能和记忆
3. **对比测试** - 在两个系统中执行相同任务，对比结果
4. **保留备份** - 迁移前备份 `~/.openclaw` 目录

---

## 标签

#AI #AI-Agent #Hermes #NousResearch #OpenClaw #自学习 #Agent #TUI #多平台
