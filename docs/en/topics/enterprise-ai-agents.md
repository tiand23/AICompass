# Enterprise AI Agents

## Overview

Bringing AI agents into the enterprise: hosted platforms and runtimes, delivery models (self-built / platform / embedded delivery), and the engineering practices around permissions, evaluation and operations. Covers platform offerings such as OpenAI Presence and Claude Managed Agents.

## Why It Matters

This is the main battleground for generative AI in the enterprise. As model capabilities converge, competition shifts to delivery and operations: who can get agents reliably connected to enterprise systems, acting within policy, and escalating to humans on failure. For developers, platform vendors' moves define the boundary between building and buying.

## Core Concepts

- **Delivery model spectrum**: pure API self-build → hosted runtime (Managed Agents) → platform + embedded engineers (Presence's FDE model).
- **Policy & permissions**: company-defined policies, permissions and evaluation standards constrain agent behavior; human escalation is table stakes.
- **Operational maturity signals**: lifecycle webhooks, session seeding, streaming observation — concrete API capabilities for judging platform maturity; hard session-budget caps and data-residency control are the latest additions to this signal set.
- **The "own your intelligence" debate**: outsource intelligence to a platform or keep it in-house — the core divide in enterprise AI architecture.
- **The migration of an "HR management" mental model**: once agent count grows, teams start managing agents the way they manage employees — ticket assignment, org structure (roles/reporting lines), budget enforcement, governance approval workflows, audit logs (the Paperclip case). A productized attempt to fold Managed Agents' budget/permission capabilities and agent workflow orchestration into a single unified management plane.
- **Three speeds of cost governance**: runtime optimization (route each request to a right-sized model in real time), workflow optimization (test and improve agent efficiency over days/weeks), continuous governance (spending caps that don't get relaxed on demand) — three different paces that need to run in parallel, not as an either-or choice; a way to organize previously scattered cost-reduction tactics (routing, caching, evaluation-driven iteration, hard spending caps) into one framework (proposed by Azure). A companion self-check: can you see cost by model/agent/workflow? Are requests over-provisioned to unnecessarily capable models? Is there a mechanism for agent efficiency to keep improving? Can you enforce spending limits during usage spikes?
- **Localized execution as a compliance middle ground**: Claude Code's self-hosted runners keep source checkouts and build artifacts inside a customer's network while prompts/conversation content still go to the cloud for inference — a more finely-grained third option between "fully managed" and "fully self-built," mapping directly onto a common enterprise compliance line: "source code can't leave the intranet, content sent to a vendor for inference is acceptable" (see [coding-agents](/en/topics/coding-agents)).

## Related Technologies

- [claude-models](/en/topics/claude-models) (the model line behind Managed Agents)
- [agentic-safety](/en/topics/agentic-safety) (permissions and isolation are prerequisites for enterprise adoption)
- [deep-agents](/en/topics/deep-agents) (evaluating long-horizon agents)

## Best Practices

- Position yourself on the delivery spectrum: with platform engineering capacity, choose a hosted runtime; short on people, evaluate embedded delivery's cost-effectiveness.
- Whichever model you choose, keep permission tiering and human escalation under your own control — never fully delegate them to the platform.

## Recommended Resources

- [Introducing OpenAI Presence](https://openai.com/index/introducing-openai-presence/)
- [Claude Managed Agents docs](https://platform.claude.com/docs/en/release-notes/overview)

## Timeline

### [2026-12-22](/en/today/2026-12-22)

LangChain publishes a tutorial, "How to Build a Company Coding Agent": per-conversation sandbox isolation paired with an auth proxy that keeps secrets out of the sandbox; GitHub MCP distinguishing agent-identity PRs from user-identity PRs; an `interrupt_on` human-approval gate before destructive actions; dual-layer memory (shared repo facts vs. per-user preferences) — a complete, hands-on blueprint for deploying an enterprise coding agent. The post reveals that 50% of LangChain's own Managed Agents runs are schedule-triggered. See [coding-agents](/en/topics/coding-agents) for the coding-agent technical details.

### [2026-12-15](/en/today/2026-12-15)

Microsoft Foundry introduces CI/CD for prompt agents: agent definitions (model, instructions, tools) live in Git, with GitHub Actions deploying a candidate version, running tests, and promoting to production via OIDC auth to Azure; production traffic stays pinned to a verified version until a candidate passes — moving the standard software-engineering release pipeline wholesale onto agent management. See [agent-workflow](/en/topics/agent-workflow) for the workflow-orchestration angle.

### [2026-12-09](/en/today/2026-12-09)

Google: the Gemini agent and "minis" arrive in Workspace — the standalone agentic "Gemini agent" extends from Enterprise to self-serve Business Standard/Plus/Starter plans, with a new unified IT/security admin console; "minis" let users create custom AI-coworker agents from a natural-language prompt, up to 8 per organization, each with its own Workspace account. Most notably, the Gemini agent can now call Anthropic Claude and OpenAI models in addition to Gemini 4 — the first time any core enterprise office-agent product from one model vendor has built in a call-out option to another vendor's models, breaking the default assumption that "enterprise agent platform = your own models first." "Routines" let these agents run on a schedule or event trigger, with human approval gates on sensitive actions — continuing the "efficiency first, human gate on risky actions" governance thread.

### [2026-12-08](/en/today/2026-12-08)

LangChain publishes the Cogent Security case study: the second "complete three-tier enterprise agent platform" case this knowledge base has recorded, after 10-13's Orange Business — this time in the cybersecurity vertical. A "General Agent" (conversational investigation/reporting/ticketing) plus automations plus an always-on "Context Engine" agent swarm, with nearly all inference routed through LangSmith for cost attribution by agent/customer; at a scale of 50,000+ traces, 1.1M model calls, and 1.35M tool calls per week, an automated production grader independently caught 3 production issues within its first week. See the newly-created [ai-cybersecurity](/en/topics/ai-cybersecurity) for the security-capability angle itself.

### [2026-11-17](/en/today/2026-11-17)

Microsoft Ignite 2026 ships a batch of enterprise-agent governance and knowledge infrastructure: **Agent 365 Business Analytics** (new — an "AI-usage ERP" layer on top of the already-GA Agent 365 identity/governance control plane, with Cost Management entering preview); **Entra Agent Identity** reaches GA — formal enterprise-grade identity/security objects for agents; **Copilot Workspaces** (shared project spaces where employees and agents collaborate); **Microsoft IQ** reaches GA — an umbrella knowledge layer unifying Work IQ, Fabric IQ, Foundry IQ, and Web IQ, with 350+ connectors, giving agents org-wide shared context; **Foundry IQ** gains knowledge-graph support (preview) and a new in-house retrieval model, "Microsoft Retriever 1" (preview), with permission-aware SharePoint retrieval reaching GA. Microsoft IQ is the first time a cloud vendor has turned "a unified enterprise-wide knowledge connector" into a cross-product foundation, following OpenAI/Anthropic/Google each shipping their own knowledge-retrieval capabilities; Entra Agent Identity's GA marks "treating an agent as an entity needing a formal identity" moving from concept to enterprise-grade productization (see the newly-created [ai-cybersecurity](/en/topics/ai-cybersecurity) for the Perception security-agent-swarm angle).

### [2026-10-13](/en/today/2026-10-13)

LangChain publishes the Orange Business case study: a three-tier enterprise agent platform, "Live Intelligence," built on LangChain/LangSmith — Studio (agent development with LangSmith Fleet and MCP support), Portal (an end-user interface for business teams), Console (administration and governance); the governance layer includes an Agent Registry (version/lifecycle management) and an MCP Registry (a centralized catalog of trusted tools and enterprise connectors); evaluation runs in three layers (RAG quality, agent-behavior validation including tool-selection accuracy and prompt-injection resistance, production monitoring). Deployed across 120,000 Orange employees and 150+ customers across France and Europe; Orange says building comparable infrastructure internally would have taken 12-18 months. A rare case in the "agents-in-production case library" disclosing a complete three-tier platform architecture rather than a single point application.

### [2026-10-02](/en/today/2026-10-02)

Anthropic launches Claude Frontier Academy: a $100M commitment to train 10,000 "Frontier Deployed Engineers" (FDEs) by end of 2027, with first cohorts from Accenture, Bain, Deloitte, McKinsey, Morgan Stanley, and Novo Nordisk, using a simulated-deployment-plus-graded-assessment and medical-residency-style practicum over 12 weeks — the first time a vendor has directly funded a large-scale talent pipeline for the platform-plus-embedded-engineer (FDE) point on the "delivery model spectrum," treating constrained delivery-engineer supply as a bottleneck to solve directly rather than waiting on consulting firms to train people on their own.

### [2026-10-01](/en/today/2026-10-01)

Barclays publishes an expanded-Claude-use case study: targeting 50% developer adoption of Claude Code by end of 2026 (rising further in 2027); its Colleague Knowledge Assistant (RAG-based, launched 2025) has processed over 1 million searches across 16,000+ users; the Global Markets team uses Claude to classify/enrich/route roughly 120,000 daily emails. All sits within a roughly £2 billion multi-year efficiency program — a rare banking example in the "agents-in-production case library" disclosing quantified metrics across three use cases at once, tied to a company-wide financial target.

### [2026-09-29](/en/today/2026-09-29)

OpenAI DevDay 2026 launches the always-on agent **Dots** (running 24/7, with its own computer and browser, connecting to 4,000+ apps, included in the Pro subscription) and **ChatGPT Space** (bringing Pages documents, files, project context, teammates, and AI agents into one shared workspace) — making "always-on autonomous agent" and "human-agent collaborative document space" default subscription features rather than standalone products, a concrete example of productizing enterprise-grade always-on agents (see [openai-models](/en/topics/openai-models)).

### [2026-09-23](/en/today/2026-09-23)

Microsoft proposes an "agent-first platform" architecture: arguing that agents acting continuously and autonomously (rather than responding to requests) need infrastructure assumptions different from traditional apps, with governance (Microsoft Foundry) separated from the execution environment (Azure Container Apps Sandboxes — hardware-isolated microVMs created in seconds and destroyed when the task ends). Three quantified cases: KPMG runs 30,000+ sandboxes concurrently; Cognite Atlas AI turns days-long investigations into traceable, minutes-long answers; South Australia's education system eliminated roughly 50,000 lines of custom state-management code. This extends "give the agent its own computer, not a pile of tools" (the 08-11 monday.com case) into an explicit architecture principle — separating the governance plane from the execution plane — for the first time (see [agent-sandboxes](/en/topics/agent-sandboxes)).

### [2026-09-17](/en/today/2026-09-17)

LangChain launches Deep Life Sci (an open-source clinical/lab research agent drawing on 600K+ clinical trials and 29M+ PubMed abstracts) and publishes the Included Health federated healthcare-navigation agent case study, on top of the 09-14 scaling lessons from Madrigal Pharmaceuticals/Abridge/Vizient — healthcare/life sciences is taking the baton as Deep Agents' next major vertical, after customer service and internal enterprise tooling (see [deep-agents](/en/topics/deep-agents)).

### [2026-09-10](/en/today/2026-09-10)

Azure publishes the finale of its "Economics of Agent Optimization" series: distilling cost governance into Visibility (multi-layer tracking via Foundry cost management/API Gateway/agent traces), Containment (project-level rate limits and quotas, cross-provider unified policy, financial budgets as a backstop), and Value Measurement (a new ROI feature tying business outcomes directly to operating cost), with the core argument being to treat agents as "managed investment systems." This closes out the Azure cost-governance series this knowledge base has tracked since the "three-speed governance model" on 08-12.

### [2026-09-03](/en/today/2026-09-03)

LangChain publishes "Agents That Pay," co-authored with Nevermined: gives LangChain agents autonomous payment capability built on the x402 protocol (created by Coinbase, now stewarded by the Linux Foundation) — detecting an HTTP 402 payment-required response, validating the amount against a session budget, signing the payment, and retrying the original request, with LangSmith audit integration. LangChain had already published a similar payment-middleware piece on 08-17 built on Amazon Bedrock AgentCore. A concrete instance of the "agent economy" extending from the coordination layer into real financial settlement; publishing two different payment approaches within the same framework in short succession suggests this is becoming a routine capability rather than a one-off experiment.

### [2026-09-02](/en/today/2026-09-02)

Azure publishes a new entry in its "Economics of Agent Optimization" series with quantified context-engineering results: Foundry IQ's knowledge base (semantic reranking plus targeted passage retrieval) improves evidence recall by 54% and cuts retrieval token cost by 34%; Toolboxes fetch tool definitions on demand rather than stuffing every tool into the prompt, cutting input token consumption by roughly 97% for large tool libraries; paired with tiered memory to reduce the cost of replaying conversation history. A further concretization of the "runtime optimization" layer from the 08-12 "three-speed governance model," and the first time this series has published gains this large (see [agent-memory](/en/topics/agent-memory)).

### [2026-08-26](/en/today/2026-08-26)

ChatGPT Work adds browser login for password-protected sites to complete end-to-end tasks (the user enters credentials themselves, ChatGPT never touches or stores them), plus webhook-triggered scheduled tasks (firing on Gmail/Slack/GitHub PR events); scheduled tasks also open up to Free users (see [agentic-safety](/en/topics/agentic-safety)). Same day, Azure publishes the second entry in its "economics of agent optimization" series, breaking the "runtime optimization" pace from its 08-12 "three-speed governance model" into four concrete levers: model routing and deployment-type selection, prompt caching, automated prompt/agent tuning, and observability plus evaluation — moving from strategic framework to tactical execution guide.

### [2026-08-24](/en/today/2026-08-24) (backfilled)

The Toyota North America case (published by LangChain): three production applications built on Deep Agents/LangSmith (ToyotaGPT, GearPal, R&D GPT), cutting agent deployment from "6 months, 6 people" to "4 days, 1 person," and equipment diagnosis from 5-6 hours to 2-3 minutes; each production line targets a minimum six-figure annual saving. "Treat AI spend as a capital investment rather than an experimental one" — the first entry in the "agents-in-production case library" to explicitly quantify financial return (see [deep-agents](/en/topics/deep-agents)).

### [2026-08-25](/en/today/2026-08-25)

LangSmith Engine (an in-platform Deep Agent that automatically scans production traces to diagnose agent failures) gets a performance upgrade: its internal IssueBench score more than doubles, the public Terminal-Bench score rises 25%, and it has scanned 60M+ traces to identify 20,000+ issues, each with an evidence chain and a ready-to-deploy fix PR; new features include self-hosted deployment and Slack/Linear integrations. A concrete productization of "agent production ops" evolving from manual triage toward "a dedicated Deep Agent that auto-diagnoses and auto-fixes" (see [agent-evaluation](/en/topics/agent-evaluation)).

### [2026-08-20](/en/today/2026-08-20)

LangSmith launches Preview Builds public beta: opening a PR automatically creates an isolated agent preview deployment linked to production, rebuilding and staying in sync as new commits land, with non-engineering roles able to test it directly — systematically bringing the mature web-dev practice of "CI/CD preview environments" into agent deployment (see [cloud-agent-platforms](/en/topics/cloud-agent-platforms)).

### [2026-08-12](/en/today/2026-08-12)

Azure proposes a "three-speed" model for agent cost governance: runtime routing, workflow iteration and continuous governance running at three paces in parallel, paired with Microsoft Foundry's model router / prompt caching / agent optimizer / AI Gateway rate limits; the core argument is shifting from "buying intelligence" once to "managing it" continuously (see [model-efficiency](/en/topics/model-efficiency)).

### [2026-08-10](/en/today/2026-08-10)

Paperclip arrives (76.2k stars total): "managing an agent team" as a standalone product — ticket tracking, org structure, budget enforcement by agent/project/company, governance approval, multi-company data isolation, audit logs; explicitly not a chatbot/framework/workflow builder, purely "enterprise management software for an agent team." Integrates previously scattered fragments — cross-session state, budgets, approval — into a unified "agent HR management" mental model (see [agent-workspaces](/en/topics/agent-workspaces)).

### [2026-08-07](/en/today/2026-08-07)

Claude Managed Agents ships four ops features at once: hard session-budget caps, Advisor models (consult a stronger model mid-turn for strategic guidance), `inference_geo` data-residency control, and GitHub-repo-loaded skills. Same day, LangSmith launches Managed Deep Agents public beta — hosted-runtime competition intensifies further (see [cloud-agent-platforms](/en/topics/cloud-agent-platforms)).

### [2026-08-06](/en/today/2026-08-06) (backfilled)

Claude Code ships self-hosted environments in public beta: Team/Enterprise organizations can move session execution inside their own network, next to internal services and security controls, while inference requests still go to Anthropic — a concrete productization of the enterprise compliance line "source code stays on the intranet, content can go out for inference" (see [coding-agents](/en/topics/coding-agents)).

### [2026-08-05](/en/today/2026-08-05)

Claude Enterprise ships Inference Hooks (beta): governed prompts get a real-time allow/deny verdict from an organization's own security server before inference, across claude.ai/Cowork/Claude Code. Enterprise agent governance opens up inference itself as a step a policy gateway can plug into, rather than only auditable after the fact (see [agentic-safety](/en/topics/agentic-safety)).

### [2026-08-04](/en/today/2026-08-04)

LangChain publishes CX-agent production lessons from Lyft, Vodafone and LATAM Airlines — following Stripe Kai, the "agents-in-production case library" is taking shape systematically; customer experience is confirmed as the deepest-penetrated enterprise scenario.

### [2026-08-03](/en/today/2026-08-03)

The Stripe Kai case study (published by LangChain): a complete production reference for company-wide agents — open-source harness + company harness + configuration layering, federated skills produced autonomously by business teams covering 500+ internal tools, 83% weekly employee adoption. "Platform provides the base, business provides the capabilities" validated at scale.

### [2026-07-30](/en/today/2026-07-30)

LangSmith shipped LLM Gateway: runtime controls for production agents (model routing, quotas, policy) — the gateway layer completing the enterprise agent ops puzzle, same trend as Agent365-style control planes.

### [2026-07-25](/en/today/2026-07-25)

Harrison Chase published "What does it mean to 'own your intelligence'?", putting the intelligence-ownership debate on the table.

### [2026-07-22](/en/today/2026-07-22)

OpenAI launched Presence: an enterprise voice/chat agent platform in limited GA, with FDE- and integrator-led delivery, reportedly already handling ~75% of OpenAI's own inbound support requests. Same day, Claude Managed Agents shipped a batch of operations-oriented API updates (effort configuration, lifecycle webhooks, session seeding, event deltas).
