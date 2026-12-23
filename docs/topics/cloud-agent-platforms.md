# Cloud Agent Platforms

## 简介

四大云厂商的托管 Agent 平台：AWS **Bedrock AgentCore**、微软 **Azure AI Foundry**（配 Agent365 管控平面）、Google **Gemini Enterprise Agent Platform**（2026 年 4 月 Cloud Next 上由 Vertex AI 改组而来，含 Agent Studio 低代码与亚秒冷启动的 Agent Runtime）、Anthropic **Claude Managed Agents**；此外还有 Salesforce Agent Fabric 等 SaaS 系玩家。

## 为什么重要

2026 年企业 Agent 平台市场已进入整合期——自建运行时的必要性在下降，选平台变成架构决策的第一步，且平台与云深度绑定，一旦选定迁移成本很高。

## 核心概念

- **选型的第一定律是跟着现有云走**：Azure 用户 → AI Foundry；AWS → Bedrock AgentCore；GCP → Gemini Enterprise Agent Platform。跨云中立需求才考虑 Anthropic/OpenAI 直连。
- **各家长板**：AgentCore 模型面最广（30+ 模型统一 API，Claude/Llama/Mistral）；Foundry 深绑 GPT 家族与 M365/Copilot Studio；Google 强在 ML 密集负载、原生多模态与 A2A 协议（Gemini API Managed Agents 已补齐 hooks/预算护栏/定时触发的生产化能力）；Managed Agents 强在 Claude 生态与 API 工程化（effort、webhook、事件流、会话预算硬顶、顾问模型、数据落地地、GitHub 加载 skills）。
- **托管 Deep Agents 成新品类**：继 Claude/Gemini 之后，LangSmith 的 Managed Deep Agents（2026-08 公测）把开源框架包装成托管运行时——持久化执行/沙箱/记忆/可观测打包交付，"框架开源 + 运行时托管"正成为多家的共同路线。
- **托管化要解决的 7 类基础设施难题**：运行时可靠性、面向用户的事件流式推送、不可信 Agent 生成代码的安全执行、上下文管理、性能评估、记忆系统、授权权限——LangChain 把此前散见于各产品页的"为什么要用托管"论点整理成一份可对照的清单，评估自建 vs 托管时可直接核对。
- **部署模式三选项**：全托管云服务 / BYOC（Bring Your Own Cloud，跑在客户自己云账号的集群里，数据不出私有环境）/ 完全自托管——BYOC 是介于"托管便利"与"数据主权"之间的折中选项，LangSmith 已在 AWS 上把这一模式做到 GA。
- **管控平面**：Agent365 这类"Agent 的 MDM"是 2026 年新出现的层——企业要统一管理成百上千个 Agent 的身份、权限与审计。
- **现实主流是"人审后执行"**：多数企业仍在 assisted workflow 阶段，全自主生产管线是少数。

## 相关技术

- [enterprise-ai-agents](/topics/enterprise-ai-agents)（交付模式与企业落地视角）
- [agent-frameworks](/topics/agent-frameworks)（框架层，常与平台搭配：AWS+LangGraph、GCP+ADK）
- [claude-models](/topics/claude-models)（Managed Agents 的模型底座）
- [a2a](/topics/a2a)（Google 平台原生支持的 Agent 协作协议）

## 最佳实践

- 用"数据在哪、身份体系在哪"决定平台，而不是用模型跑分。
- 把 Agent 定义与编排逻辑写在框架层（可迁移），平台只当运行时用，降低锁定。

## 推荐学习资料

