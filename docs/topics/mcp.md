# MCP

## 简介

MCP（Model Context Protocol）：Anthropic 提出的开放协议，标准化 AI 系统连接外部工具、数据库与数据源的方式——"AI 的 USB-C"。Claude、ChatGPT、Cursor 等主流产品均已支持，是当前事实上的工具接入标准。

## 为什么重要

在 MCP 之前，每个 AI 应用接每个工具都要写一遍胶水代码（M×N 问题）；MCP 把它变成 M+N——工具方写一次 MCP Server，所有支持 MCP 的客户端直接可用。它已是"双层协议栈"共识的下层：**MCP 管纵向接工具，A2A 管横向连 Agent**。

## 核心概念

- **Server / Client 架构**：工具方实现 MCP Server（暴露 tools、resources、prompts 三类原语），AI 应用作为 Client 连接。
- **传输**：本地 stdio 与远程 HTTP（可挂鉴权），远程 MCP 是企业集成的主形态。
- **工具发现与按需加载**：客户端可搜索/延迟加载工具 schema，缓解大工具集的上下文占用。
- **安全面**：MCP Server 是新的攻击面——工具描述注入、越权访问；企业部署要做 server 白名单与权限收敛。
- **溯源正确性是独立的核查维度**：MCP Agent 拼接多个工具调用结果作答时，传统事实核查方法（RAGAS faithfulness、MiniCheck 等）只判断"论断是否被证据池某处支持"，不判断"引用的具体来源是否就是那个支持它的来源"——这类"跨来源混淆"错误会被放过，需要能对齐"声称来源"与"实际路由来源"的专门核查（ProvenanceGuard 方案，详见 [agent-evaluation](/topics/agent-evaluation)）。

## 相关技术

- [a2a](/topics/a2a)（协议栈的横向层）
- [agent-skills](/topics/agent-skills)（MCP 接工具，skill 装用法）
- [agent-frameworks](/topics/agent-frameworks)（主流框架均已内建 MCP 支持）
- [agentic-safety](/topics/agentic-safety)（工具权限是 Agent 安全的核心）

## 最佳实践

- 企业内优先建"少而精"的 MCP Server：一个领域一个 server、权限按最小化收敛，胜过一口气暴露全部内部 API。
- 把 MCP Server 当生产服务对待：鉴权、审计日志、速率限制一个不能少。

## 推荐学习资料

