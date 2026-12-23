# Agent Skills

## 简介

Skills：可复用的 Agent 能力包——一段打包好的指令 + 资源，让 Agent 按需加载专项能力（如操作某类文档、执行某套流程）。Anthropic 2025 年 10 月随 Claude 推出，2025 年 12 月开放为开放标准后，GitHub 已成为数千个 skill 包的主要分发渠道。

## 为什么重要

Skills 把"教会 Agent 做一件事"从 prompt 工程变成了可分发、可版本化的软件工件——这是 Agent 能力生态化的关键一步，类似当年的包管理器之于代码复用。跟踪 skill 生态的热度，等于跟踪"大家都在让 Agent 干什么"。

## 核心概念

- **结构**：skill = 元数据（名称、触发描述）+ 指令文档 + 可选资源/脚本，Agent 按任务相关性自动加载。
- **与 MCP 的分工**：MCP 给 Agent **接工具**（能力的接口），Skill 给 Agent **装知识和流程**（能力的用法）——互补而非竞争。
- **分发生态**：GitHub 为主渠道，awesome 类清单（如 ComposioHQ/awesome-claude-skills）是入口，社区排行混合 star、互动热度与实测省时数据。
- **"Skill"作为术语正跨消费级/企业办公场景扩散**：Google 在 Gemini app 与 Workspace 用"Skills"取代"Gems"作为自定义 AI 指令的新方式——与此前开发者侧的 google/skills（官方产品线 skill 合集）不同，这次是终端用户可见的产品功能层采纳同一术语；其机制（自定义指令模板）与 Claude/MCP 生态里"打包的指令+资源+脚本"式 Agent Skill 并不完全等同，是不同厂商在"Skill"这个词下的不同实现，选型/沟通时需要分清楚说的是哪一种。
- **厂商中立的 skill 包管理器**：此前各家 skill 仓库各自维护、用户各自摸索安装方式；Vercel 发布的 `npx skills` 第一次给出一个不绑定具体 Agent 厂商的通用安装/管理工具（`add`/`use`/`list`/`update`，支持 75+ 种 Agent），类似 npm 之于 JS 包——skill 生态从"仓库分发"向"统一包管理器"演进的信号。
- **供给方分层**：官方厂商（Anthropic 标准制定，anthropics/skills 是其亲自维护的参考实现+规范文档）→ 云厂商官方产品线合集（google/skills 覆盖自家全产品，"文档的可执行版本"）→ 知名独立工程师的个人经验萃取（Addy Osmani、Matt Pocock）→ 垂直领域全流程知识封装（OpenMontage 把视频制作专业经验做成 700+ skill 文件）→ 匿名/社区仓库——不同层的可信度与更新同步性不同，选型时按来源分层评估。

## 生态热度（GitHub 排行）

建档时（2026-07）高星代表仓库：

