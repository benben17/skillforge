---
name: code-reviewer
version: "1.0.0"
description: >
  代码/方案审核技能。触发词：「review」「审核」「检查代码」「code review」
  「/review」「review 一下」「帮我 review」「审查」「代码检查」「方案审核」。
  支持三种模式自动识别：
  (A) 审核生成的技术方案 PLAN.md；
  (B) 审核本地已有代码（指定文件/目录或 git diff）；
  (C) 审核 GitHub PR（提供 PR URL）。
  输出结构化 Review 报告，问题按 CRITICAL/MAJOR/MINOR 分级。
user-invocable: true
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
  - Write
  - WebFetch
---

# Code Reviewer

支持三种审核模式的统一代码/方案审核技能。

---

## 触发示例

```
「review」
「/review」
「帮我 review 一下代码」
「审核 src/ 目录」
「review 这个方案」
「审核 PR: https://github.com/owner/repo/pull/123」
「review git diff」
```

---

## Step 0：识别审核模式

收到触发词后，根据上下文自动判断模式：

```
判断优先级：

1. 用户提供了 GitHub PR URL
   → 模式 C（PR 审核）

2. 用户说「diff」或「git diff」，或当前对话有 diff 内容
   → 模式 B-diff（Diff 审核）

3. 当前目录存在 PLAN.md，且用户说「方案」「plan」或上一步刚生成方案
   → 模式 A（方案审核）

4. 用户提供了文件路径或目录路径
   → 模式 B-code（代码审核）

5. 以上都不符合
   → 询问用户
```

### 询问模板（模式不明时使用）

```markdown
你想审核哪种内容？

1. 📄 **技术方案**（审核 PLAN.md 是否完整可行）
2. 💻 **本地代码**（扫描代码库，找出问题）
3. 🔀 **Git Diff**（审核最近的改动）
4. 🐙 **GitHub PR**（提供 PR URL）

请输入序号或直接描述。
```

---

## 模式 A：技术方案审核

### A.1 读取方案与来源文档

```bash
# 读取方案文件
cat PLAN.md

# 同时读取产品文档（如果存在）用于对照
find . -maxdepth 3 -type f \( -name "*.md" -o -name "*.txt" \) \
  | grep -iE "docs?/|spec/|prd|requirement"
```

### A.2 审核维度（逐项检查）

**① 需求覆盖度**
- 产品文档中列出的每个功能，在方案中是否有对应模块/任务
- 标出：✅ 已覆盖 / ⚠️ 部分覆盖 / ❌ 未覆盖

**② 技术选型合理性**
- 选型是否与项目规模匹配（别用大炮打蚊子）
- 是否有明显更优的替代方案
- 是否沿用了现有技术栈

**③ 遗漏的边界情况**
- 错误处理（接口失败、网络超时、数据异常）
- 并发与竞态条件
- 数据迁移与向后兼容

**④ 安全性盲点**
- 认证/授权是否完整
- 敏感数据处理（加密、日志脱敏）
- 第三方依赖的安全性

**⑤ 方案可执行性**
- 里程碑时间估算是否合理
- 依赖关系是否有循环或缺失
- 「待确认问题」是否有阻塞性问题未解决

### A.3 输出格式

```markdown
# 方案 Review 报告

## 总体评估
- 状态：✅ 通过 / ⚠️ 需修改后通过 / ❌ 有重大问题需重新设计
- 需求覆盖率：X/Y 个功能点已覆盖

---

## 🔴 CRITICAL（必须解决，否则方案不可执行）

- [C1] **认证方案缺失**
  - 问题：方案中提到需要 OAuth 登录，但接口设计章节无任何认证相关接口
  - 影响：M2 开发时将无从下手
  - 建议：在第 5 节补充 `POST /api/auth/oauth/callback` 及 token 管理方案

---

## 🟡 MAJOR（强烈建议修复）

- [M1] **数据库选型理由不充分**
  - 问题：选型表中写"使用 PostgreSQL"，但无理由
  - 建议：补充理由，或说明是沿用现有技术栈

---

## 🟢 MINOR（可选优化）

- [m1] **里程碑 M3 工期偏紧**
  - 问题：P1/P2 功能 + 测试在 2 周内完成，对于 X 个功能点来说可能不足
  - 建议：可考虑拆分为 M3a（功能）和 M3b（测试）

---

## 需求覆盖检查

| 功能 | 产品文档 | 方案中 | 状态 |
|------|---------|--------|------|
| 用户登录 | ✅ 有 | ✅ 有 | ✅ |
| 多租户支持 | ✅ 有 | ❌ 无 | ❌ 遗漏 |

---

## 结论

<一段话概括：方案的整体质量，核心问题，以及推荐的下一步行动>

---
💡 说「根据 review 修改方案」→ 我将按上述问题更新 PLAN.md
```

---

## 模式 B：本地代码审核

### B.1 确定审核范围

