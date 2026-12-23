# Claude Models

## 简介

Anthropic 的 Claude 模型家族。当前主要档位：旗舰的 Opus 系列（最新 Opus 5.6）、均衡档 Sonnet（最新 Sonnet 5.6）、更高一级的 Mythos 级（最新 Fable 5.2 / Mythos 5.2，位于 Opus 之上，两者同底座、安全护栏级别不同，Fable 面向所有人公开可用，Mythos 仅向通过 Cyber/Life Sciences 验证计划的受信任组织开放）、均衡的 Sonnet 与轻量的 Haiku。可通过 Claude API、Amazon Bedrock、Google Vertex AI、Microsoft Foundry、Google Cloud（Anthropic 自营托管）使用。

## 为什么重要

Claude 是 Agent 与编码场景的主流模型选择之一。其模型线的每次更新（上下文窗口、effort 机制、定价、破坏性变更）都直接影响 LLM 应用的选型、成本与迁移工作量。

## 核心概念

- **Effort 档位**：`low` / `medium` / `high` / `xhigh` / `max` 五档，是 Opus 5 起的主要调控手段，替代了大量手工 prompt 调优；`max` 用于能力优先的关键任务。
- **Thinking**：扩展思考。Opus 5 默认开启；effort 为 `xhigh`/`max` 时不可禁用（返回 400）；Opus 5.5 起始终开启、完全不可禁用；Sonnet 5.5 起 `high` 及以下 effort 需用 `thinking: {"type": "between_tools"}` 替代旧的 `"disabled"`——"自适应思考默认开启、不可完全关闭"正从 Opus 档扩散为 Opus/Sonnet 两档的统一策略。
- **上下文与输出**：Opus 5 支持 1M token 上下文（默认即最大）、128k 最大输出；Opus 5.5 延续这一规格。
- **跨账号隔离**：Sonnet 5.5 起，thinking 块只能在生成它的账号或关联账号内使用——多租户/多账号编排链路需注意这条新边界。
- **Fast mode**：以更快输出运行 Opus 档模型（不降级到小模型），支持的型号随代际变化（4.7 已移除，需用 4.8 / 5）。
- **本地会话合规审计**：Compliance API 可检索运行在用户本机的 Cowork / Claude Code 会话完整转录（`GET /v1/compliance/apps/sessions/local` 系列端点），把企业侧的 Agent 可观测性从"推理前拦截"（Inference Hooks）延伸到"事后可查"。
- **引入价转正**：Sonnet 5 的引入价（$2/$10 每百万 token）已转为长期标准价，原定涨价计划取消——定价策略上用稳定价格换长期使用承诺。

## 相关技术

- Claude Code（尚未建档）
- Claude Managed Agents（托管 Agent 运行时）
- Amazon Bedrock / Vertex AI / Microsoft Foundry（三方托管渠道）

## 最佳实践

- 迁移到 Opus 5 时检查两点：是否有 `thinking: disabled` 搭配高 effort 的调用（会 400）；是否依赖 Opus 4.7 fast mode（已移除）。
- 用 effort 而不是换模型来调节质量/成本/延迟的权衡。

## 推荐学习资料

