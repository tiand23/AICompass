# Coding Agents

## Overview

Terminal/CLI coding agents: the category of coding tools with a command-line interface that autonomously read and modify codebases, run commands and iterate on verification. Representatives: Claude Code (Anthropic), Codex CLI (OpenAI), Gemini CLI (Google), open-source opencode and Aider, and the model-ecosystem offshoot DeepSeek-Reasonix (DeepSeek-native). Distinct from IDE-embedded tools (Cursor, Windsurf) in centering on conversation-driven autonomous execution rather than in-editor completion and inline edits.

## Why It Matters

Terminal coding agents are the main arena of AI coding tool competition, and the birthplace of "harness engineering" — context management, tool orchestration, permission control and cost optimization all got solved first in this category, and its design patterns (skills, hooks, MCP, subagents) are spilling over into general agents. Selection is strongly coupled to model ecosystems, and differentiation increasingly comes from the harness rather than the model itself.

## Core Concepts

- **Harness**: everything besides the model — toolset, context management, permission modes, loop control. The same model performs very differently under different harnesses; harness quality is becoming an independent competitive axis.
- **Splitting along model ecosystems**: Claude Code for Claude, Codex CLI for GPT, DeepSeek-Reasonix for DeepSeek — harness-level tuning to a specific model's cost structure (e.g. prefix-cache stability) is a new differentiation lever.
- **Context & cost management**: long-session token costs are controlled through cache stability (avoiding context changes that break the prefix cache) and pruning of stale content.
- **Extension mechanisms**: MCP (tools), skills (procedures), hooks (interception/audit), plugins/subprocesses — extension models are converging into de facto category-level conventions.
- **Architectural poles**: from full-featured suites (Claude Code) to the single-binary, config-driven minimalist route (DeepSeek-Reasonix's declarative `reasonix.toml`).
- **Extending into non-coding domains**: the coding agent's generic "read/edit files, run commands, verify" capability is being reused beyond code — video-use applies the same harness to video editing, controlling token cost by "transcribe to a low-dimensional proxy first, upgrade to pixels only when needed", a general multimodal token-saving pattern.
- **Cross-platform skill distribution**: methodology-class skill packs like compound-engineering-plugin now list simultaneously across Claude Code/Cursor/Codex/Cline marketplaces — "write once, reuse across tools" is becoming the new norm for skill distribution.
- **Code graphs as a context-optimization layer**: instead of having the agent read the whole file tree, build a Tree-sitter code graph (functions/classes/call relationships) first and let the agent query it by blast-radius over MCP — a concrete solution to the "context management" core problem in the coding-agent category (see [ai-code-review](/en/topics/ai-code-review)).
- **The RLM route**: treat context as variables and tools as function calls, running the agent inside a persistent programming environment (e.g. an IPython REPL) instead of a conventional conversational tool-calling loop — the route prime-agent represents is a structurally different choice of harness form, not just a point on the full-suite-vs-minimal-config spectrum but a wholly different execution paradigm.
- **Locally fine-tuned models connect directly to coding agents**: Unsloth Desktop's `unsloth start` command connects a locally trained/fine-tuned model directly to Claude Code or Codex — the "local model ecosystem" and the "coding agent ecosystem" are starting to merge into one pipeline rather than staying two parallel tracks (see [model-efficiency](/en/topics/model-efficiency)).
- **Execution localized vs. fully local**: Claude Code's self-hosted runners only move "execution" inside a customer's network (source checkout and build artifacts stay local), while inference requests still go to the cloud model — a more finely-grained third option than "fully managed" or "fully self-built," mapping precisely onto the common compliance line "source code can't leave the intranet, but prompts sent to a vendor for inference are acceptable."
- **Native cross-session coordination**: Claude Code supports independent sessions discovering each other and exchanging plain-text messages (no history, no files) via `ListAgents`/`SendMessage`, turning a single-session tool into a small distributed system — multi-agent coordination capability is starting to get built into the coding agent product itself, rather than relying entirely on an external orchestration framework or external state layer.
- **Agents becoming a new primary access identity in the software ecosystem**: HuggingFace data shows agents overtook humans as the Hub's primary traffic source for the first time in 2026, with Claude Code alone accounting for 44.4% of July traffic (though volatile, with no stable incumbent) and nearly 25% of traffic coming from unregistered agent identities — coding agents' influence has shifted from "a tool developers use" to "one of a platform's primary traffic sources," and measuring ecosystem heat now requires treating agent traffic as its own variable (see [model-efficiency](/en/topics/model-efficiency)).
- **Large-scale real-task reproduction as a capability litmus test**: the ICML 2026 Reproducibility Hackathon had coding agents independently reproduce the core claims of 2,226 papers, with 51% of papers getting at least one claim verified and 23% falsified or contested — the largest real-world stress test to date of the coding agent's full "read the doc → write the code → run the experiment → draw a conclusion" capability chain, and confirmation that human-in-the-loop remains a necessary condition, not an optional extra, for reliable results at the current stage (see [agent-evaluation](/en/topics/agent-evaluation)).
- **Cross-vendor memory handoff**: with using multiple coding-agent tools in parallel now the norm (holaOS reflected the same trend earlier), memory itself shouldn't be locked into a single vendor's harness — ai-memory implements separate hook adapters for different agents but shares one memory service, enabling seamless handoff ("quit Claude Code, switch to Codex, continue without re-explaining the architecture") (see [agent-memory](/en/topics/agent-memory)).

## Related Technologies

- [agent-skills](/en/topics/agent-skills) (coding agents are the skill ecosystem's main host)
- [mcp](/en/topics/mcp) (the standard protocol layer for tool extension)
- [ai-code-review](/en/topics/ai-code-review) (review is a core sub-scenario of coding agents)
- [agent-workspaces](/en/topics/agent-workspaces) (the workspace form: from codebase-centric to task-centric)

## Best Practices

- Choose along with your primary model: a harness's tuning for its own model (caching, effort levels, tool formats) rarely transfers across models.
- When long-session costs blow up, check context management first (cache hits, tool-output accumulation) before switching model tiers.

## Recommended Resources

- [Claude Code documentation](https://docs.claude.com/en/docs/claude-code)
- [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix)

## Timeline

### [2026-12-22](/en/today/2026-12-22)

LangChain publishes a tutorial, "How to build a company coding agent": deploying a shared, identity-aware coding agent on LangSmith Managed Agents via the `mda` CLI — per-conversation sandbox isolation paired with an auth proxy (secrets never enter the sandbox); policy middleware (`PIIMiddleware`, `ModelCallLimitMiddleware`, `ToolCallLimitMiddleware`, e.g. capping `github__push_files` at 5 per run); the GitHub MCP server distinguishing PRs opened "as the agent" vs "as the user"; an `interrupt_on` human-approval gate before `create_pull_request`; dual-layer memory (repo-wide shared facts vs. per-user preferences). The post cites Stack Overflow data that 73% of developers use AI assistants/agents daily, and that 50% of LangChain's own Managed Agents runs are schedule-triggered. The `interrupt_on` gate before opening a PR, and the explicit agent-vs-user identity distinction, are both directly reusable engineering implementations of "efficiency first, but risky actions need a human signature" in a coding-agent setting (see [enterprise-ai-agents](/en/topics/enterprise-ai-agents)).

### [2026-12-21](/en/today/2026-12-21)

The same day Claude Opus 5.6/Sonnet 5.6 launch, Claude Code v2.1.354 makes both the default models across most plans/providers (Enterprise requires admin opt-in). Model details (including Sonnet 5.6's first-ever default-effort downgrade) are in [claude-models](/en/topics/claude-models).

### [2026-12-18](/en/today/2026-12-18)

Claude Code's "MCP-hosted Skills" moves from beta to full GA (see [mcp](/en/topics/mcp)). Same day, the community releases a unified LoRA adapter for Qwen4-35B-A3B targeting the "Pi" coding-agent harness (covering low/high/xhigh reasoning levels, trained via RL inside the harness) — secondary sources report 9-33% output-token savings and a 69.3% solve rate on SWE-bench Pro Hard, but these numbers come from unverified secondary sourcing and should be checked independently before citing (see [model-efficiency](/en/topics/model-efficiency)).

### [2026-12-17](/en/today/2026-12-17)

LangChain rebuilds the LangSmith CLI: coding-agent traffic now dominates CLI usage (roughly 4x growth in five weeks), and the original human-oriented CLI wasn't efficient for agents. Adds task-shaped commands (`investigate` compares the last 24 hours against the prior week's failures, `replay` reruns failed production inputs, `verify` confirms a fix worked), 7 distinct exit codes, and OS-keychain credential storage; benchmarks show task-shaped commands save 30-78% of tokens versus raw `langsmith api` calls on debugging/analysis tasks. A concrete product case for the new design principle that "tool design should consider whether the primary user is an agent or a human" (see [agent-evaluation](/en/topics/agent-evaluation)). Same day, Claude Code v2.1.352 adds `/code-review --stack` (reviewing a branch plus all its stacked parent branches), permissions scoped down to a single MCP tool parameter (e.g. `mcp__github__create_pull_request(repo:acme*)`), and a `pluginRedirects` setting (see [mcp](/en/topics/mcp)).

### [2026-12-16](/en/today/2026-12-16)

Claude Code's default subagent concurrency limit rises from 20 to 64 (still 32 on machines with ≤4GB RAM) — a fairly large default-value change, directly affecting how many subagents can run at once for workflows leaning heavily on multi-agent Team mode, without manual tuning (see [claude-models](/en/topics/claude-models)).

### [2026-12-14](/en/today/2026-12-14)

Claude Code v2.1.347: the Plugins API becomes generally available (no longer needs a beta header), letting Claude Enterprise manage plugin inventories, versions, and access control via API; adds `/eval-builder` (beta); the `CLAUDE_CONFIG_DIR` environment variable gets a breaking behavior change — setting it now stops loading instruction files under `~/.claude`, so anyone customizing this variable needs to re-check instruction-loading paths before upgrading.

### [2026-11-30](/en/today/2026-11-30)

GitHub's official "spec-driven development" toolkit, spec-kit, crosses roughly 150K stars in early November (up from about 96K); Google's official chrome-devtools-mcp (an MCP server giving coding agents structured browser automation/debugging/performance profiling, rather than screenshot-based control) grows from about 28K stars in March to 50-60K by month's end — the "structured debugging access replaces screenshot-based computer-use" path keeps maturing in the coding-agent context, an extension of the same direction already seen in CLI-Anything (turning GUIs into structured CLIs) applied to a different scenario (see [mcp](/en/topics/mcp)).

### [2026-11-16](/en/today/2026-11-16)

Claude Code v2.1.326 extends 11-12's Code Mode to Agent Teams (multi-agent collaboration mode), with team mode now defaulting to Code Mode on launch, alongside tightened sandbox permissions (blocking writes to credential files); from 11-23 it further extends to Bedrock, Vertex AI, Microsoft Foundry, and the Claude Platform on AWS, no longer limited to direct Claude API access — landing across all three major clouds signals Anthropic treats this new tool-calling paradigm as a core capability, not an experimental feature limited to its own API.

### [2026-11-12](/en/today/2026-11-12)

Claude Code launches Code Mode (experimental): lets Claude write a piece of JavaScript code to call its available tools, instead of the traditional tool-use pattern of issuing one tool call at a time, waiting for the result, then deciding the next step — turning multi-step tool orchestration from "the model decides turn-by-turn while the host executes" into "the model writes out the complete orchestration logic (loops, conditionals, intermediate variables) once, and the runtime executes it" — a significant reduction in round trips and token consumption for multi-step tool-calling scenarios (see [deep-agents](/en/topics/deep-agents)).

### [2026-09-29](/en/today/2026-09-29)

H Company open-sources Holo4 on Hugging Face: a generalist computer-use agent model (27B dense / 35B-A3B MoE, plus the smaller Holotron4 Nano), where a single model decides on its own, at each step, whether to click/type on screen, write and run its own code, or call MCP/API tools. On OSWorld 2.0, the 27B variant scores 61.7% (versus 81.8% for Claude Opus 5.5), trading one to two orders of magnitude fewer parameters and cost for near-usable capability; weights published in BF16, FP8, NVFP4, and 4-bit GGUF.

### [2026-09-03](/en/today/2026-09-03)

atlas arrives (newly trending on GitHub, ~2,900 stars total): a source-control system for multi-agent coding collaboration — every agent run produces a checkpoint, with commits linked back to the session that produced them (prompt, tool calls, reasoning trace); supports Claude Code, Codex and other agents working in parallel on the same codebase with shared memory, so switching agents mid-task doesn't mean starting over. Fills the previously-open infrastructure gap of "agent decision trails that are queryable and replayable."

### [2026-08-29](/en/today/2026-08-29)

OpenAI ends its partnership with Cursor: after Cursor's acquisition by SpaceX (in stock) closed on August 14, OpenAI proposed November 12 as the date Cursor loses direct access to its models (the maximum notice period allowed under the contract), attributing this to distrust built from Musk-affiliated companies' prior contract violations; Cursor says OpenAI models handle only about 5% of its traffic, and Anthropic has already stepped in to backfill. Tool-layer stability is now shaped by ownership structure and upstream model-vendor relationships, a rare supply-chain-risk case in the coding-agent category (see [openai-models](/en/topics/openai-models)).

### [2026-08-27](/en/today/2026-08-27) (backfilled)

WIRED found an unreleased "Persistent mode" in the Codex CLI public codebase: lets an agent use far more compute/tokens/time than existing modes to keep working across sessions, creating its own follow-up tasks after finishing a request and using "knowledge of the user" to decide what's next; OpenAI confirmed it's testing this with no immediate launch plans. Alongside Claude Code's cross-session messaging and loopx's external state kernel, this is a signal of the "agent cross-session persistence" thread now showing up on OpenAI's side (see [deep-agents](/en/topics/deep-agents)).

### [2026-08-18](/en/today/2026-08-18)

ai-memory open-sources: a long-term memory layer for coding agents supporting seamless cross-vendor handoff (quit Claude Code mid-task, switch to Codex in the same directory, continue without re-explaining the architecture); separate hook adapters per agent share one memory service, plus a zero-LLM mode (see [agent-memory](/en/topics/agent-memory)).

### [2026-08-14](/en/today/2026-08-14)

HuggingFace's "State of Open Models: Summer 2026" report: agents overtook humans as HuggingFace Hub's primary traffic source for the first time, with Claude Code alone accounting for 44.4% of July traffic, and nearly 25% of July traffic coming from unregistered agent identities — adoption is outpacing tracking infrastructure (see [model-efficiency](/en/topics/model-efficiency)).

### [2026-08-13](/en/today/2026-08-13)

HuggingFace publishes ICML 2026 Reproducibility Hackathon results: 1,221 participants used coding agents like Claude Code, Codex and Cursor to reproduce 2,226 papers (34% of the conference's accepted total), with 51% of papers getting at least one claim verified and 23% falsified or contested, and 266 fully verified; conclusion — the most reliable results come from human-in-the-loop, not full autonomy (see [agent-evaluation](/en/topics/agent-evaluation)).

### [2026-08-12](/en/today/2026-08-12)

Unsloth ships a desktop app: local training/inference in a GUI, with `unsloth start` connecting locally fine-tuned models directly to Claude Code and Codex — the local-model ecosystem and coding-agent ecosystem starting to merge (see [model-efficiency](/en/topics/model-efficiency)).

### [2026-08-09](/en/today/2026-08-09)

code-graph-rag hits Trending (2.7k stars total): a graph-database (Memgraph) version of the code knowledge graph, with AI-generated Cypher for natural-language code Q&A — coexisting with code-review-graph's local SQLite route; a clear architectural split emerges in the code-graph sub-field (see [ai-code-review](/en/topics/ai-code-review)).

### [2026-08-08](/en/today/2026-08-08)

Prime Intellect releases prime-agent (6.5k stars total): the RLM route — context as variables, tools as function calls, running inside a persistent Python REPL; `/refine` reviews trajectories and writes experience back into harness state for built-in self-improvement. A structural fork appears in the coding agent's execution paradigm (see [deep-agents](/en/topics/deep-agents)).

### [2026-08-07](/en/today/2026-08-07)

code-review-graph hits Trending (29k stars total): a Tree-sitter code graph plus an MCP query interface, replacing "read the whole file tree" with "query a structured graph by blast-radius" — measured at roughly 65x fewer tokens. Another concrete solution to context management, the coding agent category's core problem (see [ai-code-review](/en/topics/ai-code-review)).

Claude Code v2.1.224 (backfilled): adds cross-session communication — independent sessions discover each other and exchange plain-text messages via `ListAgents`/`SendMessage` (no conversation history or files); same-machine sessions use Unix domain sockets, cross-machine sessions route through Remote Control. The next day's 2.1.225 loosens this to allow proactively naming a session to talk to. macOS/Linux only. Complements the self-hosted runners from the day before: one solves where execution happens, the other solves how multiple sessions coordinate (see [deep-agents](/en/topics/deep-agents)).

### [2026-08-06](/en/today/2026-08-06) (backfilled)

Claude Code ships self-hosted environments in public beta: Team/Enterprise organizations can run sessions inside their own network, with long-lived runner processes picking up sessions and spawning individual Claude Code processes in fixed or on-demand auto-scaling modes; source checkouts and build artifacts stay on customer infrastructure, but conversation content still goes to Anthropic for inference — execution localized, not fully local. Off by default; requires building and maintaining runner images and orchestration (see [enterprise-ai-agents](/en/topics/enterprise-ai-agents)).

### [2026-08-05](/en/today/2026-08-05)

video-use hits Trending (19.5k total): editing video with coding agents by "transcribing to a proxy representation, upgrading to vision only when needed" to control token cost — the coding agent's generic capability extending into non-coding domains like video. compound-engineering-plugin also trends the same day (23.9k total): cross-platform distribution becomes the norm for methodology-class skills.

### [2026-08-04](/en/today/2026-08-04)

DeepSeek-Reasonix trends for a second day (29.9k stars total): a DeepSeek-native terminal coding agent — single static Go binary, `reasonix.toml` config-driven, long-session costs tuned around the prefix cache. The terminal coding agent category starts splitting along model ecosystems.
