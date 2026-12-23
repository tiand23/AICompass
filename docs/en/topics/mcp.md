# MCP

## Overview

MCP (Model Context Protocol): an open protocol proposed by Anthropic that standardizes how AI systems connect to external tools, databases, and data sources — "USB-C for AI." Mainstream products like Claude, ChatGPT, and Cursor all support it, making it the current de facto standard for tool integration.

## Why It Matters

Before MCP, every AI application had to write glue code for every tool it connected to (the M×N problem); MCP turns it into M+N — a tool vendor writes one MCP server, and every MCP-supporting client can use it immediately. It's now the lower layer of the "two-layer protocol stack" consensus: **MCP handles vertical tool integration, A2A handles horizontal agent connection**.

## Core Concepts

- **Server / Client architecture**: the tool side implements an MCP Server (exposing three primitives — tools, resources, prompts); the AI application connects as a Client.
- **Transport**: local stdio and remote HTTP (which can carry auth) — remote MCP is the dominant form for enterprise integration.
- **Tool discovery and on-demand loading**: clients can search/lazily load tool schemas, easing the context footprint of large toolsets.
- **The security surface**: an MCP Server is a new attack surface — tool-description injection, privilege escalation; enterprise deployments need server allowlisting and permission minimization.
- **Provenance correctness is a separate verification dimension**: when an MCP agent stitches together the results of multiple tool calls to answer, traditional fact-checking methods (RAGAS faithfulness, MiniCheck, etc.) only judge "is the claim supported somewhere in the evidence pool," not "is the specific cited source actually the one that supports it." This kind of "cross-source confusion" error slips through and needs dedicated checking that aligns the "claimed source" with the "actually routed-to source" (the ProvenanceGuard approach — see [agent-evaluation](/en/topics/agent-evaluation)).

## Related Technologies

- [a2a](/en/topics/a2a) (the horizontal layer of the protocol stack)
- [agent-skills](/en/topics/agent-skills) (MCP connects tools, skills pack in the know-how to use them)
- [agent-frameworks](/en/topics/agent-frameworks) (mainstream frameworks now all build in MCP support)
- [agentic-safety](/en/topics/agentic-safety) (tool permissions are core to agent safety)

## Best Practices

- Build "few but well-made" MCP servers inside an enterprise first: one server per domain, permissions minimized — this beats exposing your entire internal API surface in one go.
- Treat an MCP server as a production service: auth, audit logging, and rate limiting are all non-negotiable.

## Recommended Resources

