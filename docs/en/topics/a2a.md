# A2A

## Overview

A2A (Agent-to-Agent Protocol): a Google-led open protocol for agent-to-agent collaboration — standardizing message formats, task coordination, and capability discovery so independently developed agents can delegate tasks to each other. Already supported by 50+ vendors (Salesforce, MongoDB, ServiceNow, and others), with an extension for agent-to-agent payments called **AP2** (Agent Payments Protocol).

## Why It Matters

A single agent can't carry complex business processes; multi-agent collaboration needs a horizontal standard — A2A is the leader in this layer. The "two-layer protocol stack" it forms with MCP (MCP connects vertically to tools, A2A connects horizontally to agents) is becoming the default enterprise-deployment architecture; betting on a protocol is betting on the future of ecosystem interoperability.

## Core Concepts

- **Agent Card / capability discovery**: an agent declares what it can do in a standard format, which other agents use to discover and delegate to it.
- **Task lifecycle**: submission, progress, and delivery of a cross-agent task follow a unified status semantics, supporting long-running tasks.
- **Complementary to MCP, not competing**: a single agent uses MCP to call tools; multiple agents use A2A to coordinate with each other — production systems typically run both at once.
- **The AP2 payment extension**: a protocol layer for secure transactions between agents, an early scaffold for an agent economy.

## Related Technologies

- [mcp](/en/topics/mcp) (the vertical layer of the protocol stack)
- [cloud-agent-platforms](/en/topics/cloud-agent-platforms) (Google's platform natively supports A2A)
- [enterprise-ai-agents](/en/topics/enterprise-ai-agents) (the enterprise scenario of cross-organization agent collaboration)

## Best Practices

- For multiple agents within one organization, start with the orchestration built into your framework (same process/same platform); A2A earns its keep once you cross organizational or vendor boundaries — don't reach for a protocol just for its own sake.

## Recommended Resources

- [MCP vs A2A comparison guide](https://pickaxe.co/post/mcp-vs-a2a-protocol)
- [Agent Interoperability Protocols 2026: MCP, A2A, ACP, and the path to convergence (Zylos Research)](https://zylos.ai/research/2026-03-26-agent-interoperability-protocols-mcp-a2a-acp-convergence/)

## Timeline

### [2026-10-19](/en/today/2026-10-19)

Microsoft Foundry's GA batch formally adds A2A protocol support, shipping alongside Routines (scheduled agents) and Tool Search — following Google's own platform's native support, A2A further penetrates another major cloud vendor's default hosted-agent-platform capability set, a concrete instance of the "50+ vendors signing on" moving from announcement to real platform-layer adoption (see [cloud-agent-platforms](/en/topics/cloud-agent-platforms)).

### 2026-07-28

Topic created. Current state: 50+ vendors signed on, the AP2 payment extension shipped, and the two-layer stack with MCP has become architectural consensus; protocol convergence (A2A/ACP, etc.) remains an ongoing conversation in 2026.
