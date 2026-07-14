# AI 开源贡献操作系统对话总结

## 一句话结论

这个想法不应被定义为一个简单的“赏金猎人脚本”，而应定位成：

> 面向独立开发者的 AI 开源贡献与赏金任务工作台。

它通过“发现机会、评估价值、制定方案、隔离执行、人工审核、提交 PR、持续跟踪”形成完整闭环，同时服务两个目标：获得赏金收入，以及通过高质量开源贡献积累技术能力、作品和个人声誉。

## 核心产品价值

产品真正解决的不是“让 AI 自动写代码”，而是以下四个问题：

- 从大量开源 Issue 中，更早发现值得投入的机会。
- 判断任务的奖金可信度、技术匹配度和被维护者接受的概率。
- 让 AI 的分析、方案、修改、测试和提交过程可控、可审计。
- 长期积累项目、维护者、技术栈、合并率和赏金平台等贡献关系数据。

最终，系统应能根据用户的能力、历史贡献和维护者关系，推荐“最可能成功的下一个开源任务”。

## 完整产品闭环

```mermaid
flowchart TD
    A[每日扫描 GitHub 和赏金平台] --> B[收集数百个候选 Issue]
    B --> C[规则过滤与初步评分]
    C --> D[深度分析前 20～30 个候选]
    D --> E[精选每日 10 个机会]
    E --> F[用户查看详情并选择 Issue]
    F --> G[AI 阅读仓库、贡献指南和历史 PR]
    G --> H[生成结构化修改方案]
    H --> I[用户与 AI 多轮讨论]
    I --> J[锁定方案版本]
    J --> K[隔离环境实现和测试]
    K --> L[独立 Reviewer 校对]
    L --> M[展示 Diff、测试和风险报告]
    M --> N[用户确认]
    N --> O[推送分支并创建 Draft PR]
    O --> P[跟踪审核、修改、合并和赏金]
```

系统必须把用户确认放在关键节点上，尤其不能默认自动领取任务、批量评论 Issue 或直接创建正式 PR。

## 机会来源与推荐组合

赏金任务数量并不稳定，因此不能只依赖单一平台，也不能只寻找“有钱的 Issue”。候选来源可以包括：

- GitHub Search。
- Opire、Algora、IssueHunt 等赏金平台。
- 用户关注的仓库、组织和技术关键词。
- `bounty`、`reward`、`help wanted`、`good first issue`、`contribution welcome` 等标签或文本。

每日推荐的 10 个 Issue 可以按以下结构组合：

| 类型 | 数量 | 目标 |
| --- | ---: | --- |
| 明确赏金 | 3 | 获取直接收入 |
| 高影响力项目 | 3 | 积累 GitHub 声誉和作品 |
| 技术匹配项目 | 2 | 提高完成与合并成功率 |
| 战略型项目 | 2 | 为 xcli、Agent、MCP、OpenClaw 等自身生态积累能力 |

## 三级筛选漏斗

### 1. 候选收集

每天从多个来源增量获取数百个候选 Issue。扫描服务需要缓存、去重、退避和增量同步，以控制 API 请求与 AI 成本。

### 2. 规则过滤

在调用大模型前，先排除明显不合适的任务，例如：

- 仓库已归档或没有开源许可证。
- Issue 已分配，或已有贡献者明确表示正在处理。
- 维护者长期不活跃，外部 PR 很少被合并。
- Issue 描述、验收条件或赏金规则严重缺失。
- 工作范围过大、疑似重复，或没有可运行的测试方式。

### 3. AI 深度分析

只对规则评分靠前的 20～30 个候选进行仓库和代码级分析，最终精选 10 个。这样既能提高推荐质量，也能避免对所有候选进行昂贵的全量分析。

## 机会评分模型

每个 Issue 可以得到一个 0～100 分的综合分数：

```text
总分 =
奖励与兑现可靠性 × 22%
+ 被维护者接受概率 × 20%
+ 与用户技术栈匹配度 × 18%
+ 项目影响力 × 15%
+ Issue 清晰度 × 10%
+ 当前竞争程度 × 10%
+ 学习和作品集价值 × 5%
- 风险扣分
```

其中需要重点判断：

- 奖金是否托管、是否需要 Claim、付款历史、截止时间和竞争规则。
- 维护者活跃度、响应速度、外部 PR 合并率和验收标准是否明确。
- 是否需要签署 CLA，项目是否接受 AI 辅助代码，是否已有相似 PR。
- 用户是否熟悉相关语言、框架、构建系统和测试方式。
- 项目的提交、Release、Issue、PR 和生态依赖是否持续活跃。

