# Agent Frameworks

## Overview

The agent framework landscape: LangGraph (LangChain family, graph orchestration), CrewAI (role-based multi-agent), OpenAI Agents SDK (the handoff abstraction), Google ADK 2.0 (Python/Go/TS first-class, graph workflows), Microsoft Agent Framework, LlamaIndex Workflows, Claude Agent SDK, Mastra — with AutoGen entering maintenance mode in 2026.

## Why It Matters

The framework determines how agent logic is expressed and how portable it is — platforms lock you in; the framework layer is where neutrality lives. Landscape shifts (who leads, who goes maintenance-mode) directly affect the long-term safety of your choice.

## Core Concepts

- **Mid-2026 standings**: LangGraph leads enterprise adoption (34.5M monthly downloads; passed CrewAI in GitHub stars in early 2026), its graph architecture mapping cleanly to production needs like audit trails and rollback; Dify leads the low-code line at 144k stars.
- **AutoGen maintenance mode**: two options if you run it in production — live with the feature set, or migrate; LangGraph is the closest architectural fit.
- **Pick by stack**: M365/Azure → Copilot Studio + Semantic Kernel; AWS → AgentCore + LangGraph; GCP → ADK; custom code → LangGraph or the Claude Agent SDK.
- **Abstraction styles differ**: graphs (LangGraph/ADK), roles (CrewAI), handoffs (OpenAI Agents SDK) — they define your mental model and debugging experience.
- **The agency vs determinism spectrum** (LangChain's official positioning): Deep Agents (an "opinionated" harness with best practices out of the box) → LangChain (the minimal "LLM in a loop calling tools" framework, customized via middleware) → LangGraph (domain knowledge encoded directly into graph topology, maximum determinism) — all three are composable on the same stack; pick the point on the spectrum by how much flexibility vs reliability the task needs.

## Related Technologies

- [agent-workflow](/en/topics/agent-workflow) (the workflow design paradigm above frameworks)
- [deep-agents](/en/topics/deep-agents) (LangChain's long-horizon direction)
- [cloud-agent-platforms](/en/topics/cloud-agent-platforms) (framework-platform pairings)
- [mcp](/en/topics/mcp) (the tool-integration standard all major frameworks support)

## Best Practices

- Default candidate for new projects: LangGraph (ecosystem and production maturity); fast role-based prototypes: CrewAI; deep on one cloud: that vendor's SDK.
- Judge frameworks on the "production four": state persistence, observability (e.g. LangSmith), human-in-the-loop nodes, error recovery — demos all look alike, the gap is here.

## Recommended Resources

- [The best AI agent frameworks in 2026 (LangChain)](https://www.langchain.com/resources/ai-agent-frameworks)
- [Best open-source agent frameworks (Firecrawl)](https://www.firecrawl.dev/blog/best-open-source-agent-frameworks)

## Timeline

### [2026-12-17](/en/today/2026-12-17)

Hugging Face releases SmolSwarm: an open training recipe that teaches LLM agents to collaborate over a shared message board via self-distillation — keeping only trajectories where the team succeeded AND agents actually communicated (fine-tuning on Qwen3.5-9B's own "team" trajectories rather than solo ones), with the loss computed only on each agent's own output tokens. Key finding: training on solo-solution data alone improves individual accuracy but hurts team performance; training on collaborative trajectories improves both. 4 SmolSwarm agents hit 76.0% on AoPS Bench using ~75,600 output tokens, versus 16 base-model agents needing ~360,000 tokens for 74.6%. Releases the model (SmolSwarm-9B), datasets, code, and a terminal tool called "Pi Swarm." "Training on solo data alone actually hurts team performance" is a concrete, counter-intuitive warning for any team hoping multi-agent collaboration will just emerge from stacking more models — collaborative ability needs to be trained specifically on collaborative trajectories (see [deep-agents](/en/topics/deep-agents)).

### [2026-08-29](/en/today/2026-08-29)

three.ws open-sources (Apache 2.0): unifies 3D embodiment generation, a multi-model agent runtime (Claude/GPT-5.x/Grok/open models), an on-chain economic identity on Solana with the x402 payment protocol, and multi-surface distribution across 72 MCP servers into a single agent instance — an "embodiment + reasoning + payment + distribution" combined framework, where the on-chain identity lets the agent autonomously send and receive USDC micropayments without human key custody (110,416 settlements completed), filling in a previously under-tracked thread on agent economic activity (see [mcp](/en/topics/mcp)).

### [2026-08-06](/en/today/2026-08-06)

LangChain publishes a post clarifying Deep Agents / LangChain / LangGraph positioning: pick Deep Agents for complex long-running tasks needing out-of-the-box context management; LangChain for fine-grained control over what reaches the model each step; LangGraph when the workflow isn't a standard loop and needs a mix of deterministic and agentic steps (see [deep-agents](/en/topics/deep-agents)).

### 2026-07-28

Topic created. Current standings: LangGraph leads both enterprise adoption and stars; AutoGen entered maintenance mode; Google ADK shipped 2.0 (three languages, graph workflows); OpenAI Agents SDK and Microsoft Agent Framework iterate steadily.

### [2026-07-27](/en/today/2026-07-27)

LangChain published "How we built LangChain's agent-first data stack" — a dogfooding account of redesigning data infrastructure for agent-driven consumption.
