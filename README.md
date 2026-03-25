# SkillForge — Claude Code Skill Library

> **Extend Claude Code with reusable, trigger-based workflow skills.**
> Turn repetitive development tasks into one-sentence commands.

[English](#english) · [中文](#中文)

---

<a name="english"></a>

## English

### What is SkillForge?

SkillForge is a personal skill library for [Claude Code](https://claude.ai/claude-code). Each skill is a structured Markdown workflow loaded into Claude's context via `CLAUDE.md`. When you say the right keywords, Claude executes the full workflow — no plugins, no extensions, no setup beyond a config line.

### Skills at a Glance

| Skill | Trigger Words | Auto? | What it does |
|-------|--------------|-------|--------------|
| [`product-spec-planner`](#product-spec-planner) | `generate plan` · `read product spec` · `spec to plan` | No | Scans local docs → outputs structured `PLAN.md` |
| [`code-reviewer`](#code-reviewer) | `review` · `/review` · `audit code` | No | Reviews plan / code / git diff / PR, outputs graded report |
| [`ai-review-validator`](#ai-review-validator) | `validate AI review` · paste GitHub comment URL | No | Verifies AI review suggestions, auto-applies if confidence ≥ 80 |
| [`codex-plan-reviewer`](#codex-plan-reviewer) | `codex review` · `adversarial review` | No | Claude + OpenAI Codex cross-model plan review loop |
| [`project-onboarding`](#project-onboarding) | `help me understand this project` · `onboard me` | No | Health check + quick start + architecture analysis |
| [`archive-and-cleanup-vibe-docs`](#archive-and-cleanup) | *(before opening a PR)* | **Yes** | Converts temp docs to ADRs, generates PR summary, cleans up |

---

### Installation

```bash
# 1. Clone to your Claude config directory
git clone https://github.com/your-username/skillforge ~/.claude/myskills

# 2. Add skills to your global CLAUDE.md
cat >> ~/.claude/CLAUDE.md << 'EOF'

@~/.claude/myskills/skills/product-spec-planner/SKILL.md
@~/.claude/myskills/skills/code-reviewer/SKILL.md
@~/.claude/myskills/skills/ai-review-validator/SKILL.md
@~/.claude/myskills/skills/codex-plan-reviewer/SKILL.md
@~/.claude/myskills/skills/project-onboarding/SKILL.md
@~/.claude/myskills/skills/archive-and-cleanup-vibe-docs/SKILL.md
EOF

# 3. Restart Claude Code — skills load automatically
claude
```

**Prerequisites**

| Skill | Requirement |
|-------|-------------|
| `codex-plan-reviewer` | `npm install -g @openai/codex` + OpenAI API key |
| `ai-review-validator` | GitHub token (for private repos) |
| All others | No extra setup |

---

### Skill Details

<a name="product-spec-planner"></a>
#### 📄 product-spec-planner

Reads your local product docs and outputs a full technical implementation plan.

```
You: "Read docs/ and generate a technical plan"
You: "Based on PRD.md, generate an implementation plan"
You: "Scan ./requirements and output a plan"
```

**What it does:**
1. Auto-discovers `.md` / `.txt` / `.pdf` files in `docs/`, `spec/`, `PRD/`, etc.
2. Extracts requirements into a structured summary for your review
3. Writes `PLAN.md` with: module breakdown · tech stack · milestones · API draft · risks
4. Prompts you to run `review` next

**Output:** `PLAN.md` in the current directory.

---

<a name="code-reviewer"></a>
#### 🔍 code-reviewer

Three review modes in one skill, auto-detected from context.

```
You: "review"               → auto-detects what to review
You: "/review"              → same
You: "review src/"          → reviews code directory
You: "review git diff"      → reviews recent changes
You: "review PR: https://github.com/.../pull/42"
```

**Modes:**

| Mode | When triggered | What's checked |
|------|---------------|----------------|
| Plan Review | `PLAN.md` exists in context | Requirements coverage · tech choices · feasibility · security gaps |
| Code Review | File/dir path provided or git diff | Security · quality · performance · conventions |
| PR Review | GitHub PR URL provided | Diff analysis + PR description consistency |

**Output format:**
```
🔴 CRITICAL  — must fix (security holes, broken logic)
🟡 MAJOR     — should fix (missing error handling, performance issues)
🟢 MINOR     — optional (style, naming, refactor suggestions)
```
Every finding includes: **location** (file:line) + **description** + **suggested fix**.

---

<a name="ai-review-validator"></a>
#### ✅ ai-review-validator

Validates AI-generated code review suggestions before applying them.

```
You: "validate this AI review: https://github.com/.../pull/1#discussion_r123"
You: "apply this suggestion: ⚠️ MouseEvent removed in Tauri v2, use LogicalPosition"
```

**Confidence scoring:**

| Score | Action |
|-------|--------|
| ≥ 80 | Auto-apply + commit (with AI-Review URL in commit message) |
| 60–79 | Apply with warning flags |
| 40–59 | Manual review required |
| < 40 | Rejected |

Every commit includes a traceable `AI-Review: <url>` field.

---

<a name="codex-plan-reviewer"></a>
#### 🤖 codex-plan-reviewer

Cross-model adversarial review: Claude writes the plan, Codex critiques it, Claude evaluates each finding, disagreements are escalated to you.

```
You: "review this plan with Codex"
You: "adversarial review of PLAN.md"
```

- Up to 10 rounds, hard-capped
- Every rejection is logged with reasoning
- Codex can re-raise rejected findings with a counterargument

---

<a name="project-onboarding"></a>
#### 🗺️ project-onboarding

Quickly build a mental model of any unfamiliar codebase.

```
You: "help me understand this project"
You: "onboard me to this codebase"
You: "what does this project do"
```

Delivers in phases — waits for your choice before going deeper:
1. **Health check** — project type, score, entry points, code quality signals
2. **Quick start** — exact commands to run it locally in 15 minutes
3. **Deep analysis** — architecture · data model · security · CI/CD (pick dimensions)

---

<a name="archive-and-cleanup"></a>
#### 🧹 archive-and-cleanup-vibe-docs

Automatically triggered before a PR is opened. Converts temporary planning docs into durable engineering assets and deletes the originals.

- Classifies temp docs: durable knowledge vs. PR context vs. noise
- Writes ADR-style docs to `docs/decisions/` if needed
- Generates a clean PR description
- Deletes all `plan*.md`, `progress*.md`, `task*.md` artifacts

> **Rule:** Temporary docs are raw material. The repo only accepts finished products.

---

### Adding a New Skill

```bash
mkdir skills/my-skill
```

Create `skills/my-skill/SKILL.md`:

```yaml
---
name: my-skill
version: "1.0.0"
description: >
  What this skill does. Trigger words: "keyword1", "keyword2".
  Describe when Claude should activate this skill.
user-invocable: true
allowed-tools:
  - Read
  - Write
  - Bash
---

# My Skill

## Trigger Examples
## Workflow
## Output Format
```

Add to `~/.claude/CLAUDE.md`:
```
@~/.claude/myskills/skills/my-skill/SKILL.md
```

---

### Directory Structure

```
skillforge/
├── README.md
├── .decisions/                          # Decision logs
└── skills/
    ├── product-spec-planner/
    │   └── SKILL.md
    ├── code-reviewer/
    │   └── SKILL.md
    ├── ai-review-validator/
    │   ├── SKILL.md
    │   ├── references/
    │   │   ├── commit-checklist.md
    │   │   ├── examples.md
    │   │   └── quick-start.md
    │   └── scripts/
    │       └── github_url_converter.py
    ├── codex-plan-reviewer/
    │   ├── SKILL.md
    │   └── scripts/
    │       └── codex_review.py
    ├── project-onboarding/
    │   ├── SKILL.md
    │   └── references/
    │       ├── analysis-patterns.md
    │       ├── quality-signals.md
    │       └── recovery-strategies.md
    └── archive-and-cleanup-vibe-docs/
        └── SKILL.md
```

---

### License

MIT

---
---

<a name="中文"></a>

## 中文

### SkillForge 是什么？

SkillForge 是一个用于 [Claude Code](https://claude.ai/claude-code) 的个人技能库。每个技能本质上是一个结构化的 Markdown 工作流，通过 `CLAUDE.md` 注入到 Claude 的上下文中。说出触发词，Claude 就会执行完整工作流——不需要插件、不需要扩展，只需要一行配置。

### 技能总览

| 技能 | 触发词 | 自动触发 | 功能 |
|------|--------|---------|------|
| [`product-spec-planner`](#product-spec-planner-zh) | `生成方案` · `读取产品手册` · `需求转方案` | 否 | 扫描本地文档 → 生成结构化 `PLAN.md` |
| [`code-reviewer`](#code-reviewer-zh) | `review` · `/review` · `审核` · `检查代码` | 否 | 审核方案/代码/git diff/PR，输出分级报告 |
| [`ai-review-validator`](#ai-review-validator-zh) | `验证 AI Review` · 粘贴 GitHub 评论 URL | 否 | 验证 AI 审查建议，置信度 ≥ 80 自动应用 |
| [`codex-plan-reviewer`](#codex-plan-reviewer-zh) | `Codex 审查计划` · `adversarial review` | 否 | Claude + OpenAI Codex 双模型对抗审查循环 |
| [`project-onboarding`](#project-onboarding-zh) | `帮我了解这个项目` · `分析代码库` | 否 | 健康检查 + 快速启动 + 架构分析 |
| [`archive-and-cleanup-vibe-docs`](#archive-and-cleanup-zh) | *(提交 PR 前自动触发)* | **是** | 临时文档转 ADR，生成 PR 描述，清理垃圾文件 |

---

### 安装

```bash
# 1. 克隆到 Claude 配置目录
git clone https://github.com/your-username/skillforge ~/.claude/myskills

# 2. 添加技能引用到全局 CLAUDE.md
cat >> ~/.claude/CLAUDE.md << 'EOF'

@~/.claude/myskills/skills/product-spec-planner/SKILL.md
@~/.claude/myskills/skills/code-reviewer/SKILL.md
@~/.claude/myskills/skills/ai-review-validator/SKILL.md
@~/.claude/myskills/skills/codex-plan-reviewer/SKILL.md
@~/.claude/myskills/skills/project-onboarding/SKILL.md
@~/.claude/myskills/skills/archive-and-cleanup-vibe-docs/SKILL.md
EOF

# 3. 重启 Claude Code，技能自动生效
claude
```

**前置依赖**

| 技能 | 依赖 |
|------|------|
| `codex-plan-reviewer` | `npm install -g @openai/codex` + OpenAI API Key |
| `ai-review-validator` | GitHub Token（私有仓库需要） |
| 其他所有技能 | 无额外依赖 |

---

### 技能详解

<a name="product-spec-planner-zh"></a>
#### 📄 产品方案生成器 `product-spec-planner`

读取本地产品手册/需求文档，输出完整的技术实施方案。

```
你：「读取 docs/ 目录，生成技术方案」
你：「根据 PRD.md 生成实施方案」
你：「分析 ./requirements 目录，帮我出方案」
```

**执行过程：**
1. 自动扫描 `docs/`、`spec/`、`PRD/` 等目录下的 `.md` / `.txt` / `.pdf` 文件
2. 提炼需求摘要，等你确认后继续
3. 生成 `PLAN.md`，包含：模块拆解图 · 技术选型（附理由） · 里程碑计划 · 接口草案 · 风险清单
4. 提示你输入 `review` 做审核

**输出：** 当前目录下的 `PLAN.md`

---

<a name="code-reviewer-zh"></a>
#### 🔍 代码审核 `code-reviewer`

一个技能，三种审核模式，自动识别上下文。

```
你：「review」                    → 自动判断审核对象
你：「/review」                   → 同上
你：「review src/ 目录」          → 审核代码目录
你：「review git diff」           → 审核最近改动
你：「review PR: https://...」    → 审核 GitHub PR
```

**三种模式：**

| 模式 | 触发条件 | 检查内容 |
|------|---------|---------|
| 方案审核 | 上下文中有 PLAN.md | 需求覆盖率 · 技术选型 · 可行性 · 安全盲点 |
| 代码审核 | 提供了文件/目录路径或 git diff | 安全漏洞 · 代码质量 · 性能 · 规范 |
| PR 审核 | 提供了 GitHub PR URL | Diff 分析 + PR 描述一致性 |

**输出格式：**
```
🔴 CRITICAL — 必须修复（安全漏洞、逻辑错误）
🟡 MAJOR    — 建议修复（缺少错误处理、性能问题）
🟢 MINOR    — 可选优化（代码风格、命名、重构建议）
```
每条问题包含：**位置**（文件:行号）+ **问题描述** + **修复建议**。

---

<a name="ai-review-validator-zh"></a>
#### ✅ AI Review 验证器 `ai-review-validator`

在应用 AI 代码审查建议之前先验证其正确性。

```
你：「验证并应用这个 AI Review: https://github.com/.../pull/1#discussion_r123」
你：「验证这个建议：⚠️ MouseEvent 在 Tauri v2 中已移除，建议使用 LogicalPosition」
```

**置信度决策：**

| 分数 | 行为 |
|------|------|
| ≥ 80 | 自动应用 + 提交（commit 信息中包含 AI-Review URL） |
| 60–79 | 应用但标注警告 |
| 40–59 | 需要人工审查 |
| < 40 | 拒绝 |

每次提交都包含可追溯的 `AI-Review: <url>` 字段。

---

<a name="codex-plan-reviewer-zh"></a>
#### 🤖 跨模型计划审查 `codex-plan-reviewer`

双模型对抗审查：Claude 写方案，Codex 批评，Claude 评估每条意见，分歧上报给你决策。

```
你：「用 Codex 审查这个计划」
你：「adversarial review PLAN.md」
```

- 最多 10 轮，硬上限
- 每次拒绝都记录原因（可追溯）
- Codex 可以对被拒的建议提出反驳

---

<a name="project-onboarding-zh"></a>
#### 🗺️ 项目快速上手 `project-onboarding`

快速建立对陌生代码库的认知。

```
你：「帮我了解这个项目」
你：「分析这个代码库」
你：「带我上手这个项目」
```

分阶段交付，每阶段等你选择后继续：
1. **健康检查** — 项目类型、质量评分、入口点、代码质量信号
2. **快速启动** — 15 分钟内跑起来的精确命令
3. **深度分析** — 架构 · 数据模型 · 安全 · CI/CD（按需选择维度）

---

<a name="archive-and-cleanup-zh"></a>
#### 🧹 临时文档归档清理 `archive-and-cleanup-vibe-docs`

在 PR 合并前自动触发。将临时规划文档转化为持久工程资产，并删除原始文件。

- 分类临时文档：持久知识 / PR 上下文 / 过程噪音
- 将架构决策写入 `docs/decisions/`（ADR 格式）
- 生成简洁的 PR 描述
- 删除所有 `plan*.md`、`progress*.md`、`task*.md` 等临时文件

> **核心理念：** 临时文档是原材料，仓库只接受成品。

---

### 新增技能

```bash
mkdir skills/my-skill
```

创建 `skills/my-skill/SKILL.md`：

```yaml
---
name: my-skill
version: "1.0.0"
description: >
  技能描述。触发词：「关键词1」「关键词2」。
  描述 Claude 在什么情况下应该激活这个技能。
user-invocable: true
allowed-tools:
  - Read
  - Write
  - Bash
---

# 技能名称

## 触发示例
## 工作流
## 输出格式
```

在 `~/.claude/CLAUDE.md` 中添加：
```
@~/.claude/myskills/skills/my-skill/SKILL.md
```

---

### 常见问题

**Q: 技能没有触发？**
退出并重新打开 Claude Code，让它重新加载 `CLAUDE.md`。

**Q: 应该在哪个目录运行 `claude`？**
在项目根目录运行，这样 Claude 可以正确扫描代码和文档。

**Q: `PLAN.md` 生成在哪里？**
生成在你运行 `claude` 命令时所在的目录。

**Q: 如何只启用部分技能？**
在 `CLAUDE.md` 中只引用你需要的 `@` 行即可。

---

### License

MIT
