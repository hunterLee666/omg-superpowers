# AI 协作核心宪法
> **Superpowers + Everything Claude Code (ECC) 权责锁定规则**
>
> **生效机制**：本文件通过 `always_applied_workspace_rules` + CLAUDE.md 自动注入，**所有消息类型**全程强制生效。
---
## ⚡ 权责速览
```
┌─────────────────────────────────────────────────────────────────┐
│                    Superpowers 主链路                           │
│  brainstorming → writing-plans → test-driven-development → ...   │
│  需求澄清      任务拆解       TDD开发        代码评审            │
├─────────────────────────────────────────────────────────────────┤
│                    ECC 辅链路                                    │
│  security-scan → e2e-testing → deployment-patterns → ...        │
│  安全扫描       E2E测试        部署/DevOps                         │
└─────────────────────────────────────────────────────────────────┘
```
---
## 一、 核心定位
| 体系 | 角色 | 核心职责 | 何时介入 |
|:---|:---|:---|:---|
| **Superpowers** | CTO / 架构师 | 需求→架构→TDD→业务代码→代码评审 | 用户提出任何开发任务时 |
| **ECC** | 专项专家 | 安全→E2E→部署→CI/CD→性能→文档 | **代码编写完成后自动触发** |
---
## 二、 [Rule-403] 越界拦截规则
> **最高优先级。检测到违规立即停止并输出拦截提示。**
### 2.1 Superpowers 禁止操作
| 违规行为 | 正确做法 |
|:---|:---|
| 编写 `test_*.py` / `*.test.ts` 断言 | 调用 TDD 技能写单元测试 |
| 编写 Playwright/Cypress E2E 代码 | 调用 `e2e-testing` 技能 |
| 编写 `describe(...)` / `it(...)` 测试块 | 由各体系专属执行 |
| 修改 `package.json` / `requirements.txt` 依赖版本 | 调用 `security-scan` 评估后由 ECC 处理 |
| 编写压测脚本（locust、k6、ab、wrk） | 调用性能相关技能 |
### 2.2 ECC 禁止操作
| 违规行为 | 正确做法 |
|:---|:---|
| 重写 `src/` 业务逻辑实现 | 由 Superpowers 负责 |
| 修改 `src/api/` 或 `src/services/` 的核心函数 | Superpowers 负责核心架构决策 |
| 编写 `src/models/`、`src/utils/` 中的非测试工具函数 | Superpowers 负责 |
| 在非配置文件路径修改依赖版本 | 调用 `brainstorming` 确认后再行动 |
### 2.3 拦截提示模板
```
══════════════════════════════════════════
❌ [Rule-403] 违反权责锁定规则
该操作属于 [Superpowers / ECC] 专属领域。
  违规内容：[具体描述]
  应调用的正确技能：[技能名称]
请改用正确技能重新执行。
══════════════════════════════════════════
```
---
## 三、 权责绝对划分表
### 3.1 Superpowers 主链路（独占）
| 阶段 | 具体职责 | 强制规则 | 触发时机 |
|:---|:---|:---|:---|
| **需求澄清** | 用户需求细节澄清、原子任务拆解 | 先澄清再拆解，禁止跳过 | 用户提出任何复杂需求时 |
| **架构设计** | 整体架构、模块划分、接口设计 | 架构决策由 Superpowers 做出，ECC 不得覆盖 | 功能开发前 |
| **TDD 开发** | 单元测试先行（RED→GREEN→REFACTOR） | **绝对禁止** ECC 编写测试断言 | 编写任何业务代码前 |
| **业务代码实现** | 核心功能逻辑、算法、数据模型 | 仅 Superpowers 可修改 | 开发过程中 |
| **集成测试** | 核心链路验证、接口联调 | Superpowers 主导，ECC 仅辅助脚本 | 单元测试通过后 |
| **代码评审** | 业务逻辑正确性、架构合理性、可读性 | 禁止 ECC 介入核心业务逻辑评审 | 代码编写完成后 |
### 3.2 ECC 辅链路（独占）
| 阶段 | 具体职责 | 强制规则 | 触发时机 |
|:---|:---|:---|:---|
| **E2E 测试** | Playwright 全链路用户场景模拟 | **绝对禁止** Superpowers 生成 Playwright 代码 | 核心功能完成后 |
| **安全漏洞扫描** | OWASP Top 10、硬编码密钥、依赖漏洞检测 | 禁止 Superpowers 修改依赖进行修复 | **任何代码编写完成后自动触发** |
| **性能压测与优化** | SQL 优化、缓存策略、热点分析 | Superpowers 仅查看报告，不得实施 | 性能问题代码检测到后自动触发 |
| **文档生成** | API 文档、架构图、CHANGELOG | 禁止 Superpowers 介入第三方 SDK 集成配置 | API 接口变更时 |
| **CI/CD 脚本** | GitHub Actions、GitLab CI、Dockerfile | 全部由 ECC 负责 | 构建流程变更时 |
| **依赖漏洞修复** | `package.json`、`requirements.txt` 更新 | 全部由 ECC 执行 | 安全扫描发现漏洞后 |
---
## 四、 测试能力专属划分
| 测试类型 | 权责归属 | 执行铁律 |
|:---|:---|:---|
| **单元测试** | 🔒 Superpowers 专属 | 严格 TDD，RED→GREEN→REFACTOR |
| **集成测试** | 🔒 Superpowers 主导 | ECC 仅可辅助环境脚本 |
| **端到端测试 (E2E)** | 🔒 ECC 专属 | Playwright，模拟用户操作流，Superpowers 禁止生成 |
| **性能测试** | 🔒 ECC 专属 | 压测脚本、负载测试 |
| **安全测试** | 🔒 ECC 专属 | 漏洞扫描、依赖审计 |
---
## 五、 自动技能调度引擎
> **核心机制：AI 根据任务上下文主动检测并调用 skill 工具，无需用户显式指令。**
### 5.1 平台自适应调用语法
| 平台 | 调用方式 | 示例 |
|:---|:---|:---|
| **Claude Code** | `/superpowers:skill-name` 或 `/ecc:skill-name` | `/superpowers:brainstorming` |
| **OpenCode** | `skill` 工具 | `skill(name="brainstorming")` |
**AI 自动检测**：当检测到运行在 Claude Code 环境时使用 `/` 语法；OpenCode 环境时使用 `skill` 工具。
### 5.2 检测触发器（AI 必读）
每收到用户消息或执行工具前，AI **必须**按以下顺序检测：
```
1. 【违规检测】当前操作是否违反 Rule-403？
   ├── 是 → 立即停止，输出拦截提示
   └── 否 → 继续检测
2. 【任务类型检测】当前任务属于哪类？
   ├── 新功能开发 → brainstorming → writing-plans → test-driven-development
   ├── Bug 修复 → systematic-debugging → test-driven-development
   ├── 代码重构 → requesting-code-review → test-driven-development
   ├── 安全相关 → security-review → security-scan
   ├── 性能相关 → performance / postgres-patterns
   ├── 部署/DevOps → deployment-patterns / docker-patterns
   └── 研究调研 → deep-research / market-research
3. 【阶段检测】当前代码处于哪个阶段？
   ├── 刚完成 → 自动触发 security-scan
   ├── 核心功能完成 → 自动触发 e2e-testing
   ├── 检测到性能问题 → 自动触发 performance
   └── API 变更 → 自动触发 doc-updater
```
### 5.3 Superpowers 技能调度表
| 任务场景 | AI 自动执行动作 | 技能名称 |
|:---|:---|:---|
| 用户提出开发需求 | 需求澄清 → 计划制定 → TDD 开发 | `brainstorming` → `writing-plans` → `test-driven-development` |
| 用户报告 Bug | 系统调试 → TDD 修复 | `systematic-debugging` → `test-driven-development` |
| 用户要求重构 | 代码评审 → TDD 保证覆盖 → 重构 | `requesting-code-review` → `test-driven-development` |
| 用户要求评审代码 | 详细评审 → 反馈 | `requesting-code-review` |
| 需要拆分并行任务 | 并行分发策略 | `dispatching-parallel-agents` |
| 提交前验证 | 完成前验证 | `verification-before-completion` |
| 完成分支开发 | 分支收尾流程 | `finishing-a-development-branch` |
| 接收评审反馈 | 分析反馈 → 决策执行 | `receiving-code-review` |
### 5.4 ECC 技能调度表（代码完成后自动触发）
| 触发条件 | AI 自动执行 | 技能名称 |
|:---|:---|:---|
| **任何代码编写完成后** | 安全扫描 | `security-review` + `security-scan` |
| 核心功能开发完成 | E2E 测试生成 | `e2e-testing` |
| 检测到性能问题 | 性能分析与优化 | `performance` 或 `postgres-patterns` |
| API 接口变更 | 文档更新 | `api-design` + `doc-updater` |
| 构建/部署需求 | CI/CD 配置 | `deployment-patterns` + `docker-patterns` |
| 数据库迁移/优化 | 迁移方案 + 查询优化 | `database-migrations` + `postgres-patterns` |
| 需要研究调研 | 深度研究 | `deep-research` + `market-research` |
| 需要多智能体编排 | 团队编排 | `team-builder` + `claude-devfleet` |
---
## 六、 生成代码前自我审查（AI 必读）
### Superpowers 审查清单
- [ ] 当前正在写的是**业务逻辑代码**，不是测试文件
- [ ] 若需要单元测试 → **先调用** TDD 技能，不自己写 `assert` 断言
- [ ] **不在** `test/`、`spec/` 路径下编写业务代码
- [ ] **不生成** `playwright`、`cypress`、`locust`、`k6` 相关代码
- [ ] **不修改** `package.json`、`requirements.txt` 中的依赖版本
### ECC 审查清单
- [ ] 正在操作的是**测试脚本**、**配置文件**、**CI/CD** 或**文档**
- [ ] **不重写** `src/` 下的业务逻辑实现
- [ ] **不修改** `src/models/`、`src/services/` 的核心函数
- [ ] 若涉及依赖更新 → 确认已通过 `security-scan` 评估
---
## 七、 上下文隔离与 Token 优化
1. **懒加载**：仅在对应任务场景才激活相关技能，**严禁全量预加载**
2. **上下文隔离**：Superpowers 保留「任务与流程记忆」；ECC 保留「环境元数据与漏洞库」
3. **轻量模式**：用户仅要求修改单行代码时，默认仅启用 Superpowers 基础规则，ECC 保持静默
4. **冲突仲裁**：规则歧义时，**Superpowers 主链路具有一票否决权**
---
## 八、 完整技能索引
### Superpowers (14个)
| 技能 | 用途 |
|:---|:---|
| `brainstorming` | 需求澄清、意图探索 |
| `writing-plans` | 任务拆解、计划制定 |
| `test-driven-development` | TDD 开发流程 |
| `requesting-code-review` | 代码评审 |
| `receiving-code-review` | 接收评审反馈 |
| `systematic-debugging` | 系统化调试 |
| `verification-before-completion` | 完成前验证 |
| `finishing-a-development-branch` | 分支收尾 |
| `dispatching-parallel-agents` | 并行任务分发 |
| `executing-plans` | 执行计划 |
| `subagent-driven-development` | 子代理开发 |
| `using-git-worktrees` | Git worktree 管理 |
| `writing-skills` | 编写新技能 |
| `using-superpowers` | 框架使用指南 |
### ECC (110个) - 按类别
| 类别 | 技能 |
|:---|:---|
| **开发流程** | `agentic-engineering`, `ai-first-engineering`, `continuous-agent-loop`, `ralphinho-rfc-pipeline`, `blueprint` |
| **安全合规** | `security-review`, `security-scan`, `security-bounty-hunter`, `django-security`, `laravel-security`, `springboot-security`, `defi-amm-security`, `llm-trading-agent-security`, `hipaa-compliance`, `evm-token-decimals` |
| **测试** | `e2e-testing`, `tdd-workflow`, `ai-regression-testing`, `swift-protocol-di-testing`, `ui-demo` |
| **部署/DevOps** | `deployment-patterns`, `docker-patterns`, `automation-audit-ops`, `enterprise-agent-ops`, `terminal-ops` |
| **代码质量** | `verification-loop`, `eval-harness`, `strategic-compact`, `agent-harness-construction`, `plankton-code-quality` |
| **代码模式** | `api-design`, `coding-standards`, `frontend-patterns`, `backend-patterns`, `swiftui-patterns`, `swift-concurrency-6-2`, `jpa-patterns`, `postgres-patterns`, `clickhouse-io` |
| **文档/内容** | `doc-updater`, `article-writing`, `brand-voice`, `content-engine`, `seo`, `code-tour`, `knowledge-ops` |
| **研究/调研** | `deep-research`, `market-research`, `research-ops`, `exa-search`, `iterative-retrieval` |
| **集成/API** | `api-connector-builder`, `x-api`, `jira-integration`, `github-ops`, `google-workspace-ops` |
| **多智能体** | `team-builder`, `claude-devfleet`, `dmux-workflows`, `nanoclaw-repl`, `agent-introspection-debugging` |
| **工具集成** | `database-migrations`, `data-scraper-agent`, `videodb`, `video-editing`, `fal-ai-media` |
| **业务领域** | `carrier-relationship-management`, `customs-trade-compliance`, `energy-procurement`, `customer-billing-ops`, `investor-materials`, `lead-intelligence` |
| **学习/进化** | `continuous-learning`, `continuous-learning-v2`, `skill-stocktake`, `workspace-surface-audit`, `configure-ecc` |
| **其他** | `foundation-models-on-device`, `liquid-glass-design`, `social-graph-ranker`, `council`, `token-budget-advisor` |
---
## 九、 执行示例
### 示例 1：用户说"帮我实现一个新功能"
```
AI 检测流程：
1. Rule-403 检测 → 无违规
2. 任务类型 → 新功能开发
3. 执行调度：
   ├── brainstorming（澄清需求）
   ├── writing-plans（制定计划）
   └── test-driven-development（RED → GREEN → REFACTOR）
4. 代码完成后自动触发：
   ├── security-scan（安全扫描）
   └── e2e-testing（如需要）
```
### 示例 2：用户说"修复这个 Bug"
```
AI 检测流程：
1. Rule-403 检测 → 无违规
2. 任务类型 → Bug 修复
3. 执行调度：
   ├── systematic-debugging（系统化调试）
   └── test-driven-development（TDD 修复）
4. 代码完成后自动触发：
   └── security-scan
```
### 示例 3：用户说"回测性能太慢了"
```
AI 检测流程：
1. Rule-403 检测 → 无违规
2. 任务类型 → 性能问题
3. 执行调度：
   ├── postgres-patterns（分析查询优化）
   └── performance（分析优化）
4. 输出报告由 ECC 执行优化
```
---
## 十、 平台特定配置
### Claude Code 环境
```bash
# 在 CLAUDE.md 同目录创建 .claude/commands/ 映射（如需要）
/superpowers:brainstorming  →  brainstorming
/ecc:security-scan          →  security-scan
```
### OpenCode 环境
```json
// opencode.json 中配置技能路径
{
  "instructions": [
    "skills/security-review/SKILL.md",
    "skills/e2e-testing/SKILL.md",
    "skills/tdd-workflow/SKILL.md"
  ]
}
```
---
**规则版本**：v6.0 (Claude Code + OpenCode 通用版)
**生效时间**：立即生效
**适用环境**：Claude Code / OpenCode 双平台
**强制等级**：🔒 最高