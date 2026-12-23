# Deep Agents

## Overview

Deep Agents is LangChain's concept and product direction: agents that execute long-horizon, multi-step autonomous tasks — with planning, subtask decomposition, persistent memory and error recovery — as opposed to "shallow" single-turn tool-calling agents.

## Why It Matters

Long-horizon autonomy is the current frontier of agent capability competition, and the hardest part to evaluate: single-turn benchmarks can't measure planning, tool use or error recovery. A leading framework vendor is building concepts, products and evaluation methodology around it — worth tracking to calibrate your own agent architecture.

## Core Concepts

- **Long-horizon tasks**: goal completion across many steps, tools and extended time.
- **The evaluation problem**: process correctness vs. outcome correctness; measuring mid-task recovery.
- **Middleware combo**: filesystem (persistent cross-turn references), sandboxed execution (isolated code runs), context summarization (long-session cost control) — the standard trio for long-session agents, validated by the Stripe Kai case.
- **Layered architecture**: open-source harness (Deep Agents) → company-specific harness → configuration layer (custom agent instances) — the division of labor between a general base and enterprise customization.
- **Read/write privilege separation**: read-only diagnosis/analysis can be fully autonomous; any write with side effects must go through human approval (HITL) — the core design rule from the Kubernetes SRE agent case, with approval scope narrowed to "a human can understand it" rather than broadly greenlighting a whole class of operations.
- **External state kernel**: cross-session goals, todos, evidence and handoffs of ownership don't fit well inside a single conversation's context — agent-agnostic external control planes like loopx are emerging as a standalone layer for long-horizon multi-agent collaboration, rather than a built-in feature of any one framework.
- **Managed/hosted**: hosted runtimes are appearing on top of open-source frameworks — LangSmith's Managed Deep Agents (public beta, 2026-08) bundles durable execution, sandboxes, memory and observability behind a one-command `mda deploy`, an instance of the "open-source framework + hosted runtime" layering applied to Deep Agents.
- **Self-improvement loop (built-in vs external)**: prime-agent's `/refine` makes "review the trajectory, then update the harness's own state" a built-in agent capability (writing back into harness state) — an alternative implementation path to loopx's external state layer, for the same goal of letting a run leave behind reusable residue.
- **Cost reduction via model routing**: most calls in a long-horizon task don't need a frontier model — LangChain's Switchyard benchmark on the Deep Agents eval suite routed 93% of calls to a 30B-class model, with only 7% escalated to a frontier model, cutting overall cost 74% (see [model-efficiency](/en/topics/model-efficiency)).
- **Capability comes from the compute environment, not tool count**: the monday.com Sidekick case shows that cramming 200+ pre-defined tools into an agent pollutes context and makes it dumber and more expensive; giving the agent a persistent, isolated, code-executing sandbox — not an exhaustive tool catalog — is where the capability ceiling actually lives (see [agent-sandboxes](/en/topics/agent-sandboxes)).
- **Vertical full-pipeline orchestration with mandatory human checkpoints**: OpenMontage standardizes a research→proposal→script→scene-plan→assets→edit→compose pipeline into long-horizon, multi-stage work with mandatory human approval and decision audit trails at every key node — a complete engineering implementation of "autonomous execution with retained human checkpoints" in a specific vertical (video production).
- **Context-propagation modes (Forked vs Isolated Subagents)**: LangChain explicitly splits "how much context a subagent gets" in supervisor/subagent architectures into two modes — Isolated (default, subagent gets only the task description, starting from blank context, good for parallel/independent verification) and Forked (`'mode': 'fork'`, subagent inherits the supervisor's current state and conversation history, reusing it via prompt caching to avoid redundant context-gathering); guidance is Worker/Memory agents → fork, Verifier/Researcher agents → isolated.
- **Multi-path reasoning to handle uncertainty**: Microsoft's Discovery Engine (powered by CLIO) represents a different long-horizon pattern — not a single-threaded plan-execute-recover loop, but multiple independent reasoning paths exploring in parallel and comparing notes, deciding on its own to keep exploring, switch strategy, swap models, or bring in a human expert; delivers comparable benchmark scores on a high-uncertainty vertical task, scientific discovery (see [enterprise-ai-agents](/en/topics/enterprise-ai-agents)).
- **Managed credentials and per-caller identity**: LangSmith Managed Deep Agents' Connections splits credential management into two independent axes — Owner (agent-shared vs. per-caller) and Type (static secret vs. OAuth) — solving both key rotation for hosted agents and "an action should carry the actual caller's identity, not a generic bot identity," without hand-building an OAuth callback pipeline.
- **Binding tool disclosure to skill disclosure**: a problem that emerges once an enterprise skill library scales to thousands of skills — tools disclosed separately from skills let an agent bypass the instructions and use a tool directly; `include_tools` lets a skill bind tools in its metadata, hidden from context until the agent reads that skill and only then arriving as a new system message (on models that accept new tools mid-conversation, this keeps the prompt cache intact); `pinned_skills` preloads a named skill's full instructions before the model call (skipping the "discover, then load" round trip); setting `skills_metadata` to `None` at invocation lets a long-running thread pick up new or changed skills without restarting — none of these three changes break the "progressive disclosure" core design principle.
- **Deployments configured dynamically by runtime context**: the same hosted deployment can choose its model/instructions/skills/tools/sandbox based on runtime context (e.g. the triggering Slack channel), instead of copy-pasting a near-identical agent per scenario; paired with chat-triggered scheduling (a recurring task binds a prompt to a cron rule, a one-time task runs at a given time and replies in the original thread), both "configuring an agent" and "scheduling an agent" become runtime-declarable parameters rather than fixed deployment-time constants.

## Related Technologies

- LangGraph (LangChain's agent orchestration framework)
- [enterprise-ai-agents](/en/topics/enterprise-ai-agents)

## Best Practices

- When evaluating your own long-horizon agents, use LangChain's benchmark methodology as a reference — don't measure end-to-end success rate alone.

## Recommended Resources

- [How We Benchmark Deep Agents (LangChain Blog)](https://www.langchain.com/blog/)

## Timeline

### [2026-12-19](/en/today/2026-12-19)

LangChain publishes a deep-dive on "patterns for building persistent agents," breaking down concrete primitives built around 12-09's LangSmith Managed Agents: **watch mode** (monitors Slack, replying `[quiet]` on its own when no response is needed); goals recorded in Markdown files (`/memories/user/goals/<slug>.md`, with status/outcome/next-step, advanced by a shared heartbeat); shared skills with per-user cron settings; hourly heartbeat middleware; an **"attention budget"** (at most one unsolicited offer per 24 hours, working hours only, with a 7-day backoff); nightly memory consolidation ("dreaming") compressed into AGENTS.md; and **agent swarms** (a lead agent delegating via `define_deep_agent` to researcher/reviewer/forked-clone subagents, the example using `claude-opus-5-5`). The "attention budget" directly encodes the principle of "efficiency first, but don't over-intrude" into a configurable parameter (at most once a day, working hours only, 7-day cooldown) — the most concrete engineering answer yet, in this knowledge base, to "how much proactivity should an agent have"; the "dreaming" memory consolidation also gives a concrete implementation to 11-21's Knowledge Factory thesis that "knowledge should be reconciled offline by a background task, not rewritten live by the agent itself" (see [agent-memory](/en/topics/agent-memory)).

### [2026-12-17](/en/today/2026-12-17)

Anthropic publishes Claude Conjectures (see [claude-models](/en/topics/claude-models)): agents generate biology hypotheses in bulk, with external human scientists funded to verify them. Appearing the same week as 12-15's LangChain protein-design case, these are two different "AI-driven science" landing modes worth comparing — generating hypotheses vs. generating candidate solutions.

### [2026-12-15](/en/today/2026-12-15)

LangChain publishes a scientific-discovery case study: the open-source Deep Agents harness paired with open-weight models (Kimi K3, GLM-5.3, called via Amazon Bedrock) designs protein minibinders, with a Deep Agents controller running on a CPU-only EC2 instance orchestrating work on a separate H100 GPU host, all traced end-to-end in LangSmith. 5 target proteins, 3 runs per model per target (30 total), each run producing 30 candidates over 24 hours and scored via ipSAE; results: open models matched Claude Opus 5 on simple single-subunit targets but trailed on complex multimeric ones, with scores still rising at the 24-hour cutoff — suggesting the bottleneck is time, not capability, which echoes 12-14's BackOfficeBench theme from a different angle: some tasks aren't failures of capability, just of time allotted. An architecture case study (context summarization, sandboxed compute, recoverable state), not a product launch.

### [2026-12-14](/en/today/2026-12-14)

LlamaIndex releases BackOfficeBench, throwing cold water on always-on goal-pursuing agents: across 71 simulated workdays each for 9 frontier models, even the best performer, Astra 6.3, achieves a fully clean "every workday passed" sequence in only 2 of 20 simulated companies, with Astra 6.2 and Gemini 4 Neon each managing just 1 of 20; judgment/scope-of-job errors account for 58% of all failures among the top 5 models. Landing exactly one week after 12-09's LangSmith Managed Agents launch, the contrast is stark — the hosted infrastructure (scheduling, memory, human interrupt points) is ready, but model reliability over many consecutive days remains the real bottleneck (see [agent-evaluation](/en/topics/agent-evaluation)).

### [2026-12-09](/en/today/2026-12-09)

LangChain launches LangSmith Managed Agents: formally productizing the "persistent, goal-pursuing agent," integrating a whole thread of ideas from 11-16's "From Tasks to Goals," 11-21's "Knowledge Factory," 11-24's "The Agent Lake," 12-03's LangSmith Engine Goals, and 12-08's "Building Persistent Agents" (goal delegation, knowledge maintenance, trace-driven improvement, persistent architecture) into a single product. Core capabilities: goal pursuit (isolated sandboxes + async subagents + durable threads with human interrupt points); always-on operations (durable execution/state, triggers, idle scale-down, crash recovery, mid-run human steering); self-learning (scoped memory plus a "dreaming" process over past work); multi-channel (Slack/Gmail adapters); governance (model/tool gateways, egress allowlists, kill switches, audit logs, an agent registry). Built via a no-code Studio or code export deployed through the `mda` CLI, with behavior stored as version-controlled plain-text files in Context Hub. The clearest landing point yet for the narrative thread of "Deep Agents evolving from bounded tasks to persistent goal pursuit" (see [cloud-agent-platforms](/en/topics/cloud-agent-platforms)).

### [2026-12-08](/en/today/2026-12-08)

LangChain publishes "Building Persistent Agents": a 3-layer reference architecture for persistent, goal-pursuing agents — the Harness layer (Deep Agents: context management via summarization/file-offloading/progressive tool disclosure, async subagents, three-scope file-based memory, guardrail middleware), the Runtime layer (LangSmith Agent Server: thread/run APIs, cron scheduling, run priority queues, "double-texting" controls, checkpointed durable execution, resumable streaming), and the Environment/Managed layer (channel adapters, user/agent-owned credential connections, self-scheduling, Context-Hub-backed memory, sandboxes). A key design principle: credentials are attached only at request time and live outside the execution environment, so a sandbox crash doesn't wipe durable state — the direct theoretical basis for 12-09's LangSmith Managed Agents.

### [2026-11-16](/en/today/2026-11-16)

LangChain publishes "From Tasks to Goals": Harrison Chase argues that agent delegation is shifting from "bounded tasks" (a clearly scoped task that ends on completion) to "open-ended goals" (a result-oriented goal the agent plans toward and keeps pursuing on its own). The infrastructure this requires: agent-managed task lists, finer-grained tool-permission controls (since the agent chooses tools dynamically), a human-facing "clarification inbox," feedback loops (metric plus human, with a warning against naively optimizing the metric itself), and wake mechanisms (heartbeats, recurring/one-off cron, event streams) paired with pause/ignore controls. Every piece of infrastructure listed here was later productized item-by-item in 12-09's LangSmith Managed Agents — the theoretical starting point for this period's narrative of "Deep Agents evolving from bounded tasks to persistent goal pursuit" (see also [agent-workflow](/en/topics/agent-workflow) for the orchestration/HITL-paradigm angle).

### [2026-10-30](/en/today/2026-10-30)

OpenAI ships three session-management changes to the Agents API at once: the available tool list can now be updated mid-session; background context compaction becomes default-on (can be disabled); and an experimental "automatic review" is added — the model itself approves or denies eligible tool-call requests, reducing the cases requiring human intervention. "Automatic review" touches directly on the line around agent autonomy — handing part of what used to require human-in-the-loop approval back to the model's own judgment creates real tension with this knowledge base's governance principle of "AI augments rather than replaces, risky actions need a human signature" — worth continuing to track exactly where the boundary of "eligible" tool calls actually lands in practice (see [agentic-safety](/en/topics/agentic-safety)).

### [2026-10-23](/en/today/2026-10-23)

OpenAI's Agents API adds scheduled automations: one-time/recurring task scheduling, including letting an agent schedule its own follow-up tasks. Continuing the thread of "agents moving from passive response to proactive, continuous operation" — rather than relying on an external cron trigger, "the agent itself decides when to wake up again" is closer to the wake-mechanism concept described three weeks later in 11-16's "From Tasks to Goals," and was productized three weeks after that as "self-scheduling" in 12-09's LangSmith Managed Agents.

### [2026-10-16](/en/today/2026-10-16)

OpenAI's Agents API sandbox adds the Artifact SDK (generating interactive artifacts) and built-in spreadsheet/presentation/document skills, alongside a new "Ultrafast" execution mode to shorten task completion time. Built-in skills mean the agent no longer has to assemble the code to generate an Office file from scratch every time; this moves in the same direction as the capability expansion happening concurrently at LangChain Deep Agents and Anthropic Managed Agents — all three vendors converging on "faster, and better at using ready-made tools" (see [cloud-agent-platforms](/en/topics/cloud-agent-platforms)).

### [2026-10-13](/en/today/2026-10-13)

LangChain publishes a ScaleDown integration with Deep Agents: specialized "constrained decoding models" (CDMs) take over long-session context-management decisions that are slow and expensive to make with a frontier LLM — `ScaledownSummarizationMiddleware` replaces the built-in summarization middleware to condense older history (41x cheaper than GPT-class models); a tool-result compression middleware extracts relevant portions from large tool outputs before the agent sees them (~90% context reduction in demonstrated traces); an extraction mode copies structured values (order IDs, emails) exactly rather than paraphrasing; a classification mode labels text with confidence and reasoning, useful for detecting behavior drift or routing. ScaleDown says these narrow-task models run 200x faster and 467x cheaper than frontier models. A concrete specialization of the "vertical scenarios don't need frontier intelligence" efficiency philosophy applied to long-session context management (see [model-efficiency](/en/topics/model-efficiency)).

### [2026-10-09](/en/today/2026-10-09)

Claude Managed Agents previews Dynamic Workflows: for tasks involving many similar items, the agent itself can write a workflow program — scheduling multiple agents across phases, running them in parallel, and merging results; the workflow executes server-side as a background workflow run, trackable via its event stream. A step in hosted runtimes evolving from "a single agent plus tools" toward "an agent that generates and hosts the execution of its own multi-agent orchestration program" — delegating the generation of orchestration logic itself to the agent, not just its execution environment (see [claude-models](/en/topics/claude-models)).

### [2026-10-07](/en/today/2026-10-07)

LangSmith Managed Deep Agents v0.9 public beta: adds a Schedules SDK (create/modify/list/delete scheduled tasks via chat — recurring tasks bind a prompt to a cron rule, one-time tasks run at a given time and reply in the original thread), per-run configuration (one deployment choosing its model/instructions/skills/tools/sandbox based on runtime context), and configurable Slack acknowledgment reactions. Same day, LangChain publishes "Revamping Skills in Deep Agents," overhauling Skills to fix three problems that emerge once enterprise skill libraries scale to thousands (tool/skill disclosure decoupling, an extra round trip to load explicitly-requested skills, long-running threads blind to skill updates) — details above under Core Concepts. Following v0.8 (new auth/memory/channels) two weeks ago and Connections three weeks ago, hosted-runtime capability expansion is clearly accelerating (see [cloud-agent-platforms](/en/topics/cloud-agent-platforms)).

### [2026-09-24](/en/today/2026-09-24)

LangSmith Managed Deep Agents v0.8 launches: adds authentication, memory management, and messaging channels — another hosted-runtime capability expansion right after 09-09's Connections, part of a bundled LangSmith update wave alongside the same day's Engine v2 (red-teaming), Trajectories (readable session view), Fine-Tuning, and Custom Apps (see [cloud-agent-platforms](/en/topics/cloud-agent-platforms)).

### [2026-09-17](/en/today/2026-09-17)

LangChain launches Deep Life Sci: an open-source clinical/lab research agent built on the Deep Agents harness, drawing on 600K+ ClinicalTrials.gov studies, 29M PubMed abstracts, and 12M PubMed Central full-text articles, accepting PDFs, images, tables, RIS files, SMILES/FASTA sequences, RNA-seq, and proteomics data, with sandboxed subagents dividing search/review/analysis and LangSmith logging the full chain — search, code execution, document review, subagent routing, final answer — for debugging and audit; being open source, it can be customized with proprietary data, swapped models, and custom guardrails. The same day, Included Health publishes a case study on a federated healthcare-navigation agent built with Deep Agents + LangGraph, on top of 09-14's scaling lessons from Madrigal Pharmaceuticals/Abridge/Vizient — healthcare/life sciences is taking the baton as the next major vertical, after customer service and internal enterprise tooling, continuing the "open general harness + deep vertical customization" pattern (following OpenMontage for video production and Harvey LAB for legal) (see [enterprise-ai-agents](/en/topics/enterprise-ai-agents)).

### [2026-09-09](/en/today/2026-09-09)

LangChain launches Connections: LangSmith Managed Deep Agents adds a managed-credential system, named credentials stored in the workspace (not in code/`.env`), retrieved at runtime via `connections.get("<slug>", {"type": "agent"|"user"})`; two independent axes — Owner (agent-shared vs. per-caller) and Credential Type (static secret vs. OAuth) — removing the need to hand-build an OAuth callback route/token store/refresh logic, solving both key rotation and "an action should carry the actual caller's identity" for hosted agents.

### [2026-09-08](/en/today/2026-09-08)

LangChain explicitly splits multi-agent context propagation in Deep Agents into two modes: Isolated (default, subagent starts from blank context, good for parallel verification/independent research) and the new Forked (`'mode': 'fork'`, inherits the supervisor's current state and conversation history via prompt caching, avoiding redundant context-gathering), with role-based guidance (Worker/Memory → fork, Verifier/Researcher → isolated). Same day, Microsoft launches Discovery Engine (powered by CLIO): multiple independent reasoning paths explore in parallel, compare notes, and converge on one evidence-backed result, deciding on its own to keep exploring, switch strategy, swap models, or bring in a human expert — scoring 61.6% on health, 75.2% on physical sciences, and 64.6% on life sciences on the "Agent's Last Exam" benchmark, and claiming to have helped discover a novel organic redox flow battery — another pattern (multi-path exploration vs. single-threaded plan-and-recover) for handling uncertainty in long-horizon agents, applied to the scientific-discovery vertical (see [enterprise-ai-agents](/en/topics/enterprise-ai-agents)).

### [2026-08-27](/en/today/2026-08-27) (backfilled)

WIRED found an unreleased "Persistent mode" in OpenAI's Codex CLI public codebase: an agent that creates its own follow-up tasks after finishing a request and keeps working across sessions, using past interactions and "knowledge of the user" to decide what's next — alongside loopx's external state kernel and Claude Code's cross-session messaging already tracked here, another instance of "agent cross-session persistent coordination"; OpenAI confirmed testing it with no immediate launch plans (see [coding-agents](/en/topics/coding-agents)).

### [2026-08-25](/en/today/2026-08-25)

IBM releases Granite 4.2: an Apache 2.0 open reasoning model family (3B/8B/30B); its core innovation is a multi-stage RL chain — following foundational RL, a dedicated agentic RL stage trains the 8B/30B models' SWE agent, terminal operations and web search directly inside real sandboxed repositories, terminals and browsers rather than synthetic simulations; the 30B model hits 57% on SWE-Bench Verified. Training is now adopting real environments too, echoing the same trend already seen on the evaluation side with "real-task-derived benchmarks" (see [model-efficiency](/en/topics/model-efficiency)).

### [2026-08-24](/en/today/2026-08-24) (backfilled)

The Toyota North America case (published by LangChain): three production applications — ToyotaGPT, GearPal, R&D GPT — cutting agent deployment from "6 months, 6 people" to "4 days, 1 person," and equipment diagnosis from 5-6 hours to 2-3 minutes, with the team requiring six-to-seven-figure annual ROI per project — a quantified case for treating AI as capital investment rather than experimental spend (see [enterprise-ai-agents](/en/topics/enterprise-ai-agents)).

### [2026-08-12](/en/today/2026-08-12)

LangChain systematically lists 7 infrastructure challenges that must be solved to take an agent to production (runtime reliability, event streaming, safely executing untrusted code, context management, performance evaluation, memory systems, authorization), arguing managed services bundle this infrastructure; same day, LangSmith's BYOC deployment mode goes generally available on AWS (see [cloud-agent-platforms](/en/topics/cloud-agent-platforms)).

OpenMontage open-sources (47.3k stars total): turns an AI coding assistant into a full-pipeline video production orchestrator; all 12 structured production pipelines follow a research→proposal→script→scene-plan→assets→edit→compose standard, with mandatory human approval at every key node — a complete landing example of "autonomous execution + human checkpoints" for long-horizon, multi-stage agent tasks, applied to a vertical domain (see [agent-skills](/en/topics/agent-skills)).

### [2026-08-11](/en/today/2026-08-11)

LangChain's NVIDIA Switchyard benchmark: 93% of calls in its own Deep Agents eval suite can be routed to a 30B-class model, with only 7% genuinely needing a frontier model, cutting overall cost 74% for a 6-point accuracy loss (see [model-efficiency](/en/topics/model-efficiency)). Same day, a post reveals the monday.com Sidekick case: a single agent crammed with 200+ pre-defined tools caused context pollution and got dumber and more expensive; switching to LangSmith Sandboxes (hardware-virtualized microVMs) to give the agent "its own computer" solved it — the capability ceiling comes from a dynamically executable compute environment, not tool count (see [agent-sandboxes](/en/topics/agent-sandboxes)).

### [2026-08-08](/en/today/2026-08-08)

Prime Intellect releases prime-agent (6.5k stars total): the RLM (Recursive Language Model) idea — context as variables, tools as function calls, running in a persistent Python REPL; `/refine` reviews the trajectory and writes experience back into harness state as built-in self-improvement, an alternative path to loopx's external state kernel toward the same goal (see [coding-agents](/en/topics/coding-agents)).

### [2026-08-07](/en/today/2026-08-07)

LangSmith launches Managed Deep Agents public beta: a hosted Deep Agents runtime bundling durable execution, sandboxes, memory, Slack/GitHub channels, OIDC identity, Harbor evals and full-chain observability, with `mda dev`/`mda deploy` closing the develop-to-deploy loop; the third vendor, after Claude and Gemini, to launch "hosted deep agents" as a product line (see [cloud-agent-platforms](/en/topics/cloud-agent-platforms)).

Claude Code v2.1.224 (backfilled): adds cross-session communication, with independent sessions exchanging plain-text messages via `ListAgents`/`SendMessage` to coordinate — multi-agent coordination capability gets built into the coding agent product itself, rather than relying entirely on an external orchestration framework or external state layer, another implementation path alongside the "external state kernel" approach (loopx-style) (see [coding-agents](/en/topics/coding-agents)).

### [2026-08-06](/en/today/2026-08-06)

LangChain publishes a post clarifying Deep Agents / LangChain / LangGraph positioning: Deep Agents is an "opinionated" harness with built-in filesystem backends, subagents, skills and memory management — the default starting point for complex long-running tasks; all three are composable, three points on the "agency vs determinism" spectrum (see [agent-frameworks](/en/topics/agent-frameworks)).

loopx arrives (2.1k stars total): not another agent framework, but an agent-agnostic external state kernel layered on top of any agent (Codex/Claude Code/Cursor) — durable goals, handoff-able todos, quota-aware scheduling, evidence logs. State management for long-horizon multi-agent collaboration is becoming its own independent layer.

### [2026-08-05](/en/today/2026-08-05)

LangChain publishes an autonomous Kubernetes SRE agent case study: a scheduler runs lightweight periodic checks (Haiku) → anomalies trigger parallel specialist subagents to investigate → a Sonnet orchestrator synthesizes a fix proposal → execution is strictly gated behind human approval. "Reads are autonomous, writes are always gated", with approval scope narrowed to human-legible — a joint application of cost-layered models and read/write privilege separation (see [enterprise-ai-agents](/en/topics/enterprise-ai-agents)).

### [2026-08-03](/en/today/2026-08-03)

Stripe case study published: company-wide agent "Kai" built on Deep Agents — first version by one engineer in one week, the middleware trio (filesystem/sandbox/summarization) plus 1,000+ federated skills; 5,000+ users within four weeks, 83% of employees weekly.

### [2026-07-29](/en/today/2026-07-29)

Deep Agents v0.7 released: 65% fewer base input tokens, filesystem tool overhaul, DeltaChannel incremental checkpoints, experimental QuickJS code execution; TodoListMiddleware now opt-in (breaking change).

### [2026-07-23](/en/today/2026-07-23)

LangChain published "How We Benchmark Deep Agents", opening up its long-horizon agent evaluation methodology.
