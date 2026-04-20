# Obsidian 迁移计划：从当前 Vault → claude-obsidian

## 目标
将本地 Obsidian vault（jimmy）迁移到 [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) 模板。
claude-obsidian 是一个增强型 Obsidian 模板，支持 AI 自动处理（.raw → wiki 双向同步、hook 自动化）。

---

## 当前状态

| 项目 | 详情 |
|------|------|
| 本地 Vault 路径 | `/Users/mac/Library/Mobile Documents/iCloud~md~obsidian/Documents/jimmy` |
| Vault 结构 | `wiki/`, `raw/`, `index.md`, `log.md`, `.wiki-schema.md` |
| 文件数 | 442 个文件，约 2.9MB |
| 已有 Git 远程 | `git@github.com:timjim16/Jimmy-Obsidian.git`（已有提交历史）|
| 未提交变更 | 3 个 modified + 15 个 untracked 文件 |
| .obsidian 配置 | **不存在**（可能由 iCloud 同步到其他位置）|

---

## 关键发现

1. **claude-obsidian 结构**：`raw/` 存放原始笔记，`wiki/` 存放 AI 处理后的笔记（双向同步）
2. **hooks/agents**：claude-obsidian 内置自动化 hooks，需在初始化后安装
3. **迁移不是简单的文件替换**：需要把 `wiki/` 内容迁移到新 vault 的 `wiki/`，`raw/` 同理
4. **.obsidian 配置**：需要从 claude-obsidian 模板获取

---

## 执行计划

### Phase 1：备份当前 Vault

**1.1 提交所有未提交变更到 Jimmy-Obsidian**

```bash
cd "/Users/mac/Library/Mobile Documents/iCloud~md~obsidian/Documents/jimmy"
git add -A
git commit -m "chore: pre-migration backup $(date +%Y-%m-%d)"
git push origin main
```

**验证**：确认 GitHub 上有最新提交。

---

### Phase 2：准备 claude-obsidian 模板

**2.1 克隆 claude-obsidian 到临时目录**

```bash
git clone git@github.com:AgriciDaniel/claude-obsidian.git /tmp/claude-obsidian-template
```

**2.2 检查必要文件和模板结构**

```bash
ls /tmp/claude-obsidian-template/
cat /tmp/claude-obsidian-template/README.md
ls /tmp/claude-obsidian-template/.obsidian/   # 配置文件
ls /tmp/claude-obsidian-template/hooks/       # 自动化脚本
ls /tmp/claude-obsidian-template/commands/     # Obsidian commands
```

**2.3 阅读 CLAUDE.md / AGENTS.md / WIKI.md**，了解推荐的初始化步骤。

---

### Phase 3：重置 Vault

**3.1 确认备份完成后，删除 Vault 中非备份内容**

> ⚠️ 注意：删除前再次确认 Phase 1 已完成。

```bash
cd "/Users/mac/Library/Mobile Documents/iCloud~md~obsidian/Documents/jimmy"

# 删除所有现有文件（保留 .git 目录作为备份快照）
find . -maxdepth 1 ! -name '.git' ! -name '.' -exec rm -rf {} +

# 确认只剩 .git
ls -la
```

---

### Phase 4：安装 claude-obsidian

**4.1 复制 claude-obsidian 模板到 Vault**

```bash
cp -a /tmp/claude-obsidian-template/. "/Users/mac/Library/Mobile Documents/iCloud~md~obsidian/Documents/jimmy/"
```

**4.2 调整 Git 远程**

```bash
cd "/Users/mac/Library/Mobile Documents/iCloud~md~obsidian/Documents/jimmy"
git remote set-url origin git@github.com:AgriciDaniel/claude-obsidian.git
git remote add backup git@github.com:timjim16/Jimmy-Obsidian.git  # 备份远程
git remote -v
```

**4.3 安装 Obsidian 插件**
claude-obsidian 可能依赖特定插件，检查 `.obsidian/plugins.json` 或 `README` 中说明。
通常需要：
- `obsidian-git`（备份到 Git）
- `hooks` 相关插件（如果有）
- 其他模板指定插件

**4.4 按 CLAUDE.md / WIKI.md 执行 Quick Start 初始化**

---

### Phase 5：迁移原有笔记

**5.1 确定迁移策略**

当前 vault 结构：
```
jimmy/
├── wiki/          ← wiki 格式笔记
│   ├── concepts/
│   ├── entities/
│   ├── sources/
│   ├── synthesis/
│   └── topics/
├── raw/           ← 原始笔记
│   ├── articles/
│   ├── Clippings/
│   ├── notes/
│   └── tweets/
└── (index.md, log.md 等)
```

claude-obsidian 预期结构：
```
vault/
├── wiki/          ← AI 增强后的 wiki
├── raw/           ← 原始内容
└── (claude-obsidian 特有文件)
```

**5.2 合并文件到新 vault**

```bash
VAULT="/Users/mac/Library/Mobile Documents/iCloud~md~obsidian/Documents/jimmy"

# 从备份分支恢复 wiki/ 和 raw/ 内容
cd "$VAULT"
git checkout backup/main -- wiki/ raw/ 2>/dev/null || \
git fetch backup && git checkout backup/main -- wiki/ raw/

# 或者：直接从备份目录复制
BACKUP="/tmp/jimmy-vault-backup-$(date +%Y%m%d)"
cp -a "$VAULT/wiki" "$VAULT/"
cp -a "$VAULT/raw" "$VAULT/"
```

**5.3 手动处理冲突**
如果新模板中已有同名文件，需合并或选择保留策略（建议保留 claude-obsidian 模板文件）。

**5.4 验证文件完整性**
```bash
# 检查主要文件是否存在
ls vault/wiki/
ls vault/raw/
find vault -name "*.md" | wc -l  # 应 > 400
```

---

### Phase 6：初始化 Git 提交并推送

```bash
cd "/Users/mac/Library/Mobile Documents/iCloud~md~obsidian/Documents/jimmy"
git add -A
git commit -m "feat: migrate to claude-obsidian template - initial setup"
git push origin main
```

---

### Phase 7：验证

- [ ] Obsidian 能正常打开 vault
- [ ] .obsidian 配置文件正确加载
- [ ] `raw/` 和 `wiki/` 内容完整
- [ ] Git 推送正常
- [ ] Hooks 脚本可执行（检查 `hooks/` 目录权限）

---

## 风险与注意事项

1. **iCloud 同步冲突**：删除文件到重置期间，iCloud 可能尝试合并。操作时断开 iCloud 同步或快速完成切换。
2. **.obsidian 丢失**：当前 vault 没有 .obsidian，可能 Obsidian 配置存在别处。重置后确保 .obsidian 从模板正确复制。
3. **git remote 变更**：原来推送到 `Jimmy-Obsidian`，切换远程后原备份链需要额外小心。
4. **hook 脚本兼容性**：claude-obsidian 的 hook 脚本可能依赖特定环境（Python 版本、依赖包），需要检查。
5. **raw/wiki 双向同步**：claude-obsidian 的核心特性，需要按其文档正确配置才能工作。

---

## 文件变更清单

| 操作 | 文件/目录 |
|------|---------|
| 新增 | `claude-obsidian/` 全部模板文件 |
| 保留 | `.git/` |
| 迁移 | `wiki/` 全部内容 |
| 迁移 | `raw/` 全部内容 |
| 可能覆盖 | `index.md`, `log.md`（如模板有的话）|
| 删除 | 现有非 .git 文件（重置前已备份）|

---

## 依赖检查

```bash
# 确认必要工具
git --version
python3 --version  # hooks 可能需要
```
