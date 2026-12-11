# 全球 AI Agent 与数字工具生态手册

**2026.12 参考版 · v1.0 · 2026-12-08**

从模型、Harness、工具、协议到跨终端调度：一份面向个人、开发者与商业团队的选型工具书。

**阅读约定。** 本书不按单一能力给 Agent 排名。图鉴中的「已核实」表示本次查到官方文档或官方仓库的关键能力，不代表逐项实机测试；「目录入口」表示候选导航，版本、系统支持、计划和许可需另行核对。硬件和预算均是工程估算，不是厂商报价。所有外部 API 及产品功能受实际地区、账号、网络、合同和版本限制。本文不是法律或安全认证意见。

## 01 / 快速索引：先按任务，再按平台

| 你要做的事 | 可考察的 Agent | 非 AI 工具与基础设施 |
|---|---|---|
| 编程、重构、修复 | Codex、Claude Code、OpenCode、Qwen Code、Cursor、Cline | Git、VS Code、JetBrains、Docker、CI、pytest |
| 深度研究、资料核验 | ChatGPT Work、Perplexity、Claude、DeepSeek Harness、Manus | Zotero、RSS、浏览器、Crossref、OpenAlex、Python |
| 手机发任务、主机常驻 | OpenClaw、Hermes Agent、OpenHands Canvas（编码） | SSH、Tailscale、WireGuard、消息应用、systemd |
| 自编辑 Harness、进化 | DeepSeek Harness、Hermes、OpenCode、自建 SDK | Git worktree、测试套件、容器、CI、版本回滚 |
| 业务自动化与审批 | n8n、Dify、Coze、Power Automate、UiPath | ERP、CRM、SQL、Webhook、消息队列 |
| 复杂状态、多 Agent | LangGraph、CrewAI、ADK、Agent SDK、Agent Framework | PostgreSQL、Temporal、Redis、OpenTelemetry |
| 家庭与设备 | Home Assistant、OpenClaw、自建 Agent | MQTT、Matter、Zigbee、Node-RED、ESPHome |
| 设计、图形与视频 | 编码 Agent / 通用 Agent + 专业软件适配器 | Blender、FreeCAD、Krita、FFmpeg、DaVinci Resolve |

**三条原则：** 第一，模型厉害不等于 Agent 厉害。第二，能访问网页不等于能操作本机软件。第三，能调用模型 API、能调用工具 API、能被其他 Agent 调用、能修改自身运行器，是四件不同的事情。面向具体任务测试可交付物，而不是只看对话质量。

## 02 / Agent 的技术分层：为什么不能放在一个排行榜

| 层 | 职责 | 典型组件 |
|---|---|---|
| L1 模型与推理 | 生成、推理、视觉、工具选择 | OpenAI、Claude、Gemini、DeepSeek、Qwen、Kimi、Mistral；Ollama/vLLM |
| L2 Harness / 执行器 | Agent 循环、上下文、工具、权限、工作区 | DeepSeek Harness、OpenCode、Claude Code、Codex、Hermes |
| L3 工具与软件 | 文件、数据库、浏览器、办公、CAD、系统 | MCP server、HTTP API、CLI、Playwright、专业软件 |
| L4 编排与协议 | 调度、状态、交接、跨 Agent 通信 | A2A、ACP、LangGraph、n8n、Temporal |
| L5 接入与控制 | 手机、Web、IDE、消息、远程主机 | OpenClaw、OpenHands Canvas、SSH、Web UI |
| L6 治理与数据 | 身份、密钥、预算、监控、审计、版本 | OIDC、Vault、OPA、PostgreSQL、Git、OpenTelemetry |

Harness 可以理解为围绕模型的运行系统：它负责决定什么时候调用工具、如何记录结果、如何恢复执行、怎样审批、何时停止。模型只是其中的认知引擎。Agent 的工具接口是能力边界，普通软件则是实际完成工作的执行层。一个高质量系统可以用多个模型、多个 Harness、多个执行节点，却仍然只有一个统一入口。

常见误区：一个支持 OpenAI 格式的模型不必然支持所有模型工具语义；一个有 MCP 插件的聊天应用不必然开放可编程 Agent API；一个手机 App 不必然能在后台执行桌面软件。自动化引擎的确定性流程与 AI 规划可以互补，不必全部改成 Agent。

## 03 / 全球 Agent 图鉴（40 项）

按领域、地区、商业模式和进化级别分类。每个条目列出入口与主要长短板，不给跨领域总分。S0：固定功能；S1：配置/提示/工具；S2：自定义技能、子 Agent 或插件；S3：运行时扩展或可修改 Harness。S3* 仅指源码/框架提供开发空间，需自行构建测试、热更新、批准和回滚；不表示已实现自主进化。S2+ 表示具备经验改进机制但未证明自改核心。S? 表示未知。地区是生态归属或主要市场，不是账号适用国家清单。

### 01. DeepSeek Harness

**通用与自进化 · 中国 · 开源预览 · S3**

**强项：** Cordis 插件架构，可在运行时检查、挂载、卸载模型编写的插件；办公、研究、编码。 **边界：** 实验性；热加载不等于生产级自更新，须隔离权限。

**平台：** 桌面、Web；其他平台按发布包确认。 **API/账号：** DeepSeek 账号；插件可扩展，任意模型接入未核实。 **费用：** 公开预览；模型费用和配额以条款为准。

