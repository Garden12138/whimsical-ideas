# Mobile Agent Runtime 对话总结

## 一句话结论

与其继续为“有赞商城上架、良久素材采集、微信群发布”等场景分别堆叠自动化脚本，更值得长期投入的方向是：把现有的 `iPhone-use + WDA + 真机微信操作` 抽象成一个面向真实业务流程的 **Mobile Agent Runtime（手机智能体运行时）**。

它的目标不是宣称短期内可以稳定操作任意 App，而是先提供通用的手机观察、定位、操作、验证和恢复能力，再通过技能、页面知识和执行轨迹逐步扩展业务覆盖范围。

## 产品定位

用户只描述业务目标，例如：

> 从良久素材选择两个新品，提取商品内容，生成营销文案，并发送到“良久自动化AI运营”群。

系统负责完成完整闭环：

```text
理解目标
  -> 拆分任务
  -> 选择已有技能
  -> 观察手机状态
  -> 操作 App 或小程序
  -> 验证阶段结果
  -> 异常恢复或重新规划
  -> 高风险操作前请求确认
  -> 输出业务结果和执行证据
```

核心价值不再是“自动点击微信”，而是：

> 让通用 AI Agent 能够可靠地观察、理解、操作和验证手机界面，并完成真实业务任务。

## 建议的整体架构

系统可以分为四层：

| 层级 | 主要职责 | 核心模块或实现 |
| --- | --- | --- |
| 通用业务 Agent | 理解业务目标、编排跨系统任务 | OpenClaw、LangGraph、自研 Agent、Codex 等 |
| Mobile Agent Orchestrator | 任务规划、技能选择、状态管理、权限控制和记忆 | Planner、Skill Router、State Manager、Policy Engine、Memory |
| Mobile Interaction Runtime | 可靠完成手机观察、定位、操作、验证和恢复 | Observer、Grounder、Executor、Verifier、Recovery、Recorder |
| Device Runtime / Adapters | 隔离底层设备与自动化框架差异 | iPhone-use、WDA、Appium、ADB、Cloud Phone |

层与层之间可通过 MCP、HTTP 或 A2A 连接，使上层 Agent 不依赖 WDA 的底层接口，也便于未来支持 Android、模拟器和云手机。

## 核心设计原则

### 1. 用统一设备接口屏蔽 WDA 细节

设备层只负责控制手机，不理解“采集商品”或“发布营销文案”等业务语义。对上层提供少量稳定能力，例如：

```text
device.status
device.screenshot
device.get_ui_tree
device.tap
device.long_press
device.swipe
device.type_text
device.get_clipboard
device.set_clipboard
device.launch_app
device.go_back
device.pull_media
device.record_screen
```

上层描述语义目标，例如“点击文本为新品首发的静态文本”，底层再决定使用 Accessibility ID、Predicate、UI 树、OCR、视觉坐标或固定坐标完成操作。

### 2. Accessibility-first，Vision-fallback

每次操作前应构造完整状态，而不是只截一张图。观察信息包括：

- 当前 App、设备方向和分辨率。
- WDA Accessibility Tree、截图与 OCR 结果。
- UI 元素位置、键盘和弹窗状态。
- 前后帧差异、剪贴板变化和网络等待状态。
- 上一步动作及近期执行轨迹。

优先使用结构化 UI 信息，因为成本低、定位稳定；结构化信息无法覆盖目标时，再用视觉模型定位。为降低深层 UI 树的性能开销，应支持局部树、裁剪、缓存和按需获取，而不是每一步都生成完整 XML。

### 3. 语义定位优先于固定坐标

Agent 不应只返回 `(x, y)`，而应描述目标的文本、角色、所在卡片、相对关系和预期区域。Grounder 可以按以下顺序尝试：

```text
文本精确匹配
  -> Accessibility ID
  -> Predicate / Class Chain
  -> 相对位置匹配
  -> OCR 匹配
  -> 视觉模型坐标预测
  -> 有限制的探索式点击
```

这样可以减少页面布局变化造成的脚本失效。

### 4. 只暴露少量统一动作

建议将动作空间控制在约 15～25 个基础动作，例如 `tap`、`long_press`、`scroll_until`、`type_text`、`copy`、`paste`、`open_app`、`back`、`wait_for`、`capture`、`download_media`、`ask_user` 和 `finish`。

