# Enterprise AI Agents

## 简介

企业级 AI Agent 的落地：托管平台与运行时、交付模式（自建 / 平台 / 驻场交付）、以及围绕权限、评估、运维的工程实践。覆盖 OpenAI Presence、Claude Managed Agents 等平台形态。

## 为什么重要

这是"生成 AI 进企业"的主战场。模型能力趋同后，竞争转向交付与运维：谁能让 Agent 可靠地接入企业系统、按策略行动、出错时升级到人。对开发者，平台方的动向决定了自建与外采的边界在哪里。

## 核心概念

- **交付模式光谱**：纯 API 自建 → 托管运行时（Managed Agents）→ 平台 + 驻场工程师（Presence 的 FDE 模式）。
- **策略与权限**：企业定义的 policy、permission、评估标准约束 Agent 行为；人工升级（escalation）是标配。
- **运维成熟度信号**：生命周期 webhook、会话预置、流式观测等 API 能力是评估平台成熟度的具体指标；会话级预算硬顶、数据落地地控制是这一信号集的最新补充。
- **"拥有你的智能"之争**：智能外包给平台还是握在自己手里——企业 AI 架构选型的核心分歧。
- **"人力管理"心智模型的迁移**：Agent 数量一多，团队开始用管理员工的方式管理 Agent——工单分派、组织架构（角色/汇报线）、预算强制、治理审批流、审计日志（Paperclip 案例）。这是把 Managed Agents 的预算/权限能力和 Agent 工作流编排整合到一个统一管理面的产品化尝试。
- **成本治理的三种节奏**：运行时优化（实时按成本路由请求到合适规格模型）、工作流优化（以天/周为周期测试迭代 Agent 效率）、持续治理（设定不会被随意放宽的支出上限）——三层节奏不同、需同时并行而非二选一，是把分散的降本手段（路由、缓存、评估驱动迭代、支出硬顶）组织成统一框架的思路（Azure 提出）；配套的自查清单：能否按模型/Agent/工作流拆解看清成本？请求是否被过度配置到不必要的高规格模型？Agent 效率是否有机制随时间持续改进？用量激增时能否强制止损？
- **执行本地化作为合规折中方案**：Claude Code 自托管 runner 把源码检出、构建产物留在客户网络内，但 prompt/对话内容仍发给云端推理——是"全托管"与"完全自建"之间更细粒度的第三条路，直接对应"源码不能出内网、可接受内容经供应商推理"这条常见企业合规红线（详见 [coding-agents](/topics/coding-agents)）。

## 相关技术

- [claude-models](/topics/claude-models)（Managed Agents 依托的模型线）
- [agentic-safety](/topics/agentic-safety)（权限与隔离是企业落地的前提）
- [deep-agents](/topics/deep-agents)（长时程 Agent 的评估）

## 最佳实践

- 选型时按"交付模式光谱"定位自己：有平台工程能力选托管运行时，缺人则评估驻场交付的性价比。
- 无论哪种模式，权限分级与人工升级机制自己必须掌控，不能全权委托平台。

## 推荐学习资料

