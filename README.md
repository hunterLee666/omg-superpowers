# Superpowers + ECC 工作环境

<!--
AI Agent 快速理解:
- 这是一个 AI 协作框架配置文件
- 包含 Superpowers(主链路) + ECC(辅链路) 两套技能系统
- 核心规则: Rule-403 权责划分，技能自动调度
-->

> AI Agent 协作框架 - 需求澄清 → TDD开发 → 安全扫描 → E2E测试

[![AI Workflow](https://img.shields.io/badge/AI-Agent-Ready-brightgreen)](./CLAUDE.md)
[![Superpowers](https://img.shields.io/badge/Superpowers-14_skills-blue)](./superpowers/skills/)
[![ECC](https://img.shields.io/badge/ECC-110_skills-orange)](./ecc-skills/)
[![OpenCode](https://img.shields.io/badge/OpenCode-Compatible-purple)](https://opencode.ai)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Supported-blue)](https://claude.com/claude-code)

## 目录结构

```
.
├── CLAUDE.md          # 工作流宪法（必读，已加载）
├── README.md          # 本文件
├── superpowers/       # Superpowers 主框架
│   ├── skills/        # 14个核心技能
│   ├── commands/     # CLI 命令
│   └── CLAUDE.md     # 框架配置
└── ecc-skills/       # ECC 扩展技能（110个）
```

## 一句话说明

**AI 协作框架**：通过 Rule-403 权责规则 + 技能自动调度，实现 AI Agent 分工协作（Superpowers 主链路：需求→设计→TDD→代码评审；ECC 辅链路：安全→测试→部署→文档）。

---

## 快速调用指南

### 技能调用语法

```python
# OpenCode 环境
skill(name="brainstorming")      # Superpowers
skill(name="security-scan")      # ECC
```

```bash
# Claude Code 环境
/superpowers:brainstorming
/ecc:security-scan
```

### 任务类型 → 技能调度映射

| 任务类型 | 调用技能链 |
|:---|:---|
| 新功能开发 | `brainstorming` → `writing-plans` → `test-driven-development` |
| Bug 修复 | `systematic-debugging` → `test-driven-development` |
| 代码评审 | `requesting-code-review` |
| 接收评审反馈 | `receiving-code-review` |
| 并行任务分发 | `dispatching-parallel-agents` |
| 完成前验证 | `verification-before-completion` |
| 分支收尾 | `finishing-a-development-branch` |
| 任何代码完成后 | 自动触发 `security-scan` |
| 核心功能完成 | 自动触发 `e2e-testing` |
| 性能问题 | 自动触发 `postgres-patterns` |

---

## Superpowers 技能（14个 - 主链路）

| 技能名称 | 用途 | 关键字 |
|:---|:---|:---|
| `brainstorming` | 需求澄清、设计探索 | requirement, design, specification, idea |
| `writing-plans` | 任务拆解、实施计划 | implementation, plan, task |
| `test-driven-development` | TDD 开发流程 | TDD, RED, GREEN, REFACTOR, test |
| `requesting-code-review` | 代码评审 | code review, review |
| `receiving-code-review` | 接收评审反馈 | feedback, review response |
| `systematic-debugging` | 系统化调试 | debug, bug, fix, issue |
| `verification-before-completion` | 完成前验证 | verify, completion, check |
| `finishing-a-development-branch` | 分支收尾 | branch, merge, PR |
| `dispatching-parallel-agents` | 并行任务分发 | parallel, multi-agent |
| `executing-plans` | 执行计划 | execute, run plan |
| `subagent-driven-development` | 子代理开发 | subagent, delegate |
| `using-git-worktrees` | Git worktree 管理 | git worktree, branch |
| `writing-skills` | 编写新技能 | skill, create |
| `using-superpowers` | 框架使用指南 | help, usage |

---

## ECC 技能（110个 - 辅链路）

### 高频技能速查

| 场景 | 技能 | 关键字 |
|:---|:---|:---|
| 安全扫描 | `security-scan`, `security-review` | security, vulnerability, scan |
| E2E 测试 | `e2e-testing`, `tdd-workflow` | playwright, e2e, test |
| 部署配置 | `deployment-patterns`, `docker-patterns` | deploy, docker, ci/cd |
| 数据库优化 | `postgres-patterns`, `database-migrations` | database, sql, migration |
| 代码质量 | `verification-loop`, `eval-harness` | quality, verification |

### 按类别索引

| 类别 | 技能 |
|:---|:---|
| **开发流程** | `agentic-engineering`, `ai-first-engineering`, `continuous-agent-loop`, `ralphinho-rfc-pipeline`, `blueprint` |
| **安全合规** | `security-review`, `security-scan`, `security-bounty-hunter`, `django-security`, `laravel-security`, `springboot-security`, `defi-amm-security`, `llm-trading-agent-security`, `hipaa-compliance`, `evm-token-decimals` |
| **测试** | `e2e-testing`, `tdd-workflow`, `ai-regression-testing`, `swift-protocol-di-testing`, `ui-demo` |
| **部署/DevOps** | `deployment-patterns`, `docker-patterns`, `automation-audit-ops`, `enterprise-agent-ops`, `terminal-ops` |
| **代码质量** | `verification-loop`, `eval-harness`, `strategic-compact`, `agent-harness-construction`, `plankton-code-quality` |
| **代码模式** | `swiftui-patterns`, `swift-concurrency-6-2`, `jpa-patterns`, `postgres-patterns`, `clickhouse-io` |
| **文档/内容** | `article-writing`, `brand-voice`, `content-engine`, `seo`, `code-tour`, `knowledge-ops` |
| **研究/调研** | `deep-research`, `market-research`, `research-ops`, `exa-search`, `iterative-retrieval` |
| **集成/API** | `api-connector-builder`, `x-api`, `jira-integration`, `github-ops`, `google-workspace-ops` |
| **多智能体** | `team-builder`, `claude-devfleet`, `dmux-workflows`, `nanoclaw-repl`, `agent-introspection-debugging` |
| **工具集成** | `database-migrations`, `data-scraper-agent`, `videodb`, `video-editing`, `fal-ai-media` |
| **业务领域** | `carrier-relationship-management`, `customs-trade-compliance`, `energy-procurement`, `customer-billing-ops`, `investor-materials`, `lead-intelligence` |
| **学习/进化** | `continuous-learning`, `continuous-learning-v2`, `skill-stocktake`, `workspace-surface-audit`, `configure-ecc` |
| **其他** | `foundation-models-on-device`, `liquid-glass-design`, `social-graph-ranker`, `council`, `token-budget-advisor` |

---

## 权责规则（Rule-403）

### Superpowers 专属领域（不可越界）
- 业务逻辑代码实现
- 单元测试编写（RED→GREEN→REFACTOR）
- 架构设计决策
- 数据模型设计

### ECC 专属领域（不可越界）
- E2E 测试（Playwright）
- 安全漏洞扫描
- CI/CD 脚本编写
- 依赖版本修复

### 违规拦截示例

```
═══════════════════════════════════════════
❌ [Rule-403] 违反权责锁定规则
该操作属于 [Superpowers / ECC] 专属领域。
  违规内容：[具体描述]
  应调用的正确技能：[技能名称]
请改用正确技能重新执行。
═══════════════════════════════════════════
```

---

## 核心工作流

```
用户任务
    ↓
[Rule-403 检测] ← 必执行，违规即拦截
    ↓
[任务类型识别] ← 新功能/Bug/重构/安全/性能
    ↓
[技能调度] ← 自动调用对应技能链
    ↓
[执行] ← Superpowers 主链路 或 ECC 辅链路
    ↓
[自动触发] ← 代码完成后触发后续技能
```

### 执行示例

**用户："帮我实现一个新功能"**
```
1. Rule-403 检测 → 无违规
2. 任务类型 → 新功能开发
3. 调度: brainstorming → writing-plans → test-driven-development
4. 代码完成后自动触发: security-scan → e2e-testing
```

**用户："修复这个 Bug"**
```
1. Rule-403 检测 → 无违规
2. 任务类型 → Bug 修复
3. 调度: systematic-debugging → test-driven-development
4. 代码完成后 → security-scan
```

---

## 配置文件说明

| 文件 | 用途 |
|:---|:---|
| `CLAUDE.md` | 当前工作区 AI 协作宪法（AI 必读） |
| `superpowers/CLAUDE.md` | Superpowers 框架配置 |
| `superpowers/GEMINI.md` | Gemini 平台配置 |
| `superpowers/README.md` | Superpowers 官方文档 |
| `ecc-skills/*/SKILL.md` | ECC 技能定义文件 |

---

## GitHub 搜索优化

### 搜索关键词

在 GitHub 搜索以下关键词可找到本项目：

```
superpowers ECC AI agent workflow TDD skill automation
```

### Topics 标签

如需发布到 GitHub，建议添加：
- `superpowers`
- `ai-agent`
- `claude-code`
- `opencode`
- `tdd`
- `workflow-automation`
- `skill-framework`

### 描述优化

```markdown
Superpowers + Everything Claude Code (ECC) - AI 协作框架

- Rule-403 权责划分规则
- 14个 Superpowers 核心技能（需求→设计→TDD→评审）
- 110个 ECC 扩展技能（安全→测试→部署→文档）
- 自动技能调度引擎
- 支持 OpenCode / Claude Code / Gemini
```

---

## 相关资源

- [Superpowers 官方仓库](https://github.com/obra/superpowers)
- [OpenCode 官网](https://opencode.ai)
- [Claude Code 文档](https://docs.anthropic.com/en/docs/claude-code)
- [Skill 工具文档](https://docs.anthropic.com/en/docs/claude-code/core-concepts#skills)