动作应表达目标和完成条件。例如使用 `scroll_until(text_visible = "商品详情")`，而不是让 Agent 连续输出多个无条件的 `swipe(up)`。

### 5. 按需反思，分层验证

不必在每一个动作后都调用大模型重新规划。更合理的执行方式是：

- 动作级验证：页面是否变化、目标是否消失、预期元素是否出现、是否弹出错误。
- 阶段级验证：例如进入详情页后，检查标题、页面类型、图片、价格或描述是否符合预期。
- 任务级反思：只有在连续失败、状态偏离或无法推进时，才让 Planner 重新规划。

对应的职责拆分为：Executor 快速执行、Verifier 验证、Recovery 处理常见异常、Planner 按需重新规划。

### 6. API 与 GUI 混合执行

不应为了获取数据而强制 Agent 在手机上点击十几次。能力选择顺序应优先考虑：

```text
官方 API
  -> 已有服务接口
  -> Deep Link / URL Scheme
  -> 剪贴板或文件接口
  -> Accessibility 自动化
  -> 视觉 GUI 操作
```

以“良久素材”为例，手机只负责进入微信小程序、打开商品和触发媒体保存；服务端负责接收媒体、OCR、ASR、文案生成和 Excel 映射；发布前由策略模块核对目标群与最终内容。

## 技能、记忆与数据飞轮

### 主动探索与页面知识

Agent 第一次进入陌生 App 时，可以有限探索导航栏、底部 Tab、返回按钮、滚动区域和主要入口，并建立页面跳转图。后续任务可复用这些页面知识，减少冷启动探索。

### 将成功轨迹沉淀为参数化技能

已经跑通的操作不应只保存在日志中，而应转换成带有参数、前置条件、里程碑、成功标准和风险等级的技能。

技能内部可以采用：

```text
稳定步骤 + 可变定位 + Agent 决策 + 验证条件
```

其中，AI Agent 负责处理不确定性，Skill 负责约束业务流程。这比固定录制回放更灵活，也比完全自由的 GUI Agent 更稳定。

### 将失败轨迹沉淀为恢复规则

如果一次执行发现“菜单尚未完全弹出导致下载按钮点击无效”，系统应记录失败特征、等待条件和重试动作。下次遇到相同问题时，优先执行已有恢复规则，而不是再次调用大模型分析。

长期应形成五类资产：

- 成功轨迹库。
- 失败模式与恢复规则库。
- 页面知识库。
- 参数化技能库。
- 元素别名和定位规则库。

## 项目的差异化方向

很多 Mobile Agent 项目主要面向自动化测试、Benchmark、Android 模拟器或单次演示。本项目更适合聚焦 **真实业务手机自动化**，并建立以下差异化能力。

### 1. 业务语义执行契约

系统不仅判断“按钮是否点击成功”，还要根据业务约束判断任务是否完成。例如核对目标群名称、商品数量与唯一性、发送内容是否一致，并返回结构化业务结果、截图、轨迹和导出文件。

### 2. 事务化执行

将高影响任务拆成四个阶段：

```text
Prepare：采集商品、生成文案、准备媒体
Validate：检查目标群、重复商品和文案内容
Commit：执行发送、发布或提交
Verify：确认结果已经出现在目标系统中
```

在 Commit 之前失败时，不应产生外部副作用。这种模式尤其适合发消息、商品上架、改价、删除、下单和支付。

### 3. 风险分级与人工确认

| 级别 | 示例 | 建议策略 |
| --- | --- | --- |
| L0 | 截图、读取页面、获取剪贴板 | 可自主执行 |
| L1 | 打开页面、搜索、填写内容 | 可自主执行 |
| L2 | 保存草稿、添加商品 | 按配置决定是否确认 |
| L3 | 发送消息、发布内容、提交订单 | 提交前预览或执行严格验证 |
| L4 | 付款、删除、修改账号安全信息 | 默认要求人工确认 |

### 4. 顺序化多模态采集

“良久素材”场景不仅需要获取文本、图片和视频，还需要保留原页面中的内容顺序，例如“文字 1、图片 1、图片 2、文字 2、视频 1”。

这一能力可以泛化成 **移动端多模态页面采集 Agent**，用于微信小程序、小红书、抖音、企业微信和没有开放 API 的内部移动系统。

## 最现实的落地路线

### 阶段一：标准化 iPhone-use 设备服务