| 仓库 | Star | 定位 |
|---|---|---|
| ECC | ~226k | Claude Code 生态工具 |
| hermes-agent | ~209k | Agent 框架/工具 |
| cc-switch | ~113k | Claude Code 配置切换 |
| ui-ux-pro-max-skill | ~101k | UI/UX 专项 skill |
| awesome-claude-skills | ~67k | 精选清单（50+ skills） |
| book-to-skill | 新晋（2026-07-29 上榜 Trending） | PDF → Claude Code skill 自动转换 |
| superpowers | 新晋（2026-07-30 上榜，08-05 回榜 +653） | Agentic skills 框架 + 开发方法论 |
| last30days-skill | 新晋（2026-07-31 上榜，连续在榜至 08-03） | 跨平台"最近 30 天"调研 skill |
| reverse-skill | 新晋（2026-08-01 上榜，08-04/05 连续两日 +2,300 上下高热） | 逆向/渗透/安全研究 skill 路由包 |
| addyosmani/agent-skills | 新晋（2026-08-06 上榜，累计 8.2 万 star） | 覆盖全开发生命周期的 24 个专业工程 skill |
| mattpocock/skills | 新晋（2026-08-07 上榜，累计约 20.7 万 star，目前 skill 生态单点最高热） | 从个人 `.agents` 目录提炼的工程纪律 skill（面谈式规划/TDD/架构评估） |
| google/skills | 新晋（2026-08-08 上榜，累计 1.62 万 star，Google 官方） | 覆盖 GKE/BigQuery/Gemini API 等 Google 全产品线的官方 skill 合集 |
| agency-agents | 新晋（2026-08-09 上榜，累计约 14 万 star） | 230+ 跨领域专家人格 Agent 团队模板，8+ 平台转换脚本 |
| anthropics/skills | 新晋（2026-08-12 上榜，累计 16.8 万 star，Anthropic 官方） | 标准制定者官方参考实现：规范文档 + 示例 skill + 模板，Claude 原生文档能力背后同款实现 |
| Anthropic-Cybersecurity-Skills | 新晋（2026-08-18 上榜，累计 2.85 万 star） | 817 条网络安全从业者 skill，映射 MITRE ATT&CK/ATLAS/D3FEND、NIST CSF/AI RMF、MITRE F3 六大框架 |
| archify | 新晋（2026-08-31 上榜，累计约 3.6 万 star） | 自然语言/Mermaid 输入生成架构・工作流・时序・数据流・生命周期图，自包含 HTML 输出 |
| scientific-agent-skills | 新晋（2026-08-31 上榜，累计约 3-4 万 star） | 165 条科研场景验证 skill + 100 余个科学数据库，覆盖生物/化学/医学/药物发现 |
| academic-research-skills | 新晋（2026-09-01 上榜，累计约 4.4 万 star） | 学术研究全流程 skill 套件：调研→写作→评审→修改→定稿，另有 Codex 原生版本 |
| ponytail | 新晋（2026-09-03 上榜，9 天内冲至约 12.2 万 star，近期增速最快） | 强制"决策梯"流程压缩 AI 生成代码量，官方基准平均减少 54% 代码输出 |
| mattpocock/skills | 2026-12-22 时点累计 355,436 star（仅当周新增约 7,815，持续领跑 skill 生态单点热度；较 10-08 时点约 28.1 万持续上涨） | 从个人 `.agents` 目录提炼的工程纪律 skill，明确以"技能而非框架"自我定位，反对 Spec-Kit/GSD/BMAD 这类接管整个开发流程的框架型工具 |
| google-gemini/gemini-skills | 新晋（2026-12-22 上榜，累计 7,760 star） | Google 官方发布，面向 Gemini API/SDK 与模型-Agent 交互的官方 Skill 合集——与现有 google/skills（覆盖 Google 全产品线）并行的另一条 Google 官方 Skill 供给线 |
| rea | 2026-10-09 单日再涨 +54,706（10-08 首次上榜时为 +7,744），两日内累计约 18.6 万 star，skill/Agent 工具类仓库近期最快涨速 | MCP server + CLI，把 Ghidra/IDA Pro 等逆向工程工具接到 Agent 背后，分析原生二进制/Electron/.NET/APK/网站并给出证据链与复现步骤 |
| vercel-labs/skills | 新晋（2026-10-09 上榜，`npx skills`） | Vercel 官方发布的厂商中立 skill 包管理器，支持 Claude Code/OpenCode/Codex/Cursor 等 75+ Agent |
| HKUDS/CLI-Anything | 新晋（2026-10-14 上榜，累计约 5.2 万 star） | 7 阶段自动化流水线，为任意 GUI 软件生成 Agent 原生命令行接口（REPL+JSON+SKILL.md），已统一收纳进 `skills/` 目录 |
| vxcontrol/pentagi | 新晋（2026-10-14 上榜，累计约 2.88 万 star） | 全自主渗透测试 Agent 系统，隔离 Docker 沙箱 + 20 余种内置安全工具 |
| ifixai-ai/iFixAi | 新晋（2026-10-14 上榜，累计约 2.37 万 star） | 120 秒内独立审计 Agent 是否真的完成了业务该做的事（而非只测技术能力），对标 EU AI Act/ISO 42001/NIST AI RMF/OWASP LLM Top 10 出合规分 |
| cloudflare/security-audit-skill | 新晋（2026-12-09 重新发布，此前版本据报道已突破 8 万 star） | Cloudflare 官方发布，六阶段多子 Agent 安全审计 Skill，把 Claude Code/Copilot 等编码 Agent 变成代码库安全审计员 |
| knowledge-work-plugins | 新晋（2026-10-08 上榜，累计约 2.73 万 star） | 面向知识工作者的开源插件仓库，主要配合 Claude Cowork 使用 |
| superpowers | 2026-10-01 重新上榜（单日 +888） | Agentic skills 框架 + 开发方法论 |
| OpenShell（NVIDIA） | 新晋（2026-10-01 上榜，单日 +2,503，当日涨速最快） | Rust 编写的"安全、私有"自主 AI Agent 运行时——官方大厂亲自下场做 Agent 执行隔离基础设施 |

