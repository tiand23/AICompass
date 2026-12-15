# Agent Memory

## 简介

Agent 记忆：让 Agent 跨会话、跨任务保留并复用信息的基础设施层——从会话内上下文管理，到长期记忆（用户偏好、决策历史），再到团队级共享记忆资产。代表项目/产品：Mem0、Zep、LangMem（LangChain），以及把记忆做成团队资产枢纽的 TencentDB-Agent-Memory。

## 为什么重要

上下文窗口再大也只是"工作记忆"——Agent 要长期服务一个用户或团队，必须有独立于单次会话的记忆层。记忆质量直接决定 Agent 的"熟练度"：不记得偏好的助手每次从零开始，不记得决策历史的 Agent 会重复犯错。团队级记忆（如腾讯的四资产架构）进一步把个人经验变成组织资产，是企业 Agent 落地的关键拼图。

## 核心概念

- **分层记忆架构**：从原始对话（L0）逐层提炼到摘要、事实、人格/偏好（L3）——存储粒度与检索成本的分层权衡（TencentDB-Agent-Memory 的 Chat Memory 分层是典型实现）。
- **记忆资产类型**：不止对话记忆——技能（可执行流程）、知识（Wiki/文档）、代码图谱（符号与调用关系）都可以资产化，各有不同的提炼与检索方式。
- **写入策略**：什么值得记（显式指令 vs 自动提炼）、何时更新、何时遗忘/失效——记忆的信噪比管理是工程难点。
- **权限与作用域**：团队级记忆需要 RBAC（private/team/restricted）与按 Agent 绑定（loadout）而非全局注入——记忆越权是新的安全面。
- **与 RAG 的关系**：技术栈高度重叠（向量检索、结构化存储），区别在数据来源与生命周期——RAG 检索静态知识库，记忆持续从交互中生长。
- **经验记忆的投喂策略**：从执行轨迹提炼"经验教训"时，别压缩总结（会丢信息），按支持次数逐条保留明细；但投喂环节要做选择性检索而非全量注入——ALTK-Evolve 用"核心准则打底+按任务挑选相关条目"比 ACE 的"每步全量注入 playbook"节省 60-85% token，且准确率不降反升（尤其在弱模型/难任务上，过长上下文反而拖累判断）。
- **记忆投喂要按模型档位校准，而非一刀切**：IBM Research 后续研究（8 个模型、117B-745B 参数，AppWorld 585 任务）发现"记忆越多越好"并不成立——有余力的强模型（DeepSeek-V3.2）从完整准则注入中获益最大；较弱/较小模型（gpt-oss-120b）反而是精选检索表现更好（准确率提升更多且 token 更省）；已饱和模型（GLM-5）无论怎么投喂都没有提升。记忆优化的本质是"校准剂量"而非"信息量最大化"，投喂策略需要按目标模型能力档位分别调优。
- **记忆的跨厂商可移植性**：此前记忆讨论大多聚焦"同一 Agent/同一厂商内怎么记得住"——ai-memory 把范围扩大到"换一个厂商的 Agent 继续干活，记忆能不能带得走"：不存原始对话日志而是把生命周期事件脱敏提炼成可检索的 Markdown wiki，为不同 Agent（Claude Code、Codex、Cursor 等）分别适配 hook schema，但都写入同一个记忆服务，跨供应商交接由此实现；提供不依赖任何 LLM 调用的"零 LLM 模式"，把记忆系统本身与"用不用得起大模型"解耦。
- **记忆系统的好坏取决于它能不能"忘记"**：代码库/知识持续演进，此前准确的记忆会过时，但传统记忆系统缺乏检测"支撑证据是否已变化"的机制，导致记忆漂移与污染；OpenWiki 把每条陈述表示为"声明+版本化证据引用"，证据对应的源变化后声明自动标记为"存疑"而非直接删除或保留，下次更新时重新核验——用"证据版本化+存疑标记"取代"要么全信要么全删"，实测把过期声明占比从 3.5% 降到 0.5%、幻觉声明从 0.7% 降到 0%。
- **知识维护该交给谁**：LangChain 的 "Knowledge Factory" 模式明确主张 Agent 不应自己实时维护知识库——而是由 Agent 上报"知识缺失/错误"标记，再由一个定时运行的后台"策展 Agent"综合标记、原始来源与历史 trace 后统一离线回写。这和"人工修正要被系统记住、但不能让 Agent 无监督地自主改写判断标准"的治理原则是同一件事的两种表述：知识更新必须经过一个可审计的中间环节，而不是被使用中的 Agent 实时自改。