保留现有 `iphone-use serve`，统一整理为设备状态、观察、动作、验证、等待、媒体导出、工作流执行和轨迹查询接口。

每次动作记录：

- 动作前后截图与 UI 树快照。
- 动作耗时和元素匹配方式。
- 验证结果和错误类型。
- 自动重试与恢复记录。

### 阶段二：封装 Mobile MCP Server

优先提供少量高质量工具：

```text
mobile_observe
mobile_find
mobile_act
mobile_wait
mobile_verify
mobile_run_skill
mobile_get_trace
mobile_request_approval
```

这样不同的通用 Agent 可以复用同一套手机能力。

### 阶段三：改造三个已跑通的业务流程

优先将以下流程转换成参数化技能：

```text
collect_wechat_mini_program_product
list_youzan_product
send_wechat_group_message
```

第一阶段不追求覆盖所有 App，而是把现有流程做稳定、可验证、可复用。

### 阶段四：加入 Planner、Verifier 和 Recovery

让自然语言目标可以组合多个技能，并在执行过程中自动验证业务结果、处理常见错误，必要时重新规划。

### 阶段五：建立轨迹学习与技能生成

从真实执行中持续生成新技能候选、页面知识、元素定位规则、异常恢复规则和流程优化建议，形成长期数据飞轮。

## 模型策略

第一版不建议训练自有手机 GUI 模型，采用混合架构即可：

| 组件 | 职责 |
| --- | --- |
| 通用大模型 | 业务理解、任务规划和复杂异常分析 |
| 视觉语言模型 | 截图理解、元素定位和页面状态判断 |
| 规则执行器 | 稳定动作、超时、重试和验证 |
| 技能系统 | 流程约束、经验复用和业务成功标准 |

积累足够真实轨迹后，再考虑训练小型 Grounding 模型，专门完成“截图 + 目标描述 -> 元素坐标”，由更强模型负责复杂规划，形成云端规划与端侧快速定位的组合。

## MVP 建议

第一版产品可以定义为：

> 面向真实业务流程的手机智能体运行时：通过 WDA、iPhone-use、视觉模型和业务技能，让通用 AI Agent 操作 iOS 真机，完成采集、录入、发布和验证任务。

首个完整示范闭环是：

```text
良久素材采集
  -> 保序提取文字、图片和视频
  -> 服务端生成营销文案
  -> 有赞商品上架或内容准备
  -> 发布前核对内容与目标群
  -> 微信群发布
  -> 验证业务结果并保存证据
```

MVP 的优先成功标准应是稳定性、可验证性、失败可恢复和高风险操作可控，而不是 App 覆盖数量。

## 建议立即推进的工作

1. 盘点现有 `iPhone-use` 和 WDA 能力，定义统一的设备状态、观察、动作和错误模型。
2. 先实现 `observe -> find -> act -> verify -> trace` 最小闭环。
3. 给每个动作补充前后截图、目标匹配信息、验证条件与重试记录。
4. 将“良久素材采集”改造成第一个参数化技能，验证保序多模态采集能力。
5. 将“微信群发布”改造成带 Prepare、Validate、Commit、Verify 和人工确认的事务化技能。
6. 最后再组合“采集两个新品 -> 生成文案 -> 发送指定群”的端到端自然语言任务。

## 对话中提及的参考方向

- [Mobile-Agent-v3.5](https://arxiv.org/abs/2602.16855)：多平台 GUI Agent、记忆、MCP 和云边协同。
- [WebDriverAgent](https://github.com/facebookarchive/WebDriverAgent)：基于 XCTest 的 iOS WebDriver 服务。
- [Mobile MCP](https://github.com/mobile-next/mobile-mcp)：面向移动设备的 MCP 接口与结构化/视觉操作方式。
- [Appium XCUITest Driver](https://appium.github.io/appium-xcuitest-driver/11.17/reference/execute-methods/)：iOS 自动化与 Accessibility 快照相关能力。
- [UI-TARS](https://arxiv.org/abs/2501.12326)：跨平台 GUI 语义动作与界面定位。
- [MobileUse](https://arxiv.org/abs/2507.16853)：主动探索与层级反思。
- [UI-TARS-2](https://arxiv.org/abs/2509.02544)：GUI、文件系统和终端工具的混合执行。
- [Appium 生态工具](https://appium.io/docs/en/3.4/ecosystem/tools/)：Appium MCP 等相关项目。
