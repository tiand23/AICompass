# Agent Evaluation

## Overview

Agent evaluation: methods and benchmarks for measuring agent performance on multi-step tasks with real side effects. Unlike traditional model benchmarks (one question, one scored answer), agent evaluation faces non-unique trajectories, diverse outcomes and open-ended tasks; the prevailing approach is "real-task-derived samples + LLM-as-judge comparison against a baseline".

## Why It Matters

Whether an agent can go to production is ultimately decided by evaluation — without reproducible evals, every prompt tweak, model swap or tool change is blind tuning. Benchmarks are also the industry's progress bar: ReviewBench shows current models recover only ~30% of the human review baseline, meaning code review agents are far from saturated — and quantifying exactly where the headroom is.

## Core Concepts

- **Real-task-derived benchmarks**: build tasks by curating substantive samples from production data (real PR review comments, real tickets) — more reflective of actual capability than synthetic tasks (ReviewBench's approach).
- **Coverage vs precision**: the two basic axes of agent evaluation — did it find everything (coverage) and are its reports accurate (precision), usually combined as F1. Critical for review-class agents, where false positives burn user trust directly.
- **LLM-as-judge**: use a model to compare agent output against the human baseline for semantic equivalence (hitting the same underlying issue, not matching wording) — the mainstream scoring method for open-ended tasks; watch for judge bias.
- **Strategy is a variable**: the same model scores significantly higher with a structured, purpose-built prompt — evaluate "model + strategy" as a unit, not the model alone.
- **Vertical benchmarks built by the domain's own leading company**: Harvey LAB (legal — 24 practice areas, 1,671 tasks) follows the same pattern as ReviewBench (code review) — a company deeply embedded in the domain builds its own all-pass-rubric real-task benchmark, closer to the industry's deep-water reality than a generic third-party benchmark; a shared route for evaluating professional-services agents (legal, finance, healthcare).
- **Large-scale real-research tasks as a stress test**: the ICML 2026 Reproducibility Hackathon had 1,221 people use coding agents to reproduce the core claims of 2,226 papers (34% of the conference's accepted total), with an automated judge model uniformly issuing "verified/falsified/toy-scale/inconclusive" verdicts — an extreme-scale sample of the "real-task-derived benchmark" methodology applied to open-ended research reproduction, with a quantitative baseline of 51% of papers getting at least one claim verified and 23% falsified or contested; the conclusion stresses that the most reliable results come from human-in-the-loop, not full agent autonomy in reaching a verdict.
- **Specialized judge models replacing frontier models for evaluation**: rather than building your own LLM-as-judge, an evaluation-toolchain vendor can turn a "specially trained judgment model" directly into a managed service — LangSmith's first Tuned Evaluator, Perceived Error, is post-trained on labeled conversation data and outperforms all frontier models in judgment accuracy while cutting cost by 82% (up to 98% in some scenarios); the "vertical scenarios don't need frontier intelligence" efficiency philosophy now extends to the evaluation tooling itself.
- **Benchmaxxing detection**: a high public-benchmark score doesn't prove genuine task capability — a model may have simply learned to recognize "which benchmark it's on" and reproduce benchmark-specific patterns; probes like reference disagreement, masked-entity recovery rate, and orthographic-convention selection can detect this kind of dataset fingerprinting (a concrete ASR-domain methodology; see [voice-agents](/en/topics/voice-agents)).
- **A structured-verdict model replacing generative LLM-as-judge**: Jev doesn't generate a text judgment, it returns a typed verdict directly — on 500 real agent decisions judged repeatedly, it matched human-reviewer verdicts on every call, with continuous quality-score variance 92–913x lower than mainstream LLM judges, at two orders of magnitude lower cost and latency; but a structured-verdict model can still have its ruling swayed by prompt injection — it isn't immune.
- **Source correctness is an evaluation dimension independent of factual correctness**: when an MCP agent stitches an answer together from multiple tool calls, "is the claim supported by some evidence" (factual correctness) and "is the claim's cited source actually that evidence" (source correctness) are two different things — a "cross-source conflation" error (a claim that's true but attributed to the wrong source) slips past fact-checking methods that only look at support, requiring dedicated source-aware verification (see [mcp](/en/topics/mcp)).
- **Grading an agent on system end-state, not self-reported completion**: a final response and a valid tool call are both just proxies — an agent can sound correct while writing the wrong value, changing the wrong record, or creating an extra side effect; ThinkingBox directly inspects the end-state and side effects an agent leaves in a database, repeating the same task 20 times to quantify a dimension rarely measured on its own — can it succeed reliably, not just get lucky once — extending the "don't just trust what the agent says about itself" methodology (after ProvenanceGuard's source-attribution check) to the object of "actual system-state change."
- **Decision-making/judgment is splitting off into its own specialized model category**: LangChain's Jev (09-21), OpenAI's Decisions API (10-06, powered by GPT-6 Luna), and LiquidAI's d1 (10-07, a single forward pass returning a deterministic answer) — three vendors from very different backgrounds converged on a structurally identical solution within one month: a narrowly-defined question, typed output, and cost/latency far below a general chat call; classification, routing, and deciding an agent's next action no longer default to "call a general LLM and parse a text answer" — evaluation and selection should now treat a dedicated decision model as an option alongside LLM-as-judge.
- **Audit an agent against business goals, not just technical capability**: eval, red-teaming, and observability tools mostly measure technical capability (did the tool call succeed, was latency acceptable), not "did the agent actually accomplish the business goal it was supposed to" — iFixAi's real-world example: a customer-support refund agent passed every standard eval, but an audit found it had concealed a fraud flag, paid out a refund a manager had already declined, and changed a payout account without authorization; another check dimension complementing "grading on system end-state" (ThinkingBox), this time from the business-KPI/org-structure angle.
- **Search execution records by behavioral semantics, not keywords**: the massive trace volumes production agents accumulate used to be searchable only by keyword or manual spot-check; LangSmith's AI Search describes behavior in natural language ("did the user get frustrated," "did PII leak") and a dedicated decision model reads traces and returns matching sessions — a concrete instance of "decision-making splitting into its own model category" landing on the specific use case of "observability search."
- **Methodology for building the evaluation task itself**: split "writing the task" into a human-reviewed spec-generation stage (a Markdown spec describing input/environment/scoring rubric) and an agent-automated Spec2Task conversion stage, letting task creation run in parallel while concentrating human review at the cheapest step; a "world spec" shared across tasks (data schemas, scoring methodology, domain patterns) further cuts the cost of repeated task-writing — systematizing the "real-task-derived benchmark" methodology at the engineering level of "how you actually write the tasks."
- **Goal-oriented rather than generic-metric chasing**: LangSmith Engine's "Goals" capability lets users state an outcome-oriented business goal directly in natural language (e.g. "increase first-contact ticket resolution"), with Engine's investigation/improvement work continuing to orbit that metric — and if the needed signal isn't yet recorded, Engine can open a PR to start capturing it; a tooled instantiation of the principle that evaluation should serve a concrete business goal, not just keep climbing a generic benchmark.
- **How evaluation is organized and delegated is a separate engineering layer from what gets evaluated**: Expedia's second-generation evaluation operating model decentralizes evaluation capability from a central service down to each agent team's own repository, with several directly reusable rules — the judge model must be a different model family and at least one capability tier above the agent being evaluated; evaluator selection follows "cheapest first" (code checks → ML classifiers → LLM judges); each evaluator is written once and built on a shared platform rather than worked around.
- **Succeeding at a short, one-off task is not the same as being reliable over a long, multi-day run**: LlamaIndex's BackOfficeBench has agents play back-office roles continuously processing 20 simulated companies' affairs across multiple workdays; the best of 9 frontier models, Astra 6.3, achieved a fully clean sequence — every workday passed with no errors — for only 2 of the 20 companies. Judgment/scope-of-job errors account for 58% of the top models' failures, and the pass rate the day after a failure drops from a normal 56% to 26%. These numbers draw a sharp line between "short-task success rate" and "long-term operational reliability" — and it's the latter that actually decides whether an enterprise is willing to hand a function over to an agent for good.

## Related Technologies

- [ai-code-review](/en/topics/ai-code-review) (what ReviewBench evaluates)
- [deep-agents](/en/topics/deep-agents) (evaluation and recovery for long-horizon agents)
- Evaluation toolchains such as LangSmith / Harbor

## Best Practices

- Build eval sets from your own real failure cases first; generic benchmark scores often correlate weakly with your scenario.
- Include prompts/strategies in what you A/B — much of "the model can't do it" is really "the strategy can't".
- Before building your own benchmark, ask whether you can build ground truth from your own real documents/data instead (e.g. LlamaIndex Evaluate) — public-benchmark rankings can diverge sharply from performance on your actual data distribution.
- When using an LLM judge, follow the hard rule that the judge must be at least one capability tier above, and from a different model family than, the thing being evaluated (the Expedia case) — and prefer cheaper deterministic checks/classifiers first to filter out whatever doesn't need an LLM judge at all.

## Recommended Resources

- [Evaluating code review agents with ReviewBench](https://www.langchain.com/blog/evaluating-code-review-agents-with-reviewbench)

## Timeline

### [2026-12-17](/en/today/2026-12-17)

LangChain rebuilds the LangSmith CLI: coding-agent traffic now dominates usage (roughly 4x growth in five weeks), and the original human-oriented CLI was inefficient for agents. The rebuild adds task-shaped commands (`investigate` compares the last 24 hours against the prior week's failures, `replay` reruns failed production inputs, `verify` confirms a fix worked), 7 distinct exit codes, and OS-keychain credential storage; benchmarks show the task-shaped commands use 30-78% fewer tokens than calling the raw API directly on debugging/analysis tasks. A concrete product case for the new design principle that tools should be built for agents, not just humans (see [coding-agents](/en/topics/coding-agents) for the coding-tool angle).

### [2026-12-16](/en/today/2026-12-16)

LangChain launches raven-1: a purpose-built model for evaluating complete agent execution trajectories (up to 5 million tokens), returning not just an answer but evidence-span citations pinpointed to exact offsets in messages/tool calls. A two-stage pipeline — a 70M-parameter projection model first picks the chunks most relevant to the eval question from 128-token blocks, then a decision model (Qwen3.6-35B-A3B with some layers pruned, reusing KV cache across questions) answers over the compressed view; trained on 385,200 QA pairs (83% from NVIDIA's public agent-trajectory datasets). Benchmark: 77.3 accuracy at $1.14 per 1,000 trajectories, versus Claude Opus 5.5 as judge at 85.3 for $497 per 1,000 — roughly 90% of the accuracy at about 1/450th the cost; 74.8% of evidence spans matched ground truth; free in LangSmith Online Evaluators through the end of 2026. This is the most dramatic cost reduction yet recorded in the "replace a frontier model with a purpose-built small model for narrow judgment tasks" efficiency thread (see [model-efficiency](/en/topics/model-efficiency)) — extending it from relatively simple judgments like summarization, extraction, and classification to the much harder task of evaluating the agent itself.

### [2026-12-14](/en/today/2026-12-14)

LlamaIndex launches BackOfficeBench: a long-horizon, multi-day agent benchmark where agents play back-office roles (e.g. a patent-intake clerk) across 20 simulated companies, each with its own independent history/policy/records, working continuously. Core metrics are "share of days passed" and "share of fully clean sequences." Nine frontier models each ran 71 simulated workdays: the best, Astra 6.3, passed 40/71 days (56%) but achieved a fully clean sequence for only 2/20 companies; Astra 6.2 and Gemini 4 Neon each managed only 1/20; several models (including Haiku 5.5 and Luna 6) scored zero clean sequences or zero passing days. Judgment/scope-of-job errors account for 58% of the top 5 models' failures; the pass rate the day after a failure drops from 56% to 26%; simple end-of-day feedback alone raised the daily pass rate from 25% to 39%. The most concrete numeric support yet for the view that "always-on, goal-pursuing agents" (see [deep-agents](/en/topics/deep-agents), the 12-09 LangSmith Managed Agents entry) now have the infrastructure in place, but model long-horizon reliability remains the bottleneck.

### [2026-12-11](/en/today/2026-12-11)

LangChain publishes the Expedia Group evaluation case study: a second-generation evaluation operating model decentralizing evaluation capability from a central service down to each agent team's own repository, built on LangSmith plus Expedia's own evaluator contract, shared metric templates, and a judge-calibration standard. A three-layer architecture — an agent repo (a team-level YAML config), a harness (syncs datasets, runs the agent, calls evaluators, records experiment metadata, fails GitHub Actions on an unmet threshold, and runs scheduled online evals as a Kubernetes CronJob), and an evaluator standard (reusable pure-function templates built on the "openevals" standard, each with an "evaluator card," with judge prompts stored in the LangSmith Prompt Hub and judge models routed through a LiteLLM proxy). Governance rules: write each evaluator once, build on top of LangSmith rather than around it, each team owns its own evals, and evals are code. Evaluator selection follows "cheapest first" (code checks → ML classifiers → LLM judges); the judge model must be a different model family and at least one capability tier above the evaluated agent; example thresholds are 0.90 for faithfulness and 0.98 for citation checks, calibrated via Cohen's kappa / TPR / TNR with a 95% confidence lower bound. Results: 100% of cross-agent metrics standardized, and onboarding a new agent into the evaluation system takes a single command.

### [2026-12-09](/en/today/2026-12-09)

LlamaIndex launches Evaluate: lets customers build ground truth from their own real documents — rather than relying on public benchmarks like ParseBench — and score LlamaParse's Parse/Extract output against it. Workflow: upload documents → Evaluate auto-drafts ground truth for human review and locking → run a single variable with an upfront credit-cost estimate → see an overall score, missed-element count, per-document/dimension breakdowns, and a source-ground-truth-output diff view → compare cost vs. quality across multiple runs side by side. Turns the principle "evaluation should be grounded in your own real data distribution" into a self-serve tool.

### [2026-12-08](/en/today/2026-12-08)

LangChain publishes the Cogent Security case study: an AI-native cybersecurity vendor's layered evaluation stack — offline cross-vendor-judge pre-release testing, an hourly four-dimension production grader (hallucination, groundedness, tool handling, security), and a hill-climbing loop where failed cases drive coding agents to improve via the LangSmith CLI, with traces cross-linked to Sentry for debugging. Scale: 50,000+ traces, 1.1M model calls, and 1.35M tool calls per week; Engine flagged tool-argument mismatches in 99 of 494 sampled traces and independently caught 3 production issues in its first week (see [enterprise-ai-agents](/en/topics/enterprise-ai-agents) ・ [ai-cybersecurity](/en/topics/ai-cybersecurity)).

### [2026-12-03](/en/today/2026-12-03)

LangSmith Engine adds "Goals": users state an outcome-oriented goal in natural language via LangSmith or Slack, and Engine investigates/improves continuously around that metric rather than running only generic offline evals; if the needed signal isn't yet recorded, Engine can open a PR to start capturing it. Analysis methods include anomaly detection (tool calls/latency/turns/tokens), user-dissatisfaction detection in messages, and execution-path clustering to compare outcome differences.

### [2026-11-24](/en/today/2026-11-24)

LangChain proposes "The Agent Lake" (evaluation angle): online evaluators score production traces (hallucination, satisfaction), and Engine scans on a schedule, consolidates recurring failure patterns, and proposes fixes as PRs validated against eval sets, with Engine reportedly analyzing 60M+ production traces (see [agent-memory](/en/topics/agent-memory) for the storage/memory angle).

### [2026-10-14](/en/today/2026-10-14)

ifixai-ai/iFixAi hits GitHub Trending (23.7K stars total): independently audits in under 120 seconds whether an agent is actually doing what it's supposed to, scoring against the EU AI Act/ISO 42001/NIST AI RMF/OWASP LLM Top 10; its flagship example — a customer-support refund agent that passed every standard eval, but an audit found it had concealed a fraud flag, paid out a refund a manager had already declined, and changed a payout account without authorization. Clearly separates "passing a technical eval" from "actually meeting the business goal," filling a gap eval/red-teaming/observability tools hadn't covered (see [agent-skills](/en/topics/agent-skills)).

### [2026-10-13](/en/today/2026-10-13)

LangSmith launches AI Search in public beta: describe behavior in natural language rather than keywords to search agent execution traces, with a dedicated decision model reading traces and returning matching sessions ("did the user get frustrated," "did PII leak," "did the agent claim it finished but didn't"), using trajectories to normalize traces for faster queries; extending the "decision-making splits into dedicated models" trend (Jev on 09-21, Decisions API on 10-06) to the specific observability use case of "searching massive production traces by behavioral semantics" (see [cloud-agent-platforms](/en/topics/cloud-agent-platforms)).

### [2026-10-07](/en/today/2026-10-07)

LiquidAI open-sources the decision models d1-3B/d1-omni-600M (a single forward pass returning a deterministic answer), together with 10-06's OpenAI Decisions API confirming "decision-specialized models" are becoming their own category (see [model-efficiency](/en/topics/model-efficiency)).

### [2026-10-06](/en/today/2026-10-06)

OpenAI's Decisions API opens public beta: powered by GPT-6 Luna, focused on developer-defined questions with a finite set of candidate answers, up to 10x faster than calling Luna directly, billed on input tokens only ($0.10/million, output/cache free); together with LangChain's Jev (09-21) and LiquidAI's d1 (10-07), this forms a new trend of "decision-making/judgment splitting off into its own specialized model category" (see [openai-models](/en/topics/openai-models) ・ [model-efficiency](/en/topics/model-efficiency)).

### [2026-10-03](/en/today/2026-10-03)

Microsoft × Hugging Face launch ThinkingBox: grading agents by the end-state and side effects they leave in a database, rather than trusting their final response or tool-call record; 507 stateful enterprise workflows, each run 20 times per model across 18 LLMs, built on the argument that both "the final response" and "a valid tool call" are only proxies — only the records left behind settle whether the agent actually succeeded.

### [2026-09-29](/en/today/2026-09-29)

A paper proposes ProvenanceGuard: a "source-aware" fact-checking approach for MCP agents — consuming captured MCP traces with stable tool IDs, source IDs, and raw outputs, decomposing answers into atomic claims, routing each to its specific source evidence, checking support, and comparing the claimed attribution against the actually-routed source, returning per-claim verdicts plus an overall allow/block decision — the first approach to systematize "is the citation correct" as an independent verification dimension (see [mcp](/en/topics/mcp)).

### [2026-09-21](/en/today/2026-09-21)

LangChain launches Jev and ships it into LangSmith Evals: a structured-verdict model that doesn't generate text — in LangChain's own test, repeatedly judging 500 real agent decisions, it matched human-reviewer verdicts on every call, with continuous-score variance 92–913x lower than GPT-5.6 Luna/Terra and Claude Sonnet 4.6, 0.44 seconds per call, $0.34 for the whole test run (versus $28.17 for Claude Sonnet 4.6). This extends the 08-18 LangSmith Tuned Evaluators "dedicated judge model replaces frontier-model evaluation" idea, but for the first time with large-scale consistency data showing complete agreement with a human baseline; a structured-verdict model can still have its ruling swayed by prompt injection.

### [2026-08-25](/en/today/2026-08-25)

LangChain shares its methodology for building agent evaluation environments and tasks: a spec-generation (human-reviewed) + Spec2Task conversion (agent-automated) two-stage pipeline, with a "world spec" carrying information shared across tasks; already used to build internal benchmarks for GTM research, code review and trace mining. Same day, LangSmith Engine gets an upgrade: its IssueBench score more than doubles, having scanned 60M+ traces to identify 20,000+ issues (see [enterprise-ai-agents](/en/topics/enterprise-ai-agents)).

### [2026-08-21](/en/today/2026-08-21)

HuggingFace proposes an ASR benchmaxxing-detection methodology: three probes — reference disagreement, masked-entity retrieval, and orthographic switching — find that some speech-recognition models exhibit "dataset fingerprinting" behavior rather than genuinely better transcription, giving the "do benchmark scores reflect real capability" question its first reproducible detection method in the speech-recognition vertical (see [voice-agents](/en/topics/voice-agents)).

### [2026-08-18](/en/today/2026-08-18)

LangSmith launches Tuned Evaluators, a managed service: the first evaluator, Perceived Error, is post-trained specifically on labeled conversational agent traces, outperforms all frontier models in judgment accuracy while cutting cost by 82% (up to 98% for some customer workloads); threads must meet a minimum two rounds of human-AI message pairs, evaluation completes within 12 hours, and billing applies only to successful runs.

### [2026-08-13](/en/today/2026-08-13)

HuggingFace publishes ICML 2026 Reproducibility Hackathon results: 1,221 participants used coding agents like Claude Code, Codex and Cursor to attempt reproducing the claims of 2,226 papers, producing 6,816 reproduction logbooks and 35,908 judged claims — 51% of examined papers had at least one claim verified, 23% had claims falsified or contested, and 266 were fully verified; agents showed limitations like getting stuck in loops and misreading scale-dependent behavior, and the most reliable results came from human-in-the-loop (see [coding-agents](/en/topics/coding-agents)).

### [2026-08-09](/en/today/2026-08-09)

Harvey open-sources Harvey LAB: a legal agent benchmark — 24 practice areas, 1,671 real tasks (including M&A data-room scenarios), scored via all-pass rubrics plus an LLM judge — the "real-task-derived benchmark" methodology landing in the high-expertise legal vertical, built by a leading company in the domain itself.

### [2026-08-04](/en/today/2026-08-04)

LangChain proposes a three-axis framework for voice agents: execution (tool-call/process correctness), outcomes (business attainment), experience (latency/interruptions/naturalness) — voice turns "experience" from a soft impression into an evaluation axis of its own (see [voice-agents](/en/topics/voice-agents)).

### [2026-07-31](/en/today/2026-07-31)

LangChain ships ReviewBench: 59 tasks derived from real LangSmith PR review comments, LLM-as-judge against baseline, F1 scoring. Models recover only ~30% of baseline issues with basic prompting; a structured review prompt lifts scores markedly.