- [Introducing OpenAI Presence](https://openai.com/index/introducing-openai-presence/)
- [Claude Managed Agents 文档](https://platform.claude.com/docs/en/release-notes/overview)

## Timeline

### [2026-12-22](/today/2026-12-22)

LangChain 发布教程《如何搭建一个公司级编码 Agent》：沙箱按对话隔离配合认证代理让密钥不进沙箱、GitHub MCP 区分 Agent 身份与用户身份发 PR、`interrupt_on` 在破坏性操作前设人工审批关卡、双层记忆（仓库共享事实 vs 用户偏好）——企业级编码 Agent 部署的完整实操范例；文中透露 LangChain 自己的 Managed Agents 运行中有 50% 由定时任务触发。编码 Agent 技术细节角度详见 [coding-agents](/topics/coding-agents)。

### [2026-12-15](/today/2026-12-15)

Microsoft Foundry 为 Prompt Agent 引入 CI/CD：Agent 定义（模型、指令、工具）存放 Git，GitHub Actions 部署候选版本、跑测试、经 OIDC 认证发布到 Azure，生产流量锁定在已验证版本上直到候选通过测试——把"软件工程标准发布流程"完整搬到 Agent 管理上，工作流编排角度详见 [agent-workflow](/topics/agent-workflow)。

### [2026-12-09](/today/2026-12-09)

Google：Gemini agent 与 "minis" 登陆 Workspace——独立的"Gemini agent"从企业版扩展到自助式的 Business Standard/Plus/Starter 套餐，新增统一 IT/安全管理控制台；"minis" 让用户用自然语言 prompt 创建自定义 AI 协作者 Agent，每个组织最多 8 个，各自拥有独立 Workspace 账号。最值得注意的是，Gemini agent 现在除了 Gemini 4 之外，也可以调用 Anthropic Claude 与 OpenAI 的模型——这是三大模型厂商生态里第一次出现"厂商 A 的核心办公 Agent 产品直接内置调用厂商 B/C 模型"的选项，打破了"企业 Agent 平台=自家模型优先"的默认预期。"Routines" 让这些 Agent 按计划/事件触发运行，敏感操作设有人工审批关卡——延续"效率优先、风险操作留人工关卡"的治理思路。

### [2026-12-08](/today/2026-12-08)

LangChain 发布 Cogent Security 案例：继 10-13 Orange Business 之后本知识库收录的第二个"完整三层企业 Agent 平台"案例，这次是网络安全垂直领域——"General Agent"（对话式调查/报告/开工单）+ 自动化 + 持续运行的"Context Engine" Agent 群，几乎全部推理经 LangSmith 路由以按 Agent/客户做成本归因；每周 5 万+ trace、110 万次模型调用、135 万次工具调用的规模下，自动化生产评分器一周内独立抓出 3 个生产问题。安全能力本身的角度详见新建的 [ai-cybersecurity](/topics/ai-cybersecurity)。

### [2026-11-17](/today/2026-11-17)

Microsoft Ignite 2026 发布一批企业 Agent 治理与知识基础设施：**Agent 365 Business Analytics**（新，在已 GA 的 Agent 365 身份/治理控制面之上新增"AI 用量 ERP"层，Cost Management 进入预览）；**Entra Agent Identity** 转 GA——为 Agent 建立正式的企业级身份/安全对象；**Copilot Workspaces**（员工与 Agent 共享协作的项目空间）；**Microsoft IQ** 转 GA——统一 Work IQ、Fabric IQ、Foundry IQ、Web IQ 的知识层伞状产品，350+ 连接器，给 Agent 提供全组织共享上下文；**Foundry IQ** 新增知识图谱支持（预览）与自研检索模型"Microsoft Retriever 1"（预览），SharePoint 权限感知检索转 GA。Microsoft IQ 是继 OpenAI/Anthropic/Google 各自推出知识库检索能力之后，云厂商第一次把"企业全量知识连接器"做成跨产品线的统一底座；Entra Agent Identity GA 标志着"把 Agent 当作需要正式身份的实体"从概念走向企业级产品化（安全 Agent 群 Perception 的角度详见新建的 [ai-cybersecurity](/topics/ai-cybersecurity)）。

### [2026-10-13](/today/2026-10-13)

LangChain 发布 Orange Business 案例：基于 LangChain/LangSmith 构建三层架构企业 Agent 平台"Live Intelligence"——Studio（Agent 开发环境，含 LangSmith Fleet 与 MCP 支持）、Portal（面向业务团队的终端用户界面）、Console（管理与治理）；治理层含 Agent Registry（版本/生命周期管理）、MCP Registry（受信任工具与企业连接器的集中目录）；评估分三层（RAG 质量、Agent 行为校验含工具选择准确率与提示注入抵抗力、生产监控）；已覆盖 Orange 内部 12 万员工、法国与欧洲 150+ 客户，官方称自建同等基础设施需 12-18 个月。是"Agent 生产化案例库"里少见的披露完整三层平台架构（开发/使用/治理分离）而非单点应用的案例。

### [2026-10-02](/today/2026-10-02)

Anthropic 设立 Claude Frontier Academy：投入 1 亿美元，计划到 2027 年底培训 1 万名"前沿驻场工程师"（FDE），首批学员来自 Accenture、Bain、Deloitte、McKinsey、Morgan Stanley、Novo Nordisk 等机构，采用模拟部署评分 + 医学规培式实训的 12 周模式——是"交付模式光谱"里平台+驻场工程师（FDE）这一环，首次由厂商自己大规模投钱建人才管线来解决交付能力供给瓶颈，而非被动等咨询公司自行培养。

### [2026-10-01](/today/2026-10-01)

Barclays 扩大 Claude 应用案例发布：目标 2026 年底 Claude Code 覆盖该行 50% 开发者（2027 进一步提升）；Colleague Knowledge Assistant（RAG，2025 年上线）已处理超 100 万次检索、覆盖 1.6 万+ 用户；Global Markets 团队用 Claude 对约 12 万封日常邮件分类/补全信息/路由。整体服务于约 20 亿英镑的多年效率提升计划——是"Agent 生产化案例库"里少见的同时披露三类场景量化指标并挂钩公司级财务目标的银行业样本。

### [2026-09-29](/today/2026-09-29)

OpenAI DevDay 2026 发布常驻 Agent **Dots**（7×24 小时运行、自带电脑与浏览器、接入 4000+ 应用，包含在 Pro 订阅内）与 **ChatGPT Space**（把 Pages 文档、文件、项目上下文、团队成员与 AI Agent 整合进同一共享工作空间）——把"常驻自主 Agent"与"人机协作文档空间"做成订阅内默认功能而非独立产品，是企业级常驻 Agent 产品化的具体样本（详见 [openai-models](/topics/openai-models)）。

### [2026-09-23](/today/2026-09-23)

Microsoft 提出"Agent 优先平台"架构：主张 Agent 持续自主行动（而非响应式）需要与传统应用不同的基础设施假设，治理（Microsoft Foundry）应与执行环境（Azure Container Apps Sandboxes，按秒创建/任务结束即销毁的硬件级隔离 microVM）分离；三个量化案例——毕马威同时运行超 3 万个沙箱，Cognite Atlas AI 把数天调查压缩成分钟级可追溯答案，南澳教育系统省去约 5 万行自建状态管理代码。延续"给 Agent 一台自己的电脑而非一堆工具"（08-11 monday.com 案例）思路，首次把"治理面/执行面分离"作为显式架构原则提出（详见 [agent-sandboxes](/topics/agent-sandboxes)）。

### [2026-09-17](/today/2026-09-17)

LangChain 发布 Deep Life Sci（开源临床/实验室科研 Agent，接入 60 万+ 临床试验、2900 万+ PubMed 摘要）与 Included Health 联邦医疗导航 Agent 案例，叠加 09-14 Madrigal Pharmaceuticals/Abridge/Vizient 规模化经验分享——生命科学/医疗正接棒成为 Deep Agents 继客服、企业内部工具之后的下一个重点垂直场景（详见 [deep-agents](/topics/deep-agents)）。

### [2026-09-10](/today/2026-09-10)

Azure 发布"Agent 优化经济学"系列终篇：把成本治理归纳为可见性（Foundry 成本管理/API Gateway/Agent trace 多层追踪）、约束（项目级限流配额、跨厂商统一策略、财务预算兜底）、价值度量（新增 ROI 功能把业务结果与运行成本直接挂钩）三支柱，核心主张是把 Agent 当"持续管理的投资系统"。是本知识库自 08-12"三速治理模型"起持续跟踪的 Azure 成本治理系列收官篇。

### [2026-09-03](/today/2026-09-03)

LangChain 发布与 Nevermined 合作文章《Agents That Pay》：给 LangChain Agent 接入基于 x402 协议（Coinbase 创建，现由 Linux Foundation 托管）的自主支付能力——检测 API 返回的 HTTP 402 付款请求、按会话预算校验金额、签名支付并重试原请求，带 LangSmith 审计集成；此前 08-17 已发布过基于 Amazon Bedrock AgentCore 的同类支付中间件文章。"Agent 经济"从协调层向真实资金结算层延伸的具体样本，同一框架短期内发布两种不同支付方案说明这已成为常规能力供给而非单点实验。

### [2026-09-02](/today/2026-09-02)

Azure 发布"Agent 优化经济学"系列新文章，给出上下文工程量化数据：Foundry IQ 知识库（语义重排序+定向段落检索）证据召回率提升 54%、检索 token 成本降低 34%；Toolboxes 按需检索工具定义（而非全量塞入 prompt）使大型工具库场景输入 token 消耗降低约 97%；配合分级记忆减少对话重放消耗。是 08-12"三速治理模型"里"运行时优化"层的又一次具体化，也是这一系列里首次给出如此大幅的量化改善数字（详见 [agent-memory](/topics/agent-memory)）。

### [2026-08-26](/today/2026-08-26)

ChatGPT Work 支持登录密码保护网站并执行端到端任务（用户亲自输入凭证，ChatGPT 不接触存储），新增 Webhook 触发定时任务（响应 Gmail/Slack/GitHub PR 事件），免费版也开放定时任务（详见 [agentic-safety](/topics/agentic-safety)）。同日 Azure 发布"Agent 优化经济学"系列第二篇，把 08-12"三速治理模型"里的"运行时优化"拆解成四个具体杠杆：模型路由与部署类型选型、prompt 缓存、prompt/Agent 自动化调优、可观测性与评估——从战略框架推进到战术执行指南。

### [2026-08-24](/today/2026-08-24)（补漏）

Toyota 北美案例（LangChain 发布）：基于 Deep Agents/LangSmith 构建三款生产应用（ToyotaGPT、GearPal、R&D GPT），单 Agent 部署周期从"6 个月 6 人"压缩到"4 天 1 人"，设备诊断从 5-6 小时压缩到 2-3 分钟；每条产线年化目标至少六位数美元节省。"把 AI 投入当资本支出而非实验开支"，是"Agent 生产化案例库"里首个明确量化财务回报的样本（详见 [deep-agents](/topics/deep-agents)）。

### [2026-08-25](/today/2026-08-25)

LangSmith Engine（平台内置 Deep Agent，自动扫描生产 trace 诊断 Agent 故障）性能升级：内部基准 IssueBench 得分翻倍以上，公开基准 Terminal-Bench 提升 25%，累计扫描 6000 多万条 trace、识别 2 万多个 issue，每个 issue 附证据链与可部署修复 PR；新增自托管部署、Slack/Linear 集成。"Agent 生产运维"从人工巡检向"专用 Deep Agent 自动诊断+自动修复"演进的具体产品化案例（详见 [agent-evaluation](/topics/agent-evaluation)）。

### [2026-08-20](/today/2026-08-20)

LangSmith 发布 Preview Builds 公测：PR 打开时自动创建关联生产环境的隔离 Agent 预览部署，新提交自动重建同步，支持非工程角色直接访问测试——把"CI/CD 预览环境"这一 Web 开发成熟实践系统性搬进 Agent 部署（详见 [cloud-agent-platforms](/topics/cloud-agent-platforms)）。

### [2026-08-12](/today/2026-08-12)

Azure 发文提出 Agent 成本治理"三速模型"：运行时路由、工作流迭代、持续治理三层节奏并行，配套 Microsoft Foundry 的模型路由器/prompt 缓存/Agent optimizer/AI Gateway 速率限制；核心主张从"一次性采购智能"转向"持续管理智能"（详见 [model-efficiency](/topics/model-efficiency)）。

### [2026-08-10](/today/2026-08-10)

Paperclip 登场（累计 7.62 万 star）：把"管理 Agent 团队"做成独立产品——工单追踪、组织架构、按 Agent/项目/公司的预算强制、治理审批流、多公司数据隔离、审计日志；明确不做聊天机器人/框架/工作流编排，只做"给 Agent 团队配的企业管理软件"。把此前分散的跨会话状态、预算、审批碎片能力整合进统一的"Agent 人力管理"心智模型（详见 [agent-workspaces](/topics/agent-workspaces)）。

### [2026-08-07](/today/2026-08-07)

Claude Managed Agents 一次上线四项运维能力：会话预算硬顶、Advisor 顾问模型（中途咨询更强模型的策略建议）、`inference_geo` 数据落地地控制、GitHub 仓库自动加载 skills。同日 LangSmith 发布 Managed Deep Agents 公测，托管化竞争进一步升温（详见 [cloud-agent-platforms](/topics/cloud-agent-platforms)）。

### [2026-08-06](/today/2026-08-06)（补漏）

Claude Code 上线自托管环境公测：Team/Enterprise 组织可把会话执行放进自己网络，紧邻内部服务与安全管控，但推理请求仍发给 Anthropic——是企业"源码留内网、内容可外发推理"这条合规红线的具体产品化实现（详见 [coding-agents](/topics/coding-agents)）。

### [2026-08-05](/today/2026-08-05)

Claude Enterprise 上线 Inference Hooks（beta）：受管辖 prompt 在推理前实时 POST 给企业自建安全服务器等待 allow/deny，覆盖 claude.ai/Cowork/Claude Code。企业 Agent 治理第一次把"推理"本身开放成策略网关可插入的环节，而非只能事后审计（详见 [agentic-safety](/topics/agentic-safety)）。

### [2026-08-04](/today/2026-08-04)

LangChain 发布 Lyft・Vodafone・LATAM 航空的 CX Agent 生产经验——继 Stripe Kai 之后，"Agent 生产化案例库"在系统性成形，客服（CX）确认为渗透最深的企业场景。

### [2026-08-03](/today/2026-08-03)

Stripe Kai 案例（LangChain 发布）：公司级 Agent 的完整生产参考——开源 harness + 企业 harness + 配置层的分层，联邦 skills 由业务团队自治生产覆盖 500+ 内部工具，83% 员工周活。"平台供底座、业务供能力"的分工模式得到大规模验证。

### [2026-07-30](/today/2026-07-30)

LangSmith 推出 LLM Gateway：生产 Agent 的运行时管控（模型路由、配额、策略）——Gateway 层补上企业 Agent 运维拼图，与 Agent365 管控平面同趋势。

### [2026-07-25](/today/2026-07-25)

Harrison Chase 发表《What does it mean to "own your intelligence"?》，把"智能所有权"之争摆上台面。

### [2026-07-22](/today/2026-07-22)

OpenAI 发布 Presence：企业语音/对话 Agent 平台，受限 GA，FDE 与集成商主导交付，自称已处理其约 75% 的入站支持请求。同日 Claude Managed Agents 发布一批运维向 API 更新（effort 配置、生命周期 webhook、会话预置、event deltas）。
