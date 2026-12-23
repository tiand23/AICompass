# Claude Models

## Overview

Anthropic's Claude model family. Current tiers: the flagship Opus line (latest: Opus 5.6); the balanced Sonnet (latest: Sonnet 5.6); the higher Mythos class (latest: Fable 5.2 / Mythos 5.2, positioned above Opus — same underlying model, different safeguard levels, with Fable generally available to everyone and Mythos restricted to trusted organizations verified through the Cyber/Life Sciences verification programs); and the lightweight Haiku. Available via the Claude API, Amazon Bedrock, Google Vertex AI, Microsoft Foundry, and Google Cloud (Anthropic's own managed offering).

## Why It Matters

Claude is one of the mainstream model choices for agent and coding workloads. Every update to the model line — context windows, the effort mechanism, pricing, breaking changes — directly affects model selection, cost, and migration work for LLM applications.

## Core Concepts

- **Effort levels**: five levels (`low` / `medium` / `high` / `xhigh` / `max`), the primary steering control from Opus 5 onward, replacing much manual prompt tuning; `max` is for capability-critical work.
- **Thinking**: extended thinking. On by default on Opus 5; cannot be disabled at effort `xhigh`/`max` (returns 400); always on and fully non-disableable from Opus 5.5; from Sonnet 5.5, effort `high` and below must use `thinking: {"type": "between_tools"}` in place of the old `"disabled"` — "adaptive thinking on by default, not fully disableable" is spreading from the Opus tier into a unified policy across both Opus and Sonnet.
- **Context & output**: Opus 5 supports a 1M-token context window (default and maximum) and 128k max output; Opus 5.5 keeps the same spec.
- **Cross-account isolation**: from Sonnet 5.5, thinking blocks only work within the account that produced them or a linked account — a new boundary to watch for multi-tenant/multi-account orchestration.
- **Fast mode**: runs Opus-tier models with faster output (no downgrade to a smaller model); supported models change across generations (removed for 4.7 — use 4.8 / 5).
- **Local-session compliance auditing**: the Compliance API can retrieve full transcripts of Cowork/Claude Code sessions running on a user's own machine (`GET /v1/compliance/apps/sessions/local` and related endpoints), extending enterprise agent observability from "pre-inference blocking" (Inference Hooks) to "after-the-fact audit."
- **Introductory price made permanent**: Sonnet 5's introductory pricing ($2/$10 per MTok) is now the long-term standard price, with the planned increase cancelled — a pricing strategy that trades a stable price for a long-term usage commitment.

## Related Technologies

- Claude Code (not yet documented here)
- Claude Managed Agents (hosted agent runtime)
- Amazon Bedrock / Vertex AI / Microsoft Foundry (third-party hosting channels)

## Best Practices

- When migrating to Opus 5, check two things: calls combining `thinking: disabled` with high effort (will 400), and any dependency on Opus 4.7 fast mode (removed).
- Tune the quality/cost/latency trade-off with effort rather than by switching models.

## Recommended Resources