- [Claude 平台 Release Notes](https://platform.claude.com/docs/en/release-notes/overview)
- [What's new in Claude Opus 5](https://platform.claude.com/docs/en/about-claude/models/whats-new-opus-5)
- [模型总览](https://platform.claude.com/docs/en/about-claude/models/overview)

## Timeline

### [2026-12-22](/today/2026-12-22)

Messages API 新增 Resumable Messages（beta）：因 `max_tokens`、超时或暂停而被截断的响应，现在可凭续传 token 继续接收，不必整个请求重新发起——是对 12-09 已上线"异步工具调用"的直接补充，两者合起来让长时间运行的 Agent 请求在网络/时限层面更有韧性。

### [2026-12-21](/today/2026-12-21)

Claude Opus 5.6（`claude-opus-5-6`，4/20 美元每百万 token）与 Claude Sonnet 5.6（`claude-sonnet-5-6`，2/10 美元每百万 token）发布，均 100 万 token 上下文，经 Claude API、Bedrock、AWS/GCP 上的 Claude Platform（两种托管方式）、Microsoft Foundry 提供（暂未登陆 Bedrock Mantle 端点）。Opus 5.6 要求 30 天数据留存（ZDR 合规组织除外）。**Sonnet 5.6 默认思考强度改为 `medium`（5.5 默认 `high`）——本知识库记录到的第一次主力模型默认思考强度"降档"而非提升或维持**，可能意味着 Sonnet 档能力已提升到无需默认拉满思考强度也能达标，也可能是成本/延迟与质量的新权衡，值得持续观察后续代际是否延续这个方向。新增 stop reason `schema_enforcement_failed`（结构化输出/严格工具调用失败场景）。**破坏性变更**：编辑 system prompt/工具列表/历史消息，或读取 thinking 摘要时间信息的代码，升级后可能失效。Google Cloud 上的 Opus 5.6 支持 Fast mode（溢价计费）。同日 Claude Code v2.1.354 把 Opus 5.6/Sonnet 5.6 设为多数方案/供应商下的默认模型（企业版需管理员手动开启，详见 [coding-agents](/topics/coding-agents)）。

### [2026-12-18](/today/2026-12-18)

TLS 将迁移到 P-384 密钥，未来会要求 TLS 1.3——仍固定在 TLS 1.2 且未配 P-384 的客户端需提前升级，属于典型"容易被忽略、过期后直接连不上"的基础设施类破坏性变更。同日新增 MCP 工具图片返回 beta（详见 [mcp](/topics/mcp)）。

### [2026-12-17](/today/2026-12-17)

Anthropic 发布 Claude Conjectures：开放目录收录数百条由 Claude Agent 与 Anthropic 分子生物学团队合作产出的 AI 生成生物学假说（基于公开基因组数据，历时约两个月、数万候选中筛选），配套最高 1 亿美元资助（单项目约 12 万美元现金 + 约 10 万美元 Claude 额度）供外部科学家验证，已有 4 条假说获初步实验室证据支持。与同周 12-15 LangChain 的 Deep Agents 蛋白质设计案例是两种并行的"AI 驱动科研"落地模式——生成假说+资助验证 vs 直接生成候选方案（详见 [deep-agents](/topics/deep-agents)）。

### [2026-12-16](/today/2026-12-16)

Anthropic 当日发布多项平台/工具更新：Rust SDK 公测（`cargo add anthropic`，支持类型化请求/流式/结构化输出/OTel 追踪，1.0 前可能有破坏性变更）；OpenTelemetry 导出转为正式 GA（不再需要 beta header）；"Sign in with Claude" 公测（面向第三方应用/连接器的 OAuth 式登录）。同日 Claude Code 默认子 Agent 并发上限从 20 提到 64（内存 ≤4GB 机器仍为 32，可经 `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` 覆盖）——对大量使用多 Agent Team 模式的工作流，直接影响同时能跑多少个子 Agent（详见 [coding-agents](/topics/coding-agents)）。

### [2026-12-09](/today/2026-12-09)

Messages API 新增异步工具支持：耗时较长的工具调用可先返回 `status: "running"`，不必让整个请求挂起等待完成——是对同步工具调用模型的基础性补充，覆盖真正耗时的操作（长时间批处理、外部系统审批流程）而不必靠轮询或客户端拆分请求模拟异步。同日 Admin API 新增 IP 白名单管理，Security Center 对企业版转为正式 GA。

### [2026-11-23](/today/2026-11-23)

Claude Opus 4.5 宣布退役，计划 2027-01-22 停止服务，约两个月迁移窗口延续 Sonnet 4.5 退役的节奏。同日 Claude Code 的 Code Mode（见 [coding-agents](/topics/coding-agents) 11-12 条目）扩展到 Bedrock/Vertex/Foundry/AWS 上的 Claude Platform。

### [2026-11-09](/today/2026-11-09)

Claude Fable 5.2 与 Claude Mythos 5.2 发布：定位高于 Opus 5.5 的最高档，Fable 公开可用，Mythos 仍限定通过 Cyber/Life Sciences 验证计划的受信任组织访问。定价维持 8/40 美元每百万 token（输入/输出），快速模式（输出提速最高 2.5 倍）16/80 美元；输出速度比 5.1 代际快约 30%。关键基准：FrontierCode 2.0 得 49.1%（对比 Fable 5.1 的 32.4%、Opus 5.5 的 45.5%、GPT-6 Astra 的 42.8%、Gemini 4 Carbon 的 41.1%）；OSWorld 2.1 得 89.3%；Humanity's Last Exam（带工具）74.2%。在 High effort 下，Fable 5.2 编码得分可追平 Opus 5.5 最佳成绩，成本约为后者一半——effort 分档替代模型选型的策略延续。**破坏性变更**：`prefix_mismatch_behavior` 未设置时失败的前缀检查改为直接 400；旧版 `computer_20251124` 工具在 Bedrock 之外返回 400；Advisor 顾问工具仅接受 Fable/Mythos 5.2 作为被咨询对象；thinking 块跨模型切换会被丢弃；要求 30 天数据留存。

### [2026-10-22](/today/2026-10-22)

Claude 模型上线 Google Cloud（"Claude Models on Google Cloud"）：Anthropic 自营托管，经 GCP Marketplace 计费，区别于此前通过 Vertex AI 的集成方式——延续"多云分发"策略，Bedrock、Vertex AI、Microsoft Foundry 之外的又一条通道（详见 [cloud-agent-platforms](/topics/cloud-agent-platforms)）。

### [2026-10-21](/today/2026-10-21)

Anthropic 发布新 API 主版本 `2026-10-21`，配套全线客户端 SDK 大版本升级——Python 2.0.0、TypeScript 1.0.0、C# 13.0.0、Go 2.0.0、Java 3.0.0、PHP 1.0.0（新增）、Ruby 2.0.0、`ant` CLI 2.0.0，且全部从 MIT 协议改为 Apache 2.0 协议重新授权。Apache 2.0 附带明确专利授权条款，对企业法务合规审查更友好；几乎全语言 SDK 同日跳大版本号，意味着背后有一批跨语言破坏性接口变更，升级前需逐一检查各语言 SDK 的 changelog。

### [2026-10-09](/today/2026-10-09)

Claude Managed Agents 公测 Dynamic Workflows（需 `managed-agents-2026-04-01` beta header）：面向"要处理大量相似条目"的任务（如审阅数百份文档），Agent 本身可以编写一个工作流程序——分阶段调度多个 Agent 并行工作、合并各阶段结果；工作流在服务端作为后台 workflow run 执行，经 `workflow_run.*` 系列事件跟踪进度；通过 `multiagent` 字段设为 `{"type": "multiagent_20261001", "workflows": {"type": "enabled"}}` 开启。是 Managed Agents 从"单 Agent 配工具"向"Agent 自己生成并托管执行多 Agent 编排程序"演进的一步——把编排逻辑的生成也下放给了 Agent 本身（详见 [deep-agents](/topics/deep-agents)）。

### [2026-10-07](/today/2026-10-07)

Claude Haiku 5.5 发布：100 万 token 上下文、12.8 万最大输出、effort 参数驱动自适应思考，经 Claude API、Amazon Bedrock、AWS/Google Cloud 上的 Claude Platform、Microsoft Foundry 同步提供；从 Haiku 4.5 迁移的破坏性变更——手工指定思考预算（`budget_tokens`）返回 400，自适应思考默认开启、回复可能以 `thinking` 块开头。Opus/Sonnet/Haiku 三档在一个月内全部完成 5.5 代际升级。同日 Sonnet 5.5 缓存读取价从 $0.20 降到 $0.10/百万 token（基础输入价的 0.05 倍，此前 0.1 倍）；Python/TypeScript SDK 新增浏览器与计算机使用工具的 beta 封装类；Max/Team 订阅新增每月 API 额度；Managed Agents 新增 `allowed_hosts` 网络白名单与 `web_fetch` 反数据泄露的 URL 溯源限制——`web_fetch` 现在只能抓取本次会话用户消息原文中已出现过的 URL（详见 [agentic-safety](/topics/agentic-safety)）。

### [2026-09-30](/today/2026-09-30)

Claude Sonnet 4.5（`claude-sonnet-4-5-20250929`）宣布退役，2026-11-30 停止服务，建议迁移到刚发布的 Sonnet 5.5——两个月迁移窗口是近期模型退役的典型节奏。

### [2026-09-28](/today/2026-09-28)

Claude Sonnet 5.5 发布：effort 为 `high` 及以下时须用 `thinking: {"type": "between_tools"}` 替代旧的 `"disabled"`；`tool_choice` 的 `any`/`tool` 强制调用类型返回 400；旧版计算机工具 `computer_20251124` 在 Claude API/Google Cloud 上不再接受；Advisor 顾问工具不再接受 Opus 4.8、4.7、Sonnet 5 作为被咨询对象；thinking 块仅限生成它的账号或关联账号使用。继 09-22 Opus 5.5 之后一周内完成 Opus/Sonnet 两档同代际升级。

### [2026-09-22](/today/2026-09-22)

Claude Opus 5.5 发布：默认即最大 100 万 token 上下文、12.8 万最大输出、自适应思考始终开启不可禁用（`thinking: disabled` 返回 400）；定价 $4/$20 每百万 token；经 Claude API、Amazon Bedrock、AWS/Google Cloud 上的 Claude Platform、Microsoft Foundry 同步提供。破坏性变更：`tool_choice` 的 `any`/`tool` 返回 400；计算机工具需升级到 `computer_toolset_20260801`。同日上线 Fast Mode 研究预览（Opus 5.5 专属）与 Inline Tools beta（对话中途的 system 消息里可定义工具），同日也登陆 Microsoft Foundry（详见 [cloud-agent-platforms](/topics/cloud-agent-platforms)）。

### [2026-09-17](/today/2026-09-17)

Anthropic 开放 Life Sciences Verification Program（LSVP）公测：验证通过的团队可解除 Fable 系列在药物发现/研究生物学/临床开发/制造等场景的默认拦截，分团队级年度 Standard Use 与项目级 6 个月 High-risk Use（为 Opus 5/Sonnet 5 完全移除生命科学拦截）两档；执法方式从逐条实时拦截转向跨行为模式的离线监控，相关数据保留 30 天——是 08-27 预告的生命科学访问计划的正式产品化（详见 [agentic-safety](/topics/agentic-safety)）。

### [2026-09-01](/today/2026-09-01)

Claude Fable 5.1 与 Claude Mythos 5.1 发布：Terminal-Bench-Science 0.1 从 Fable 5 的 24.7% 提升到 52.6%（翻倍以上）；Terminal-Bench 4.0 编码基准 Fable 5.1 得 55.8%（Fable 5 为 42.0%、Opus 5 为 52.3%），Mythos 5.1 在更宽松护栏下达 60.9%；GDPval-AA v2 知识工作基准得分 1,853（Opus 5 为 1,824）。缓存读取成本降 75%，典型工作负载综合降本约 25%、高强度 Agent 场景最高降 45%，基础定价维持 $10/$50 每百万 token 不变；网络安全护栏误报减少 60%。默认 100 万 token 上下文、12.8 万最大输出、始终开启自适应思考；生成内容附带水印与 C2PA 内容凭证；均要求 30 天数据留存。同日发布 Enterprise Frontier Safeguards（详见 [agentic-safety](/topics/agentic-safety)）。

### [2026-08-27](/today/2026-08-27)

Anthropic 预览 Model Hardware Standard（MHS）：让 Agent 安全并行操作实验室/制造设备的共享规范，与模型无关，经 MCP 等标准协议访问，把设备集成从数周数月压缩到几小时（详见 [agentic-safety](/topics/agentic-safety)）。同日宣布向科学家开放 1 万个免费/折扣 Claude Team 席位，建立在 Claude Science（06-30 发布）之上，并与美国政府合作为生命科学研究者开放 Mythos 级模型访问计划——科研正成为除企业 Agent 外的第二条重点产品线。

### [2026-08-26](/today/2026-08-26)

Compliance API 会话相关端点（Cowork、Claude Code）转正式 GA；本地会话检索新增覆盖 Claude Science 与 Claude for Microsoft 365（Excel/PowerPoint/Word/Outlook）会话完整转录，Claude Enterprise beta——合规审计能力随 Claude 产品面扩张同步铺开。

### [2026-08-20](/today/2026-08-20)

Claude Python SDK 发布 v1.0：httpx 迁移至 httpx2，移除 legacy Text Completions API 等长期废弃接口，要求 Python 3.10+——大版本清债式发布，对停留旧版本、依赖 httpx 补丁的集成方是破坏性变更。

### [2026-08-19](/today/2026-08-19)（补漏）

Claude API 新增浏览器工具（`browser_toolset_20260801`，浏览器视口内操作、读无障碍树而非纯截图）、计算机工具转 GA、Managed Agents 自托管沙箱支持挂载记忆库（详见 [agent-sandboxes](/topics/agent-sandboxes) ・ [agent-memory](/topics/agent-memory)）。

### [2026-08-11](/today/2026-08-11)

Compliance API 新增本地会话检索端点：可获取运行在用户本机上的 Cowork / Claude Code 会话完整转录，beta 阶段面向 Claude Enterprise。与 08-05 上线的 Inference Hooks 合起来，构成"事前拦截 + 事后审计"的完整企业治理闭环（详见 [agentic-safety](/topics/agentic-safety)）。

### [2026-08-10](/today/2026-08-10)

Claude Sonnet 5 引入价（$2/$10 每百万 token）转为长期标准价，原定 2026-09-01 上调至 $3/$15 的计划取消——主力模型定价不确定性收敛的信号。

### [2026-08-07](/today/2026-08-07)

Fable 5 生物安全分类器重训：重写分类"宪法"、补充良性用途豁免、专家反馈+新训练数据，生物学相关误拦截降约 85%；病毒学/毒理学/分子设计仍拦截并路由至 Opus 5。双重用途护栏从"一刀切"走向"规则细化+数据反哺"的精细化校准。Managed Agents 同日上线会话预算硬顶、Advisor 顾问模型、`inference_geo` 数据落地控制、GitHub 仓库加载 skills（详见 [cloud-agent-platforms](/topics/cloud-agent-platforms)）。

### [2026-08-05](/today/2026-08-05)

Claude Enterprise 上线 Inference Hooks（beta）：受管辖 prompt 推理前实时经企业安全服务器裁决 allow/deny，覆盖 claude.ai/Cowork/Claude Code（详见 [agentic-safety](/topics/agentic-safety)）。同日 Claude Opus 4.1 正式退役，请求返回错误，建议迁移 Opus 5。

### [2026-08-01](/today/2026-08-01)

Managed Agents 的 Dreams（research preview）支持 Opus 5（详见 [cloud-agent-platforms](/topics/cloud-agent-platforms)）。

### [2026-07-24](/today/2026-07-24)

Claude Opus 5 发布：1M 上下文（默认即最大）、128k 输出、thinking 默认开启、$5/$25 定价与 Opus 4.8 持平；effort 五档成为主要调控手段；破坏性变更——高 effort 下不可禁用 thinking、Opus 4.7 fast mode 移除。同日：mid-conversation tool changes 进入 beta（多轮间增删工具且保留 prompt cache）、`fallbacks` 新增 `"default"` 模式。

### [2026-07-22](/today/2026-07-22)

Claude Managed Agents 更新：agent 模型配置支持 effort；webhook 覆盖 environment / memory store 生命周期；session 创建支持 `initial_events` 预置并直接启动；`version` 字段改为可选（乐观并发）；线程级事件流支持 event deltas。
