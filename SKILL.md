---
name: code-squad
version: 1.0.0
description: 多维度代码审查小队 — 启动4个专业审查Agent并行工作，生成综合代码健康报告
author: AI赋能引擎团队
tags: [code-review, security, performance, accessibility, multi-agent]
triggers:
  - /code-squad
  - 代码审查
  - code review
  - 全面审查
  - 健康检查
---

# Code Squad — 多维度代码审查小队

> 一键启动 4 个专业 Agent，从安全、性能、无障碍、代码质量四个维度并行审查你的代码，最终生成一份结构化的 **Code Health Report**。

---

## 触发条件

当用户输入以下任一关键词或命令时触发本 Skill：
- `/code-squad`
- `/code-squad <target>` — 指定审查目标（文件/目录/git diff）
- "代码审查"、"全面审查"、"健康检查"、"code review"
- "帮我审查一下这段代码"

---

## 执行流程

### Step 1: 解析输入

```
用户输入 → 提取目标(target) + 选项(options)
```

- **target**: 文件路径、目录路径、git diff、或当前打开的文件
- **options**:
  - `--severity=high|medium|low` — 最低报告级别，默认 `low`
  - `--output=markdown|json` — 输出格式，默认 `markdown`
  - `--scope=full|quick` — 审查深度，`full`（全量）/ `quick`（仅高危）

### Step 2: 收集代码上下文

```typescript
// 根据 target 类型收集代码
if (isFile(target)) → 读取文件内容
if (isDirectory(target)) → 遍历目录，收集所有代码文件
if (isGitDiff(target)) → 获取变更文件列表及 diff 内容
if (isCurrentFile) → 使用 IDE 当前打开的文件
```

对收集到的代码做预处理：
- 统计文件数、代码行数
- 识别语言/框架（React/Node/TypeScript 等）
- 提取依赖列表（package.json）

### Step 3: 并行启动 4 个审查 Agent

这是 Skill 的核心 — **4 个 Agent 同时工作，每个从不同维度审查代码**：

```
                    ┌─────────────────────────────┐
                    │      Code Squad 启动         │
                    └──────────┬──────────────────┘
                               │
            ┌──────────────────┼──────────────────┐
            │                  │                  │
            ▼                  ▼                  ▼
   ┌────────────────┐ ┌────────────────┐ ┌────────────────┐
   │  🔒 安全审查    │ │  ⚡ 性能审查    │ │  ♿ 无障碍审查   │
   │  (Security)    │ │  (Performance) │ │ (Accessibility)│
   └───────┬────────┘ └───────┬────────┘ └───────┬────────┘
           │                  │                  │
           └──────────────────┼──────────────────┘
                              │
                              ▼
                    ┌────────────────┐
                    │  📋 代码质量    │
                    │  (Quality)     │
                    └───────┬────────┘
                            │
                            ▼
                    ┌────────────────┐
                    │  综合报告合成   │
                    └────────────────┘
```

**每个 Agent 的调用规范**：

| Agent | 调用时 Prompt 文件 | 输出 Schema |
|-------|-------------------|-------------|
| Security | `prompts/security-review.md` | `schemas/finding-schema.json` |
| Performance | `prompts/performance-review.md` | `schemas/finding-schema.json` |
| Accessibility | `prompts/accessibility-review.md` | `schemas/finding-schema.json` |
| Code Quality | `prompts/code-quality-review.md` | `schemas/finding-schema.json` |

Agent 调用指令：
```
对以下代码进行 [维度] 审查。使用结构化输出，每项发现包含：
- id, severity, title, description, file, line, recommendation
- 只报告 severity >= [用户指定的最低级别] 的问题
- 如果没有发现问题，返回空数组并说明审查通过
```

### Step 4: 结果聚合与评分

收集 4 个 Agent 的返回结果后：

1. **去重合并**：按文件+行号去重（同一问题可能被多个维度标记）
2. **严重性校准**：统一严重性标准，确保各维度输出一致
3. **计算健康分**：

```
健康分数 = 100 - (critical × 25 + high × 15 + medium × 5 + low × 1)
等级：A(90-100) B(75-89) C(60-74) D(40-59) F(0-39)
```

4. **优先级排序**：Critical → High → Medium → Low → Info

### Step 5: 生成最终报告

使用 `templates/report-template.md` 模板，填充：
- 项目信息（名称、审查时间、目标范围）
- 健康评分 + 等级
- 严重性分布图
- 按维度分组的详细发现列表
- 每个发现包含：严重性徽章、文件位置（可点击）、问题描述、修复建议
- 修复优先级排序的操作清单
- 执行摘要

输出到对话窗口，同时可选保存为 `.md` 或 `.json` 文件。

---

## 使用示例

```bash
# 审查当前文件
/code-squad

# 审查指定文件
/code-squad src/components/GamePlayer.tsx

# 审查整个目录（仅高危问题）
/code-squad src/ --severity=high

# 审查 git 变更
/code-squad HEAD~3..HEAD --output=json

# 快速模式（只查 critical + high）
/code-squad src/ --scope=quick
```

---

## 配置

可在项目根目录 `.code-squad.yaml` 中自定义：

```yaml
# .code-squad.yaml
dimensions:
  security: true       # 启用安全审查
  performance: true    # 启用性能审查
  accessibility: false # 禁用无障碍审查（如为后端项目）
  code-quality: true   # 启用代码质量审查

thresholds:
  min_severity: low    # 最低报告级别
  health_score_weights:
    critical: 25
    high: 15
    medium: 5
    low: 1

ignore:
  files:
    - "*.test.ts"
    - "*.spec.ts"
    - "node_modules/**"
  rules:
    - "no-console"     # 忽略特定规则

output:
  format: markdown
  save_to_file: true
  file_path: "./reports/"
```

---

## 依赖的 Prompt 文件

| 文件 | 用途 |
|------|------|
| `prompts/security-review.md` | 安全审查指令模板 |
| `prompts/performance-review.md` | 性能审查指令模板 |
| `prompts/accessibility-review.md` | 无障碍审查指令模板 |
| `prompts/code-quality-review.md` | 代码质量审查指令模板 |
| `schemas/finding-schema.json` | 结构化发现输出 Schema |
| `templates/report-template.md` | 最终报告模板 |
