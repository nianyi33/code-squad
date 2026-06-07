# 🛡️ Code Squad — 多维度代码审查小队

<div align="center">

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-orange)](https://claude.ai/code)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)](https://github.com/ai-empowerment-engineer/code-squad)

**一键启动 4 个 AI Agent 并行审查你的代码**

Security · Performance · Accessibility · Code Quality

[快速开始](#-快速开始) · [使用指南](#-使用指南) · [审查维度](#-审查维度) · [输出示例](#-输出示例)

</div>

---

## 📖 What is Code Squad?

**Code Squad** 是一个 Claude Code Skill，它同时启动 **4 个专业 AI Agent**，从不同维度并行审查你的代码：

```
你的代码
    │
    ├── 🔒 Security Agent    → OWASP Top 10 安全漏洞检测
    ├── ⚡ Performance Agent  → 性能瓶颈 + 内存泄漏分析
    ├── ♿ Accessibility Agent → WCAG 2.1 AA 无障碍合规
    └── 📋 Code Quality Agent → 代码味道 + 最佳实践审查
    │
    ▼
📊 Code Health Report（综合健康报告）
```

与单 Agent 审查相比，Code Squad 的并行多维度审查能发现 **2-3 倍** 的问题，且每个维度都由该领域的专家 Agent 负责。

---

## 🚀 快速开始

### 安装

```bash
# 1. 克隆仓库
git clone https://github.com/ai-empowerment-engine/code-squad.git

# 2. 将 skill 链接到 Claude Code
claude code skills install ./code-squad

# 3. 开始使用
/code-squad src/
```

### 基本用法

```bash
# 审查当前打开的文件
/code-squad

# 审查指定文件
/code-squad src/components/GamePlayer.tsx

# 审查整个目录
/code-squad src/

# 审查 git 变更（最近3次提交）
/code-squad HEAD~3..HEAD

# 快速模式（仅显示高危问题）
/code-squad src/ --scope=quick

# 输出 JSON 格式
/code-squad src/ --output=json
```

---

## 📋 使用指南

### 命令参数

| 参数 | 说明 | 可选值 | 默认值 |
|:-----|:-----|:------|:------|
| `target` | 审查目标 | 文件路径 / 目录 / git diff | 当前文件 |
| `--severity` | 最低报告级别 | `critical` `high` `medium` `low` | `low` |
| `--output` | 输出格式 | `markdown` `json` | `markdown` |
| `--scope` | 审查深度 | `full` `quick` | `full` |

### 配置文件

在项目根目录创建 `.code-squad.yaml` 来自定义行为：

```yaml
# .code-squad.yaml
dimensions:
  security: true
  performance: true
  accessibility: false  # 后端项目可关闭
  code-quality: true

thresholds:
  min_severity: medium  # 只报告 medium 及以上

ignore:
  files:
    - "*.test.ts"
    - "node_modules/**"
  rules:
    - "no-console"

output:
  save_to_file: true
  file_path: "./reports/code-health/"
```

---

## 🔍 审查维度

### 🔒 Security（安全审查）

基于 **OWASP Top 10:2021** 和 **CWE Top 25** 标准：

- 硬编码密钥/Token 检测
- SQL/XSS/命令注入扫描
- 认证与授权缺陷
- 依赖库漏洞检查
- 敏感数据泄露
- CORS/CSRF 配置审查

> 审查 Agent: `Security Architect` + `Application Security Engineer`

### ⚡ Performance（性能审查）

覆盖前端 + 后端全栈性能：

- React 重渲染分析
- 大列表虚拟滚动
- 代码分割与懒加载
- N+1 查询检测
- 内存泄漏扫描
- 缓存策略建议
- Bundle 体积分析

> 审查 Agent: `Performance Benchmarker`

### ♿ Accessibility（无障碍审查）

严格遵循 **WCAG 2.1 Level AA** 标准：

- 语义化 HTML 审计
- ARIA 属性正确性
- 键盘导航完整性
- 色彩对比度检查
- 屏幕阅读器兼容性
- 焦点管理审查

> 审查 Agent: `Accessibility Auditor`

### 📋 Code Quality（代码质量审查）

专注可维护性和工程最佳实践：

- TypeScript 类型安全
- DRY 原则检查
- 圈复杂度分析
- 错误处理完整性
- 命名规范审查
- 测试覆盖率评估

> 审查 Agent: `Code Reviewer`

---

## 📊 输出示例

审查结果是一份结构化的 **Code Health Report**：

```markdown
## 🔍 代码健康报告

### 🏥 总体健康评分
**82 / 100** — 等级 **B** (良好)

### 📊 严重性分布
- 🔴 Critical:  1
- 🟠 High:      3
- 🟡 Medium:    7
- 🔵 Low:       4
- ⚪ Info:      2

### 🔴 Critical 发现
#### SEC-001: 硬编码的 API 密钥
- **文件**: src/config/api.ts:12
- **问题**: DeepSeek API Key 硬编码在源码中
- **修复**: 移至 .env 文件，使用 process.env 引用
- **CWE**: CWE-798
- **修复难度**: ⚡ Quick (5 min)
```

健康评分计算方式：

```
分数 = 100 - (critical×25 + high×15 + medium×5 + low×1)
等级 = A(90-100) B(75-89) C(60-74) D(40-59) F(0-39)
```

---

## 📁 文件结构

```
code-squad/
├── SKILL.md                          # Skill 主定义文件
├── README.md                         # 本文件
├── prompts/                          # 审查 Prompt 模板
│   ├── security-review.md            # 安全审查指令
│   ├── performance-review.md         # 性能审查指令
│   ├── accessibility-review.md       # 无障碍审查指令
│   └── code-quality-review.md        # 代码质量审查指令
├── schemas/
│   └── finding-schema.json           # 结构化发现 JSON Schema
└── templates/
    └── report-template.md            # 报告模板
```

---

## 🔧 要求

- **Claude Code** CLI 或 IDE 扩展（最新版本）
- 支持 Skill 系统的 Claude 模型（Claude Opus 4.x / Sonnet 4.x）
- 项目需包含源码文件（`.ts`, `.tsx`, `.js`, `.jsx`, `.py`, `.go` 等）

---

## 🗺️ 路线图

- [ ] **v1.1**: 支持更多语言（Python, Go, Rust）
- [ ] **v1.2**: 历史报告对比（trend analysis）
- [ ] **v1.3**: 自动修复建议（auto-fix CLI）
- [ ] **v2.0**: CI/CD 集成（GitHub Action）
- [ ] **v2.1**: 自定义审查规则引擎

---

## 🤝 贡献

欢迎贡献新的审查维度、Prompt 改进或 Bug 修复！

```bash
# 开发流程
1. Fork 本仓库
2. 创建功能分支: git checkout -b feat/new-dimension
3. 添加审查 Prompt 到 prompts/ 目录
4. 更新 SKILL.md 中的 Agent 编排
5. 提交 PR
```

### 添加新的审查维度

1. 在 `prompts/` 目录创建新的审查 Prompt 文件
2. 在 `SKILL.md` 的 Step 3 中添加新的 Agent 调用
3. 更新 `finding-schema.json` 的 `category` enum
4. 更新 `report-template.md` 添加新维度的报告区域

---

## 📄 许可证

MIT License © 2026 AI赋能引擎团队

---

<div align="center">

🔒 **Security** · ⚡ **Performance** · ♿ **Accessibility** · 📋 **Code Quality**

*Four Agents. One Report. Better Code.*

</div>