Star 数只能作为项目影响力的一项指标，不能独立决定推荐结果。

## Issue 详情页

详情页应集中展示六类信息：

1. **项目信息**：简介、语言、License、Star、维护活跃度、Release、贡献规则、测试方式和 CLA。
2. **Issue 分析**：原始需求、AI 摘要、当前行为、预期行为、验收条件、缺失信息、相似 Issue/PR 和竞争者。
3. **潜在价值**：赏金金额与可信度、技术匹配度、项目影响力、学习价值、作品集价值、预计投入和综合推荐指数。
4. **修改方案**：目标、相关文件、实施步骤、测试、命令、风险和需要向维护者确认的问题。
5. **方案对话**：允许用户限制修改范围、禁止新增依赖、要求兼容旧版本或先补测试等。
6. **执行与审核结果**：文件列表、完整 Diff、测试结果、失败项、新增依赖、风险、Commit 和 PR 文案。

## 方案版本管理

修改方案不应是一段临时文本，而应保存为结构化、可追踪的对象：

```json
{
  "goal": "需要解决的问题",
  "acceptance_criteria": [],
  "files_to_inspect": [],
  "files_likely_to_change": [],
  "implementation_steps": [],
  "tests_to_add": [],
  "commands_to_run": [],
  "risks": [],
  "questions_for_maintainer": []
}
```

每轮讨论生成一个新的方案版本，例如 `Plan V1`、`Plan V2`、`Plan V3`。执行前必须锁定明确版本及其 Hash，避免 Agent 在执行过程中自行改变目标。

## 五阶段执行流程

### 1. Explore：只读探索

克隆并阅读仓库、README、CONTRIBUTING、代码结构、测试、Git 历史和相似 PR，但不能修改文件。

### 2. Implement：实现修改

根据锁定方案创建任务分支，修改代码和测试，并记录执行命令与修改原因。

### 3. Verify：自动验证

按项目实际情况运行单元测试、集成测试、Lint、类型检查、构建、依赖检查、Secret Scan 和修改范围检查。

### 4. Review：独立校对

由独立 Reviewer 检查需求覆盖、兼容性、测试完整性、无关修改、依赖风险和 PR 描述，避免编码 Agent 自我审核。

### 5. Submit：用户确认后提交

先向用户展示完整结果。用户可以继续修改、进入工作区、重跑测试或接受修改；默认只创建 Draft PR，不默认正式提交。

## 安全隔离原则

开源仓库中的安装、测试和构建脚本都应被视为不可信代码，不能直接在主机上执行。运行环境至少需要：

- 使用一次性 Docker 容器和独立文件系统。
- 不挂载 SSH 私钥，不注入 GitHub Token 或用户环境变量。
- 限制网络、CPU、内存和磁盘。
- 记录所有命令，执行结束后销毁环境。

代码执行和 GitHub 提交必须分离：

```text
Sandbox Runner
  只处理临时仓库和生成 Git Diff
  没有 GitHub 写权限

GitHub Service
  只读取用户审核通过的 Diff
  用户确认后才允许 Push 和创建 PR
```

这是产品的核心安全边界，而不是后期补充功能。

## 任务状态设计

状态模型需要覆盖真实开源协作流程，而不是简单的 Todo、Doing、Done：

```text
Discovered -> Watching -> Interested -> Claim Pending -> Claimed
-> Analyzing -> Planning -> Plan Approved -> Executing -> Reviewing
-> Ready -> Draft PR -> Submitted -> Changes Requested
-> Merged -> Reward Pending -> Rewarded
```

任务也可能进入 `Rejected` 或 `Abandoned`。所有状态变化应保留时间和原因，方便后续统计成功率与失败模式。

## 贡献面板与长期数据

每日可记录：

- 扫描、分析、入选和完成方案的 Issue 数量。
- 执行任务、提交 PR、合并 PR 和收到 Review 的数量。
- 赏金收入、Token 成本、人工时间和 PR 合并率。

贡献热力图可以在代码贡献、PR 提交、PR 合并、赏金收入和开源活跃度之间切换，并进一步生成月度报告。

长期来看，系统还应积累：

- 用户在哪些技术栈上的合并率最高。
- 哪些项目适合持续贡献。
- 哪些维护者曾积极回复或合并用户的 PR。
- 哪些赏金平台更可靠、兑现更快。
- 不同任务类型的实际投入、成功率和收益。

