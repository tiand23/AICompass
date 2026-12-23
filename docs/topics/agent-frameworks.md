# Agent Frameworks

## 简介

Agent 开发框架版图：LangGraph（LangChain 系，图编排）、CrewAI（角色制多 Agent）、OpenAI Agents SDK（handoff 抽象）、Google ADK 2.0（Python/Go/TS 三语、图工作流）、Microsoft Agent Framework、LlamaIndex Workflows、Claude Agent SDK、Mastra 等；AutoGen 已于 2026 年进入维护模式。

## 为什么重要

框架决定了 Agent 逻辑的表达方式和可迁移性——平台会锁定，框架层是保持中立的地方。版图变化（谁领先、谁维护模式）直接影响技术选型的长期安全性。

## 核心概念

- **当前格局（2026 年中）**：LangGraph 企业采用领先（月下载 3450 万，2026 年初 GitHub star 反超 CrewAI），图架构天然契合审计与回滚等生产需求；Dify 以 144k star 领跑低代码线。
- **AutoGen 维护模式**：在产的两条路——维持现状或迁移，架构最接近的迁移目标是 LangGraph。
- **选型跟栈走**：M365/Azure → Copilot Studio + Semantic Kernel；AWS → AgentCore + LangGraph；GCP → ADK；纯代码自建 → LangGraph 或 Claude Agent SDK。
- **抽象风格差异**：图（LangGraph/ADK）、角色（CrewAI）、handoff（OpenAI Agents SDK）——决定了心智模型和调试方式。
- **能动性 vs 确定性光谱**（LangChain 官方定位）：Deep Agents（开箱即用最佳实践的"有主见" harness）→ LangChain（"LLM 在循环里调用工具"的极简框架 + middleware 定制）→ LangGraph（图拓扑直接编码领域知识，最大确定性）——三者同栈可组合，按任务对"灵活 vs 可靠"的要求选择刻度。

## 相关技术

- [agent-workflow](/topics/agent-workflow)（框架之上的工作流设计范式）
- [deep-agents](/topics/deep-agents)（LangChain 在长时程方向的延伸）
- [cloud-agent-platforms](/topics/cloud-agent-platforms)（框架与平台的搭配关系）
- [mcp](/topics/mcp)（各框架的工具接入标准）

## 最佳实践

- 新项目默认候选：LangGraph（生态与生产成熟度）；快速原型多 Agent 角色戏：CrewAI；深绑某家云则用该家 SDK。
- 关注框架的"生产四件套"：状态持久化、可观测性（如 LangSmith）、人工介入节点、错误恢复——demo 都一样，差距在这。

## 推荐学习资料

- [The best AI agent frameworks in 2026（LangChain）](https://www.langchain.com/resources/ai-agent-frameworks)
- [开源 Agent 框架横评（Firecrawl）](https://www.firecrawl.dev/blog/best-open-source-agent-frameworks)

## Timeline

### [2026-12-17](/today/2026-12-17)

Hugging Face 发布 SmolSwarm：开放训练方案，通过自蒸馏教会 LLM Agent 通过共享留言板协作——只保留团队任务成功、且 Agent 之间确实发生交流的轨迹（在 Qwen3.5-9B 自己产出的"团队"轨迹上微调，而非单体轨迹），损失函数只计算每个 Agent 自己产出的 token。关键发现：只用单体解答数据训练，个体准确率提升但团队表现反而下降；用协作轨迹训练则两者同时提升。4 个 SmolSwarm Agent 在 AoPS Bench 上用约 75,600 输出 token 拿到 76.0% 的得分，16 个基座模型 Agent 需要约 36 万 token 才拿到 74.6%。已开源模型（SmolSwarm-9B）、数据集、代码及终端工具 "Pi Swarm"。"只用单体数据训练反而损害团队表现"是对任何想靠多 Agent 协作提效的团队的具体反直觉警示——协作能力需要专门用协作轨迹训练，而非堆模型数量就能涌现（详见 [deep-agents](/topics/deep-agents)）。

### [2026-08-29](/today/2026-08-29)

three.ws 开源（Apache 2.0）：把 3D 具身生成、多模型路由运行时（Claude/GPT-5.x/Grok/开源模型）、基于 Solana 与 x402 支付协议的链上经济身份、72 个 MCP server 等多端分发整合进单一 Agent 实例——"具身+推理+支付+分发"四件套的综合框架，其中链上身份让 Agent 可自主收发 USDC 微支付而无需人工托管私钥（已完成 110,416 笔结算），补上 Agent 经济活动这条此前较少涉及的线（详见 [mcp](/topics/mcp)）。

### [2026-08-06](/today/2026-08-06)

LangChain 发文厘清 Deep Agents / LangChain / LangGraph 三者定位：复杂长任务要开箱即用上下文管理选 Deep Agents；需精确控制每步喂给模型什么选 LangChain；流程非标准循环、需混合确定性与自主步骤选 LangGraph（详见 [deep-agents](/topics/deep-agents)）。

### 2026-07-28

建档。当前格局：LangGraph 双料领先（企业采用 + star），AutoGen 进入维护模式，Google ADK 发布 2.0（三语言、图工作流），OpenAI Agents SDK 与 Microsoft Agent Framework 稳定迭代。

### [2026-07-27](/today/2026-07-27)

LangChain 发文《How we built LangChain's agent-first data stack》——为 Agent 驱动的数据消费重新设计数据基础设施的自用实践。
