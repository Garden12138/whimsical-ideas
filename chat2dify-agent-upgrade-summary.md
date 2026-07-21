# Chat2Dify Agent 产品升级对话总结

## 一句话结论

Chat2Dify 已经具备升级为成熟 Dify Workflow Agent 的工程底座。下一阶段不应继续堆叠 Prompt 或推翻现有架构，而应在 Plan IR、编译器、DSL 预检、草稿 Hash、风险保护和任务队列之上增加一个 **Agent Runtime**，让系统形成完整的自主工作闭环：

```text
Observe → Plan → Act → Validate → Repair → Review
观察     规划    执行     校验       修复      审阅
```

产品的核心定位可以是：

> 最懂 Dify 工作流结构、版本、DSL、节点连接和运行错误的 AI Workflow Agent。

## 当前基础与所处阶段

Chat2Dify 已经拥有：

- Dify Console 内嵌面板与独立 Sidecar。
- 创建、修改、运行、发布的统一入口。
- Plan IR、修改预览与草稿 Hash。
- DSL 规范化、编译、预检和破坏性变更保护。
- 后台任务持久化。
- 对 Dify 多种应用类型的支持。

当前产品更接近一个 **安全的 Workflow Copilot 1.0**：用户请求会先被归类为创建、修改预览、应用或运行等预定义操作，再进入确定性的执行链路。

这套设计安全、可测试且不容易误操作 Dify，但也限制了 Agent 的自主性：

- 一次通常只能处理一种预定义意图。
- 不擅长完成包含多个步骤的业务目标。
- 不会根据中间结果主动调整计划。
- 校验或运行失败后不能自动诊断和修复。
- 用户需要按照系统预期的表达方式发出指令。

因此，已有安全执行层应该继续保留，新 Agent Runtime 只负责观察状态、规划步骤和选择能力。

## n8n AI Workflow Builder 的关键启发

n8n 给人“无所不能”的感觉，并非只因为模型更强，而是因为它同时具备以下能力：

1. **完整上下文感知**：能够读取当前工作流、节点定义、参数、连接和模拟执行数据，从而理解“这里”“这个节点”等局部指代。
2. **持续增量编辑**：不会每轮重建整份工作流，而是读取当前状态后只修改相关部分。
3. **动态能力目录**：通过节点目录和 Schema 获取节点用途、必填参数、输入输出及 Credential 信息，而不是依赖 Prompt 记忆全部节点知识。
4. **可见的执行过程**：持续展示分析、选节点、配置、连接、校验和修复等阶段，让用户知道系统正在做什么。
5. **创建与调试一体化**：生成后还能运行、定位失败节点、分析错误、修改并重新验证。

Chat2Dify 不必复制 n8n 的广度，而应在 Dify 的理解和调试深度上形成差异化。

## 建议的产品定位

建议使用 `Chat2Dify — Dify Workflow Copilot` 或 `Chat2Dify Agent Studio` 作为产品方向。

核心能力包括：

- 解释已有 Dify Workflow。
- 根据自然语言完成局部、增量修改。
- 自动补齐变量映射并检查类型兼容性。
- 检测不可达节点、孤立节点和错误连接。
- 根据运行错误定位并修复失败节点。
- 自动生成测试输入并验证草稿。
- 为工作流增加异常处理和人工兜底。
- 重构复杂工作流或拆分子工作流。
- 迁移不同 Dify 版本的 DSL。
- 自动生成工作流说明文档。
- 围绕业务目标持续迭代，而非一次性生成。

与 n8n 的差异可以概括为：

> n8n AI Workflow Builder 擅长广泛构建自动化流程；Chat2Dify 擅长深入理解、创建、修改、测试、诊断和修复 Dify 应用。

## 建议的整体架构

```text
Chat2Dify UI
对话 / 进度 / Diff / 运行结果 / 回滚
  ↓
Agent Runtime
Context Builder / Goal Planner / Tool Loop
Policy & Approval / Validation & Repair / Trace & Memory
  ↓
Tool Registry
读取 / 资源发现 / 编辑 / 校验 / 运行 / 修复 / 提交
  ↓
现有安全执行层
Plan IR / Compiler / Normalizer / Guard
Draft Hash / Dify Adapter / Task Queue
  ↓
Dify
```

最重要的边界是：

> Agent 只能调用结构化 Tool，Tool 再调用现有安全执行层；Agent 永远不能直接修改原始 DSL。

