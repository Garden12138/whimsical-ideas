# AI Capability Router 对话总结

## 一句话结论

这个方向技术上可行，也非常适合纳入现有的“通用 AI Agent + 浏览器、桌面与手机自动化执行层”。但产品不能定位为“绕过 API 收费、无限使用 AI”，而应定义为：

> 基于用户自有账号、合法额度、官方 API 和本地模型的多模态 AI 能力编排 Agent。

其本质是建立一层 **GUI-as-API**：把原本需要人工操作的 AI 网页能力，抽象成 Agent 可以统一发现、选择和调用的标准能力。

## 产品定位

用户只需要描述目标，例如：

> 生成一张适合小红书推广猫粮的竖版海报。

系统负责完成完整流程：

```text
理解需求与优化提示词
  -> 判断任务类型
  -> 查询可用 Provider
  -> 根据额度、质量、速度、成本和合规规则路由
  -> 调用 API、本地模型、浏览器或手机执行层
  -> 等待并识别生成结果
  -> 下载、校验、重命名和归档产物
  -> 返回结果及来源信息
```

未来可以统一承载文本、图片、视频、音频、PPT、文档和数据分析等能力。可考虑使用 `FreeAI Router`、`AI Capability Hub`、`Web AI Agent`、`BYOA Agent` 或“多模态 AI 能力聚合器”等名称。

## 必须明确的合规边界

系统可以做：

- 使用用户本人拥有的账号、订阅和免费额度。
- 接入官方免费 API、试用额度或用户自己的付费 API Key。
- 优先选择本地模型和官方 API。
- 感知额度是否耗尽以及页面显示的恢复时间。
- 在多个已授权且合法的 Provider 之间切换。
- 在用户设备本地执行浏览器操作，避免上传账号凭据。
- 明确标注实际生成平台和执行方式。

系统不应做：

- 批量注册或轮换虚假账号以规避限制。
- 绕过验证码、Cloudflare、设备验证或其他保护措施。
- 修改指纹、代理、Cookie 等信息欺骗平台风控。
- 将个人网页版套餐包装成面向大量客户的公共 API。
- 隐藏真实服务商，误导用户认为能力来自自有模型。
- 在额度耗尽后模拟其他用户继续调用。

不同平台对自动化访问的规定不同，因此不能默认将所有网页服务都做成全自动、无人值守的“伪 API”。Provider Registry 需要持续记录和更新各平台允许的接入方式。

## 三种建议的接入模式

| 模式 | 适用场景 | 特点 |
| --- | --- | --- |
| Official API | 有官方接口、免费额度或用户 API Key | 最稳定、最适合批量执行，应优先选择 |
| Local Web Agent | 用户本人登录，且平台允许个人自动化辅助 | 登录态和 Cookie 留在本地，用户可观察和接管 |
| Assisted Mode | 自动化限制较严格或需要验证的平台 | Agent 预填内容并整理结果，由用户完成提交、验证或确认 |

系统应由 `Policy Gate` 根据 Provider 条款、任务风险和账号状态，为每次调用选择合适的执行模式。

## 建议的整体架构

```text
用户入口
Web / Desktop / xcli / OpenClaw
  ↓
Intent Agent
需求理解、提示词优化、任务拆解
  ↓
Capability Router
能力匹配、额度、质量、成本、速度
  ↓
Policy Gate
决定 API、自动、半自动或人工接管
  ↓
Provider Runtime
API Adapter / Browser Adapter / Local Adapter / Mobile Adapter
  ↓
Artifact Pipeline
下载、校验、重命名、去重、归档
  ↓
图片 / 视频 / 音频 / 文档等结果
```

这个子系统可以直接接入现有通用执行体系：

```text
Claw Agent / OpenClaw
  -> Task Planner
  -> Universal Action Runtime
       -> Browser Runtime
       -> Desktop Runtime
       -> iPhone Runtime：WDA + iPhone-use
       -> API Runtime
       -> Local Model Runtime
```

上层 `xcli` 只关心标准任务与结果，不需要知道底层使用的是 API、Playwright、Chrome CDP、Computer Use、WDA、ComfyUI 还是人工确认。

## 核心抽象：Capability Manifest

每个平台都应通过统一清单描述自身能力，而不是让上层 Agent 了解具体页面和按钮。例如 Manifest 至少需要包含：

- Provider 名称和支持的任务类型。
- API、浏览器、本地模型或手机等执行方式。
- 全自动、半自动或人工辅助等交互模式。
- 支持的输入、参考文件和输出格式。
- 额度来源、重置规则和观测方式。
- 自动提取、商业转售、账号池和验证码等政策边界。
- 当前可用性、质量、速度和成本指标。