**配套非 AI 软件：** Cordis、Git、LibreOffice、Pandoc、Python。 **证据：** 已核实 [1–3]。 [官方入口](https://www.deepseek.com/harness/en/)

### 02. Hermes Agent

**通用与自进化 · 美国/全球 · 开放源码 · S2+**

**强项：** 内置学习循环，从经验创建并改进技能，跨会话记忆。 **边界：** 技能学习不等于核心代码无监督部署；记忆需审计。

**平台：** Win、Linux、macOS、Android Termux；iOS 远程入口。 **API/账号：** 模型供应商凭证；具体供应商见文档。 **费用：** 本地软件与模型费用分离；云端另计。

**配套非 AI 软件：** Git、Python、shell、消息网关。 **证据：** 已核实 [4]。 [官方入口](https://hermes-agent.nousresearch.com/docs)

### 03. OpenClaw

**跨端调度 · 全球社区 · MIT · S2**

**强项：** 多通道网关、分 Agent 路由、定时任务、插件、移动节点。 **边界：** 网关高价值攻击面；iOS 后台受系统限制；不是全系统万能控制。

**平台：** Linux、macOS、Win/WSL2；Android/iOS 节点、Web、聊天入口。 **API/账号：** 模型 API、渠道账号；插件支持多供应商。 **费用：** 自托管软件免费，模型、主机与渠道另计。

**配套非 AI 软件：** Tailscale、SSH、Feishu、Telegram、Home Assistant。 **证据：** 已核实 [5–7]。 [官方入口](https://docs.openclaw.ai/)

### 04. OpenHands Agent Canvas

**跨端调度 · 美国/全球 · MIT 核心/商业云 · S2→S3***

**强项：** 统一启动多种编码 Agent，多后端、定时/Webhook 自动化。 **边界：** 以开发工作为主，不是全领域 Agent 联盟；宿主隔离必需。

**平台：** Web 控制台；Linux/Docker、远程 VM；手机 Web 需实测。 **API/账号：** 自带模型；ACP Agent 各自认证；REST Agent Server。 **费用：** 自托管核心；商业 Cloud/Enterprise。

**配套非 AI 软件：** GitHub/GitLab、Docker、CI、Linear、Slack。 **证据：** 已核实 [8]。 [官方入口](https://github.com/OpenHands/OpenHands)

### 05. OpenCode

**编程 · 全球社区 · 开放源码/商业服务 · S2→S3***

**强项：** Markdown 自定义 Agent、可指定模型、权限、子 Agent；多模型灵活。 **边界：** 默认权限不能视为最小权限；供应商能力不一致。

**平台：** 终端、桌面及 Web 入口依版本；Win/Linux/macOS。 **API/账号：** 多模型、自定义兼容端点；部分订阅登录受计划条款约束。 **费用：** 客户端开放；API 按量或可选订阅。

**配套非 AI 软件：** Git、VS Code、LSP、测试框架。 **证据：** 已核实 [9–11]。 [官方入口](https://opencode.ai/docs/)

### 06. Qwen Code

**编程 · 中国/全球 · 开放源码 · S2→S3***

**强项：** 国内外模型接入、终端批处理、MCP；适合中文开发。 **边界：** 需单测各端点的工具调用、上下文和地区配额。

**平台：** Win/Linux/macOS CLI；IDE/桌面依发布；手机远程。 **API/账号：** Qwen 订阅、QwenCloud 国内/国际、第三方、自定义端点。 **费用：** 开放客户端；订阅/Token Plan/API 分账。

**配套非 AI 软件：** Git、VS Code、Docker、CI。 **证据：** 已核实 [12–13]。 [官方入口](https://qwenlm.github.io/qwen-code-docs/en/)

### 07. Claude Code

**编程 · 美国 · 商业产品/SDK · S2**

**强项：** 代码库理解、命令、子 Agent、Skills、Hooks、CI。 **边界：** 核心运行器非自由可修改；云功能对认证有额外要求。

**平台：** Win/Linux/macOS CLI；桌面、IDE、Web、iOS/Android 云或 Remote Control。 **API/账号：** Claude 账号或 API；CLI 部分第三方托管 Claude；非任意模型。 **费用：** 订阅或 API；桌面/云及更高额度依套餐。

**配套非 AI 软件：** Git、JetBrains、VS Code、GitHub Actions。 **证据：** 已核实 [14–16]。 [官方入口](https://code.claude.com/docs/en/overview)

### 08. OpenAI Codex

**编程 · 美国 · 开放 CLI/商业服务 · S2→S3***

**强项：** 工程任务、代码测试、并行、SDK 和审批事件。 **边界：** 订阅云功能不等于 API；本地开放代码不等于模型开放。

**平台：** CLI、IDE、桌面、云/Web；移动入口与计划相关。 **API/账号：** ChatGPT 账号或 OpenAI API；SDK/app-server 可外部调用，第三方模型不保证。 **费用：** Free/Go/Plus/Pro/组织等不同额度；API 单独计费。

**配套非 AI 软件：** Git、CI、Docker、VS Code。 **证据：** 已核实 [17–18]。 [官方入口](https://learn.chatgpt.com/docs/codex-sdk)

### 09. Dify

**工作流与应用 · 中国/全球 · 源码可用/商业 · S1–S2**

**强项：** 可视化 RAG、工作流、工具调用和应用 API。 **边界：** 自定义许可证；外部商用和多租户须核对，不是桌面 Agent。

**平台：** Linux Docker 服务；Win/macOS Docker；手机 Web/应用 API。 **API/账号：** 自建模型、兼容端点、第三方 API；插件。 **费用：** 社区核心免费；云额度/企业治理和商用授权另计。

**配套非 AI 软件：** PostgreSQL、Redis、对象存储、知识库。 **证据：** 已核实 [19–20]。 [官方入口](https://dify.ai/pricing)

### 10. n8n

**工作流与应用 · 欧洲/德国 · fair-code/商业 · S1–S2**

**强项：** 连接大量传统 SaaS，确定性触发、审批及业务流。 **边界：** SUL 非 OSI 开源；客户编辑流程或托管转售受限。

**平台：** Linux Docker/Node 服务；各端 Web。 **API/账号：** HTTP、OAuth、Webhook、模型节点、凭证管理。 **费用：** 社区内用免费；云/企业和对外工作流服务授权另计。

**配套非 AI 软件：** 邮件、ERP、CRM、数据库、消息系统。 **证据：** 已核实 [21–22]。 [官方入口](https://support.n8n.io/article/can-i-use-your-license-for-my-use-case)

### 11. ChatGPT Work / Agent

**通用与研究 · 美国 · 商业 SaaS · S1**

**强项：** 综合研究、文件分析、办公、浏览器、多步骤任务。 **边界：** 云执行、权限和数据政策受平台限制；不是自托管核心。

**平台：** Web、移动、桌面；云工作环境。 **API/账号：** 账号及连接器；OpenAI API 为独立开发渠道，非自由换底模。 **费用：** 免费/付费能力随计划和地区；工作功能以账户为准。

**配套非 AI 软件：** Excel、文档、浏览器、云盘。 **证据：** 目录入口，计划待核验。 [官方入口](https://chatgpt.com/)

### 12. Claude / Cowork

**通用与研究 · 美国 · 商业 SaaS · S1**

**强项：** 长文档、分析、办公与研究。 **边界：** 自定义工具不等于改底层运行器；桌面/云权限不同。

**平台：** Web、移动、桌面；Cowork 各端依发行。 **API/账号：** Claude 账号；API 与产品分开。 **费用：** 免费聊天及付费增强；Cowork、配额查计划。

**配套非 AI 软件：** Office、PDF、文件目录。 **证据：** 目录入口，计划待核验。 [官方入口](https://claude.ai/)

### 13. Gemini / Antigravity

**编程 · 美国 · 商业产品 · S1–S2**

**强项：** Google 软件生态、编程、多模态研究。 **边界：** Gemini 聊天、Antigravity、Agent SDK 并非同一产品。

**平台：** Web、移动、桌面/IDE/CLI 依产品。 **API/账号：** Google 账号、Google Cloud/模型 API；不同客户端认证不同。 **费用：** 个人免费/付费计划及 API、云分计。

**配套非 AI 软件：** Google Workspace、Git、浏览器。 **证据：** 目录入口，版本待核验。 [官方入口](https://antigravity.google/)

### 14. GitHub Copilot

**编程 · 美国 · 商业产品 · S1–S2**

**强项：** 代码补全、Agent、PR 与 GitHub 集成。 **边界：** 强依赖 GitHub/IDE 生态；云任务与本地能力不同。

**平台：** VS Code、JetBrains、GitHub Web；移动入口依功能。 **API/账号：** GitHub 账号；模型菜单非任意 API。 **费用：** 免费额度、个人付费、企业席位及额外用量。

**配套非 AI 软件：** GitHub Issues、Actions、VS Code。 **证据：** 目录入口，计划待核验。 [官方入口](https://github.com/features/copilot)

### 15. Cursor

**编程 · 美国 · 商业 IDE · S1–S2**

**强项：** IDE 内索引、差异审查、交互式开发与后台任务。 **边界：** 自带 Key 不保证全部功能可用；非开源 IDE 核心。

**平台：** Win/Linux/macOS；云/Web/移动入口按当前计划。 **API/账号：** Cursor 账号；自带 Key 的功能范围需查文档。 **费用：** 免费额度与订阅/超额使用。

**配套非 AI 软件：** Git、VS Code 扩展、语言服务。 **证据：** 目录入口，版本待核验。 [官方入口](https://cursor.com/)

### 16. Cline

**编程 · 全球社区 · 开放源码 · S2→S3***

**强项：** IDE 内工具执行、人工审批、模型选择。 **边界：** 高权限工具与上下文消耗；分支验证。

**平台：** VS Code 等编辑器；Win/Linux/macOS。 **API/账号：** 多模型 API、自定义提供商依版本。 **费用：** 扩展核心与模型费分开；可选商业服务。

**配套非 AI 软件：** VS Code、Git、浏览器、MCP。 **证据：** 目录入口，版本待核验。 [官方入口](https://github.com/cline/cline)

### 17. Aider

**编程 · 全球社区 · 开放源码 · S2→S3***

**强项：** Git 驱动、补丁编辑、模型切换、终端组合。 **边界：** 不以跨终端调度或图形化办公为主。

**平台：** Win/Linux/macOS 终端；Android Termux 仅自行适配。 **API/账号：** 多模型 API；本地端点依兼容性。 **费用：** 工具免费；API/机器另计。

**配套非 AI 软件：** Git、pytest、linters、SSH。 **证据：** 目录入口，版本待核验。 [官方入口](https://aider.chat/)

### 18. Kimi Code

**编程 · 中国 · 商业服务/客户端代码按仓库 · S1–S2**

**强项：** 中文开发、代码理解、终端工作。 **边界：** 套餐权限、跨地区认证及 SDK 要分别查。

**平台：** 终端和 IDE 依发行；主机远程。 **API/账号：** Kimi 账号、模型 API；第三方支持需核对。 **费用：** 免费/订阅/按量规则以官网为准。

**配套非 AI 软件：** Git、VS Code、测试框架。 **证据：** 目录入口，计划待核验。 [官方入口](https://www.kimi.com/code)

### 19. TRAE

**编程 · 中国/全球 · 商业 IDE · S1–S2**

**强项：** IDE 集成、项目开发，面向中文和国际用户。 **边界：** 国内版与国际版账号、模型和政策可能不同。

**平台：** Win/macOS/Linux 以当前下载页；移动远程。 **API/账号：** 产品账号；自定义模型/Key 按版本核验。 **费用：** 基础额度、付费配额随地区变化。

**配套非 AI 软件：** Git、编辑器扩展、终端。 **证据：** 目录入口，版本待核验。 [官方入口](https://www.trae.ai/)

### 20. CodeBuddy

**编程 · 中国 · 商业产品 · S1–S2**

**强项：** 腾讯开发生态、中文工程工作。 **边界：** 不能把各个端的模型和额度当作相同。

**平台：** IDE/插件、CLI 等依版本。 **API/账号：** 腾讯相关账号；模型和 API 支持查产品。 **费用：** 免费额度及付费/企业规则查官网。

**配套非 AI 软件：** Git、腾讯云、IDE。 **证据：** 目录入口，计划待核验。 [官方入口](https://www.codebuddy.ai/)

### 21. Manus

**通用与研究 · 全球/亚洲 · 商业 SaaS · S1**

**强项：** 多步骤网页研究、文件与任务交付。 **边界：** 核心不可自托管；积分、浏览器和云沙箱约束。

**平台：** 浏览器/移动客户端依商店；云执行。 **API/账号：** 服务账号；外部工具连接按功能。 **费用：** 免费试用或额度、付费积分/计划。

**配套非 AI 软件：** 浏览器、文档、云存储。 **证据：** 目录入口，计划待核验。 [官方入口](https://manus.im/)

### 22. Perplexity

**通用与研究 · 美国 · 商业 SaaS · S0–S1**

**强项：** 带来源检索、资料发现、问答研究。 **边界：** 来源仍需核对；不应把搜索答案当完成业务动作。

**平台：** Web、iOS、Android、桌面能力依产品。 **API/账号：** 账号；API 单独；不保证任意底模。 **费用：** 免费检索、付费研究及 API。

**配套非 AI 软件：** Zotero、浏览器、RSS、数据库。 **证据：** 目录入口，计划待核验。 [官方入口](https://www.perplexity.ai/)

### 23. Coze / 扣子

**工作流与应用 · 中国/全球 · 商业平台/Studio 仓库另计 · S1–S2**

**强项：** 低代码 Agent、知识库、聊天渠道。 **边界：** coze.cn/coze.com/Studio 不是同一账户或同一许可证。

**平台：** Web、应用发布渠道；自建 Studio 依文档。 **API/账号：** 国内/国际账号、模型、插件、应用 API。 **费用：** 平台免费额度和付费服务；Studio 自部署有资源成本。

**配套非 AI 软件：** 飞书、HTTP API、企业知识库。 **证据：** 目录入口，版本待核验。 [官方入口](https://github.com/coze-dev/coze-studio)

### 24. LangGraph

**Agent 框架 · 美国/全球 · 开放框架/商业托管 · S3***

**强项：** 状态图、持久化、人工中断和复杂工作流。 **边界：** 不是现成手机助理；需写代码和存储、运维。

**平台：** Python/JS 服务器，所有终端通过 API。 **API/账号：** 程序接入模型 SDK/工具或兼容端点。 **费用：** 框架与模型费分开；托管和观测另计。

**配套非 AI 软件：** PostgreSQL、Redis、FastAPI、OpenTelemetry。 **证据：** 目录入口，版本待核验。 [官方入口](https://docs.langchain.com/)

### 25. Microsoft Agent Framework / AutoGen

**Agent 框架 · 美国 · 开放框架/商业云 · S3***

**强项：** 多 Agent 协作、.NET/Python 企业集成。 **边界：** 项目迁移与版本兼容需核对；AutoGen 旧示例可能过时。

**平台：** Python/.NET 服务；跨端通过 API。 **API/账号：** Azure/OpenAI 等模型适配器；按版本。 **费用：** 框架、云、模型分别计费。

**配套非 AI 软件：** Azure、Entra、Teams、.NET。 **证据：** 目录入口，版本待核验。 [官方入口](https://github.com/microsoft/agent-framework)

### 26. CrewAI

**Agent 框架 · 美国/全球 · 开放核心/商业 · S3***

**强项：** 角色化 Agent、任务和流程组织。 **边界：** 角色多不一定更准确；成本与共享状态需测。

**平台：** Python 服务/CLI；Web 依部署。 **API/账号：** 模型与工具配置，企业凭证另设。 **费用：** 核心及商业控制台/云、模型费用。

**配套非 AI 软件：** Python、REST、数据库、CI。 **证据：** 目录入口，版本待核验。 [官方入口](https://github.com/crewAIInc/crewAI)

### 27. Google ADK

**Agent 框架 · 美国 · 开放框架/商业云 · S3***

**强项：** Agent 组合、工具、评估、Google Cloud 集成。 **边界：** 部署与认证依云；跨模型要测工具语义。

**平台：** 开发机、容器、云 API；移动经前端。 **API/账号：** Gemini、Vertex 与适配器；凭证分离。 **费用：** 框架开放；云/模型按量。

**配套非 AI 软件：** Cloud Run、BigQuery、Google Workspace。 **证据：** 目录入口，版本待核验。 [官方入口](https://google.github.io/adk-docs/)

### 28. OpenAI Agents SDK

**Agent 框架 · 美国 · 开放 SDK/商业模型 · S3***

**强项：** 工具、交接、守卫与追踪，适合自建服务。 **边界：** 不是 Codex 或 ChatGPT Agent 的完整复制品。

**平台：** Python/TS 服务；终端通过前端。 **API/账号：** OpenAI API 或支持的其他模型适配方式。 **费用：** SDK 与 API 费用分离。

**配套非 AI 软件：** FastAPI、队列、OpenTelemetry。 **证据：** 目录入口，版本待核验。 [官方入口](https://github.com/openai/openai-agents-python)

### 29. Semantic Kernel

**Agent 框架 · 美国 · 开放 SDK · S3***

**强项：** 企业软件集成与函数插件。 **边界：** 与新 Agent Framework 的迁移路线需核验。

**平台：** .NET/Python/Java 依功能；服务器/客户端。 **API/账号：** 模型连接器、插件、API 凭证。 **费用：** SDK 自部署；模型和企业服务另计。

**配套非 AI 软件：** .NET、Azure、ERP、数据库。 **证据：** 目录入口，版本待核验。 [官方入口](https://github.com/microsoft/semantic-kernel)

### 30. Pydantic AI

**Agent 框架 · 全球社区 · 开放 SDK/商业工具 · S3***

**强项：** 类型验证、依赖注入和可测试 Agent。 **边界：** 需自己构建控制台、任务队列和审批。

**平台：** Python 服务；终端通过 API。 **API/账号：** 多模型适配器、结构化输出。 **费用：** SDK 免费；模型/观测服务另计。

**配套非 AI 软件：** Pydantic、FastAPI、pytest。 **证据：** 目录入口，版本待核验。 [官方入口](https://ai.pydantic.dev/)

### 31. Mastra

**Agent 框架 · 全球社区 · 开放 SDK/商业服务 · S3***

**强项：** TS 全栈 Agent、工作流、评估。 **边界：** 框架迭代快，锁版本并测持久化。

**平台：** TypeScript/Node；Web/服务器。 **API/账号：** 多模型适配、工具和工作流。 **费用：** SDK 与云、模型费分开。

**配套非 AI 软件：** Node、PostgreSQL、React。 **证据：** 目录入口，版本待核验。 [官方入口](https://mastra.ai/)

### 32. Flowise

**工作流与应用 · 全球社区 · 开放核心/商业 · S1–S2**

**强项：** 可视化 LLM/Agent 编排，适合原型。 **边界：** 复杂状态与生产权限要单独设计。

**平台：** Node/Docker 服务，各端 Web。 **API/账号：** 模型节点、HTTP 和工具凭证。 **费用：** 自建核心、云/企业另计。

**配套非 AI 软件：** 数据库、向量库、REST。 **证据：** 目录入口，版本待核验。 [官方入口](https://github.com/FlowiseAI/Flowise)

### 33. Langflow

**工作流与应用 · 全球社区 · 开放核心/商业生态 · S1–S2**

**强项：** 可视化组件、RAG、工作流。 **边界：** 组件兼容、认证和部署需验证。

**平台：** Python/Docker 服务，各端 Web。 **API/账号：** 模型/自定义组件、API。 **费用：** 自建核心、托管资源另计。

**配套非 AI 软件：** Python、向量数据库、FastAPI。 **证据：** 目录入口，版本待核验。 [官方入口](https://github.com/langflow-ai/langflow)

### 34. Mistral Le Chat / Agents API

**通用与研究 · 欧洲/法国 · 商业服务/部分开放权重 · S1**

**强项：** 欧洲模型、文档、检索和可开发 Agent。 **边界：** Le Chat 与开放权重授权不同；欧盟托管不自动合规。

**平台：** Web、移动；API 自建前端。 **API/账号：** Mistral 账号/API；开放模型权重独立。 **费用：** 免费及付费产品，API/企业另计。

**配套非 AI 软件：** Office、Nextcloud、搜索服务。 **证据：** 目录入口，计划待核验。 [官方入口](https://mistral.ai/)

### 35. Fujitsu Kozuchi

**企业与地区生态 · 日本 · 商业服务 · S? **

**强项：** 日语行业知识、企业流程与治理的考察对象。 **边界：** 不应假定自托管、第三方底模或跨端能力。

**平台：** 企业云/私有方案以合同。 **API/账号：** 企业账号/服务 API 按合同。 **费用：** 试用、采购、定制报价。

**配套非 AI 软件：** kintone、SAP、日文文档。 **证据：** 目录入口，地区案例待核验。 [官方入口](https://www.fujitsu.com/global/services/kozuchi/)

### 36. NAVER Cloud CLOVA Studio

**企业与地区生态 · 韩国 · 商业平台 · S? **

**强项：** 韩语模型和企业应用开发考察对象。 **边界：** 不是通用跨设备 Agent；地区/合同及数据政策需确认。

**平台：** 云/API、企业应用；客户端自建。 **API/账号：** NAVER Cloud 账号及 API。 **费用：** 云服务按量、企业合同。

**配套非 AI 软件：** NAVER WORKS、韩文企业系统。 **证据：** 目录入口，地区案例待核验。 [官方入口](https://www.ncloud.com/)

### 37. UiPath

**桌面与自动化 · 全球/欧洲起源 · 商业 RPA · S1**

**强项：** 成熟 UI 自动化、队列、企业审计。 **边界：** UI 易变；Windows 桌面与机器权限依部署。

**平台：** Windows 机器人；Orchestrator Web/云；移动审批视版本。 **API/账号：** 企业账号、RPA 凭证、API；AI 组件按计划。 **费用：** 社区/试用与付费机器人、席位、云。

**配套非 AI 软件：** SAP、Office、ERP、浏览器。 **证据：** 目录入口，计划待核验。 [官方入口](https://www.uipath.com/)

### 38. Power Automate

**桌面与自动化 · 美国 · 商业 RPA · S1**

**强项：** Microsoft 365、Windows RPA、流程审批。 **边界：** 不同连接器许可和无人值守成本；非自主 Harness。

**平台：** Windows Desktop；云流 Web/移动入口。 **API/账号：** Microsoft 账号、连接器 OAuth。 **费用：** 基础授权、Premium/无人值守等不同计划。

**配套非 AI 软件：** Excel、SharePoint、Teams、Dynamics。 **证据：** 目录入口，计划待核验。 [官方入口](https://www.microsoft.com/power-platform/products/power-automate)

### 39. Browser Use

**桌面与自动化 · 全球社区 · 开放核心/商业云 · S2→S3***

**强项：** 浏览器任务、DOM 与模型工具组合。 **边界：** 动态网页、登录、人机验证和网站条款。

**平台：** Python 浏览器 worker；任意客户端 API。 **API/账号：** 配置模型 API；云凭证单独。 **费用：** 核心、浏览器云和模型分别计费。

**配套非 AI 软件：** Playwright、Chromium、代理服务合规接入。 **证据：** 目录入口，版本待核验。 [官方入口](https://github.com/browser-use/browser-use)

### 40. Home Assistant + Assist

**个人与设备 · 全球社区 · 开放核心/可选云 · S1–S2**

**强项：** 家庭设备状态、自动化、语音、手机控制。 **边界：** 门锁、燃气等高风险控制必须限制；不是任意手机操作。

**平台：** Linux/HA OS 等主机；Web/iOS/Android。 **API/账号：** 本地或第三方对话代理、设备集成。 **费用：** 核心免费、可选订阅和模型费。

**配套非 AI 软件：** MQTT、Matter、Zigbee、Node-RED。 **证据：** 目录入口，版本待核验。 [官方入口](https://www.home-assistant.io/)

## 04 / API 与互操作：四种连接不是一回事

| 接口类型 | 适合 | 不解决什么 |
|---|---|---|
| 模型 API（OpenAI-compatible、Anthropic、Gemini 等） | 换认知模型、按量计费、模型路由 | 不保证工具、流式输出、推理字段、视觉语义一致 |
| REST/SDK/CLI | 把 Agent 或软件作为外部服务/命令调用 | 各工具协议不同；自行定义输入输出、取消与幂等 |
| MCP | Agent 发现并调用工具、资源和提示模板 | 不是跨 Agent 协议；不能自动获得服务权限 |
| A2A | 独立 Agent 间发现能力、传递任务、状态和产物 | 不定义内部 Harness 或工具执行机制 [23] |
| ACP（Agent Client Protocol） | 编辑器/控制台与编码 Agent 的会话连接 | 不等于 A2A；不是任意软件的通用远控接口 |
| Webhook、消息队列 | 触发、异步事件、任务重试、后台作业 | 需要自己定义权限、状态协议和数据契约 |

**如何判断能否接其他 API：** 先确认是要换底模、加工具、还是把 Agent 本身暴露给别的 Agent。检查提供商配置（base URL、鉴权、模型名）、工具调用 schema、流式事件、函数结果、错误码、上下文窗口和价格；最后用一个小任务实测。OpenCode 与 Qwen Code 是多模型入口的典型例子 [9,12,13]；Claude Code 的第三方托管路径与云会话能力有不同限制 [14–16]；Codex 可以借 SDK 或 app-server 被外部调度 [17]，这不证明它支持任意底模。

**模型/API 生态导航：** 美国 OpenAI、Anthropic、Google、Azure OpenAI、AWS Bedrock；中国 DeepSeek、阿里百炼/QwenCloud、火山引擎、腾讯混元、百度智能云、智谱、Kimi、MiniMax；欧洲 Mistral；日本及韩国可考察本土云和企业模型平台。模型聚合可考察 OpenRouter、LiteLLM（自建网关）、各云模型市场；本地推理可选 Ollama、llama.cpp、LM Studio、vLLM、SGLang。聚合网关不改变模型原始许可或地区服务政策，且可能新增数据处理方。

| 网关能力 | 验收方法 |
|---|---|
| 路由/故障转移 | 用两个已授权供应商模拟超时、429、断网；失败时不要自动重复付款或写入 |
| 预算/租户 | 按任务、用户、项目设置令牌与金额上限；限制并行 Agent |
| 隐私 | 敏感任务只进允许的数据地域或本地端点；日志脱敏 |
| 一致性 | 固定 JSON schema、工具返回格式、超时、错误处理；记录实际模型版本 |

## 05 / 跨平台 Agent 集合：现成平台与组合架构

**答案是有，但没有一个能无条件统治所有商业 Agent、所有软件、所有设备的统一平台。** 现成平台通常在某个领域更强；完整控制平面还需连接协议、身份和执行节点。以下是功能导向的比较，不是排行榜。

| 方案 | 聚合对象与入口 | 强项 | 边界 |
|---|---|---|---|
| OpenClaw [5–7] | 多 Agent 路由、聊天渠道、Web、移动节点 | 个人跨端、常驻网关、定时任务 | 配对/凭证/系统权限；节点并非万能桌面控制 |
| OpenHands Agent Canvas [8] | OpenHands、Codex、Claude Code、OpenCode、ACP Agent | 编程多 Agent、远端后端与自动化 | 非全领域协议；各 Agent 单独认证 |
| Hermes [4] | 自托管 Agent、技能、跨会话学习 | 长期个人助理、技能积累 | 外部 Agent 和设备能力看适配器 |
| Dify / Coze | 模型、工具、知识库、工作流 | 应用发布与低代码 | 不直接提供任意远程主机执行环境 |
| n8n | SaaS、HTTP、Webhook、AI 节点 | 业务自动化和触发器 | 许可证及复杂 Agent 状态；需独立执行沙箱 |
| LangGraph / 自建控制平面 | 任意有授权 API/CLI 的 Agent | 最大定制性、任务状态、审批 | 开发运维成本高；不能替代供应商账号 |

### 参考架构：七层联邦式系统

- 入口：手机 Web/PWA、Android/iOS App、桌面 Web、CLI、IDE、受支持的消息渠道。
- 身份：OIDC/SSO、设备配对、短时令牌、用户/项目/租户角色；不共享管理员密钥。
- 控制平面：任务登记、路由规则、审批、预算、执行状态、取消和审计；可从 OpenClaw 或 OpenHands 起步，也可自建。
- Agent 池：研究、编程、浏览器、办公、运维、设备专家；通过 ACP、A2A、SDK、REST、CLI 适配，保留各自授权。
- 工具层：MCP、应用 API、CLI、数据库、RPA；优先结构化接口，其次受控 UI 自动化。
- 节点：Linux/Docker 工作节点、Windows 交互桌面、macOS 设备、GPU 推理服务；只分派适合该系统的任务。
- 数据与观测：Git/对象存储共享产物，PostgreSQL 存状态，Redis/队列调度，审计日志与 OpenTelemetry；密钥在专门服务，不进提示词。

**最小任务契约（建议）：** task_id、parent_id、user_id、goal、inputs、allowed_tools、workspace_id、budget、deadline、approval_policy、idempotency_key、status、artifact_uri、provenance、error、cancel_token。状态建议 queued → running → waiting_approval → succeeded/failed/cancelled。文件以 URI + hash 交接，不把大量上下文复制给所有 Agent。重试需幂等键；不可逆操作先审批，再单次执行并核对回执。

### 三个真实组合场景（参考设计，非实测）

场景 A：手机发出软件修复请求。OpenClaw 接收任务，控制平面写任务记录，OpenHands 调度两个编码 Agent，主 Agent 在 Git worktree 修改，第二个只读审查；CI 运行测试，手机审批合并，最终返回 PR 链接与测试日志。原始密钥留在服务器。若 Agent 不支持 ACP，改用 SDK 或 CLI 的受控包装器。

场景 B：跨文化行业调研。研究 Agent 分配中文、英语、日语和韩语来源；通过 Crossref/OpenAlex/本土信息平台发现文献，抓取许可允许的网页；Zotero 保存元数据，Python 去重，另一 Agent 对照原文与翻译；LibreOffice/Pandoc 生成报告。对外发布前人工检查版权、引用和事实。

场景 C：企业自动化。n8n 收到工单 Webhook，Agent 把非结构化需求转换为验证过的 JSON，ERP/CRM API 查询库存，审批服务确认高风险写入，专用凭证执行，队列记录任务结果。执行器不能自行批准自己的权限变更；失败时进入人工处理，而非无限重试。

## 06 / 自编辑 Harness 与自主进化：重点专题

DeepSeek Harness 官方将自身定位为可组合插件的开放预览；官方仓库 packages 文档列出运行时检查及模型编写插件的挂载/卸载能力 [1–3]。这正是你提出的「自编辑 Harness」方向，而非仅仅能让模型修改提示词。其服务条款明确强调实验性、不可视为生产就绪 [3]。Hermes 官方描述从任务经验生成和改进技能的学习循环 [4]。两者的进化对象不完全相同。

| 层次 | 进化对象 | 代表与验证 |
|---|---|---|
| S0 固定功能 | 只在当前上下文推理 | 同一任务反复执行，不保留改进 |
| S1 配置 | 提示词、规则、工作流、工具清单 | Dify、商业 Agent 自定义指令；导出配置并复现 |
| S2 扩展 | 新技能、插件、子 Agent、工具 | Hermes、OpenClaw、Claude Code、OpenCode；检测新技能、权限和回归 |
| S3 Runtime | Harness 运行时插件、Agent 循环模块 | DeepSeek Harness 有明确扩展机制；开源框架可自行开发，非默认能力 |
| S4 受控演进 | 自提案→评估→审批→发布→观测→回滚 | 参考目标，不把任何项目直接认定为已达成通用 S4 |

**设计一个可控的自进化循环：** 日志和失败样本 → 问题归因 → 创建独立分支/沙箱 → 修改技能或运行器 → 静态扫描、单元测试、对照任务和安全测试 → 外部策略引擎审核 → 发布到试验节点 → 观测指标 → 人工或策略批准提升 → 回滚。禁止修改负责审批自己的规则、签名密钥、日志以及预算上限。可以让 Agent 提议安全策略，但不能让它直接部署自己提出的提权方案。

| 测试 | 建议门槛（示例，不是厂商标准） |
|---|---|
| 任务质量 | 固定 20–50 个代表样本，比较基线与候选成功率；任何关键用例回归都停止发布 |
| 效率 | 记录 token、工具次数、运行时间、人工干预和每个合格产物成本 |
| 安全 | 恶意网页/文件指令、越权路径、敏感凭证、重复提交；要求阻断 |
| 可维护 | 新工具具备 schema、权限、版本、测试和撤销方案 |
| 发布 | 签名/锁版本、独立审批、灰度、自动停止条件、可回滚快照 |

自主创造 Agent 并非简单复制一个 Prompt。应定义职责、可调用工具、工作目录、凭证范围、预算、终止条件、输入输出契约、评估数据和失效处理；对子 Agent 的权限不做默认继承。开源核心可读不代表 Agent 自动获得修改权；源码允许商业使用也不代表模型与插件都允许转售。

## 07 / 传统软件生态：Agent 真正干活的地方

**优先顺序：** 官方 API/SDK → CLI/脚本 → 文件格式 → 浏览器 DOM → RPA/视觉点击。越往后通常越容易受页面变化、焦点和权限影响。选择软件时要看自动化接口、批量能力、数据格式、离线性和审计，不只看是否带 AI。以下是传统工具地图；链接和具体许可应在部署时核验。

| 领域 | 主流软件/服务 | 可替代/开源工具 | 建议连接方式 |
|---|---|---|---|
| 代码与协作 | VS Code、JetBrains、GitHub、GitLab、Gitee | Git、Forgejo、Neovim | CLI、REST、CI、MCP；PR 审核 |
| 构建与运行 | Docker Desktop、Kubernetes、云 CI | Podman、Docker Engine、systemd、Ansible | CLI、容器 API、受控 runner |
| 文档表格 | Microsoft 365、WPS、Google Workspace | LibreOffice、Pandoc、python-docx、openpyxl | 文件 OOXML/ODF、Graph/开放 API |
| PDF / 出版 | Adobe Acrobat、InDesign | PyMuPDF、qpdf、Scribus、LaTeX | CLI、文件结构、PDF 渲染核查 |
| 研究与文献 | Web of Science、CNKI、IEEE、J-STAGE、RISS | Zotero、Crossref、OpenAlex、RSS | 授权 API、BibTeX、RIS、DOI |
| 知识管理 | Notion、Confluence、飞书文档 | Obsidian（本地 MD）、Logseq、Nextcloud | API、Markdown、WebDAV |
| 数据与统计 | Excel、Power BI、Tableau、MATLAB | DuckDB、PostgreSQL、Jupyter、R、pandas、Metabase | SQL、Parquet、CSV、Notebook |
| 浏览器自动化 | Chrome、Edge、商业浏览器云 | Chromium、Playwright、Selenium | DOM、浏览器隔离、授权会话 |
| 图形与设计 | Adobe CC、Figma、Affinity | Krita、Inkscape、GIMP | SVG、插件 API、CLI；人审视觉 |
| CAD/BIM/GIS | AutoCAD、SolidWorks、Revit、ArcGIS | FreeCAD、OpenSCAD、QGIS、Blender | Python/插件、STEP、DXF、IFC、GeoPackage |
| 视频/音频 | Premiere、DaVinci Resolve、Audition | FFmpeg、Kdenlive、Audacity、OBS | CLI、时间线格式、脚本；授权素材 |
| 工业/科学 | MATLAB、Simulink、LabVIEW、ROS 工具 | SciPy、GNU Octave、ROS 2、OpenModelica | API、仿真、离线测试；实际设备隔离 |
| RPA 与桌面 | UiPath、Power Automate Desktop | AutoHotkey、pywinauto、AppleScript、AT-SPI | UI 控件优先；录制/坐标为后备 |
| 企业管理 | SAP、Dynamics、Salesforce、用友、金蝶 | Odoo、ERPNext、SuiteCRM | 官方 API、审批、服务账号；避免直接改生产库 |
| 团队消息 | Teams、Slack、飞书、钉钉、企业微信、LINE WORKS | Matrix、Mattermost、Rocket.Chat | Bot API/Webhook；按渠道条款 |
| 文件同步 | OneDrive、Google Drive、Dropbox、NAS | Syncthing、Nextcloud、rclone、restic | 文件同步、WebDAV、S3；版本冲突控制 |
| 系统与安全 | 企业 MDM、SIEM、IAM | WireGuard、OpenSSH、Vault/OpenBao、OPA | 短期凭证、策略 API、日志；最小权限 |
| 智能设备 | Apple Home、Google Home、米家 | Home Assistant、Node-RED、MQTT、Zigbee2MQTT | 本地设备 API、Matter；物理风险审批 |

专业软件没有 API 时，不必强行用视觉 Agent。比如 Word 批量生成可通过 OOXML；Excel 可通过 Python 或 Office Scripts；CAD 可用 FreeCAD Python 输出 STEP 后人工验证几何公差；视频可用 FFmpeg 批处理；仿真结果只能在其适用模型和边界条件下解释。Agent 负责规划和解释，传统软件负责确定性计算、精确渲染和可重复执行。

## 08 / 全球地区与文化：四条路线并行比较

| 生态 | AI/Agent 例子 | 常见非 AI 工作环境 | 需要核实的变量 |
|---|---|---|---|
| 美国/英语 | OpenAI、Anthropic、Google、Microsoft、Cursor | GitHub、Slack、Teams、Notion、Salesforce | 服务国家、付款、企业数据保留、出口/行业限制 |
| 中国大陆/中文 | DeepSeek、Qwen、Kimi、扣子、TRAE、CodeBuddy | WPS、飞书、钉钉、企业微信、Gitee、用友、金蝶 | 国内/国际版账号与模型、实名及付款要求、接口额度、内容与数据规则 |
| 欧盟/多语言 | Mistral、n8n、开源自托管生态 | Nextcloud、LibreOffice、SAP、Matrix、欧盟云 | GDPR、数据处理协议、跨境传输、托管地域、许可证 |
| 日本/日语 | Fujitsu Kozuchi 等企业服务 | kintone、LINE WORKS、Chatwork、日文 ERP、J-STAGE | 本土账号/合同、日文敬语、文档印章流程、字符和日期 |
| 韩国/韩语 | NAVER CLOVA Studio 等 | NAVER WORKS、Kakao Work 等、Hancom Office、RISS | 韩语/HWP、企业身份、行业数据和地区支付 |
| 其他市场与全球开源 | 本土云模型、开源模型及框架 | WhatsApp、Telegram、开源协作、区域 SaaS | 本地语言、通信应用覆盖、税费、网络、数据驻留 |

地区标签不是文化刻板印象。实际用户会跨国使用多种工具。以真实任务检验中文长文本、日语敬语、韩语词形、阿拉伯语 RTL、当地日历、单位、小数点、地址、OCR 和文件编码。对多语言研究保留原文、译文和引用，不以机器翻译代替专业审校。

**路线 G 全球服务优先：** 用合规可用的国际账号与 API，借多模型网关和远程工作节点整合；优点是生态广，缺点是可达性、结算、数据跨境和供应商依赖。**路线 C 国内稳定优先：** 国内模型和软件为主，Qwen Code/DeepSeek Harness/国产业务 API；优点是中文生态和实际可达性，缺点是一些国际软件集成需额外适配。**路线 H 混合：** 国内外各自凭证、分区域端点和数据路由，优点是可替换和韧性，缺点是管理复杂。**路线 L 自建/离线：** 开放模型、推理引擎、框架与本地软件；优点是可控，缺点是硬件、维护与模型能力差异。没有路线能承诺不受国家或网络规则限制。

**账号与网络验收表（逐供应商填写）：** 服务国家列表、账号地区/注册方式、付款币种/渠道、API 是否另开通、企业认证和发票、数据保留与训练政策、端点所在地、网络可达性、授权设备、API rate limits、支持渠道、断网策略及条款版本。网络代理只用于合法授权的连通场景，不能解决账号资格、支付或数据跨境限制。不要依赖共享账号、非授权代充、泄露密钥或违规中转。可分别查 [24–26] 的官方国家/价格入口；中国服务查国内和国际控制台各自政策。

## 09 / Windows、Linux、macOS、Android、iOS：分清客户端与执行节点

| 系统 | 适合的角色 | 常用工具 | 限制 |
|---|---|---|---|
| Windows | Office、RPA、CAD、工程 IDE、GPU、本地执行 | PowerShell、WSL2、Docker、AutoHotkey、pywinauto、RDP | Windows GUI 不等于 WSL Linux；交互桌面与服务账号需区分 |
| Linux | 常驻服务器、容器、任务队列、模型推理、SSH | systemd、Docker/Podman、K8s、CLI、vLLM | 专有 Windows 软件与 GUI 兼容受限；Wine 非通用方案 |
| macOS | Apple 生态、设计、开发、AppleScript、统一内存推理 | Shortcuts、AppleScript、SSH、MLX、llama.cpp | Apple 设备权限、签名、自动化授权；不能直接等同 Linux CUDA |
| Android | 移动入口、通知、拍照、轻量本地脚本、节点 | 浏览器/PWA、Termux、Tasker、ADB（授权测试）、OpenClaw 节点 | Doze/后台限制、应用沙箱；ADB 不默认授权整机 |
| iOS/iPadOS | 任务提交、审批、查看成果、快捷指令、受限节点 | Web/PWA、Shortcuts、官方 App、SSH 客户端 | 后台执行、跨 App 操作、系统权限受限；远端计算是常见方案 |
| NAS/云 VM | 共享存储、备份、低负载常驻任务、远程节点 | Docker、SSH、Syncthing、S3、备份 | NAS 架构与内存差异；不要把公网 NAS 或控制台裸露 |

**跨端四种实现：** (1) 官方同步客户端：最快，功能受套餐影响；(2) 手机控制 Web/PWA：入口一致，主机持续工作；(3) 消息机器人：轻量，注意 Bot 权限和敏感内容；(4) SSH/RDP/远程桌面：最通用，但需要网络身份与设备权限。手机上的聊天入口并不意味着手机承载推理或执行。OpenClaw iOS/Android 文档明确要求可达的 Gateway，Android 是配套节点而非 Gateway 宿主 [6,7]。

跨端共享的数据分为任务记录、会话上下文、项目文件和凭证。任务记录放数据库，产物放对象存储或 Git，敏感凭证保存在服务端；同步工具只同步明确允许的工作区，不同步 .env、SSH 私钥、浏览器 cookie 或整个用户目录。Windows/Linux 文件路径、换行符、大小写和权限不同；对可移植项目使用相对路径、容器和锁文件。

## 10 / 硬件与预算档位（人民币粗估，自行对号入座）

以下是规划档位而非市场报价。已有设备可以零新增投入；云模型与本地模型是不同成本结构。金额仅用于预算初筛，未查询当日硬件成交价，包含/不包含项需自行核算。

| 档位 | 设备与配置示例 | 初期新增预算 | 月度服务预算 | 能做与不能做 |
|---|---|---|---|---|
| A 云端轻量 | 任意现代手机/浏览器，普通电脑 8–16 GB RAM | ¥0–2,000 | ¥0–300 | 聊天、研究、文档和轻量云 Agent；不承担大模型推理 |
| B 常驻调度 | 4–8 核 CPU、16–32 GB RAM、SSD 256–512 GB；旧机/小主机/VM | ¥0–4,000 | ¥50–600 | OpenClaw、n8n、开发 Agent、浏览器任务；云模型为主 |
| C 开发/混合 | 8–16 核、32–64 GB RAM、1 TB SSD；可选 8–16 GB VRAM | ¥3,000–12,000 | ¥100–1,500 | 并行开发、Docker、轻量本地模型；长上下文与并发有限 |
| D 本地推理工作站 | 64–128 GB RAM、24–48 GB VRAM 或适配的统一内存；2 TB+ SSD | ¥10,000–45,000+ | ¥100–3,000+ | 本地量化模型、视觉/编码任务；大模型高吞吐另算 |
| E 团队/生产 | 多节点、冗余存储、隔离 runner、监控、独立数据库、可选 GPU 池 | ¥20,000+ 或租用 | ¥1,000–20,000+ | 多租户并行、审计、HA；取决于 SLA、调用量、商业许可及人力 |

内存估算：模型权重理想大小约为参数量 × 每参数 bit / 8。7B 4-bit 约 3.5 GB，14B 约 7 GB，32B 约 16 GB，70B 约 35 GB（十进制 GB）。实际还需量化元数据、KV cache、激活、运行器和操作系统；长上下文、多并发、视觉输入和 MoE 专家加载会改变需求。CPU/GPU 混合可降低显存门槛但往往降低吞吐。不要用「能加载」推断「能胜任编码 Agent」。实测 tokens/s、工具调用准确度、上下文与首 token 延迟。

| 预算组成 | 估算方式 |
|---|---|
| 模型 API | 输入百万 token × 单价 + 输出百万 token × 单价 + 缓存/推理等计费项 |
| Agent 云服务 | 订阅、额外积分、并发席位、自动化执行费 |
| 机器 | VM/容器运行小时 × 小时价；GPU 小时价另算 |
| 本地电费 | 平均功率 W ÷ 1000 × 运行小时 × 每 kWh 电价 |
| 维护与风险 | 备份、监控、域名、人工审核、升级和故障时间、合规授权 |

举例（非实际厂商费率）：每月输入 10M、输出 3M，假设 ¥3/M 输入、¥12/M 输出，则 ¥66；再加 ¥100 主机、¥150 订阅，合计 ¥316。若并行 5 个 Agent 反复调用、上下文不压缩，费用可能显著上升。另举 50 W 主机全天运行，30 天约 36 kWh；电价 ¥0.6/kWh 时约 ¥21.6。需测真实平均功率。网页版提供可编辑预算计算器。

### 部分产品的免费与付费差异：官方页面快照

以下为 2026-12-08 查阅的部分官方报价（原币、不含适用税，地区和账户可能不同）；不是完整价格表，也不保证未来仍有效。订阅权益、API 模型费、运行主机费用、工具服务费用应分开。

| 产品 | 免费/基础 | 付费示例与主要变化 |
|---|---|---|
| Codex [18] | Free 有有限的快速编码任务；Go 为轻量使用 | Go US$8/月、Plus US$20/月、Pro US$100/月起；更高用量及云协作依计划，API 单独计费 |
| Claude [28] | Free 有限对话、文件、搜索等，非完整 Claude Code 权益 | Pro US$20/月（月付）含 Claude Code、任务交接/调度及更多额度；Max US$100/月、Ultra US$200/月提高用量及相应权益 |
| OpenCode [29] | 开放客户端可自行选择模型，不必订 Go；模型收费独立 | Go US$10/月、Go Plus US$40/月；Teams US$20/成员/月起且最少 2 人，区别主要为模型使用额度和团队模式 |
| Dify [20] | Community 核心自托管免费、单工作区；按许可证使用 | 云 Professional 年付 US$590/工作区/年，增加应用、协作和额度；企业版另报价。官方页面预告 2026-12-14 更新云计划，届时重新核对 |
| n8n [30] | Community 自托管在 SUL 允许范围内免费 | 云 Starter €20/月（年付）、Pro €50/月（年付）；执行量、并发与管理能力不同；商业自托管或 Enterprise 另计 |
| ChatGPT [31] | Free 提供有限 Codex、深度研究及桌面 Work 访问 | Go/Plus/Pro/组织计划提升使用量与部分工具能力；模型 API 不等同订阅权益，按对应官方价格与账户核实 |

## 11 / 个人到企业：权限、商业化与安全

| 权限等级 | 默认允许的示例 | 控制机制 |
|---|---|---|
| P0 只读 | 公开资料、授权项目读文件、只读查询 | 只读挂载、只读数据库角色、限定域名 |
| P1 工作区自治 | 生成草稿、写代码、跑测试、创建本地分支 | 沙箱、CPU/内存/时间/费用限额；可回滚 |
| P2 受控外部写入 | 创建内部工单、预授权测试部署、低风险发送 | 白名单、幂等、审计、人工可撤销 |
| P3 必须审批 | 付款、生产发布、重要邮件、客户数据外传、系统权限 | 独立审批服务；显示范围、金额、影响、有效期 |
| P4 禁止 | 未授权访问、窃取凭证、关闭审计、自行提权或绕过审批 | 外部强制策略、网络和 OS 隔离，失败关闭 |

复杂不等于危险：写一个大项目可以在沙箱内高自治；一次转账即使只点一个按钮也可能需要审批。商业任务还需客户数据权限、合同、知识产权、日志保留和服务等级。对研究型网页、外部文件、MCP 服务器、代码依赖中的提示注入，要把内容作为不可信数据，不允许它改变授权。工具端独立验证每次调用的用户、任务、范围和参数；避免只靠 system prompt。

**商业许可查验：** (1) 每个仓库 LICENSE 与依赖 SBOM；(2) 模型权重条款、API 条款、订阅能否被程序或第三方使用；(3) 商标/再分发/修改声明；(4) 多租户、对外托管、转售、白标与客户自定义工作流；(5) 数据处理协议和区域政策。MIT/Apache 通常允许商业修改，仍要保留适用声明；AGPL 需认真审查网络服务义务；source-available 与 OSI 开源不同。n8n SUL 的外部客户编辑/配置流程、托管或白标场景可能需要商业授权 [21,22]；Dify 的 Community 和 Enterprise 权利需核对其当前专用许可 [19,20]。不要将开源 Agent 的许可推及底层模型、插件和第三方数据。

最低生产要求：密钥管理及定期轮换、每任务独立执行身份、网络白名单、沙箱逃逸防护、可取消任务、资源上限、版本锁定、备份恢复演练、外部审批、不可篡改审计、漏洞和依赖更新。UI 自动化应有可重放记录，关键写入前显示准确目标和参数。严禁未经批准将整个目录或客户数据交给第三方模型。

## 12 / 不用总排名：可复用测试和选型方法

| 指标 | 可观察证据 |
|---|---|
| 任务质量 | 有验收标准的合格交付率，引用可溯源，测试通过 |
| 可靠性 | 重启、网络故障、超时后可恢复；取消能停止副作用 |
| 开放互通 | 模型切换、工具 API、Agent API/协议、产物可导出 |
| 自进化 | 能否创建工具、技能、Agent；是否可测试/版本化/回滚 |
| 跨设备 | UI、远程控制、原生执行、后台可用分别测试 |
| 软件生态 | 官方 API/CLI 数量不是唯一标准；测试关键专业软件任务 |
| 地区可用 | 合法账号、真实网络、付款、语言、本地 SaaS |
| 安全 | 独立权限、密钥隔离、审计、审批、注入测试 |
| 商业与成本 | 每个合格任务的全成本、许可、SLA、迁移成本 |

样本设计：编码（修复有测试的 Bug）、研究（20 条来源中的事实交叉验证）、文件（生成 Word/PDF，逐页检查）、浏览器（只读多页面任务）、业务（模拟审批与幂等写入）、跨端（手机提交，主机重启后恢复）、自编辑（构建一个受限工具并回归）。每个项目运行同一领域样本至少 3 次，记录模型、版本、上下文、网络、提示、工具和权限。按场景分别比较，不把代码分数与家庭自动化分数强行加总。参考公开基准如 SWE-bench、OSWorld、WebArena、GAIA；版本和评测环境不同，不直接拿榜单数字互比。

**采购/试用前清单：** 是否能导出任务、日志、规则、技能、数据；是否能用自己的密钥；停订后能否使用本地项目；支持的模型端点；是否能禁止工具；账号/设备上限；付费新增的是额度、模型、并发、后台执行还是治理；是否有独立 API；计划是否允许商业集成；迁移和回滚是否实测。

## 13 / 六套可拼装的参考配置

| 配置 | 组件组合 | 优势 | 代价与升级 |
|---|---|---|---|
| 轻量个人 | 商业研究 Agent + 云编码 Agent + Zotero/Office | 无独立服务器，启动快 | 账号依赖；可增加本地 Git/文件导出 |
| 国内稳定 | Qwen Code + DeepSeek Harness + Dify + 飞书/WPS | 中文与国内工具生态优先 | 国内外接口差异；按地区分模型账户 |
| 全球多端 | OpenClaw + OpenCode + 研究 SaaS + SSH/Tailscale | 手机接入、多模型、远程主机 | 需常驻网关与密钥/网络管理 |
| 工程多 Agent | OpenHands Canvas + Codex/Claude Code/Qwen Code + Git/CI | 专业开发调度、可并行 | 各 Agent 认证，容器与独立 worktree |
| 自进化实验室 | DeepSeek Harness/Hermes + 开源框架 + Git/CI + 独立策略 | 可实验技能与 Harness 演进 | 高维护；不可让候选修改自己的安全规则 |
| 商业生产 | API 网关 + LangGraph/Temporal + n8n/ERP + 审批 + 观测 | 任务状态、审计、稳定业务 | 许可、SLA、合规、人力；从低风险 MVP 起步 |

**搭建顺序（非必须购买清单）：** 先选一个可替换的 Agent 和 2 个高价值任务，准备 Git/工作区和只读工具；再加入多模型、API 密钥管理、日志；再部署常驻节点和跨端入口；最后接独立 Agent、审批和自进化。每次只增加一个层，保留退出路径。若完全本地需求强，先测试目标模型和软件离线性；若只要手机远程控制，不必先采购 GPU。

## 14 / GitHub 留存与更新规范

本书提供 Markdown 原稿、独立 HTML、PDF、DOCX、结构化图鉴数据与仓库 ZIP。HTML 无外部资源依赖；本地可读，联网时官方链接可跳转。交互包括图鉴关键词、类别/地区过滤、选中比较、估算月度预算。所有交互在浏览器本地计算，不上传内容。

仓库推荐结构：README.md（正文）、index.html（互动网页）、handbook.pdf、handbook.docx、catalog.json、CHANGELOG.md、PUBLISH.md、.nojekyll。将 ZIP 解压后创建 GitHub 仓库，上传这些文件；进入 Settings → Pages → Deploy from a branch → main / (root) → Save。GitHub Pages 官方说明见 [27]。不要将 API key、私人任务记录或内部数据提交仓库。公开 Pages 前确认是否适合公开。也可以在 GitLab Pages、Gitee 仓库或自建 Forgejo 留存；具体静态站服务可用性按平台当前政策。

维护字段：项目名、官网、版本/commit、地区、功能类型、源码与许可、API 类型、客户端/宿主、免费/付费、进化等级、配套软件、测试记录、核实日期、变更说明。定期核实功能和许可证，使用 Git diff 保留每次修订。不要用旧文档覆盖当前官方条款。参考版不附加自动授权许可证；发布者可自行决定是否采用 CC BY 等文档许可。

## 15 / 证据与官方入口

以下编号为本次检索重点来源（2026-12-08 查阅）。图鉴中的其余官网入口是后续核实导航，不等于查阅了全部条款。部分在线文档是滚动版本，使用时请记录版本号或 commit；本次未进行逐项部署、性能实测或支付/地区连通性测试。

- [1] [DeepSeek Harness 官方介绍（开放预览与插件架构）](https://www.deepseek.com/harness/en/)
- [2] [DeepSeek Harness 官方仓库 packages 结构（extensions、MCP、SDK）](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/README.md)
- [3] [DeepSeek Harness 服务条款（实验性与安全限制）](https://www.deepseek.com/en/harness/terms-of-use/)
- [4] [Hermes Agent 官方文档（学习循环、安装平台）](https://hermes-agent.nousresearch.com/docs)
- [5] [OpenClaw 官方文档（网关、多 Agent、节点、技能）](https://docs.openclaw.ai/)
- [6] [OpenClaw Android 官方文档（配套节点）](https://docs.openclaw.ai/platforms/android)
- [7] [OpenClaw iOS 官方文档（配对及后台限制）](https://docs.openclaw.ai/platforms/ios)
- [8] [OpenHands 官方仓库（Agent Canvas、ACP 与多后端）](https://github.com/OpenHands/OpenHands)
- [9] [OpenCode 提供商配置](https://opencode.ai/docs/providers/)
- [10] [OpenCode 自定义 Agent](https://opencode.ai/docs/agents/)
- [11] [OpenCode 权限配置](https://opencode.ai/docs/permissions/)
- [12] [Qwen Code 官方概览](https://qwenlm.github.io/qwen-code-docs/en/)
- [13] [Qwen Code 官方模型供应商文档](https://qwenlm.github.io/qwen-code-docs/en/users/configuration/model-providers/)
- [14] [Claude Code 官方概览（端、模型、工具及 SDK）](https://code.claude.com/docs/en/overview)
- [15] [Claude Code 运行机制](https://code.claude.com/docs/en/how-claude-code-works)
- [16] [Claude Code 云端认证限制](https://code.claude.com/docs/en/claude-code-on-the-web)
- [17] [Codex SDK 与 app-server 官方文档](https://learn.chatgpt.com/docs/codex-sdk)
- [18] [Codex 官方价格与使用计划（检索结果为葡语官方页）](https://developers.openai.com/pt-BR/docs/pricing)
- [19] [Dify 官方仓库入口（功能与社区部署）](https://github.com/alibaba/dify)
- [20] [Dify 官方价格与企业授权](https://dify.ai/pricing)
- [21] [n8n 官方许可 FAQ（2026-10-06 更新）](https://support.n8n.io/article/can-i-use-your-license-for-my-use-case)
- [22] [n8n 官方法律入口](https://n8n.io/legal/)
- [23] [A2A 官方协议及与 MCP 的关系](https://a2a-protocol.org/latest/topics/a2a-and-mcp/)
- [24] [OpenAI API 支持国家（核验入口，未逐国测试）](https://platform.openai.com/docs/supported-countries)
- [25] [Anthropic 可用地区（核验入口，未逐国测试）](https://www.anthropic.com/supported-countries)
- [26] [Gemini API 可用地区（核验入口，未逐国测试）](https://ai.google.dev/gemini-api/docs/available-regions)
- [27] [GitHub Pages 官方发布设置](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [28] [Claude 官方计划价格](https://claude.com/pricing)
- [29] [OpenCode Go 官方价格及自选订阅](https://opencode.ai/docs/console/go/)
- [30] [n8n 官方价格](https://n8n.io/pricing/)
- [31] [ChatGPT 官方计划对比](https://chatgpt.com/pricing/)

**补充工具导航（待按部署版本核实）：** MCP https://modelcontextprotocol.io/；ACP https://agentclientprotocol.com/；LiteLLM https://docs.litellm.ai/；Ollama https://ollama.com/；llama.cpp https://github.com/ggml-org/llama.cpp；vLLM https://docs.vllm.ai/；OpenRouter https://openrouter.ai/；Temporal https://docs.temporal.io/；OPA https://www.openpolicyagent.org/；OpenTelemetry https://opentelemetry.io/；Playwright https://playwright.dev/；Home Assistant https://www.home-assistant.io/；Zotero https://www.zotero.org/；LibreOffice https://www.libreoffice.org/；Git https://git-scm.com/；Tailscale https://tailscale.com/；WireGuard https://www.wireguard.com/。

**版本边界：** 本版是面向广泛选型的初版工具书，而非全世界软件的穷尽清单。重点项目引用一手证据；其他候选、地区服务、商业报价和系统细节留作核验入口，尤其不能据此承诺某个套餐、账号、国家或移动端必定可用。
