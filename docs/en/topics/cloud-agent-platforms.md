# Cloud Agent Platforms

## Overview

The four hyperscalers' managed agent platforms: AWS **Bedrock AgentCore**, Microsoft **Azure AI Foundry** (with the Agent365 control plane), Google **Gemini Enterprise Agent Platform** (reorganized from Vertex AI at Cloud Next in April 2026, including the low-code Agent Studio and a sub-second cold-start Agent Runtime), and Anthropic **Claude Managed Agents**; plus SaaS-native players like Salesforce Agent Fabric.

## Why It Matters

By 2026 the enterprise agent-platform market has entered a consolidation phase — the need to build your own runtime is shrinking, and picking a platform has become the first architectural decision, with deep cloud lock-in once you commit.

## Core Concepts

- **The first law of platform selection is to follow your existing cloud**: Azure shops → AI Foundry; AWS → Bedrock AgentCore; GCP → Gemini Enterprise Agent Platform. Cross-cloud neutrality needs are what push teams toward a direct Anthropic/OpenAI connection instead.
- **Each vendor's edge**: AgentCore has the broadest model surface (30+ models under one unified API, including Claude/Llama/Mistral); Foundry is deeply tied to the GPT family and M365/Copilot Studio; Google leads on ML-heavy workloads, native multimodality, and the A2A protocol (the Gemini API's Managed Agents have filled out production-grade hooks/budget guardrails/scheduled triggers); Managed Agents leads on the Claude ecosystem and API-level engineering (effort, webhooks, event streams, hard session-budget caps, advisor models, data-residency controls, loading skills from GitHub).
- **Hosted Deep Agents is a new category**: following Claude and Gemini, LangSmith's Managed Deep Agents (public beta, 2026-08) wraps an open-source framework into a hosted runtime — durable execution, sandboxing, memory, and observability, all bundled and delivered. "Open framework + hosted runtime" is becoming a shared playbook across vendors.
- **7 infrastructure problems hosting has to solve**: runtime reliability, user-facing event streaming, safe execution of untrusted agent-generated code, context management, performance evaluation, memory systems, and authorization — LangChain organized this "why go managed" argument, previously scattered across product pages, into a single checklist teams can use directly when weighing build-vs-buy.
- **Three deployment options**: fully managed cloud service / BYOC (Bring Your Own Cloud — running in a cluster inside the customer's own cloud account, data never leaves the private environment) / fully self-hosted — BYOC is the middle ground between hosting convenience and data sovereignty, and LangSmith has already taken this mode to GA on AWS.
- **Control planes**: "MDM for agents" layers like Agent365 are a new 2026 category — enterprises need to centrally manage identity, permissions, and auditing across hundreds or thousands of agents.
- **The real-world mainstream is still "human review before execution"**: most enterprises remain at the assisted-workflow stage; fully autonomous production pipelines are still the minority.

## Related Technologies

- [enterprise-ai-agents](/en/topics/enterprise-ai-agents) (delivery models and enterprise-adoption angle)
- [agent-frameworks](/en/topics/agent-frameworks) (the framework layer, often paired with a platform: AWS+LangGraph, GCP+ADK)
- [claude-models](/en/topics/claude-models) (the model foundation behind Managed Agents)
- [a2a](/en/topics/a2a) (the agent-collaboration protocol Google's platform supports natively)

## Best Practices

- Choose a platform by "where your data lives, where your identity system lives," not by model benchmarks.
- Keep agent definitions and orchestration logic at the framework layer (portable) and treat the platform purely as a runtime, to minimize lock-in.

## Recommended Resources

- [A decision guide comparing the three major cloud agent platforms (AgentMarketCap)](https://agentmarketcap.ai/blog/2026/04/07/azure-ai-foundry-enterprise-agent-platform-2026)
- [AWS Bedrock vs Microsoft Foundry vs Vertex AI 2026](https://www.epcgroup.net/blog/aws-bedrock-vs-microsoft-foundry-vs-vertex-ai-2026)

## Timeline

### [2026-12-21](/en/today/2026-12-21)

OpenAI's GPT-Ada becomes available through Microsoft Foundry private preview (application/eligibility review required), with GPT-6.3 Astra reaching formal GA on Foundry for production agents the same day — continuing OpenAI's cadence of landing on Foundry within a short window after release (full model detail in [openai-models](/en/topics/openai-models)).

### [2026-12-09](/en/today/2026-12-09)

LangChain officially launches **LangSmith Managed Agents**: bundling the Deep Agents harness with the LangSmith Agent Server (built-in memory, scheduling, auth) into a complete hosted product for persistent, goal-pursuing agents — goal pursuit, always-on operations (idle scale-down/crash recovery/mid-run human steering), self-learning (scoped memory + "dreaming" review), multi-channel adapters, and governance (model/tool gateways, egress allowlists, kill switches, audit logs), deployable to LangSmith Cloud / BYOC / self-hosted. It's the latest vendor — after Claude Managed Agents and the Gemini Enterprise Agent Platform — to establish "hosted runtime for persistent agents" as its own independent strategic product line (see [deep-agents](/en/topics/deep-agents) for the full architecture arc).

### [2026-12-01](/en/today/2026-12-01)

Anthropic's Managed Agents reaches Amazon Bedrock (beta), previously available mainly through a direct Claude API connection — continuing the cadence of Claude models and hosted capabilities rolling out across multiple clouds in sync; enterprises already on Bedrock can now use the full Managed Agents feature set without switching to a direct channel.

### [2026-11-19](/en/today/2026-11-19)

LangChain ships the **LangSmith Tool Gateway** in public beta: it centralizes the credentials, identity, and access permissions behind every agent tool call behind a single gateway URL (register any MCP server by URL or use built-in connectors, bundle large numbers of tools into "tool kits," two identity modes, deny/approval policies, and per-call tracing). It's compatible with any MCP client, complements the existing LLM Gateway, and forms part of the governance foundation for LangSmith Managed Agents (see [mcp](/en/topics/mcp) for the protocol/tooling details).

### [2026-10-22](/en/today/2026-10-22)

Anthropic launches a self-hosted, Anthropic-managed "Claude Models on Google Cloud," billed through the GCP Marketplace — distinct from the prior Vertex AI integration path, another channel in the multi-cloud distribution strategy (see [claude-models](/en/topics/claude-models)).

### [2026-10-19](/en/today/2026-10-19)

Microsoft Foundry ships three capabilities to GA in a batch: **Routines** (scheduled agents triggered by timers/GitHub/Teams events), **Tool Search**, and **A2A protocol support**; the full GPT-6 Astra/GPT-6.1 Sol/GPT-6 Luna lineup joins the platform with a unified 1.05M-token context window; voice agents enter public beta. Routines plus A2A support is Foundry's key move to close gaps in the four-way hyperscaler agent-platform race (see [a2a](/en/topics/a2a)).

### [2026-10-16](/en/today/2026-10-16)

OpenAI's Agents API sandbox gains an Artifact SDK (for generating interactive artifacts) and built-in spreadsheet/presentation/document skills, plus an "Ultrafast" execution mode — in step with concurrent capability expansions at LangChain's Deep Agents and Anthropic's Managed Agents; all three vendors are converging on "faster, and better at using ready-made tools" (see [deep-agents](/en/topics/deep-agents)).

### [2026-10-13](/en/today/2026-10-13)

LangSmith ships AI Search in public beta (LangSmith Cloud, free in the US/EU/APAC GCP regions): it searches agent execution traces by describing the *behavior* you're looking for in natural language rather than keywords, using a dedicated fast-judging model to read traces and return matching sessions (e.g., "did the user seem dissatisfied," "was any PII leaked," "did the agent claim to finish the task when it didn't"), with trajectories normalizing and compressing trace context to speed up queries — an observability capability upgrading from "event keyword search" to "semantic behavior search" (see [agent-evaluation](/en/topics/agent-evaluation)).

### [2026-10-06](/en/today/2026-10-06)

Gemini Enterprise adds Antigravity management controls: admins can now centrally govern the availability of Boost (a layered multi-agent architecture for complex algorithmic/deep-debugging tasks, already GA) and Teamwork (coordinating autonomous sub-agents on large, long-horizon projects, in preview) — Google's version of "giving enterprise agent features a governance switch."

### [2026-09-24](/en/today/2026-09-24)

Microsoft Foundry adds voice agents in public beta (sub-second latency, 80+ languages/140+ regions, deployable to Web/Teams/Teams Phone/Twilio, supporting both prompt-based and hosted forms), expands model choice (adding GPT-6-series SKUs and Claude Opus 5.5), and adds continuous optimization (tuning an agent for quality/latency/cost from production traces) — voice agents close Foundry's last gap versus Google Gemini Live (see [voice-agents](/en/topics/voice-agents)). Same day, LangChain ships five LangSmith updates: Engine v2 (adding red-teaming and automated testing to the Engine that auto-diagnoses agent failures), **Managed Deep Agents v0.8** (adding identity auth, memory management, and messaging channels — another hosted-runtime expansion right after Connections on 09-09), Trajectories (a full, readable view of an agent session), LangSmith Fine-Tuning (built-in platform fine-tuning), and LangSmith Custom Apps (building custom UIs around agent data) — LangSmith is converging from a toolset into an integrated agent-production platform (see [deep-agents](/en/topics/deep-agents)).

### [2026-09-22](/en/today/2026-09-22)

The full GPT-6 Astra/Sol/Luna lineup and the just-released Claude Opus 5.5 join Microsoft Foundry the same day for production agent use cases, brought under a unified model evaluation/deployment/governance control plane — the gap between a new model's release and its appearance on the platform keeps shrinking, letting the two model lines be compared side-by-side for selection (see [openai-models](/en/topics/openai-models) ・ [claude-models](/en/topics/claude-models)).

### [2026-09-05](/en/today/2026-09-05)

Microsoft Foundry brings GPT-6 Astra online (released 09-03): rolled out in stages through a Limited Access Program, currently purchasable only in the Global and US data regions — **no EU data region** — priced at $10–$75 per million tokens in the Global standard tier (tiered by context length, with a premium in the US region); available as Standard (pay-as-you-go) or Provisioned Throughput (dedicated throughput); integrated with Microsoft Entra identity management, encryption, dedicated networking, and full operational logging. It continues the "multi-vendor model marketplace" strategy from the 08-31 xAI Grok 4.6 integration, but this time comes with explicit regional restrictions and staged access for the first time — the model's Critical cybersecurity risk rating is directly feeding into the cloud vendor's access policy (see [openai-models](/en/topics/openai-models)).

### [2026-08-31](/en/today/2026-08-31)

Microsoft Foundry (formerly Azure AI Foundry) adds xAI Grok 4.6 in public preview: a 1.5T-scale model family focused on long-horizon reasoning and complex workflows, spanning code engineering, office productivity, scientific research, and reasoning optimization, brought under Foundry's unified model evaluation/deployment/governance control plane. It continues the "multi-vendor model marketplace" strategy (having already added GPT/Cohere/Llama/Mistral), further confirming "pick the platform before the model" — enterprises already tied to the Azure ecosystem can evaluate more frontier models without switching vendor contracts. Same day, Foundry Agent Service ships an Azure Cosmos DB long-term-memory reference implementation (see [agent-memory](/en/topics/agent-memory)).

### [2026-08-19](/en/today/2026-08-19)

Claude Managed Agents adds domain allowlists/blocklists for network tools: an agent's `web_search`/`web_fetch` tools can be configured with `allowed_domains` or `blocked_domains`, and `web_fetch` additionally supports `max_content_tokens` — another refinement of the least-privilege principle applied to a hosted agent's network access. Same batch, the Agent Skills API reaches formal GA (see [agent-skills](/en/topics/agent-skills)), and the Claude API's browser/computer tools plus self-hosted sandbox memory-store mounting also ship (see [agent-sandboxes](/en/topics/agent-sandboxes) ・ [agent-memory](/en/topics/agent-memory)).

### [2026-08-12](/en/today/2026-08-12)

LangChain publishes "Why managed agents are the next big thing in agent building": it systematically lists the 7 classes of infrastructure problems that must be solved to put an agent into production (runtime reliability, event streaming, safely executing untrusted code, context management, performance evaluation, memory systems, authorization), arguing that a hosted service bundles this infrastructure so developers can focus on business logic. Same day, LangSmith's BYOC deployment mode reaches formal GA on AWS — enterprises can run LangSmith inside a cluster in their own AWS account, keeping data inside the private environment, a third deployment option between hosting convenience and data sovereignty (see [deep-agents](/en/topics/deep-agents)).

### [2026-08-07](/en/today/2026-08-07)

Claude Managed Agents ships four things at once: hard session-budget caps (auto-pause on `budget_reached`), an Advisor model (consulting a stronger model mid-session for strategic advice), `inference_geo` inference-location controls (data-residency compliance), and auto-discovering and loading skills from a mounted GitHub repo. Same day, LangSmith ships Managed Deep Agents in public beta, the third vendor to launch hosted Deep Agent runtimes as a product line (see [deep-agents](/en/topics/deep-agents)).

### [2026-08-01](/en/today/2026-08-01)

Claude Managed Agents: Dreams (research preview) now supports Opus 5 — a new model reaching the hosted product line a week after release.

### [2026-07-28](/en/today/2026-07-28)

Google expands Gemini API Managed Agents: the default model upgrades to Gemini 3.6 Flash; pre/post execution hooks inside the sandbox (intercepting/linting/auditing tool calls); `max_total_tokens` budget guardrails, cron scheduling, the Environments API, and a free tier — production-grade capabilities now on par with Claude Managed Agents.

Topic created the same day. Current landscape: all four hyperscaler platforms are production-ready, and the market has entered a consolidation phase — Google reorganized Vertex AI into the Gemini Enterprise Agent Platform (April 2026), Microsoft launched the Agent365 control plane, AWS AgentCore is in large-scale production, and Salesforce relaunched Agent Fabric.