## 相关技术

- [vector-databases](/topics/vector-databases)（记忆的存储检索层）
- [rag](/topics/rag)（同栈不同源：静态知识 vs 交互生长）
- [agent-skills](/topics/agent-skills)（skill 可以是记忆提炼的产物）
- [enterprise-ai-agents](/topics/enterprise-ai-agents)（团队记忆是企业 Agent 运维的一环）
- [model-efficiency](/topics/model-efficiency)（选择性记忆投喂本质是一种 token 效率优化）

## 最佳实践

- 先分清"要记什么"再选方案：用户偏好类少而精可结构化存储；经验类多而杂需要提炼管线；别把所有对话原文都灌进向量库当记忆。
- 记忆写入要有信噪比闸门（评审、置信度阈值），脏记忆比没记忆更糟。

## 推荐学习资料

- [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory)
- [Mem0](https://github.com/mem0ai/mem0)

## Timeline

### [2026-11-26](/today/2026-11-26)

thedotmack/claude-mem（Claude Code 持久记忆插件）星标持续增长：钩入会话生命周期事件，用 LLM 压缩观察记录存入本地 SQLite + ChromaDB 向量检索，再注入未来会话；部分来源报告星标已超 10 万（来源偏推广性质，口径需谨慎对待）。与 10-08 条目一脉相承，印证"Agent 跨会话记忆"仍是开发者自发解决、而非完全依赖厂商原生能力的高需求缺口。

### [2026-11-24](/today/2026-11-24)

LangChain 提出 "The Agent Lake"：为 Agent trace 建专用存储+"智能计算"层，区别于 Snowflake/Databricks 这类通用数据湖——trace 存入 SmithDB 并按线程分组，结果（点赞/点踩、评分、已合并 PR、标注标签）与 trace/线程建立一对一或多对多关联，Insights 随时间把 trace 聚类成类别，SmithTune 基于最佳执行轨迹对模型做微调（IssueBench 子集上微调后的 Kimi K3 得 96 分，优于基础版 90 分与 GPT-5.6 Sol 的 87 分）。把"记忆"的范围从"给 Agent 用的上下文"扩展到"组织沉淀下来的、可供训练/查询的历史行为资产"，是记忆基础设施向"可被二次利用的数据资产"演进的一个具体样本（评估角度详见 [agent-evaluation](/topics/agent-evaluation)）。

### [2026-11-21](/today/2026-11-21)

LangChain 提出 "Knowledge Factory" 模式：区分三类知识（技能/流程、稳定领域知识、数据访问指引），Agent 通过反馈标记工具上报知识缺失/错误，由后台"策展 Agent"定时综合标记、原始来源（Notion、Slack）与历史 trace 统一回写知识库——明确反对让 Agent 自己实时维护知识库。存储方式可选 GitHub 中的 Skill 格式文件、Notion、LangSmith Context Hub 的 Open Knowledge Format（OKF）、或 Neo4j 知识图谱；文章也承认目前尚无语义记忆表示的统一标准。

### [2026-10-08](/today/2026-10-08)

claude-mem 登上 GitHub Trending（累计 9.8 万+ star，单日 +662）："跨会话持久上下文"层——捕获并压缩会话数据，按需把相关上下文注入后续交互，兼容 Claude Code、OpenClaw、Codex、Gemini 等多个平台。延续 ai-memory 开创的"记忆跨厂商可移植"路线，这次以"持久上下文压缩注入"作为具体实现模式，兼容平台范围更广（详见 [coding-agents](/topics/coding-agents)）。

### [2026-09-02](/today/2026-09-02)

Azure "Agent 优化经济学"系列新文章给出记忆与检索的量化数据：Foundry IQ 知识库用语义重排序+定向段落检索，证据召回率提升 54%、检索 token 成本降低 34%；配合分级记忆（会话/用户/流程级）减少对话重放消耗，另有 Toolboxes 按需检索工具定义使大型工具库场景输入 token 降约 97%。延续 08-31 Cosmos DB 记忆参考实现之后，Azure 在"记忆+检索"上下文工程上又一次给出实测量化数字（详见 [enterprise-ai-agents](/topics/enterprise-ai-agents)）。

### [2026-08-31](/today/2026-08-31)

Microsoft Foundry Agent Service 发布 Azure Cosmos DB 长期记忆参考实现：示例 `CosmosMemoryContextProvider` 结合向量相似度（语义相关）、全文检索（词面匹配）与结构化元数据（用户/记忆类型）三种检索方式；按稳定用户 ID 而非会话 ID 持久化记忆，新会话不携带原始对话记录但能召回该用户此前偏好，不同用户之间记忆严格隔离即使共用同一个数据库，同时支持事实型、程序型、情节型三类记忆。把此前散见于 Mem0/Zep/LangMem 等专用记忆产品里的核心设计用云厂商自家数据库配 Microsoft Agent Framework 官方示例的形式重新实现——已绑定 Azure/Cosmos DB 技术栈的团队现在有了"不额外引入记忆专用产品"的官方参考路径（详见 [cloud-agent-platforms](/topics/cloud-agent-platforms)）。

### [2026-08-25](/today/2026-08-25)

LangChain 分享 OpenWiki 自我校正记忆设计：每条声明配版本化证据引用，代码变更后相关声明标记"存疑"而非删除，下次更新时自动重新核验；实测 2000 条声明过期率从 3.5% 降至 0.5%、幻觉率从 0.7% 降至 0%，成本与代码变更量成正比而非累积声明总量。补上"记住的东西过时了怎么办"这一记忆信噪比管理难题。

### [2026-08-19](/today/2026-08-19)（补漏）

Claude Managed Agents 自托管沙箱会话可挂载记忆库：SDK worker 在会话启动时下载挂载的记忆库进沙箱，并把 Agent 产生的变更同步回库——把此前只存在于 API 层面的记忆能力下沉到托管执行环境本身，记忆读写与沙箱生命周期直接绑定。

### [2026-08-18](/today/2026-08-18)

IBM Research 发布 ALTK-Evolve 后续研究：8 个模型（117B-745B 参数）在 AppWorld 585 个任务上验证"记忆该给多少"因模型档位而异——强模型（DeepSeek-V3.2）用完整准则注入任务完成率提升 9.5 个百分点；弱模型（gpt-oss-120b）用精选检索提升 16.1 个百分点且仅多耗 5% token；饱和模型（GLM-5）两种方式提升均为 0。记忆优化应理解为"按档位校准"而非"信息量最大化"。

ai-memory 开源：编码 Agent 长期记忆层，核心场景是跨厂商无缝交接（Claude Code 中途退出，同目录换 Codex 继续，不必重讲架构）；会话生命周期事件脱敏后编译成 Markdown wiki，为 Claude Code/Codex/Cursor 等分别适配 hook 但共用同一记忆服务；提供零 LLM 模式（详见 [coding-agents](/topics/coding-agents)）。

### [2026-08-11](/today/2026-08-11)

IBM Research 开源 ALTK-Evolve：与 ACE（Agentic Context Engineering）同源——都从执行轨迹提炼经验、按支持次数逐条保留而非压缩总结，但投喂方式不同：ACE 每步全量注入 playbook，ALTK-Evolve 只打底核心准则+按任务选相关条目。AppWorld 基准上，DeepSeek-V3.2 达到更高准确率（89.3% vs 80.4%）且 token 成本只有 ACE 的约 40%；弱模型 gpt-oss-120b 上准确率打平但 token 成本仅为 ACE 的约七分之一。

### [2026-08-03](/today/2026-08-03)

腾讯云 TencentDB-Agent-Memory 登上 Trending（单日 +602，累计 11k）：团队级记忆枢纽，四类资产（分层对话记忆/Skills/Wiki/CodeGraph）+ RBAC + 按 Agent 绑定 loadout——记忆从会话上下文升级为团队资产层。
