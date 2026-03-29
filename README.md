# OpenSpec 中文入门教程（从 0 到 1）

这是一份给新手准备的 OpenSpec 教程。
目标是 30 分钟内理解三件事：

1. OpenSpec 是什么
2. 为什么要用 OpenSpec
3. 如何在真实项目里一步步用起来

---

## 1. OpenSpec 是什么

OpenSpec 是一个 **面向 AI 协作开发** 的规范化工作流工具。

你可以把它理解成：

- 给每次需求变更建立一个独立工作目录
- 在写代码前，先写清楚「为什么做」「要做什么」「怎么做」「具体任务是什么」
- 让你和 AI 助手始终围绕同一份文档协作，而不是只靠聊天上下文

OpenSpec 通过 CLI（命令行）管理这些过程。

---

## 2. 为什么要用 OpenSpec

很多 AI 编码问题，不是模型不行，而是需求不清晰：

- 需求在聊天里，过几轮就丢失
- AI 改了代码，但没有明确验收标准
- 多人协作时，不知道改动边界
- 做完后难复盘：当时为什么这么设计？

OpenSpec 的价值：

1. **先对齐再编码**：先产出 proposal/spec/design/tasks，再写代码
2. **变更可追踪**：每个改动都有独立目录，历史清晰
3. **AI 更稳定**：AI 有明确上下文，输出更可控
4. **适合团队协作**：文档是共识，不依赖个人记忆

---

## 3. 环境准备

### 3.1 Node 版本

OpenSpec 需要 Node.js 20.19.0+。

检查版本：

```bash
node -v
```

### 3.2 安装 OpenSpec

```bash
npm install -g @fission-ai/openspec@latest
```

检查是否安装成功：

```bash
openspec --version
```

---

## 4. 第一次使用：完整步骤（可直接照做）

下面用一个示例需求：`add-dark-mode`（给网站增加深色模式）

### Step 1: 进入你的项目目录

```bash
cd your-project
```

### Step 2: 初始化 OpenSpec

```bash
openspec init --tools none
```

说明：

- `--tools none` 表示只初始化 OpenSpec 目录，不自动注入特定 AI 工具指令
- 如果你想给 Codex 注入工作流，可以用 `openspec init --tools codex`

初始化后会生成：

```text
openspec/
  config.yaml
```

### Step 3: 新建一个变更

```bash
openspec new change add-dark-mode --description "Add dark mode toggle"
```

会生成：

```text
openspec/changes/add-dark-mode/
  .openspec.yaml
  README.md
```

### Step 4: 看当前进度

```bash
openspec status --change add-dark-mode
```

你会看到类似状态（简化示例）：

```text
proposal: ready
specs: blocked by proposal
design: blocked by proposal
tasks: blocked by specs, design
```

含义是：先完成 proposal，后面的文档才会解锁。

### Step 5: 生成 proposal 的写作说明

```bash
openspec instructions proposal --change add-dark-mode
```

它会告诉你：

- proposal 要写哪些章节
- 输出文件路径在哪里
- 模板结构是什么

然后你把内容写到：

```text
openspec/changes/add-dark-mode/proposal.md
```

### Step 6: 继续生成 specs / design / tasks 说明

```bash
openspec instructions specs --change add-dark-mode
openspec instructions design --change add-dark-mode
openspec instructions tasks --change add-dark-mode
```

按说明依次写文件。

### Step 7: 校验格式和结构

```bash
openspec validate add-dark-mode --type change --strict
```

如果报错，通常是：

- spec 场景标题没用 `#### Scenario:`
- requirement 没有 scenario
- 缺少必要文档

### Step 8: 实现阶段（让 AI 或你自己按 tasks 执行）

```bash
openspec instructions apply --change add-dark-mode --json
```

这会输出：

- 当前任务总数/完成数
- 被阻塞原因
- 需要读取哪些上下文文件

### Step 9: 完成后归档

```bash
openspec archive add-dark-mode
```

这一步会把已完成变更归档，并更新主规格。

---

## 5. 一个最小可用示例（带文件示例）

本仓库 `examples/add-dark-mode/` 目录里放了最小示例文件：

- `proposal.md`
- `specs/theme-preference/spec.md`
- `design.md`
- `tasks.md`

你可以直接参考这个结构写自己的变更。

---

## 6. 常用命令速查

```bash
# 初始化
openspec init --tools none

# 新建变更
openspec new change <change-name>

# 列出变更
openspec list

# 查看状态
openspec status --change <change-name>

# 获取某个工件的写作指引
openspec instructions proposal --change <change-name>
openspec instructions specs --change <change-name>
openspec instructions design --change <change-name>
openspec instructions tasks --change <change-name>
openspec instructions apply --change <change-name>

# 验证
openspec validate <change-name> --type change --strict

# 归档
openspec archive <change-name>
```

---

## 7. 推荐实践

1. 每个 change 保持单一目标，不要一个 change 做太多事。
2. proposal 只讲动机和边界，不提前写太多实现细节。
3. spec 用 SHALL/MUST 这种可测试语句。
4. tasks 要拆成可勾选的小任务，避免写成大段叙述。
5. 实现前先过一遍 `openspec validate`，能减少返工。

---

## 8. 常见问题

### Q1: 我只有个人项目，也需要 OpenSpec 吗？

需要。个人项目同样会遇到「过几天忘了当时为什么这样做」的问题。OpenSpec 能显著提升可维护性。

### Q2: OpenSpec 会限制开发速度吗？

短期看会多写一些文档，长期看会减少返工、减少沟通成本，整体更快。

### Q3: 我必须用某个 AI 工具吗？

不必须。OpenSpec 是工作流层，可搭配多种 AI 工具或纯手工使用。

---

## 9. 一句话总结

OpenSpec 的核心不是“多写文档”，而是“先达成清晰共识，再高质量执行”。