> 此排行由 `/update` 在 skill 类仓库登上 GitHub Trending 时自动更新。

## 相关技术

- [mcp](/topics/mcp)（工具接入层，与 skill 互补）
- [agent-frameworks](/topics/agent-frameworks)
- [ai-code-review](/topics/ai-code-review)（review 类是最常见的 skill 场景之一）

## 最佳实践

- 写 skill 的核心是**触发描述**——Agent 靠它决定何时加载；描述含混的 skill 等于不存在。
- 团队内先从"重复给 AI 解释的流程"里挑素材做 skill，收益最直接。

## 推荐学习资料

- [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)
- [Claude Code 高星仓库排行](https://githublb.vercel.app/topic/claude-code)

## Timeline

### [2026-12-22](/today/2026-12-22)

GitHub Trending：**mattpocock/skills** 以"反框架"姿态本周继续狂揽星标（新增约 7,815，累计 355,436），明确把自己定位为一套可组合的工程技能，而非像 Spec-Kit（11-30 已收录，突破 15 万星）那样接管整个开发流程的框架；同期 **google-gemini/gemini-skills**（7,760 星）上线，是 Google 官方在"Agent Skill 打包"赛道上针对 Gemini API/SDK 的官方入场。"Skill 该是一套可组合小能力包，还是该接管整个流程的框架"这场分歧，第一次在 GitHub Trending 热度上有了直观对比；Google 的官方入场也延续"Skill 打包正从社区自发走向厂商官方供给"的趋势（详见 10-13、11-25、12-09 各条目）。

### [2026-12-09](/today/2026-12-09)

Cloudflare 重新发布开源 **security-audit-skill**：六阶段多子 Agent 安全审计 Skill，把 Claude Code、Copilot 等编码 Agent 变成多阶段安全审计员，覆盖代码库安全扫描；此前版本据报道已突破 8 万星。和已收录的 iFixAi（业务目标审计）、pentagi/ARTEX（渗透测试）共同构成"用 Agent 审计 Agent/代码安全"这一细分方向里厂商自营与社区开源并行发展的格局——基础设施厂商亲自下场发布安全审计 Skill，说明这类工具正从纯社区项目走向厂商官方供给（详见新建的 [ai-cybersecurity](/topics/ai-cybersecurity)）。

### [2026-11-25](/today/2026-11-25)

Claude Code 新增"从 MCP 服务器加载 Skill"公测——MCP 服务器现在可以直接暴露 Skill 定义供 Claude Code 使用，把 Skill 的分发路径从"仓库/awesome 清单"扩展到"随 MCP 服务器一起分发"，是 Skill 生态分发渠道的又一次扩张（协议侧细节详见 [mcp](/topics/mcp)）。

### [2026-10-14](/today/2026-10-14)

三个方向不同的 Agent 工具同期登上 GitHub Trending：**HKUDS/CLI-Anything**（累计 5.2 万星）为任意开源 GUI 应用生成"Agent 原生"命令行接口（REPL+JSON+SKILL.md），让 Agent 不必靠截图识别界面即可操作图形软件，统一收纳进 `skills/` 目录、一条 `npx skills add` 即可安装；**ifixai-ai/iFixAi**（2.37 万星）120 秒内独立审计"Agent 是不是真的在做它该做的事"（而非只测技术能力），对标 EU AI Act/ISO 42001/NIST AI RMF/OWASP LLM Top 10；**vxcontrol/pentagi**（2.88 万星）全自主渗透测试 Agent 系统，隔离 Docker 沙箱 + 20 余种内置安全工具。三者分别补齐"Agent 操作 GUI 软件""审计 Agent 是否真的完成业务目标""自主攻防测试"这三个此前覆盖不足的能力面（详见 [mcp](/topics/mcp) ・ [agent-evaluation](/topics/agent-evaluation) ・ [agentic-safety](/topics/agentic-safety)）。

### [2026-10-13](/today/2026-10-13)

Google 在 Gemini app 与 Workspace 推出 Skills，取代 Gems：模块化、可复用地把定制指令应用到对话与工作流中，预计 11 月中旬全量完成，后续追加分享能力与 Google Drive 集成——"Skill"这一命名/心智模型从开发者工具向消费级/办公产品层扩散的信号，但其实现与 Claude/MCP 生态的 Agent Skill 并不等同（详见上方核心概念）。

### [2026-10-09](/today/2026-10-09)

`rea`（MCP 逆向工程工具，10-08 首次登榜）单日再暴涨 +54,706 star，两日内累计约 18.6 万，登上当日 Trending 榜首——把 Ghidra、IDA Pro 等专业逆向工程工具接到 Agent 背后，无需源码即可解释某功能实现原理并给出证据链、置信度与复现步骤，兼容 Claude Code/Codex/Cursor/Gemini CLI 等主流编码 Agent。同日 Vercel 发布 `vercel-labs/skills`（`npx skills`）：`skills add/use/list/update` 等命令，支持 Claude Code、OpenCode、Codex、Cursor 等 75+ 种 Agent，官方 v1.1.1 带来交互式技能发现（`npx skills find`）——第一个与具体 Agent 厂商解耦的通用 skill 包管理器（详见 [mcp](/topics/mcp) ・ [coding-agents](/topics/coding-agents)）。

### [2026-10-08](/today/2026-10-08)

GitHub Trending 快照：`mattpocock/skills` 累计涨至约 28.1 万 star 持续领跑；`rea`（基于 Agent 的逆向工程工具，覆盖应用与原生二进制的行为分析到底层检查）单日暴涨 +7,744，近期 skill/Agent 工具类仓库中最快涨速，延续 reverse-skill 证明的"安全研究类 Agent 工具需求旺盛"这一观察；`knowledge-work-plugins`（面向知识工作者、主要配合 Claude Cowork 使用的开源插件仓库，累计约 2.73 万 star）新晋上榜。

### [2026-10-01](/today/2026-10-01)

GitHub Trending 快照：`mattpocock/skills` 累计 star 涨至约 27.3 万，持续领跑 skill 生态；`superpowers` 单日 +888 重回热榜；NVIDIA 开源 **OpenShell**（Rust 编写，面向自主 AI Agent 的"安全、私有"运行时）单日涨 2,503 star，是继 Google/Anthropic 官方 skill 合集之后又一家大厂亲自开源 Agent 基础设施的样本；同期上榜 `pi`（统一 LLM API + Agent loop + TUI + 编码 Agent CLI，累计 11 万+ star）、`context-mode`（编码 Agent 上下文窗口优化与工具沙箱，累计 2.47 万 star）、`openrig`（共享上下文的持久化 Agent 团队构建工具，累计 3,405 star）。NVIDIA 下场呼应 09-23"Agent 优先平台"文章"执行环境需要专门隔离设施"的主张（详见 [agent-sandboxes](/topics/agent-sandboxes)）。

### [2026-09-03](/today/2026-09-03)

ponytail 登场（GitHub Trending，9 天内冲至约 12.2 万 star，近期 skill 仓库增速最快）：兼容 Claude Code/Codex/Copilot CLI 等 15+ 平台的通用 skill，核心是写代码前的强制"决策梯"——逐层反问是否真的需要新代码、代码库/标准库/平台原生能力/已装依赖能不能做到，全部"否"才动手；官方基准显示平均减少 54% 代码输出，最高减少 94%。延续"防 Agent 偷懒/过度工程"脉络（Addy Osmani 的 agent-skills 此前已提出"反驳偷懒借口"），把"少写代码"做成强制流程而非倡议，是这条思路的进一步极端化，也印证"约束类" skill 的市场需求可能不亚于"能力扩展类"。

### [2026-09-01](/today/2026-09-01)

academic-research-skills 登上 GitHub Trending（累计约 4.4 万 star）：把学术研究全流程（调研→写作→评审→修改→定稿）封装成 Claude Code skill 套件，另有配套的 Codex 原生版本仓库。延续"通用工程纪律 skill → 垂直领域全流程知识封装"的生态扩张脉络，是继视频制作、科研之后又一个高星垂直领域封装样本。

### [2026-08-31](/today/2026-08-31)

archify（累计约 3.6 万 star）与 scientific-agent-skills（累计约 3-4 万 star）同日登上 GitHub Trending：前者把架构图/工作流图/时序图/数据流图/生命周期图生成打包成 skill，接受自然语言或粘贴的 Mermaid 输入，产出自包含 HTML（含动效）及 PNG/SVG/WebM/分享卡片导出；后者面向科研场景，165 条验证过的 skill 加 100 余个科学数据库，覆盖生物/化学/医学/药物发现，兼容 Claude Code/Cursor/Codex 等平台。延续"通用工程纪律 skill → 垂直领域全流程知识封装"的生态扩张脉络，scientific-agent-skills 是继视频制作（OpenMontage）之后规模更大的垂直领域封装样本。

### [2026-08-19](/today/2026-08-19)

Claude Platform 的 Agent Skills 与 Skills API（`/v1/skills`）正式转为 GA，不再需要 `skills-2025-10-02` beta header，含通过 `container` 参数在 Messages API 里加载 Skill 的请求——自 2025 年 10 月推出以来快速扩张的 Skill 生态，终于有了官方 API 层面的生产级承诺（详见 [cloud-agent-platforms](/topics/cloud-agent-platforms)）。

### [2026-08-18](/today/2026-08-18)

Anthropic-Cybersecurity-Skills 登场（累计 2.85 万 star）：817 条来自真实从业者工作流的网络安全 skill，覆盖 29 个安全领域，系统映射到 MITRE ATT&CK v19.1、NIST CSF 2.0、MITRE ATLAS、MITRE D3FEND、NIST AI RMF、MITRE F3 六大行业框架；采用"frontmatter 轻扫描（每条约 30 token）+ 命中后加载完整内容"的渐进式披露控制 token 成本，兼容 Claude Code 等 20+ 平台（详见 [agentic-safety](/topics/agentic-safety)）。

### [2026-08-12](/today/2026-08-12)

Anthropic 官方 anthropics/skills 首次以官方身份登上 GitHub Trending（累计 16.8 万 star）：标准制定者亲自维护的参考实现（规范 `/spec` + 示例 skill + 模板），补齐供给链最上游一环——开发者可直接对照官方规范评估其他来源 skill 包质量。同日 OpenMontage 开源（累计 4.73 万 star）：700+ 个 skill/生产知识文件把视频制作全流程专业经验封装成 Agent 可加载知识层，skill 生态从"通用工程纪律"向"垂直领域全流程知识"扩张的样本（详见 [deep-agents](/topics/deep-agents)）。

### [2026-08-09](/today/2026-08-09)

agency-agents 登场（累计约 14 万 star）：230+ 个跨领域专家人格（工程/设计/营销/销售/游戏开发/GIS 等 15+ 大类），原生适配 Claude Code、脚本转换支持 Copilot/Cursor/Aider 等 8+ 平台——"预制专家人格团队"这一分发形态需求巨大，Agent 能力生态从工程师工具向通用职场角色扮演扩张的样本。

### [2026-08-08](/today/2026-08-08)

Google 官方发布 google/skills（累计 1.62 万 star）：覆盖 GKE、BigQuery、Gemini API、Well-Architected Framework 等自家全产品线——继两位独立工程师的高星 skill 包之后，首家云厂商官方亲自下场维护自己产品线的 skill 合集，"skill 是产品文档的可执行版本"这个定位开始被平台方正式采纳。

### [2026-08-07](/today/2026-08-07)

Matt Pocock 发布 skills（累计约 20.7 万 star，接棒成为生态单点最高热）：从个人 `.agents` 目录提炼，主打"面谈式规划"（先反问澄清意图再动手）等对齐类技能——继 Addy Osmani 之后一天内又一位知名独立工程师把私人经验提炼成高星 skill 包，"个人经验沉淀开源"正成为可复制模式，且开始触及"沟通对齐"这类比流程规范更难的问题。

### [2026-08-06](/today/2026-08-06)

Addy Osmani 发布 agent-skills（累计 8.2 万 star，目前生态单点最高热）：24 个覆盖全开发生命周期（Define/Plan/Build/Verify/Review/Ship）的专业工程 skill，专门列出并逐条反驳"Agent 可能用来偷懒跳步的借口"——skill 写作从"教 Agent 做什么"深化到"防 Agent 偷懒"，是内容质量的一次显著成熟。

### [2026-08-05](/today/2026-08-05)

compound-engineering-plugin 登上 Trending（累计 23.9k，单日 +40）：又一个方法论类 skill 包，且做到跨平台分发（Claude Code/Cursor/Codex/Cline/Devin CLI 同步上架）——分发正从"单工具专属"走向"一次编写、多工具复用"。

### [2026-08-03](/today/2026-08-03)

腾讯云 TencentDB-Agent-Memory 把"从 Agent 交互中提炼 skill、评审后团队共享"做进记忆管线（详见 [agent-memory](/topics/agent-memory)）——skill 的生产开始被基础设施化。同日 Stripe Kai 案例给出企业侧样本：1,000+ skills 由各业务团队联邦自治生产、动态加载，覆盖 500+ 内部工具——集中平台 + 联邦生产是 skill 规模化的可行分工。reverse-skill 持续加速（单日 +1,141）。

### [2026-08-01](/today/2026-08-01)

reverse-skill 上榜（单日 +612）：首个"skill router"形态——路由 + 按需工具链 + 自进化经验库，单领域 skill 库开始有内部结构。openwork 上榜（单日 +796）则把 skills/MCP 配置做成跨工具可移植资产（详见 [agent-workspaces](/topics/agent-workspaces)）。

### [2026-07-31](/today/2026-07-31)

last30days-skill 上榜（单日 +378）：跨 Reddit/X/YouTube/HN 的调研能力封装为 skill——一周内第三个，"定期调研综述"成为标准化能力。

### [2026-07-30](/today/2026-07-30)

superpowers 登上 Trending（单日 +616 star）：skills 框架 + 开发方法论——skill 从单点能力包升级为组织开发流程的一等单位。

### [2026-07-29](/today/2026-07-29)

book-to-skill 登上 Trending（单日 +423 star）：把 PDF 自动编译成 skill 包——"知识 → skill"工具链化的信号。

### 2026-07-28

建档。生态现状：开放标准发布约半年，GitHub 分发生态成型，头部仓库 star 达 20 万量级，awesome 清单成为主要发现入口。