- [MCP 官方文档](https://modelcontextprotocol.io/)
- [六大 Agent 协议指南（MindStudio）](https://www.mindstudio.ai/blog/six-agent-protocols-ai-builders-2026)

## Timeline

### [2026-12-18](/today/2026-12-18)

Anthropic 新增 MCP 工具返回图片支持（beta）：Claude 现在可以接收 MCP 工具返回的图片，而不只是文本/结构化数据。同日 Claude Code "从 MCP 服务器加载 Skill"（11-25 推出）转为正式 GA——确认"MCP 服务器既提供工具也提供配套 Skill"这一分发模式已足够成熟，是 MCP 与 Skill 两条分发路径合流趋势的又一进度节点（详见 [agent-skills](/topics/agent-skills)）。

### [2026-12-17](/today/2026-12-17)

Claude Code 新增工具权限精确到单个 MCP 工具参数（如 `mcp__github__create_pull_request(repo:acme*)` 只放行特定仓库前缀）——把 MCP 工具调用的权限颗粒度从"整个工具允许/禁止"下沉到"这个工具在什么参数条件下才允许"，对企业治理场景（如只许向特定仓库开 PR）是直接可用的细粒度控制能力（详见 [coding-agents](/topics/coding-agents)）。

### [2026-11-30](/today/2026-11-30)

Google 官方 **ChromeDevTools/chrome-devtools-mcp**（给编码 Agent 提供结构化浏览器自动化/调试/性能剖析能力的 MCP 服务器，而非基于截图的浏览器操作）星标从 3 月约 2.8 万持续增长到 11 月末约 5~6 万——代表 MCP 生态里"结构化调试访问替代截图式 computer-use"这条路线在编码 Agent 场景的成熟案例，与 10-14 已收录的 CLI-Anything（GUI 转结构化命令行）是同一思路的延伸（详见 [coding-agents](/topics/coding-agents)）。

### [2026-11-25](/today/2026-11-25)

Claude Code 新增"从 MCP 服务器加载 Skill"公测——MCP 服务器本身现在可以直接暴露 Skill 定义供 Claude Code 使用，把 MCP（工具协议）与 Skill（能力/用法打包）这两条此前相对独立的分发路径打通，减少"工具有了但没人知道怎么组合用"的落差（详见 [agent-skills](/topics/agent-skills)）。

### [2026-11-19](/today/2026-11-19)

LangChain 发布 **LangSmith Tool Gateway** 公测：集中管理 Agent 工具调用背后的凭证、身份与访问权限——支持按 URL 注册任意 MCP 服务器或用内置连接器（Google/Microsoft/Salesforce/GitHub/Linear/Exa/Tavily）；"工具包"把海量工具打包成一个可搜索的 MCP URL；"以用户身份"（Okta/Entra ID）与"以 Agent 身份"两种鉴权模式；拒绝策略与敏感操作审批策略；调用级追踪（不存储敏感载荷）。兼容任意 MCP 客户端，是对 10 月 MCP 生态"安全公告密集、托管服务商退场"等痛点的直接产品回应，也是 12-09 LangSmith Managed Agents 的治理层基础之一（详见 [cloud-agent-platforms](/topics/cloud-agent-platforms)）。

### [2026-10-19](/today/2026-10-19)

**MCP 生态十月震荡**：官方 MCP GitHub 组织 10 月 1-28 日披露 31 个安全公告（含 2 个 MCP Inspector 严重漏洞，已在 1.0.3+ 修复）；GitHub 官方 MCP Server 发布 2.0.0，新增结构化输出/输出 schema；第三方托管服务 Smithery 于 10-31 停止其托管服务。三件事合在一起勾勒出"协议快速扩张、但实现层安全漏洞密度上升、托管商业层尚未成熟"的阶段性特征。

### [2026-10-14](/today/2026-10-14)

HKUDS/CLI-Anything 登上 GitHub Trending（累计约 5.2 万星）：7 阶段自动化流水线为任意开源 GUI 应用（GIMP、Blender、Inkscape、OBS Studio 等）生成一套带 REPL 模式、JSON 输出、`SKILL.md` 的"Agent 原生"命令行接口——让 Agent 直接下结构化命令、读确定性反馈，而不必靠截图识别界面操作软件；兼容 OpenClaw、Claude Code、Codex 等支持 SKILL 规范的 Agent，统一收纳进 `skills/` 目录。是"Agent 怎么操作为人设计的软件"这个长期痛点的另一条更确定性路线——用结构化 CLI 接口替代计算机使用（computer-use）式的截图+点击（详见 [agent-skills](/topics/agent-skills)）。

### [2026-10-09](/today/2026-10-09)

`rea`（MCP server + CLI）单日暴涨 +54,706 star，两日内累计约 18.6 万——把 Ghidra、IDA Pro 等专业逆向工程工具通过 MCP 接到编码 Agent 背后，分析原生二进制/Electron/.NET/APK/网站，无需源码即可解释功能实现并给出证据链与复现步骤。是 MCP 把"专业工具链"而非仅"数据源/API"接入 Agent 的一个高热度样本（详见 [agent-skills](/topics/agent-skills)）。

### [2026-09-29](/today/2026-09-29)

论文提出 ProvenanceGuard：消费带稳定工具 ID/来源 ID/原始输出的 MCP 调用记录，把答案拆解成原子论断，逐条路由到对应来源证据核查支持度，再比对"声称的来源"与"实际路由到的来源"是否一致，输出逐条判定与整体放行/拦截结论——第一个把"引用对不对源"系统化为独立核查维度的方案，MCP 普及会放大这个此前被忽视的盲区（详见 [agent-evaluation](/topics/agent-evaluation)）。

### [2026-08-29](/today/2026-08-29)

three.ws 开源：官方注册表含 72 个 MCP server，作为其"多端分发"能力的一环——让同一个 Agent 实例（含 3D 具身与链上支付身份）经 MCP 客户端直接接入，是 MCP 协议在分发层的一次大规模应用样本（详见 [agent-frameworks](/topics/agent-frameworks)）。

### [2026-08-03](/today/2026-08-03)

Agent-Reach 登上 Trending（单日 +659，累计 64.7k）：与 MCP 协议化互补的"CLI 能力层"路线——复用现成 CLI 工具 + 主方法/降级列表路由，解决平台反爬与接口变动下的工具可用性运维。

### 2026-07-28

建档。现状：MCP 已成工具接入的事实标准，主流客户端（Claude/ChatGPT/Cursor）与主流框架全面支持；"MCP+A2A 双层栈"成为企业 Agent 架构默认。