- [Official MCP documentation](https://modelcontextprotocol.io/)
- [A guide to six agent protocols (MindStudio)](https://www.mindstudio.ai/blog/six-agent-protocols-ai-builders-2026)

## Timeline

### [2026-12-18](/en/today/2026-12-18)

Anthropic adds support for MCP tools returning images (beta): Claude can now receive images returned by MCP tools, not just text/structured data. Same day, Claude Code's "load Skills from MCP servers" (launched 11-25) reaches full GA — confirming that the "MCP servers provide both tools and matching Skills" distribution model is mature enough to rely on, another milestone in the convergence of the MCP and Skills distribution paths (see [agent-skills](/en/topics/agent-skills)).

### [2026-12-17](/en/today/2026-12-17)

Claude Code adds permissions scoped down to a single MCP tool parameter (e.g. `mcp__github__create_pull_request(repo:acme*)` only allows a specific repo prefix) — sinking the granularity of MCP tool-call permissions from "allow/deny the whole tool" to "allow this tool only under these parameter conditions," directly usable fine-grained control for enterprise-governance scenarios like "only allow opening PRs against a specific repo" (see [coding-agents](/en/topics/coding-agents)).

### [2026-11-30](/en/today/2026-11-30)

Google's official **ChromeDevTools/chrome-devtools-mcp** (an MCP server that gives coding agents structured browser automation/debugging/performance-profiling access, rather than screenshot-based browser control) grows its star count steadily from ~28K in March to ~50-60K by late November — a maturing example, within the MCP ecosystem, of "structured debugging access replacing screenshot-based computer-use" for coding agents, extending the same idea already seen in the 10-14 entry on CLI-Anything (turning a GUI into a structured CLI) (see [coding-agents](/en/topics/coding-agents)).

### [2026-11-25](/en/today/2026-11-25)

Claude Code adds "load Skills from MCP servers" in public beta — an MCP server can now directly expose Skill definitions for Claude Code to use, bridging the two previously separate distribution paths of MCP (the tool protocol) and Skills (packaged capability/know-how), reducing the common gap of "the tool exists, but nobody knows how to combine it into a workflow" (see [agent-skills](/en/topics/agent-skills)).

### [2026-11-19](/en/today/2026-11-19)

LangChain ships the **LangSmith Tool Gateway** in public beta: it centralizes the credentials, identity, and access permissions behind every agent tool call — supporting registration of any MCP server by URL or built-in connectors (Google/Microsoft/Salesforce/GitHub/Linear/Exa/Tavily); "tool kits" that bundle huge numbers of tools into one searchable MCP URL; two auth modes ("as the user" via Okta/Entra ID, and "as the agent"); deny policies and sensitive-action approval policies; and per-call tracing (without storing sensitive payloads). It's compatible with any MCP client, a direct product response to October's MCP-ecosystem pain points (a dense run of security advisories, a hosting vendor exiting), and one of the governance-layer foundations for the 12-09 LangSmith Managed Agents (see [cloud-agent-platforms](/en/topics/cloud-agent-platforms)).

### [2026-10-19](/en/today/2026-10-19)

**MCP's turbulent October**: the official MCP GitHub organization discloses 31 security advisories between Oct 1-28 (including two critical MCP Inspector vulnerabilities, patched in 1.0.3+); GitHub's own MCP Server ships 2.0.0, adding structured outputs/output schemas; third-party hosting provider Smithery shuts down its hosted MCP service on 10-31. Together these three events sketch a stage where "the protocol is expanding fast, but implementation-layer security-flaw density is rising and the hosting business layer hasn't yet matured."

### [2026-10-14](/en/today/2026-10-14)

HKUDS/CLI-Anything hits GitHub Trending (~52K stars total): a 7-phase automated pipeline that generates, for any open-source GUI app (GIMP, Blender, Inkscape, OBS Studio, and more), an "agent-native" CLI with a REPL mode, JSON output, and a `SKILL.md` — letting an agent issue structured commands and read deterministic feedback instead of recognizing a UI from screenshots; compatible with OpenClaw, Claude Code, Codex, and other SKILL-spec agents, unified under a `skills/` directory. It's another, more deterministic path to the long-standing problem of "how does an agent operate software built for humans" — replacing screenshot-and-click computer-use with a structured CLI interface (see [agent-skills](/en/topics/agent-skills)).

### [2026-10-09](/en/today/2026-10-09)

`rea` (an MCP server + CLI) spikes +54,706 stars in a single day, ~186K total over two days — wiring professional reverse-engineering tools like Ghidra and IDA Pro behind a coding agent, analyzing native binaries/Electron/.NET/APKs/websites without source code and explaining how a feature works, with an evidence chain and recreation steps. It's a high-heat example of MCP connecting a "professional toolchain" rather than just a "data source/API" to an agent (see [agent-skills](/en/topics/agent-skills)).

### [2026-09-29](/en/today/2026-09-29)

A paper proposes ProvenanceGuard: it consumes MCP call records carrying stable tool IDs/source IDs/raw outputs, decomposes an answer into atomic claims, routes each one to the specific source evidence that's supposed to support it, then checks whether the "claimed source" matches the "source it was actually routed to" — outputting a per-claim verdict plus an overall pass/block decision. It's the first approach to systematize "is the citation pointing at the right source" as its own independent verification dimension, a blind spot that MCP's spread will only magnify (see [agent-evaluation](/en/topics/agent-evaluation)).

### [2026-08-29](/en/today/2026-08-29)

three.ws open-sources: its official registry includes 72 MCP servers, part of its "multi-endpoint distribution" capability — letting the same agent instance (including an embodied 3D presence and an on-chain payment identity) be reached directly through an MCP client, a large-scale example of the MCP protocol applied at the distribution layer (see [agent-frameworks](/en/topics/agent-frameworks)).

### [2026-08-03](/en/today/2026-08-03)

Agent-Reach hits Trending (+659/day, 64.7K total) — a "CLI-capability layer" approach complementary to MCP's protocol-based one: reusing off-the-shelf CLI tools plus a primary-method/fallback-list router, solving tool-availability maintenance in the face of anti-scraping measures and interface churn.

### 2026-07-28

Topic created. Current state: MCP is the de facto standard for tool integration, with full support across mainstream clients (Claude/ChatGPT/Cursor) and mainstream frameworks; the "MCP+A2A two-layer stack" has become the default enterprise agent architecture.
