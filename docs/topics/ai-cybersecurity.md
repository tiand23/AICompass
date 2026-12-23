# AI Cybersecurity

## 简介

AI 被用于网络安全攻防本身——区别于 [agentic-safety](/topics/agentic-safety) 关注的"Agent 行为是否越界失控"，这里关注的是模型/Agent 作为安全能力的主体：网络安全专精模型（漏洞研究、补丁生成）、自主渗透测试 Agent、以及企业级"用 Agent 群防守网络安全威胁"的落地产品。

## 为什么重要

2026 年第四季度，OpenAI、Google、Microsoft 几乎同期分别从模型层（GPT-6 Cyber、Gemini 4 Carbon）、Agent 层（Microsoft Perception）切入网络安全这条高敏感赛道，同时开源社区（ARTEX）与基础设施厂商（Cloudflare security-audit-skill）也在并行产出同类能力。这标志着"AI 网络安全能力"已经从单一厂商的实验性项目，变成多家头部厂商与社区同时押注的独立赛道，而且进攻与防御两端都在快速产品化——企业需要同时评估"AI 能帮我防守到什么程度"和"别人的 AI 能用来攻击我到什么程度"。

## 核心概念

- **发布节奏："先限定受信任测试者，再逐步放开"**：Gemini 4 Carbon 首发仅限"网络防御者"项目受邀用户，约两周后（11-10）才扩大到全体付费开发者；GPT-6 Cyber 访问权限限定在 "Daybreak Red" 授权测试项目的审批客户——这与此前 OpenAI Daybreak Blue/Red 分层准入模式（已记录于 [agentic-safety](/topics/agentic-safety)）一致，是高风险能力模型发布的标准节奏，而非个案。
- **从"发现漏洞"到"写出能用的利用代码"，差距正在缩小**：GPT-6 Cyber 不仅发现 81 个此前未知的 Firefox 高危漏洞，还在 Linux 内核测试中为 1,724 个已知漏洞中的 948 个构建出可用的提权利用代码——这是本知识库目前记录的、关于"AI 能否独立完成漏洞发现到可用利用代码全链路"最具体的实测数字，直接把该模型在 OpenAI 自家 Preparedness Framework 下的风险评级从 "High" 推高到 "Critical"。
- **AI 对抗 AI 的防御姿态开始出现**：Microsoft Perception 用红/蓝/绿"Agent 团队"自主发现、调查、修复安全威胁；LangChain 披露的 Cogent Security 案例里，持续运行的"Context Engine" Agent 群负责防守，同时被另一层每小时运行的生产评分器实时监督——"用 Agent 管理 Agent 安全风险"这一自反性治理模式正在从概念变成具体产品。
- **开源自主渗透测试工具呈现多点并发走红，而非单一项目偶然热度**：vxcontrol/pentagi（已于 2026-10-14 收录，详见 [agentic-safety](/topics/agentic-safety)）与后来的 ARTEX（BaaRai/ARTEX）是同一赛道里几乎同期走红的两个独立开源实现，双双因"可被武器化"的双用途风险引发主流安全媒体关注，说明这是一个正在形成的工具类别。
- **厂商自营安全审计 Skill 的出现**：Cloudflare 重新发布 "security-audit-skill"，把编码 Agent 变成多阶段、多子 Agent 的安全审计员——基础设施厂商亲自下场提供安全审计类 Agent Skill，和此前主要由社区（iFixAi 等业务目标审计工具）供给的格局形成对照。
- **三大厂商在数周内集体收敛到"受限访问的网络安全专精能力"**：OpenAI（GPT-6 Cyber 11-05、GPT-6.2 Cyber 12-21）、Google（Gemini 4 Carbon 10-28、Gemini Titanium 12-16）、Microsoft（Perception 11-17）在 2026 年第四季度几乎同期各自推出网络安全专精模型/Agent 套件，且无一例外首发都采用"受邀合作伙伴/审批组织优先"的受限访问节奏——这已经不是个别厂商的试探性动作，而是整个行业在"AI 网络安全能力该怎么发布"这件事上形成的事实共识。

## 相关技术

- [agentic-safety](/topics/agentic-safety)（Agent 行为安全——本 Topic 的姊妹篇，关注"行为"而非"安全能力本身"；pentagi、rea 等已收录在此）
- [agent-skills](/topics/agent-skills)（security-audit-skill、Anthropic-Cybersecurity-Skills 等安全类 Skill 的分发载体）
- [mcp](/topics/mcp)（MCP server 本身是新攻击面，也是安全工具的标准接入协议）
- [enterprise-ai-agents](/topics/enterprise-ai-agents)（Cogent Security 的企业级交付架构角度见此）

## 最佳实践

- 评估网络安全专精模型/Agent 的访问申请时，同时审视其risk分级（如 Preparedness Framework）变化历史，而非只看当前公开能力描述。
- 部署"Agent 群防守"类产品前，先确认是否有独立于防守 Agent 本身的生产监督层（如每小时运行的评分器），避免防守系统自身成为单点故障或被绕过后无人察觉。
- 对开源自主渗透测试框架（pentagi、ARTEX 等），内部使用前明确限定在隔离沙箱与授权测试范围，并留意其双用途/可武器化风险。

## 推荐学习资料