## 推荐技术架构

```mermaid
flowchart TD
    A[Scheduler] --> B[Issue Discovery]
    B --> C[Filter and Ranking Engine]
    C --> D[Opportunity Database]
    D --> E[Web Dashboard]
    E --> F[Chat and Plan Versions]
    F --> G[Execution Orchestrator]
    G --> H[Coder]
    G --> I[Tester]
    G --> J[Reviewer]
    H --> K[Isolated Sandbox]
    I --> K
    J --> K
    K --> L[Diff, Test and Risk Report]
    L --> M[用户确认]
    M --> N[GitHub Service]
    N --> O[Fork, Push and PR]
    O --> P[Webhooks and Status Sync]
    P --> D
```

第一版技术选型建议：

| 模块 | 建议 |
| --- | --- |
| 前端 | Next.js + TypeScript + shadcn/ui |
| 后端 | FastAPI |
| 数据库 | SQLite 起步，后期 PostgreSQL |
| 队列 | Redis + Celery 或 RQ |
| Git 操作 | Git CLI + `gh` CLI |
| GitHub 接入 | 本地使用 `gh auth`，产品版使用 GitHub App |
| AI 编排 | Python 状态机 |
| 执行沙箱 | Docker；Mac 本地可配合 OrbStack |
| 实时日志 | WebSocket 或 SSE + 结构化 JSON 日志 |
| Diff 展示 | Monaco Diff Editor |

## 与 xcli 的关系

第一版不必立即实现复杂的多 Agent 编排，但应先定义统一的 Coding Provider 接口：

```python
class CodingProvider:
    def inspect(self, task, workspace): ...
    def plan(self, task, workspace): ...
    def implement(self, plan, workspace): ...
    def test(self, workspace): ...
    def review(self, plan, workspace): ...
    def repair(self, feedback, workspace): ...
```

底层先接入 Codex CLI，未来再由 xcli 统一调度 Codex CLI、Claude Code、Gemini CLI、OpenClaw Agent 或本地模型。这个平台可以成为 xcli 的首个完整真实业务场景。

## 第一版 MVP 范围

第一版只做：

1. 单用户、只支持 GitHub。
2. 重点支持 Python 和 TypeScript 项目。
3. 每日扫描、评分并精选 10 个 Issue。
4. Issue 详情与 AI 深度分析。
5. 多轮方案讨论、版本管理和方案锁定。
6. 本地 Docker 隔离执行。
7. 使用 Codex CLI 作为单一编码执行器。
8. 生成 Diff、测试结果和风险报告。
9. 用户确认后创建 Draft PR。
10. 同步 PR 状态并展示贡献热力图。

第一版暂不做：

- 自动领取所有赏金或批量评论 Issue。
- 无人确认的自动提交和正式 PR。
- 多用户 SaaS、云端开发环境和支付托管。
- 十几个 Coding Agent 的复杂编排。
- 自动处理安全漏洞。
- 支持所有语言和构建系统。

## 核心护城河

长期护城河不在模型本身，而在四类数据与能力：

1. **机会发现能力**：比用户更早找到真正值得做的任务。
2. **成功率预测**：判断任务能否被接受，而不只是能否写出代码。
3. **可审计执行**：完整记录方案、命令、修改、测试和模型调用。
4. **开源关系管理**：积累用户与项目、维护者、技术栈和赏金平台之间的长期数据。

## 建议实施顺序

1. 先接 GitHub Search，完成候选收集、规则过滤和每日榜单。
2. 实现 Issue 详情页、结构化 AI 分析和评分解释。
3. 实现方案多轮讨论、版本管理、Hash 锁定与审计日志。
4. 接入 Docker 沙箱和 Codex CLI，跑通 Explore、Implement、Verify。
5. 增加独立 Reviewer、Diff 和风险报告。
6. 用户确认后通过 `gh` 创建 Draft PR，并用 Webhook 或轮询同步状态。
7. 最后增加贡献热力图、月报和个性化成功率模型。

## 最终判断

这是一个方向清晰、与 xcli 和 Agent 编排高度契合的产品。第一阶段最重要的不是覆盖更多平台或接入更多模型，而是跑通：

```text
扫描 -> 分析 -> 方案 -> 执行 -> 审核 -> Draft PR -> 状态跟踪
```

只要这个最小闭环能够稳定、安全地帮助用户完成并合并真实 PR，后续的赏金收益预测、维护者关系、个性化推荐和多模型编排才有可靠的数据基础。