## Agent Runtime 的核心循环

Agent 应从一次性生成器升级为循环式执行器：

1. 读取当前工作流和局部上下文。
2. 根据用户目标生成可调整的分步计划。
3. 选择并调用结构化工具。
4. 将工具结果和错误加入观察记录。
5. 对当前草稿执行结构、Schema、变量和资源校验。
6. 校验失败时，根据错误重新规划并修复。
7. 必要时生成测试输入并运行 Draft。
8. 目标完成后生成业务可读 Diff，交由用户确认。
9. 达到迭代上限仍未完成时，返回部分结果和剩余错误。

为避免无限循环，应设置边界，例如：

```text
max_iterations = 8
max_test_runs = 3
max_same_error_retries = 2
```

## Tool Registry：升级的核心

能力不应继续集中在越来越长的 Planner Prompt 中，而应拆成具有严格输入输出 Schema 的工具。

### 读取类

```text
workflow.get_snapshot
workflow.get_summary
workflow.get_selected_nodes
workflow.get_variables
workflow.get_environment_variables
workflow.get_execution_history
execution.get_error
```

### 资源发现类

```text
node.catalog.search
node.schema.get
dataset.search
model.list
tool_provider.search
agent_strategy.search
trigger.search
docs.search
```

### 编辑类

```text
node.add
node.patch
node.remove
edge.connect
edge.disconnect
variable.bind
environment_variable.upsert
workflow.relayout
```

### 验证、运行与修复类

```text
workflow.validate_structure
workflow.validate_schema
workflow.validate_variables
workflow.validate_models
workflow.validate_credentials
workflow.validate_reachability
code.validate
workflow.generate_test_input
workflow.run_draft
execution.inspect
workflow.repair
workflow.rollback
```

### 预览与提交类

```text
workflow.create_preview
workflow.commit_preview
workflow.publish
```

所有工具都应使用严格的 Pydantic Schema。节点 ID、Hash 和其他确定性字段继续由服务端生成，贯彻“AI 负责理解，系统负责可靠执行”的原则。

## Plan IR 的升级方向

Plan IR 不应删除，而应拆分为两层：

| 层级 | 作用 | 特点 |
| --- | --- | --- |
| Goal Plan | 描述目标、假设、约束、步骤和依赖 | 可以根据观察和错误动态调整 |
| Patch IR | 描述新增节点、修改配置、连接等具体操作 | 严格、确定、可校验、可审阅 |

这种拆分让 Agent 可以在执行中重新规划，同时保证实际修改仍然由确定性的 Patch IR 和执行器完成。

## 验证与自动修复闭环

成熟 Agent 需要比现有 DSL 预检更细的验证体系。

### 结构校验

- 节点 ID 是否重复。
- Edge 是否引用不存在的节点。
- Start、End、Answer 是否符合应用类型。
- 是否存在孤立节点、不可达分支或非法循环。

### 变量校验

- `value_selector` 指向的节点和字段是否存在。
- 上下游输入输出类型是否兼容。
- 模板变量是否已经失效。
- 节点删除后是否仍有残留引用。

### 节点配置校验

- 必填字段是否完整。
- Model Provider、Model Name、Dataset ID 是否有效。
- Tool Provider、Agent Strategy、Trigger 是否可用。
- Code Node 的语言和代码结构是否正确。

### 运行验证

```text
生成最小测试输入
  → 运行 Draft
  → 读取执行结果
  → 定位失败节点
  → 获取错误及上下游数据
  → 选择修复工具
  → 重新运行验证
```

## 前端应升级为 Agent 工作台

### 1. Agent 状态流

通过 SSE 展示上下文加载、计划生成、工具调用、草稿修改、校验、修复、测试和确认等事件，让执行过程透明可见。

### 2. 业务可读 Diff

默认展示“新增了什么、修改了什么、连接如何变化”，同时保留 Plan IR、DSL Diff、原始 JSON/YAML 和节点级 Diff 等技术视图。

### 3. 可撤销和可恢复

每次修改建议保存：

```text
base_hash
preview_hash
patch_ir
reverse_patch
agent_trace
user_message
test_result
```

用户应能够撤销本次修改、回到上一版本、重新执行，或从某一步继续。

### 4. 局部画布上下文

从 Dify 画布打开 Chat2Dify 时，除了 `app_id`，还应传入选中节点、选中连线、当前视口、面板、脏状态和草稿 Hash，使 Agent 能准确理解“这个节点”“这两个节点之间”等指令。