- [Introducing GPT-6 Cyber（OpenAI）](https://openai.com/index/introducing-gpt-6-cyber/)
- [Introducing Gemini 4 Carbon（Google）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/)

## Timeline

### [2026-12-21](/today/2026-12-21)

OpenAI 发布 GPT-6.2 Cyber：面向代码/二进制漏洞调查与补丁验证，继任 11-05 的 GPT-6 Cyber，经 Responses API 向受审批组织开放（此前 12-01 AWS re:Invent 已预告"即将登陆 Bedrock"），暂无公开定价/基准数字。是本周内第三个网络安全专精模型发布（另两个是同期的 Google Gemini Titanium 与此前的 Microsoft Perception）。

### [2026-12-16](/today/2026-12-16)

Google 发布 Gemini Titanium：面向网络防御的前沿模型，作为 "Fairwind" 网络防御计划的一部分，仅限更严格的 "Fairwind Beacon" 层级受邀合作伙伴使用，CrowdStrike、Palo Alto Networks、Zscaler 为早期测试方；Google 宣称基准领先但未公开可独立验证的数字。延续 Gemini 4 Carbon（10-28）之后 Google 在网络防御模型赛道的第二次投入，访问节奏延续"受邀合作伙伴优先"的行业惯例。

### [2026-12-09](/today/2026-12-09)

Cloudflare 重新发布开源 "security-audit-skill"：把编码 Agent（Claude Code、Copilot 等）变成多阶段、多子 Agent 的安全审计员，六阶段审计流水线覆盖代码库安全扫描；此前版本据报道已突破 8 万星。与已收录的 iFixAi（业务目标审计）、ARTEX/pentagi（渗透测试）共同构成"用 Agent 审计 Agent/代码安全"方向里厂商自营与社区开源并行发展的格局（详见 [agent-skills](/topics/agent-skills)）。

### [2026-12-08](/today/2026-12-08)

LangChain 发布 Cogent Security 案例：AI 原生网络安全厂商构建"General Agent"（对话式调查/报告/开工单）、定时/事件/webhook 触发的自动化、持续运行的"Context Engine" Agent 群（喂养 wiki + 图数据库支撑攻击路径分析），以及两个后训练的开源安全调查/修复模型（VR-1、VR-1.1）。以 LangSmith 为中心的分层评估：离线跨厂商 judge 发布前测试、每小时运行的 4 维度生产评分器（幻觉、依据性、工具处理、安全性）、失败案例驱动编码 Agent 做爬坡式改进。规模：每周 5 万+ trace、110 万次模型调用、135 万次工具调用；Engine 在抽样的 494 条 trace 中发现 99 条工具参数不匹配，上线第一周独立抓出 3 个生产问题。企业交付架构角度详见 [enterprise-ai-agents](/topics/enterprise-ai-agents)。

### [2026-11-26](/today/2026-11-26)

开源多 Agent 自主渗透测试框架 **ARTEX**（BaaRai/ARTEX，Go 语言，AGPL-3.0，脱胎于 Autumn-27/ArtexSuite）在 GitHub Trending 持续走红，星标数据源口径不一但普遍报告在 2.5 万至 3.8 万+ 区间；双图（dual-graph）规划者/执行者架构——规划者拆解渗透目标为任务，执行者 Agent 运行真实工具，进度记录在关联的资产/探索图中，产出有证据支撑的发现。引来 Dark Reading 等主流安全媒体关注其"可被武器化"的双用途风险，是继已跟踪的 pentagi（参见 [agentic-safety](/topics/agentic-safety) 2026-10-14 条目）之后，同一赛道第二个走红的独立开源实现。

### [2026-11-17](/today/2026-11-17)

Microsoft Ignite 2026：**Perception**（AI 安全 Agent 套件）转 GA——运行红/蓝/绿"团队"Agent 自主发现、调查、修复安全威胁，是"用 Agent 管理 Agent 安全风险"这一自反性治理模式第一次在企业级产品里落地。企业 Agent 治理角度另见 [enterprise-ai-agents](/topics/enterprise-ai-agents) 同日条目。

### [2026-11-05](/today/2026-11-05)

OpenAI 发布 GPT-6 Cyber：面向授权测试环境漏洞研究的网络安全专精模型。内部 ExploitGym 基准得分 48.5%（GPT-5.6 Cyber 为 32.1%）；实测发现 81 个此前未知的 Firefox 高危漏洞，在 Linux 内核测试里复现 1,724 个已知漏洞并为其中 948 个构建出可用的提权利用代码。因能力提升，该模型在 OpenAI 自家 Preparedness Framework 下的风险评级从 "High" 升为 "Critical"；访问权限限定在 "Daybreak Red" 授权测试项目的审批客户。是目前已披露的、具体漏洞发现/利用数字最扎实的"AI 用于进攻性安全"案例，直接推高了对这类模型访问控制的现实紧迫性（详见 [agentic-safety](/topics/agentic-safety)）。

### [2026-10-28](/today/2026-10-28)

Google 发布 Gemini 4 Carbon：主打网络安全能力的新旗舰，官方宣称生成高质量安全补丁的水平是其他公开模型的"10 倍"（Google 自有基准口径），Artificial Analysis Intelligence Index v5 排名第一。首发阶段仅限"网络防御者"项目受邀用户，无公开 API/定价/消费端访问；2026-11-10 起扩大到 Gemini API/AI Studio/Gemini for Business 的付费开发者及 Android Studio。