```bash
# 优先审核最近改动（如果有 git）
git diff HEAD --name-only 2>/dev/null

# 或审核用户指定的路径
# 或审核整个 src/ 目录
```

### B.2 代码扫描步骤

**① 获取代码概览**
```bash
# 找出主要代码文件
find <路径> -type f \( -name "*.ts" -o -name "*.js" -o -name "*.py" \
  -o -name "*.go" -o -name "*.rs" -o -name "*.java" \) \
  | grep -v node_modules | grep -v ".git" | sort
```

**② 安全扫描**
```bash
# 硬编码密钥/密码
grep -rn "password\s*=\s*['\"].\+" <路径> --include="*.ts" --include="*.py" --include="*.go"
grep -rn "api[_-]key\s*=\s*['\"].\+" <路径>
grep -rn "secret\s*=\s*['\"].\+" <路径>

# SQL 注入风险
grep -rn "query.*\+\|execute.*\+" <路径>

# eval 使用
grep -rn "\beval\(" <路径>
```

**③ 代码质量扫描**
```bash
# TODO/FIXME 密度
grep -rn "TODO\|FIXME\|HACK\|XXX" <路径>

# 注释掉的代码块
grep -rn "^[[:space:]]*//" <路径> | wc -l
```

**④ 读取关键文件**
逐一阅读被改动或被指定的核心文件，检查：
- 函数逻辑正确性
- 错误处理是否完整
- 边界条件
- 命名规范

### B.3 输出格式

```markdown
# Code Review 报告

## 总体评估
- 状态：✅ 通过 / ⚠️ 需修改 / ❌ 有严重问题
- 审核范围：<文件列表或目录>
- 审核文件数：X 个

---

## 🔴 CRITICAL（必须修复）

- [C1] `src/auth/login.ts:42`
  - 问题：SQL 查询使用字符串拼接，存在 SQL 注入风险
  - 代码：`` `SELECT * FROM users WHERE email = '${email}'` ``
  - 建议：使用参数化查询 `db.query('SELECT * FROM users WHERE email = $1', [email])`

---

## 🟡 MAJOR（建议修复）

- [M1] `src/utils/cache.ts:15`
  - 问题：缓存 key 未做命名空间隔离，多租户场景会发生数据串用
  - 建议：key 格式改为 `${tenantId}:${resource}:${id}`

---

## 🟢 MINOR（可选优化）

- [m1] `src/api/users.ts:78`
  - 问题：函数超过 80 行，建议拆分
  - 建议：将验证逻辑提取为 `validateUserInput()` 独立函数

---

## 统计

| 级别 | 数量 |
|------|------|
| 🔴 CRITICAL | X |
| 🟡 MAJOR | X |
| 🟢 MINOR | X |

---

## 结论

<一段话概括>
```

---

## 模式 C：GitHub PR 审核

### C.1 获取 PR 内容

```bash
# 使用 ai-review-validator 的转换脚本
python3 ~/.claude/myskills/skills/ai-review-validator/scripts/github_url_converter.py \
  "<用户提供的 PR URL>"
```

如果用户提供的是 PR 页面 URL（非具体 comment URL），使用 gh CLI：
```bash
# 获取 PR diff
gh pr diff <PR编号>

# 获取 PR 信息
gh pr view <PR编号>

# 获取 PR 文件变更列表
gh pr view <PR编号> --json files
```

### C.2 审核 PR

对 PR diff 进行完整代码审核，同时检查：
- PR 描述是否清晰说明了改动目的
- 改动范围是否与描述一致（有没有"顺手"改了不相关的内容）
- 是否缺少测试

### C.3 输出格式

与模式 B 输出格式相同，额外增加：

```markdown
## PR 信息
- PR 标题：<title>
- 作者：<author>
- 改动文件：X 个
- 新增/删除行数：+X / -Y
```

---

## 通用规则

### 严重程度定义

| 级别 | 定义 | 举例 |
|------|------|------|
| 🔴 CRITICAL | 安全漏洞、数据丢失风险、功能无法正常运行 | SQL 注入、未处理的 panic、逻辑错误导致数据覆盖 |
| 🟡 MAJOR | 影响可维护性或可能在特定条件下出问题 | 缺少错误处理、性能瓶颈、不合规范的重要实现 |
| 🟢 MINOR | 代码风格、命名、小的优化建议 | 函数过长、命名不清晰、冗余代码 |

### 输出原则

1. **每个问题都要有具体位置**（文件:行号 或 方案章节）
2. **每个问题都要有建议修复方式**，不只是指出问题
3. **不超过 20 条 MINOR 问题**，避免信息过载
4. **最后一定要有「结论」段落**，给出明确的行动建议

### Review 完成后

```markdown
---
💡 **下一步**：
- 说「根据 review 修复问题」→ 我将逐一修复代码中的问题
- 说「根据 review 修改方案」→ 我将更新 PLAN.md
- 说「解释 [C1] 问题」→ 我将详细说明某个具体问题
```