- [Claude Platform Release Notes](https://platform.claude.com/docs/en/release-notes/overview)
- [What's new in Claude Opus 5](https://platform.claude.com/docs/en/about-claude/models/whats-new-opus-5)
- [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)

## Timeline

### [2026-12-22](/en/today/2026-12-22)

Messages API adds Resumable Messages (beta): a response truncated by `max_tokens`, timeout, or a pause can now resume via a resumption token instead of restarting the entire request — a direct complement to 12-09's async tool calling, the two together making long-running agent requests more resilient at the network/timeout layer.

### [2026-12-21](/en/today/2026-12-21)

Claude Opus 5.6 (`claude-opus-5-6`, $4/$20 per MTok) and Claude Sonnet 5.6 (`claude-sonnet-5-6`, $2/$10 per MTok) launch, both with a 1M-token context window, available via the Claude API, Bedrock, Claude Platform on AWS/GCP (both managed options), and Microsoft Foundry (not yet on Bedrock's Mantle endpoint). Opus 5.6 requires 30-day data retention (ZDR-eligible orgs excepted). **Sonnet 5.6 defaults to `medium` thinking effort (5.5 defaulted to `high`) — the first time this knowledge base has recorded a flagship model's default thinking effort being DOWNGRADED rather than raised or held** — possibly signaling the Sonnet tier's capability has improved enough that maxing out default effort is no longer necessary, or a new cost/latency-vs-quality tradeoff; worth watching whether future generations continue this direction. A new stop reason `schema_enforcement_failed` is added (for structured-output/strict-tool-call failures). **Breaking changes**: code that edits the system prompt/tool list/earlier messages, or reads thinking-summary timing information, may break after upgrading. Opus 5.6 on Google Cloud supports Fast mode (at a premium). Same day, Claude Code v2.1.354 makes Opus 5.6/Sonnet 5.6 the default models across most plans/providers (Enterprise requires admin opt-in; see [coding-agents](/en/topics/coding-agents)).

### [2026-12-18](/en/today/2026-12-18)

TLS is moving to P-384 keys, with a future requirement for TLS 1.3 — clients still pinned to TLS 1.2 without P-384 need to upgrade ahead of time, a classic "easy to overlook, then suddenly can't connect" infrastructure breaking change. Same day, MCP tool image returns enter beta (see [mcp](/en/topics/mcp)).

### [2026-12-17](/en/today/2026-12-17)

Anthropic publishes Claude Conjectures: an open catalog of several hundred AI-generated biology hypotheses produced by Claude agents working with Anthropic's molecular biology team (drawn from public genomics data, curated over roughly two months from tens of thousands of candidates), paired with up to $100M in grants (roughly $120K cash + $100K in Claude credits per project) for outside scientists to verify them; 4 hypotheses already have preliminary lab evidence. Appearing the same week as 12-15's LangChain Deep Agents protein-design case, these are two parallel "AI-driven science" landing modes — generating hypotheses plus funding verification vs. directly generating candidate solutions (see [deep-agents](/en/topics/deep-agents)).

### [2026-12-16](/en/today/2026-12-16)

Anthropic ships several platform/tooling updates the same day: a Rust SDK beta (`cargo add anthropic`, supporting typed requests/streaming/structured outputs/OTel tracing, with possible breaking changes before 1.0); OpenTelemetry export reaches full GA (no longer needs a beta header); a "Sign in with Claude" beta (OAuth-style sign-in for third-party apps/connectors). Same day, Claude Code's default subagent concurrency limit rises from 20 to 64 (still 32 on machines with ≤4GB RAM, overridable via `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`) — directly affecting how many subagents can run at once for workflows that lean heavily on multi-agent Team mode (see [coding-agents](/en/topics/coding-agents)).

### [2026-12-09](/en/today/2026-12-09)

The Messages API adds async tool support: slow-running tool calls can return `status: "running"` first, instead of holding the whole request open until completion — a basic extension to the synchronous tool-calling model, covering genuinely long-running operations (long batch jobs, external approval workflows) without having to simulate asynchrony through polling or client-side request splitting. Same day: the Admin API adds IP-allowlist management, and Security Center reaches formal GA for Enterprise.

### [2026-11-23](/en/today/2026-11-23)

Claude Opus 4.5 is announced for retirement, service ending 2027-01-22, continuing the roughly two-month cadence seen with Sonnet 4.5's retirement. Same day, Claude Code's Code Mode (see the [coding-agents](/en/topics/coding-agents) 11-12 entry) extends to the Claude Platform on Bedrock/Vertex/Foundry/AWS.

### [2026-11-09](/en/today/2026-11-09)

Claude Fable 5.2 and Claude Mythos 5.2 launch: positioned as the tier above Opus 5.5, with Fable generally available and Mythos still restricted to trusted organizations verified through the Cyber/Life Sciences verification programs. Pricing holds at $8/$40 per million tokens (input/output); fast mode (up to 2.5x faster output) runs $16/$80. Output is roughly 30% faster than the 5.1 generation. Key benchmarks: FrontierCode 2.0 scores 49.1% (vs. Fable 5.1's 32.4%, Opus 5.5's 45.5%, GPT-6 Astra's 42.8%, and Gemini 4 Carbon's 41.1%); OSWorld 2.1 scores 89.3%; Humanity's Last Exam (with tools) scores 74.2%. At High effort, Fable 5.2's coding score can match Opus 5.5's best result at roughly half the cost — continuing the strategy of using effort tiers rather than model swaps for selection. **Breaking changes**: a failed prefix check now returns a direct 400 when `prefix_mismatch_behavior` isn't set; the legacy `computer_20251124` tool returns 400 outside Bedrock; the Advisor tool only accepts Fable/Mythos 5.2 as advisors; thinking blocks are dropped across a model switch; 30-day data retention is required.

### [2026-10-22](/en/today/2026-10-22)

Claude models arrive on Google Cloud ("Claude Models on Google Cloud"): Anthropic's own managed offering, billed through the GCP Marketplace, distinct from the earlier Vertex AI integration — continuing the "multi-cloud distribution" strategy with another channel alongside Bedrock, Vertex AI, and Microsoft Foundry (see [cloud-agent-platforms](/en/topics/cloud-agent-platforms)).

### [2026-10-21](/en/today/2026-10-21)

Anthropic ships a new API major version, `2026-10-21`, alongside major-version bumps across the entire client SDK line — Python 2.0.0, TypeScript 1.0.0, C# 13.0.0, Go 2.0.0, Java 3.0.0, PHP 1.0.0 (new), Ruby 2.0.0, and the `ant` CLI 2.0.0 — all relicensed from MIT to Apache 2.0. Apache 2.0 carries an explicit patent grant, friendlier to enterprise legal review; nearly every language's SDK bumping its major version the same day signals a batch of cross-language breaking interface changes, so check each language's changelog individually before upgrading.

### [2026-10-09](/en/today/2026-10-09)

Claude Managed Agents previews Dynamic Workflows (requires the `managed-agents-2026-04-01` beta header): for tasks involving many similar items (reviewing hundreds of documents, say), the agent itself can write a workflow program — scheduling multiple agents across phases, running them in parallel, and merging each phase's results; the workflow executes server-side as a background workflow run, tracked through `workflow_run.*` events. Enabled by setting `multiagent` to `{"type": "multiagent_20261001", "workflows": {"type": "enabled"}}`. A step in Managed Agents' evolution from "a single agent plus tools" toward "an agent that generates and hosts the execution of its own multi-agent orchestration program" — delegating the generation of the orchestration logic itself to the agent (see [deep-agents](/en/topics/deep-agents)).

### [2026-10-07](/en/today/2026-10-07)

Claude Haiku 5.5 launches: 1M-token context window, 128K max output, adaptive thinking driven by the effort parameter, available via the Claude API, Amazon Bedrock, Claude Platform on AWS/Google Cloud, and Microsoft Foundry. Breaking changes migrating from Haiku 4.5: manually specifying a thinking budget (`budget_tokens`) now returns a 400 error, adaptive thinking is on by default and responses may start with a `thinking` block. All three Claude tiers (Opus/Sonnet/Haiku) complete their 5.5-generation refresh within one month. Same day: Sonnet 5.5's prompt-cache read price drops from $0.20 to $0.10/million tokens (0.05x base input, down from 0.1x); the Python/TypeScript SDKs add beta wrapper classes for the browser-use and computer-use tools; Max/Team subscriptions gain monthly API credits; Managed Agents add an `allowed_hosts` network allowlist and an anti-exfiltration URL provenance restriction — `web_fetch` now only fetches URLs that already appeared in the current session's user message text (see [agentic-safety](/en/topics/agentic-safety)).

### [2026-09-30](/en/today/2026-09-30)

Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929`) is announced for retirement, service ending 2026-11-30, with migration recommended to the just-released Sonnet 5.5 — a two-month migration window typical of recent model retirements.

### [2026-09-28](/en/today/2026-09-28)

Claude Sonnet 5.5 launches: at effort `high` and below, use `thinking: {"type": "between_tools"}` in place of the old `"disabled"`; the `tool_choice` types `any`/`tool` now return 400; the legacy computer-use tool `computer_20251124` is no longer accepted on the Claude API/Google Cloud; the Advisor tool no longer accepts Opus 4.8, 4.7, or Sonnet 5 as advisors; thinking blocks are scoped to the account that produced them or a linked account. Follows Opus 5.5 on 09-22, completing a same-generation refresh of both the Opus and Sonnet tiers within one week.

### [2026-09-22](/en/today/2026-09-22)

Claude Opus 5.5 launches: a default-and-maximum 1M-token context window, 128K max output, adaptive thinking always on and non-disableable (`thinking: disabled` returns 400); priced at $4/$20 per million tokens; available simultaneously via the Claude API, Amazon Bedrock, Claude Platform on AWS/Google Cloud, and Microsoft Foundry. Breaking changes: `tool_choice` types `any`/`tool` now return 400; the computer-use tool requires the upgraded `computer_toolset_20260801`. Same day: Fast Mode research preview (Opus 5.5 only) and Inline Tools beta (tools definable mid-conversation in a system message), and the same-day arrival on Microsoft Foundry (see [cloud-agent-platforms](/en/topics/cloud-agent-platforms)).

### [2026-09-17](/en/today/2026-09-17)

Anthropic opens the Life Sciences Verification Program (LSVP) beta: verified teams can lift Fable-series default blocks on drug discovery/research biology/clinical development/manufacturing, through a team-wide annual Standard Use tier and a project-scoped 6-month High-risk Use tier (removing all life-science blocking entirely for Opus 5/Sonnet 5); enforcement shifts from real-time per-request blocking to offline behavioral-pattern monitoring, with data retained 30 days — the formal productization of the life-sciences access program previewed on 08-27 (see [agentic-safety](/en/topics/agentic-safety)).

### [2026-09-01](/en/today/2026-09-01)

Claude Fable 5.1 and Claude Mythos 5.1 released: Terminal-Bench-Science 0.1 rose from Fable 5's 24.7% to 52.6% (more than doubling); on Terminal-Bench 4.0 coding, Fable 5.1 scores 55.8% (Fable 5: 42.0%, Opus 5: 52.3%), with Mythos 5.1 reaching 60.9% under its looser safeguards; GDPval-AA v2 knowledge-work score is 1,853 (Opus 5: 1,824). Cache-read cost drops 75%, cutting overall cost roughly 25% for typical workloads and up to 45% for highly agentic ones, base pricing unchanged at $10/$50 per million tokens; cybersecurity false positives drop 60%. Defaults to a 1M-token context window, 128k max output, always-on adaptive thinking; generated content carries a watermark and C2PA Content Credentials; both require 30-day data retention. Enterprise Frontier Safeguards also launched the same day (see [agentic-safety](/en/topics/agentic-safety)).

### [2026-08-27](/en/today/2026-08-27)

Anthropic previews the Model Hardware Standard (MHS): a shared spec letting agents safely operate lab/manufacturing equipment in parallel, model-agnostic and accessed via standard protocols like MCP, compressing device integration from weeks/months to hours (see [agentic-safety](/en/topics/agentic-safety)). Same day, Anthropic announces 10,000 free/discounted Claude Team seats for scientists, building on Claude Science (launched 06-30), plus a government-partnered access program opening Mythos-class models to life-sciences researchers — science becoming a second major product focus alongside enterprise agents.

### [2026-08-26](/en/today/2026-08-26)

Compliance API session-related endpoints (Cowork, Claude Code) reach formal GA; local-session retrieval now also covers full transcripts of Claude Science and Claude for Microsoft 365 (Excel/PowerPoint/Word/Outlook) sessions, in beta for Claude Enterprise — compliance auditing spreading in step with Claude's growing product surface.

### [2026-08-20](/en/today/2026-08-20)

Claude Python SDK v1.0 released: HTTP layer migrates from `httpx` to `httpx2`, a maintained API-compatible fork; removes long-deprecated surface including the legacy Text Completions API; requires Python 3.10+ — a debt-clearing major release, breaking for integrations still on old patterns.

### [2026-08-19](/en/today/2026-08-19) (backfilled)

Claude API adds a browser-use tool (`browser_toolset_20260801`, operating inside the browser viewport and reading the accessibility tree rather than screenshots), the computer-use tool reaches GA, and Managed Agents' self-hosted sandboxes gain memory-store attachment (see [agent-sandboxes](/en/topics/agent-sandboxes) ・ [agent-memory](/en/topics/agent-memory)).

### [2026-08-11](/en/today/2026-08-11)

Compliance API gains local-session retrieval endpoints: full transcripts of Cowork/Claude Code sessions running on a user's own machine, beta for Claude Enterprise. Together with Inference Hooks (shipped 08-05), this closes the loop between pre-inference blocking and after-the-fact audit (see [agentic-safety](/en/topics/agentic-safety)).

### [2026-08-10](/en/today/2026-08-10)

Claude Sonnet 5's introductory price ($2/$10 per MTok) becomes the long-term standard price; the planned 2026-09-01 increase to $3/$15 is cancelled — a signal of converging certainty on flagship-model pricing.

### [2026-08-07](/en/today/2026-08-07)

Fable 5's biology-safety classifier retrained: rewrote the classification "constitution," added benign-use carve-outs, retrained on expert feedback and updated data — biology-related false-positive blocks down ~85%; virology/toxicology/molecular-design requests still blocked and routed to Opus 5. Dual-use guardrails moving from blanket restriction to fine-grained "rule refinement + data feedback" calibration. Same day, Managed Agents ships hard session-budget caps, Advisor models, `inference_geo` data-residency control, and GitHub-repo-loaded skills (see [cloud-agent-platforms](/en/topics/cloud-agent-platforms)).

### [2026-08-05](/en/today/2026-08-05)

Claude Enterprise ships Inference Hooks (beta): a real-time allow/deny verdict from an organization's security server before governed prompts run, across claude.ai/Cowork/Claude Code (see [agentic-safety](/en/topics/agentic-safety)). Same day, Claude Opus 4.1 is formally retired — requests now return an error; migrate to Opus 5.

### [2026-08-01](/en/today/2026-08-01)

Dreams (research preview) in Managed Agents now supports Opus 5 (see [cloud-agent-platforms](/en/topics/cloud-agent-platforms)).

### [2026-07-24](/en/today/2026-07-24)

Claude Opus 5 released: 1M context (default and max), 128k output, thinking on by default, $5/$25 pricing unchanged from Opus 4.8; the five-level effort ladder becomes the primary control; breaking changes — thinking cannot be disabled at high effort, Opus 4.7 fast mode removed. Same day: mid-conversation tool changes entered beta (change tools between turns while preserving the prompt cache), and `fallbacks` gained a `"default"` mode.

### [2026-07-22](/en/today/2026-07-22)

Claude Managed Agents updates: effort in agent model configuration; webhooks covering environment / memory store lifecycle; session creation with `initial_events` that seeds and starts the loop; `version` now optional on updates (optimistic concurrency); thread-level event streams support event deltas.
