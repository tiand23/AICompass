# AI Cybersecurity

## Introduction

AI used for cybersecurity offense and defense itself — distinct from [agentic-safety](/en/topics/agentic-safety)'s focus on "whether agent behavior oversteps or spirals out of control," this topic is about models/agents as the actual subject of security capability: cybersecurity-specialized models (vulnerability research, patch generation), autonomous penetration-testing agents, and enterprise products that deploy "agent swarms to defend against cybersecurity threats."

## Why It Matters

In Q4 2026, OpenAI, Google, and Microsoft each pushed into this highly sensitive track within weeks of each other — from the model layer (GPT-6 Cyber, Gemini 4 Carbon) and the agent layer (Microsoft Perception) — while the open-source community (ARTEX) and infrastructure vendors (Cloudflare's security-audit-skill) produced similar capabilities in parallel. This marks "AI cybersecurity capability" shifting from a single vendor's experimental project into its own independent track that multiple top vendors and the community are simultaneously betting on, with both the offensive and defensive sides rapidly productizing — enterprises now need to assess both "how far can AI help me defend" and "how far can someone else's AI be used to attack me."

## Core Concepts

- **Release cadence: "restrict to trusted testers first, then gradually open up"**: Gemini 4 Carbon launched restricted to invited users in the "cyber defenders" program, only expanding to all paying developers about two weeks later (11-10); GPT-6 Cyber's access is limited to vetted customers of the "Daybreak Red" authorized-testing program — consistent with OpenAI's earlier Daybreak Blue/Red tiered-access model (already documented in [agentic-safety](/en/topics/agentic-safety)), confirming this is a standard release cadence for high-risk capability models, not a one-off case.
- **The gap between "finding a vulnerability" and "writing a working exploit" is narrowing**: GPT-6 Cyber not only found 81 previously unknown high-severity Firefox vulnerabilities but, in a Linux kernel test, built working privilege-escalation exploits for 948 of 1,724 known vulnerabilities — the most concrete figures this knowledge base has recorded on "can AI independently complete the full chain from vulnerability discovery to a usable exploit," and it directly pushed this model's risk rating under OpenAI's own Preparedness Framework from "High" to "Critical."
- **AI-vs-AI defensive postures are emerging**: Microsoft Perception runs red/blue/green agent "teams" to autonomously find, investigate, and fix security threats; in the Cogent Security case LangChain disclosed, a continuously running "Context Engine" agent swarm handles defense while being monitored in real time by a separate, hourly-run production grader — the self-referential governance pattern of "using agents to manage agent security risk" is moving from concept to concrete product.
- **Open-source autonomous pentesting tools are going viral in multiple, independent waves rather than one project's chance popularity**: vxcontrol/pentagi (already tracked as of 2026-10-14, see [agentic-safety](/en/topics/agentic-safety)) and the later ARTEX (BaaRai/ARTEX) are two independent open-source implementations in the same lane that went viral within weeks of each other, both drawing mainstream security-media attention for their "weaponizable" dual-use risk — a sign this is a forming tool category, not an isolated phenomenon.
- **Vendor-operated security-audit skills are emerging**: Cloudflare re-released "security-audit-skill," turning a coding agent into a multi-phase, multi-sub-agent security auditor — an infrastructure vendor stepping in directly to supply a security-audit agent skill, in contrast to the previously community-dominated supply (e.g. business-goal auditing tools like iFixAi).
- **The three major vendors converged on "restricted-access cybersecurity-specialized capability" within weeks of each other**: OpenAI (GPT-6 Cyber 11-05, GPT-6.2 Cyber 12-21), Google (Gemini 4 Carbon 10-28, Gemini Titanium 12-16), and Microsoft (Perception 11-17) each shipped a cybersecurity-specialized model or agent suite in Q4 2026 within weeks of one another, and every single launch, without exception, used a "invited partners/vetted organizations first" restricted-access cadence — this is no longer a tentative move by individual vendors but an industry-wide de facto consensus on how AI cybersecurity capability should be released.

## Related Technologies

- [agentic-safety](/en/topics/agentic-safety) (agent behavioral safety — this topic's companion piece, focused on "behavior" rather than "security capability itself"; pentagi, rea, etc. are already tracked there)
- [agent-skills](/en/topics/agent-skills) (the distribution vehicle for security-focused skills like security-audit-skill and Anthropic-Cybersecurity-Skills)
- [mcp](/en/topics/mcp) (an MCP server is itself a new attack surface, and also the standard access protocol for security tooling)
- [enterprise-ai-agents](/en/topics/enterprise-ai-agents) (see there for the enterprise delivery-architecture angle on Cogent Security)

## Best Practices

- When evaluating access requests for cybersecurity-specialized models/agents, review the history of changes to their risk tier (e.g. under the Preparedness Framework) as well as their currently published capability description.
- Before deploying an "agent-swarm defense" product, confirm there's a production-monitoring layer independent of the defending agents themselves (e.g. an hourly-run grader), so the defense system doesn't become a single point of failure or get bypassed unnoticed.
- For open-source autonomous pentesting frameworks (pentagi, ARTEX, etc.), explicitly restrict internal use to isolated sandboxes and authorized testing scope, and stay mindful of their dual-use/weaponization risk.

## Recommended Resources

- [Introducing GPT-6 Cyber (OpenAI)](https://openai.com/index/introducing-gpt-6-cyber/)
- [Introducing Gemini 4 Carbon (Google)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/)

## Timeline

### [2026-12-21](/en/today/2026-12-21)

OpenAI releases GPT-6.2 Cyber: aimed at code/binary vulnerability investigation and patch verification, succeeding the 11-05 GPT-6 Cyber, available via the Responses API to vetted organizations (previously pre-announced "coming to Bedrock" at AWS re:Invent on 12-01); no public pricing/benchmarks yet. The third cybersecurity-specialized model release this week (the other two being Google's concurrent Gemini Titanium and Microsoft's earlier Perception).

### [2026-12-16](/en/today/2026-12-16)

Google releases Gemini Titanium: a frontier model for cyber defense, part of the "Fairwind" cyber-defense program, restricted to invited partners in the stricter "Fairwind Beacon" tier, with CrowdStrike, Palo Alto Networks, and Zscaler named as early testers; Google claims benchmark leadership but hasn't published independently verifiable figures. Google's second major push into cyber-defense models after Gemini 4 Carbon (10-28), with access following the industry-standard "invited partners first" cadence.

### [2026-12-09](/en/today/2026-12-09)

Cloudflare re-releases the open-source "security-audit-skill": turns coding agents (Claude Code, Copilot, etc.) into multi-phase, multi-sub-agent security auditors, with a six-phase audit pipeline covering codebase security scanning; the prior version reportedly topped 80K stars. Alongside the already-tracked iFixAi (business-goal auditing) and ARTEX/pentagi (pentesting), it rounds out a landscape where "using agents to audit agent/code security" is developing in parallel through both vendor-led releases and community open source (see [agent-skills](/en/topics/agent-skills)).

### [2026-12-08](/en/today/2026-12-08)

LangChain publishes the Cogent Security case study: an AI-native cybersecurity vendor builds a "General Agent" (conversational investigation/reporting/ticketing), scheduled/event/webhook-triggered automations, a continuously running "Context Engine" agent swarm (feeding a wiki + graph database to support attack-path analysis), and two post-trained open security investigation/remediation models (VR-1, VR-1.1). LangSmith-centered layered evaluation: offline cross-provider-judge pre-release tests, an hourly 4-criteria production grader (hallucination, groundedness, tool handling, security), and a hill-climbing loop where failed cases drive coding-agent improvement. Scale: 50K+ traces/week, 1.1M model calls, 1.35M tool calls; Engine flagged tool-argument mismatches in 99 of 494 sampled traces and independently caught 3 production issues in its first week. See [enterprise-ai-agents](/en/topics/enterprise-ai-agents) for the enterprise delivery-architecture angle.

### [2026-11-26](/en/today/2026-11-26)

The open-source multi-agent autonomous pentesting framework **ARTEX** (BaaRai/ARTEX, Go, AGPL-3.0, descended from Autumn-27/ArtexSuite) keeps trending on GitHub, with star counts reported inconsistently but generally in the 25K-38K+ range; its dual-graph planner/worker architecture — a planner decomposes the pentest target into tasks, worker agents run real tools, and progress is recorded in linked asset/exploration graphs, producing evidence-backed findings — has drawn mainstream security-press attention (Dark Reading, etc.) for its "weaponizable" dual-use risk, the second independent open-source implementation in this lane to go viral after the already-tracked pentagi (see the 2026-10-14 entry in [agentic-safety](/en/topics/agentic-safety)).

### [2026-11-17](/en/today/2026-11-17)

Microsoft Ignite 2026: **Perception** (an AI security agent suite) reaches GA — running red/blue/green agent "teams" to autonomously find, investigate, and fix security threats, the first enterprise-grade product to land the self-referential governance pattern of "using agents to manage agent security risk." See the same-day entry in [enterprise-ai-agents](/en/topics/enterprise-ai-agents) for the enterprise agent-governance angle.

### [2026-11-05](/en/today/2026-11-05)

OpenAI releases GPT-6 Cyber: a cybersecurity-specialized model for vulnerability research in authorized test environments. Scores 48.5% on OpenAI's internal ExploitGym benchmark (vs. 32.1% for GPT-5.6 Cyber); found 81 previously unknown high-severity Firefox vulnerabilities, and in a Linux kernel test reproduced 1,724 known vulnerabilities and built working privilege-escalation exploits for 948 of them. The capability gain pushed this model's risk rating under OpenAI's own Preparedness Framework from "High" to "Critical"; access is restricted to approved customers of the "Daybreak Red" authorized-testing program. The most concrete "AI used for offensive security" case disclosed so far, with real vulnerability discovery/exploitation numbers, directly raising the real-world urgency of access controls for this class of model (see [agentic-safety](/en/topics/agentic-safety)).

### [2026-10-28](/en/today/2026-10-28)

Google releases Gemini 4 Carbon: a new flagship emphasizing cybersecurity capability, claiming its patch-generation quality is "10x" that of any other public model (Google's own benchmark claim), ranked #1 on the Artificial Analysis Intelligence Index v5. Initial access is restricted to invited users of the "cyber defenders" program, with no public API/pricing/consumer access; expanded from 2026-11-10 to paying developers via the Gemini API/AI Studio/Gemini for Business and Android Studio.
