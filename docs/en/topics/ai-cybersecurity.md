# AI Cybersecurity

## Overview

AI used for cybersecurity offense and defense itself — distinct from [agentic-safety](/en/topics/agentic-safety), which focuses on whether agent *behavior* is overstepping or out of control. This topic covers models/agents as the security capability itself: cybersecurity-specialized models (vulnerability research, patch generation), autonomous penetration-testing agents, and enterprise-grade products that use agent swarms to defend against cybersecurity threats.

## Why It Matters

In Q4 2026, OpenAI, Google, and Microsoft moved into the highly sensitive cybersecurity lane within weeks of each other — from the model layer (GPT-6 Cyber, Gemini 4 Carbon) and from the agent layer (Microsoft Perception) — while the open-source community (ARTEX) and an infrastructure vendor (Cloudflare's security-audit-skill) produced comparable capabilities in parallel. This marks "AI cybersecurity capability" shifting from a single vendor's experimental project into an independent lane that multiple leading vendors and the community are betting on simultaneously — and both offense and defense are being productized quickly. Enterprises now need to assess both "how far AI can help me defend" and "how far someone else's AI can be used to attack me."

## Core Concepts

- **Release cadence: "trusted testers first, broaden gradually"**: Gemini 4 Carbon first launched restricted to invited users in its "cyber defenders" program, only broadening to all paying developers about two weeks later (11-10); GPT-6 Cyber's access is restricted to approved customers of the "Daybreak Red" authorized-testing program — consistent with OpenAI's earlier Daybreak Blue/Red tiered-access pattern (already recorded in [agentic-safety](/en/topics/agentic-safety)), this is a standard cadence for releasing high-risk capability models, not a one-off.
- **The gap between "finding a vulnerability" and "writing a working exploit" is shrinking**: GPT-6 Cyber not only found 81 previously-unknown high-severity Firefox vulnerabilities, but in Linux kernel testing built working privilege-escalation exploits for 948 of 1,724 known vulnerabilities it reproduced — the most concrete number this knowledge base has recorded on whether AI can independently complete the full chain from vulnerability discovery to a usable exploit, and it directly pushed this model's risk rating under OpenAI's own Preparedness Framework from "High" to "Critical."
- **AI-vs-AI defensive postures are emerging**: Microsoft Perception uses red/blue/green agent "teams" to autonomously find, investigate, and fix security threats; in LangChain's disclosed Cogent Security case, an always-on "Context Engine" agent swarm handles defense while being supervised in real time by a separate, hourly-run production grader — the self-referential governance pattern of "using agents to manage agent security risk" is moving from concept to concrete product.
- **Open-source autonomous pentesting tools are going viral in parallel, not as one project's isolated popularity**: vxcontrol/pentagi (recorded 2026-10-14, see [agentic-safety](/en/topics/agentic-safety)) and the later ARTEX (BaaRai/ARTEX) are two independent open-source implementations that went viral in almost the same window within the same lane, both drawing mainstream security-media attention over their "weaponizable" dual-use risk — signaling a tool category that is actively forming, not a fluke.
- **Vendor-operated security-audit Skills are emerging**: Cloudflare re-launched "security-audit-skill," turning coding agents into multi-phase, multi-sub-agent security auditors — an infrastructure vendor stepping in directly to supply a security-auditing Agent Skill, a contrast to the prior landscape where this capability mostly came from the community (e.g. business-goal auditing tools like iFixAi).

## Related Technologies

- [agentic-safety](/en/topics/agentic-safety) (agent behavioral safety — this topic's sister page, focused on *behavior* rather than *security capability itself*; pentagi and rea are already recorded there)
- [agent-skills](/en/topics/agent-skills) (the distribution vehicle for security-focused skills like security-audit-skill and Anthropic-Cybersecurity-Skills)
- [mcp](/en/topics/mcp) (MCP servers are themselves a new attack surface, and also the standard access protocol for security tooling)
- [enterprise-ai-agents](/en/topics/enterprise-ai-agents) (Cogent Security's enterprise delivery architecture angle lives there)

## Best Practices

- When evaluating access requests for cybersecurity-specialized models/agents, review the history of their risk-tier changes (e.g. under the Preparedness Framework), not just the currently published capability description.
- Before deploying an "agent-swarm defense" product, confirm there's a production supervision layer independent of the defending agents themselves (e.g. an hourly-run grader) — otherwise the defense system itself can become a single point of failure or get bypassed unnoticed.
- For open-source autonomous pentesting frameworks (pentagi, ARTEX, etc.), explicitly restrict internal use to isolated sandboxes and authorized testing scope, and stay mindful of their dual-use/weaponizable risk.

## Recommended Resources

- [Introducing GPT-6 Cyber (OpenAI)](https://openai.com/index/introducing-gpt-6-cyber/)
- [Introducing Gemini 4 Carbon (Google)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/)

## Timeline

### [2026-12-09](/en/today/2026-12-09)

Cloudflare re-launches the open-source "security-audit-skill": turns coding agents (Claude Code, Copilot, etc.) into multi-phase, multi-sub-agent security auditors, with a six-stage audit pipeline covering codebase security scanning; the prior version reportedly passed 80K stars. Alongside already-recorded iFixAi (business-goal auditing) and ARTEX/pentagi (penetration testing), this forms a landscape of vendor-operated and community-open-source efforts developing in parallel in the "use agents to audit agent/code security" direction (see [agent-skills](/en/topics/agent-skills)).

### [2026-12-08](/en/today/2026-12-08)

LangChain publishes the Cogent Security case study: an AI-native cybersecurity vendor builds a "General Agent" (conversational investigation/reporting/ticketing), scheduled/event/webhook-triggered automations, an always-on "Context Engine" agent swarm (feeding a wiki plus a graph database for attack-path analysis), and two post-trained open models for security investigation/remediation (VR-1, VR-1.1). A LangSmith-centered layered evaluation: offline cross-vendor-judge pre-release testing, an hourly four-dimension production grader (hallucination, groundedness, tool handling, security), and a hill-climbing loop driven by failed cases. Scale: 50,000+ traces, 1.1M model calls, and 1.35M tool calls per week; Engine flagged tool-argument mismatches in 99 of 494 sampled traces and independently caught 3 production issues in its first week. See [enterprise-ai-agents](/en/topics/enterprise-ai-agents) for the enterprise-delivery-architecture angle.

### [2026-11-26](/en/today/2026-11-26)

The open-source multi-agent autonomous penetration-testing framework **ARTEX** (BaaRai/ARTEX, Go, AGPL-3.0, descended from Autumn-27/ArtexSuite) keeps trending on GitHub, with star counts reported inconsistently but generally in the 25K-38K+ range; a dual-graph planner/worker architecture — the planner decomposes a pentest goal into tasks, worker agents run real tools, and progress is recorded in linked asset/exploration graphs, producing evidence-backed findings. It drew attention from mainstream security press like Dark Reading over its "weaponizable" dual-use risk, becoming the second independently-viral open-source implementation in this lane, after the already-tracked pentagi (see the 2026-10-14 entry in [agentic-safety](/en/topics/agentic-safety)).

### [2026-11-17](/en/today/2026-11-17)

Microsoft Ignite 2026: **Perception** (an AI security agent suite) reaches GA — running red/blue/green agent "teams" to autonomously find, investigate, and fix security threats, the first enterprise-grade product to implement the self-referential governance pattern of "using agents to manage agent security risk." See the same-day entry in [enterprise-ai-agents](/en/topics/enterprise-ai-agents) for the enterprise agent-governance angle.

### [2026-11-05](/en/today/2026-11-05)

OpenAI releases GPT-6 Cyber: a cybersecurity-specialized model for vulnerability research in authorized testing environments. Internal ExploitGym benchmark score of 48.5% (vs. 32.1% for GPT-5.6 Cyber); in real testing it found 81 previously-unknown high-severity Firefox vulnerabilities, and in Linux kernel testing it reproduced 1,724 known vulnerabilities and built working privilege-escalation exploits for 948 of them. Due to this capability jump, the model's risk rating under OpenAI's own Preparedness Framework rose from "High" to "Critical"; access is restricted to approved customers of the "Daybreak Red" authorized-testing program. The most concrete "AI used for offensive security" case disclosed to date in terms of specific vulnerability-discovery/exploitation numbers, directly raising the real-world urgency of access controls for this class of model (see [agentic-safety](/en/topics/agentic-safety)).

### [2026-10-28](/en/today/2026-10-28)

Google releases Gemini 4 Carbon: a new flagship built around cybersecurity capability, with Google claiming it generates high-quality security patches at "10x" the level of other public models (by Google's own benchmark), and ranking first on the Artificial Analysis Intelligence Index v5. Initially restricted to invited users in the "cyber defenders" program, with no public API, pricing, or consumer access; broadened from 2026-11-10 to paying developers via the Gemini API/AI Studio/Gemini for Business, and to Android Studio.