## 暂不优先采用多智能体

当前阶段最合适的形态是：

> 一个主 Agent + 丰富的结构化 Tools + 确定性验证器。

过早拆成规划、节点、代码、测试、修复和审核等多个 Agent，会增加上下文同步、成本、调试、执行顺序和 Trace 可读性方面的问题。

只有在任务边界足够独立且复杂时，再考虑拆出 Code Node 编程、运行错误诊断、工作流架构审查或版本迁移等专用子 Agent。

## 建议的代码演进

可在现有 `app/agent/` 下增加以下模块：

```text
app/agent/
├── runtime.py
├── context.py
├── state.py
├── planner.py
├── policy.py
├── trace.py
├── memory.py
├── repair.py
├── registry.py
├── tools/
│   ├── base.py
│   ├── workflow_read.py
│   ├── workflow_edit.py
│   ├── node_catalog.py
│   ├── resources.py
│   ├── validation.py
│   ├── execution.py
│   └── documentation.py
└── prompts/
    ├── system.md
    ├── planning.md
    ├── repair.md
    └── summarize.md
```

同时增加 `app/evals/`，用于保存评测用例、运行器、评分器和报告。现有的 `app/compiler/`、`app/dify/`、`app/tasks.py`、Plan IR、Hash 校验和风险保护应尽量保持不变。

## 分阶段落地路线

### 阶段一：Agent Runtime MVP

- 建立 Agent 状态模型、Tool Registry 和 Workflow Snapshot。
- 实现 `inspect/search/add/patch/connect/validate` 等 6～8 个基础工具。
- 实现单 Agent 工具调用循环、最大迭代次数和完整 Trace。
- 最终仍生成现有 Modify Preview，由用户确认。

验收任务：在当前 Workflow 中增加分类分支，并保持其他节点不变。

### 阶段二：上下文感知与过程反馈

- 支持选中节点和节点级上下文。
- 增加 SSE 事件、工具调用展示和节点级 Diff。
- 支持继续修改与 Undo。

验收任务：修改选中的 LLM 节点 Prompt，并增加 JSON 输出约束。

### 阶段三：运行与自修复

- 自动生成测试输入并运行 Draft。
- 解析执行结果，定位失败节点并进行错误分类。
- 建立 Repair Loop，修复后自动重新测试。

验收任务：运行当前工作流并修复变量引用错误，直到正常返回结果。

### 阶段四：Skills 与工作流记忆

将常见能力沉淀为可复用 Skill，例如增加错误处理、人工兜底、JSON 输出、文件上传、知识检索、流式响应、工作流重构、解释工作流和优化 Prompt。

每个 Skill 应包含适用条件、目标结构、所需工具、验证规则、常见错误和测试样例。Agent 应先搜索现有 Skill，再决定是否从零规划。

### 阶段五：评测系统

建立覆盖创建、修改、修复、模型替换、错误处理、人工兜底、子工作流拆分和运行错误恢复的固定真实任务集。

持续记录：

- 任务成功率与首次成功率。
- 自动修复成功率。
- 无效 DSL 比例。
- 平均工具调用次数。
- 用户被追问次数。
- 回滚比例。
- Token 消耗与执行时间。

评测体系能够避免产品出现“看起来更智能，实际更不稳定”的问题。

## 最关键的 MVP

第一版只需打通以下闭环：

```text
读取当前 Workflow
  ↓
生成分步目标
  ↓
调用少量结构化工具
  ↓
生成 Patch IR
  ↓
执行现有校验链路
  ↓
失败时把错误反馈给 Agent 并自动修复
  ↓
生成可审阅 Diff
  ↓
用户确认应用
```

优先级应集中在三件事：

1. 建立单 Agent 的可控工具调用循环。
2. 建立结构、变量和节点配置的验证—修复闭环。
3. 将最终变化以可理解、可撤销、可确认的方式交给用户。

## 最终判断

Chat2Dify 已经解决了“AI 如何安全修改 Dify”这一成熟 Agent 产品中最难补齐的问题。真正缺少的是让 Agent 在这些护栏内拥有更强自主性的决策循环，而不是拆掉护栏或重写项目。

只要优先跑通 `Observe → Plan → Act → Validate → Repair → Review`，Chat2Dify 就能从安全的工作流 Copilot 迈向能够理解、修改、测试、诊断和修复 Dify 应用的成熟 Workflow Agent。