调用方只提交统一任务，例如 `image.generate`、提示词、比例、数量和路由策略，Router 再决定具体由哪个 Provider 执行。

这种设计可以把平台适配器做成插件，为后续 Provider 插件市场奠定基础。

## 网页自动化的稳定性设计

AI 产品页面变化频繁，不能只依赖固定 CSS Selector。定位应采用四层降级策略：

```text
稳定 DOM 属性
  -> Accessibility Tree
  -> 文本语义匹配
  -> 截图与多模态视觉定位
```

执行层不宜让视觉 Agent 从头到尾自由点击，更可靠的组合是：

- 状态机负责确定性流程。
- LLM 负责异常判断与恢复决策。
- 视觉模型负责界面理解和定位兜底。
- 人工接管负责验证码、授权和高风险操作。

以图片生成任务为例，可以建立以下状态机：

```text
SESSION_CHECK
  -> INPUT_READY
  -> PROMPT_FILLED
  -> SUBMITTED
  -> GENERATING
  -> RESULT_READY
  -> DOWNLOADING
  -> VERIFYING
  -> COMPLETED
```

每个状态都需要定义成功条件、超时条件、重试次数、恢复动作、是否需要人工接管，以及是否已经消耗生成额度。

## 额度系统：只感知，不规避

系统可以建立 `Quota Ledger`，记录：

- Provider、账号和具体能力。
- 当前是否可用或接近限制。
- 网页显示的额度提示与恢复时间。
- 观测时间、数据来源和置信度。
- 最近成功次数、失败原因和实际产物数量。

当某个平台额度不足时，可以按以下顺序降级：

```text
检查本地模型
  -> 检查其他用户已授权的平台
  -> 检查官方免费 API
  -> 询问用户是否允许使用付费 API
```

系统不能通过自动更换账号的方式绕过单账号限制。

## 推荐的产品形态

第一阶段不适合直接做中心化 SaaS。更合理的形态是：

> 本地桌面 Agent + 云端控制面板。

云端负责任务编排、Provider Registry、历史记录和配置；本地 Agent 负责登录态、浏览器操作、文件下载和人工接管。

这种方式的优势包括：

- Cookie、账号和下载文件保留在用户电脑。
- 用户能够看到并随时接管 Agent 的操作。
- 验证码和平台确认可以由用户及时处理。
- 避免大量账号集中在同一服务器 IP 下执行。
- 同一套本地执行层还能复用于微信、有赞和小红书等场景。

## MVP 路线

### MVP 1：图片能力路由

首版只聚焦图片生成，包含：

- 一个本地桌面执行器和任务面板。
- 一种官方 API Provider。
- 一个条款允许接入的网页 Provider。
- 一个本地 ComfyUI Provider。
- 提示词优化、平台与执行模式展示。
- 统一结果下载、校验和归档。
- 人工接管按钮与额度状态记录。

推荐交互：

```text
输入图片需求
  -> Agent 优化提示词
  -> 展示计划使用的平台和执行模式
  -> 用户确认
  -> 执行任务
  -> 返回图片、来源与执行记录
```

### MVP 2：多 Provider 与自愈

增加多 Provider 自动路由、参考图上传、图片编辑、失败切换、额度恢复提醒、页面变化自愈、生成质量评分和 Provider 插件机制。

### MVP 3：扩展多模态能力

扩展至视频、音频、文档等任务，并接入现有手机自动化层。

## 真正的技术壁垒

项目长期价值不在于“免费使用某个 AI 网站”，而在于以下基础设施能力：

1. 跨平台 GUI 能力标准化。
2. Provider Manifest 与插件协议。
3. 动态额度感知和多目标智能路由。
4. DOM、Accessibility 与视觉结合的自愈自动化。
5. 浏览器、桌面、手机、API 和本地模型的统一执行层。
6. Human-in-the-loop 的安全确认与接管机制。
7. 用户账号、Cookie 和凭据的本地隔离。
8. 统一的产物校验、溯源和归档能力。

## 最终建议

值得继续推进，但应从一开始确立三条原则：

1. **产品叙事合规化**：强调聚合和编排用户合法拥有的能力，不以规避收费为卖点。
2. **架构优先本地化**：登录态和网页执行留在用户设备，云端只做控制与编排。
3. **MVP 保持聚焦**：先跑通图片能力路由，再逐步扩展 Provider 和多模态任务。

建议同时建立定期维护机制，持续监控各 AI 平台的功能、额度和服务条款变化，并据此更新 Provider Registry 和 Policy Gate。

## 对话中引用的参考资料

- [ChatGPT Free Tier FAQ](https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq)
- [OpenAI Terms of Use](https://openai.com/policies/row-terms-of-use/)
- [Google Terms of Service](https://policies.google.com/terms?hl=en-GB)