- [三大云 Agent 平台对比决策指南（AgentMarketCap）](https://agentmarketcap.ai/blog/2026/04/07/azure-ai-foundry-enterprise-agent-platform-2026)
- [AWS Bedrock vs Microsoft Foundry vs Vertex AI 2026](https://www.epcgroup.net/blog/aws-bedrock-vs-microsoft-foundry-vs-vertex-ai-2026)

## Timeline

### [2026-12-21](/today/2026-12-21)

OpenAI GPT-Ada 经 Microsoft Foundry 私有预览开放（需申请审核），GPT-6.3 Astra 同日在 Foundry 转为面向生产 Agent 的正式 GA——延续 OpenAI 模型"发布后较短时间内即登陆 Foundry"的节奏（模型本身细节详见 [openai-models](/topics/openai-models)）。

### [2026-12-09](/today/2026-12-09)

LangChain 正式推出 **LangSmith Managed Agents**：把 Deep Agents harness 与 LangSmith Agent Server（内置记忆、调度、鉴权）打包成常驻目标型 Agent 的完整托管产品——目标追求、常驻运维（空闲缩容/崩溃恢复/中途人工介入）、自我学习（作用域记忆+复盘）、多渠道适配、治理（模型/工具网关、出站白名单、紧急停止、审计日志），支持 LangSmith Cloud / BYOC / 自托管三种部署。是继 Claude Managed Agents、Gemini Enterprise Agent Platform 之后，又一家把"常驻 Agent 托管运行时"确立为独立战略产品线的厂商（完整架构脉络详见 [deep-agents](/topics/deep-agents)）。

### [2026-12-01](/today/2026-12-01)

Anthropic Managed Agents 登陆 Amazon Bedrock（公测），此前主要经 Claude API 直连提供——延续 Claude 模型与托管能力"多云同步铺开"的节奏，Bedrock 生态企业无需切换到直连渠道即可用上 Managed Agents。

### [2026-11-19](/today/2026-11-19)

LangChain 发布 **LangSmith Tool Gateway** 公测：把每次 Agent 工具调用背后的凭证、身份、访问权限统一收拢到一个网关 URL 后面（按 URL 注册任意 MCP 服务器或用内置连接器、"工具包"打包海量工具、两种身份模式、拒绝/审批策略、调用级追踪），兼容任意 MCP 客户端，是对现有 LLM Gateway 的补充，也是 LangSmith Managed Agents 的治理层基础之一（协议/工具侧细节详见 [mcp](/topics/mcp)）。

### [2026-10-22](/today/2026-10-22)

Anthropic 在 Google Cloud 上线自营托管的 "Claude Models on Google Cloud"，经 GCP Marketplace 计费，区别于此前经 Vertex AI 的集成方式——多云分发策略的又一条通道（详见 [claude-models](/topics/claude-models)）。

### [2026-10-19](/today/2026-10-19)

Microsoft Foundry 批量 GA 三项能力：**Routines**（按计时器/GitHub/Teams 事件触发的定时 Agent）、**Tool Search**、**A2A 协议支持**；GPT-6 Astra/GPT-6.1 Sol/GPT-6 Luna 全系入驻，统一 105 万 token 上下文；语音 Agent 进入公测。Routines + A2A 支持是四大云 Agent 平台竞赛中 Foundry 补短板的关键一步（详见 [a2a](/topics/a2a)）。

### [2026-10-16](/today/2026-10-16)

OpenAI Agents API 沙箱新增 Artifact SDK（生成可交互产物）与电子表格/演示文稿/文档类内置技能，并推出 "Ultrafast" 执行模式——与同期 LangChain Deep Agents、Anthropic Managed Agents 的能力扩张方向一致，三家都在往"更快、更会用现成工具"收敛（详见 [deep-agents](/topics/deep-agents)）。

### [2026-10-13](/today/2026-10-13)

LangSmith 发布 AI Search 公测（LangSmith Cloud，GCP 美国/欧盟/亚太区域免费）：用自然语言描述想找的"行为"而非关键词搜索 Agent 执行轨迹，专用快速判定模型读取 trace 并返回命中会话（如"用户是否不满""是否有 PII 泄露""Agent 是否声称完成任务但其实没有"），用 trajectories 对 trace 归一化压缩上下文提升查询速度——从"event 关键词搜索"升级到"语义行为搜索"的可观测性能力（详见 [agent-evaluation](/topics/agent-evaluation)）。

### [2026-10-06](/today/2026-10-06)

Gemini Enterprise 新增 Antigravity 管理控制：企业管理员可集中管控 Boost（分层多 Agent 架构解决复杂算法/深度调试任务，已 GA）与 Teamwork（协调自主子 Agent 执行大规模长时程项目，预览阶段）两项功能的可用范围——Google 版"给企业 Agent 功能配治理开关"的落地。

### [2026-09-24](/today/2026-09-24)

Microsoft Foundry 新增语音 Agent 公测（亚秒级延迟、80+ 语言/140+ 地区，可部署到 Web/Teams/Teams Phone/Twilio，支持 prompt 式与托管两种形态）、扩展模型选择（新增 GPT-6 系列 SKU 与 Claude Opus 5.5）、持续优化能力（用生产 trace 针对质量/延迟/成本持续调优 Agent）——语音 Agent 补上对标 Google Gemini Live 的最后一块拼图（详见 [voice-agents](/topics/voice-agents)）。同日 LangChain 发布 LangSmith 五项更新：Engine v2（为自动诊断 Agent 故障的 Engine 新增红队测试与自动化测试）、**Managed Deep Agents v0.8**（新增身份认证、记忆管理、消息渠道，紧接 09-09 Connections 之后的又一次托管运行时扩充）、Trajectories（Agent 会话全过程可读视图）、LangSmith Fine-Tuning（平台内置微调）、LangSmith Custom Apps（围绕 Agent 数据构建自定义界面）——LangSmith 正从工具集合向一体化 Agent 生产平台收敛（详见 [deep-agents](/topics/deep-agents)）。

### [2026-09-22](/today/2026-09-22)

GPT-6 Astra/Sol/Luna 全系与刚发布的 Claude Opus 5.5 同日登陆 Microsoft Foundry 面向生产 Agent 场景，纳入统一模型评估/部署/治理控制面——新模型发布当天即同步上架的间隔正在缩短，两条模型线同台可直接对比选型（详见 [openai-models](/topics/openai-models) ・ [claude-models](/topics/claude-models)）。

### [2026-09-05](/today/2026-09-05)

Microsoft Foundry 上线 GPT-6 Astra（09-03 发布）：通过 Limited Access Program 分批开放，目前只有 Global 与美国数据区可购买，**没有欧盟数据区**；定价 Global 标准档 $10～$75/百万 token（按上下文长度分档），美国区有溢价；Standard（按量付费）与 Provisioned Throughput（专属吞吐量）两种购买方式；集成 Microsoft Entra 身份管理、加密、专用网络与全量操作日志。延续 08-31 xAI Grok 4.6 接入的"多厂商模型集市"策略，但这次首次伴随明确的地域限制和分批准入——Critical 级网络安全定级直接传导进了云厂商侧的准入策略（详见 [openai-models](/topics/openai-models)）。

### [2026-08-31](/today/2026-08-31)

Microsoft Foundry（原 Azure AI Foundry）引入 xAI Grok 4.6（公开预览）：1.5T 规模模型家族，主打长时程推理与复杂工作流，覆盖代码工程、办公生产力、科研与推理优化任务，纳入 Foundry 统一的模型评测/部署/治理控制面。延续"多厂商模型集市"策略（此前已接入 GPT/Cohere/Llama/Mistral 等），进一步印证"选平台先于选模型"——已绑定 Azure 生态的企业无需切换供应商合同即可评测更多前沿模型。同日 Foundry Agent Service 发布 Azure Cosmos DB 长期记忆参考实现（详见 [agent-memory](/topics/agent-memory)）。

### [2026-08-19](/today/2026-08-19)

Claude Managed Agents 新增网络工具域名白名单/黑名单：可对一个 agent 的 `web_search`/`web_fetch` 工具设置 `allowed_domains` 或 `blocked_domains`，`web_fetch` 另支持 `max_content_tokens`——权限最小化原则在托管 Agent 网络访问场景的又一次细化落地。同日 Agent Skills API 正式转 GA（详见 [agent-skills](/topics/agent-skills)），Claude API 浏览器/计算机工具、自托管沙箱记忆库挂载也在同批发布（详见 [agent-sandboxes](/topics/agent-sandboxes) ・ [agent-memory](/topics/agent-memory)）。

### [2026-08-12](/today/2026-08-12)

LangChain 发文《Why managed agents are the next big thing in agent building》：系统列出把 Agent 推向生产必须解决的 7 类基础设施难题（运行时可靠性、事件流式推送、安全执行不可信代码、上下文管理、性能评估、记忆系统、授权权限），主张托管服务打包这些基础设施让开发者专注业务逻辑。同日 LangSmith 的 BYOC 部署模式在 AWS 正式 GA——企业可把 LangSmith 跑在自己 AWS 账号下的集群里，数据不出私有环境，是托管便利与数据主权之间的第三种部署选项（详见 [deep-agents](/topics/deep-agents)）。

### [2026-08-07](/today/2026-08-07)

Claude Managed Agents 一次上线四项：会话预算硬顶（`budget_reached` 自动暂停）、Advisor 顾问模型（主线程中途咨询更强模型的策略建议）、`inference_geo` 推理地理位置控制（数据落地合规）、从挂载的 GitHub 仓库自动发现加载 skills。同日 LangSmith 发布 Managed Deep Agents 公测，第三家把 Deep Agent 托管化作为产品线推出（详见 [deep-agents](/topics/deep-agents)）。

### [2026-08-01](/today/2026-08-01)

Claude Managed Agents：Dreams（research preview）支持 Opus 5——新模型发布一周后渗透到托管产品线。

### [2026-07-28](/today/2026-07-28)

Google 扩展 Gemini API Managed Agents：默认模型升至 Gemini 3.6 Flash；沙箱内 pre/post 执行 hooks（拦截/lint/审计工具调用）；`max_total_tokens` 预算护栏、cron 定时触发、Environments API 与免费层——生产化能力对齐 Claude Managed Agents。

同日建档。当前格局：四大云平台均已生产可用，市场进入整合期——Google 把 Vertex AI 改组为 Gemini Enterprise Agent Platform（2026 年 4 月），微软推出 Agent365 管控平面，AWS AgentCore 大规模生产化，Salesforce 重启 Agent Fabric。
