# Document Parsing

## Overview

Document parsing and structuring: turning PDFs, scans, tables, and charts into LLM-usable structured data (Markdown/JSON). The 2026 mainstream is **agentic parsing via VLMs (vision-language models) plus semantic reconstruction**, which is displacing template-based OCR and traditional IDP. Representative tools: LlamaParse/LlamaExtract, Docling, Reducto, Unstructured.

## Why It Matters

80% of enterprise knowledge sits in unstructured documents, and parsing quality is the ceiling for the entire RAG/knowledge-base pipeline — garbage in, garbage out; once parsing fails, everything downstream is wasted. This layer is undergoing a generational shift (template → semantic understanding) that directly determines the feasible boundary of document-centric applications.

## Core Concepts

- **Agentic parsing vs. template OCR**: templates extract against a fixed layout and break on any new layout; agentic parsing understands structure the way a human does (section hierarchy, tables, captions), making it immune to layout changes.
- **Semantic reconstruction**: not just extracting text, but reconstructing a document's logical structure — a prerequisite for good RAG chunking.
- **Schema-based structured extraction**: define a target-field schema and produce typed JSON directly (e.g. LlamaExtract) — the most reliable path to clean structured data.
- **Selection pointers**: LlamaParse has the highest production-readiness for RAG stacks; Docling suits privacy-sensitive self-hosting (especially strong on technical/scientific documents); Reducto leads LongExtractBench at 99.6% precision/recall.
- **Spatial grounding**: a structural gap between specialized parsers and general-purpose large models — frontier models score only around 8% on ParseBench's spatial grounding, vs. 55-80% for specialized engines; an agent's evidence chain needs "which page, which location did this data come from," which is the core argument for "OCR won't be commoditized by frontier models."
- **"Fluent" errors are more dangerous than "garbled" errors**: traditional OCR errors produce visibly garbled output; LLM OCR errors produce fluent, plausible-looking but factually wrong text — when visual evidence is ambiguous, the model favors the "linguistically most likely" answer over the one the image actually supports, and high-entropy strings like account/ID numbers are exactly where linguistic priors are weakest and most prone to hallucination contamination.
- **Page-average metrics mask critical-field errors**: character/word error rate is averaged across a whole page — a page at 99% accuracy whose erroneous 1% is the total amount or an ID field is still useless data; acceptance testing should measure accuracy per field type (especially high-entropy fields), not just whole-page averages.
- **Durable workflows as the scheduling backbone for large-scale parsing pipelines**: document processing is inherently long-running, multi-stage, and failure-prone (a single document may need OCR plus a vision model plus multiple rounds of processing) — modeling "resource coordination" itself as an observable workflow entity (e.g. a semaphore workflow for concurrency control) with a durable workflow engine like Temporal is more reliable than hand-rolled locks/retry counters, since a failed task can resume automatically from its checkpoint instead of starting over (see [agent-workflow](/en/topics/agent-workflow)).

## Related Technologies

- [rag](/en/topics/rag) (parsing is the first stage of RAG)
- [vector-databases](/en/topics/vector-databases) (the storage/retrieval layer for parsed output)

## Best Practices

- Benchmark parsing against your own 20 hardest documents before choosing a tool — vendor demos always look great; your own tables and scans are the real test.
- For scenarios heavy on complex tables, prefer the schema-based structured-extraction path first — don't try to clean up general-purpose parsing output after the fact.
- Public benchmark rankings (ExtractBench Pro, ParseBench, etc.) measure general capability, which may not match your own document distribution — where possible, use a tool like Evaluate that builds ground truth from your own documents (or build an equivalent in-house process) to validate against your real document distribution, rather than copying a leaderboard's conclusion directly.

## Recommended Resources

- [Docling vs LlamaParse vs Unstructured vs Reducto comparison](https://llms.reducto.ai/document-parser-comparison)
- [2026 Document Parsing API Rankings (LlamaIndex)](https://www.llamaindex.ai/insights/top-document-parsing-apis)

## Timeline

### [2026-12-20](/en/today/2026-12-20)

LlamaIndex publishes a methodological deep-dive, "How VLMs Learn to Parse": covering the full pipeline — pretraining (joint or separate training on captions/OCR/image-QA), supervised fine-tuning (cross-entropy loss computed only on completion tokens, labeled with reference parses), and reinforcement learning via GRPO (comparing within a sampling group in place of a separate value model). Concrete numbers from training OCRia-1: 100,979 SFT pages, 11,234 RL pages; a reward function with 34 terms across 6 groups (12 of them penalties), with a mitigation that caps a term's weight decay at 70% once it stops discriminating between outputs. The post gives a concrete cautionary example: a table scored 0.999 on edit-similarity despite 82 of 83 captions being placed under the wrong header — proof that edit distance alone is a poor reward signal — and compares alternative reward designs (Infinity-Parser's paragraph matching, olmOCR-2's binary unit tests, MO-GRPO's rescaling, which the authors report failed in their setup). The training-methodology rationale behind the OCRia-1.7 release three days earlier (12-17) — turning "why this generation improved so much on charts/tables" from "just another new model" into a conclusion backed by a concrete, reproducible training method.

### [2026-12-17](/en/today/2026-12-17)

LlamaIndex releases OCRia-1.7: the Agentic tier, powered by a 4B model, rises from 87.49 to 90.09 on ParseBench-2 (the first tier ever to break 90); the Cost Effective tier, powered by a 2B model, rises from 86.02 to 88.22 — the new Cost Effective tier now beats the prior-generation Agentic tier. The biggest gains are in chart understanding (Agentic +6.27, Cost Effective +7.32), with tables/text/formatting/forms also improving; technical improvements include cross-checking chart values against PDF gridlines/axis labels to correct axis offsets, detecting and re-reading adjacent table columns that were wrongly merged, more precise bounding boxes from the 4B model, and improved handwriting transcription. A continuation of the model-iteration arc (10-22 OCRia-1 → 11-12 ParseBench-2 → this entry) — "the new generation's lower tier beats the previous generation's higher tier" again confirms how fast this specific track iterates, meaning selection needs periodic re-evaluation rather than locking in a tier once.

### [2026-12-09](/en/today/2026-12-09)

LlamaIndex launches Evaluate for LlamaParse: lets customers build ground truth from their own documents — rather than public benchmarks — and score Parse/Extract output against it. Upload documents or use a built-in sample set; Evaluate drafts ground truth for human review/locking; a run varies only one variable (tier/config) and gives an up-front cost estimate; results include an overall score, per-document scores, dimension breakdowns, and a diff view across source/ground-truth/output (Extract additionally reports Value F1). Turns the long-standing best practice above — "test on your own documents, don't just trust the leaderboard" — into a self-serve product feature.

### [2026-11-12](/en/today/2026-11-12)

LlamaIndex releases ParseBench-2: the dataset grows from 2.1K to 4.3K cases, 330+ error types, 6 evaluation dimensions, with deterministic scoring calibrated to a human severity policy; 41 configurations are benchmarked (18 parsers, 14 direct VLMs, 9 open-weight models). LlamaParse Agentic Plus ranks first overall (89.8), but the most concrete finding is on spatial grounding — VLMs score a median of just 64.5, specialized parsers 83.8, Agentic Plus 87.5 — directly continuing the "spatial grounding" gap already noted above from the original ParseBench (8% vs. 55-80%), proving this structural gap still holds on a larger second-generation benchmark. Also launches the OCRia-1.5 model family powering LlamaParse's tiers.

### [2026-10-29](/en/today/2026-10-29)

LlamaExtract's `agentic_plus` tier adds a variable-compute setting, `effort: "max"`: for high-stakes complex documents, it inspects regions at higher resolution and applies heavier processing as needed, with billing scaling to actual compute used. On ExtractBench Pro, overall Value F1 rises from 77.7 to 94.3, long dense pages jump from 12.7 to 95.0 (per-document cost rising from $0.075 to $4.19), and relational diagrams rise from 49.3 to 98.7 — the most direct product response to the long-tail score drop exposed by 10-15's ExtractBench Pro: patching long-tail weaknesses with on-demand compute rather than upgrading the whole model. Currently in Beta.

### [2026-10-28](/en/today/2026-10-28)

LlamaIndex proposes the Document Parsing Protocol (DPP) v0.1: an open rule set defining what "correctly parsed" should look like — 140 rules spanning text/tables/forms/charts/diagrams, each with a sample page and expected output, grown out of ParseBench's labeling guidelines (multi-level table headers preserved as HTML with colspan, empty form fields marked `[blank]`, charts converted to value tables, diagrams converted to Mermaid where fully expressible or described in prose otherwise, unreadable text marked `[illegible]`). The protocol is open-sourced at github.com/run-llama/document_parsing_protocol and usable directly via a Claude Skill or a ChatGPT reference file; there are no co-announcing partners yet, so whether other vendors (not just LlamaIndex) adopt it is the key signal for whether it becomes an industry standard.

### [2026-10-22](/en/today/2026-10-22)

LlamaIndex releases OCRia-1: a 4B-parameter specialized vision-language model powering LlamaParse, trained on 100K+ pages (VLM-generated plus human-reviewed plus synthetic generators) with SFT followed by RLVR; scores 87.4 on ParseBench (12.1 points ahead of the runner-up), 83.5 on olmOCR-bench, 84.1 on PulseBench-Tab, and 72.1 on fr-bench-pdf2md — ranking #1 on all four benchmarks. At just 4B parameters, it substantially beats larger general-purpose models on hard cases like tables/charts/formulas, confirming that the "specialized small models beat general large models" efficiency trend has reached this specific document-parsing track (see [model-efficiency](/en/topics/model-efficiency)).

### [2026-10-15](/en/today/2026-10-15)

LlamaIndex releases ExtractBench Pro: adding 100 synthetic documents across 6 long-tail challenge categories (interpretation rules, custom terminology, conditional aggregation, relational diagrams, charts/maps, long single pages) to the original 370-document ExtractBench, plus a new "% of documents with perfect Value F1" metric; 12 systems are tested under a 30-minute-per-document limit. Results: LlamaExtract tiers drop 18.5-47.0 points in Value F1 versus the original benchmark, exposing the gap between "scoring well on a standard benchmark" and "real long-tail extraction ability"; below $0.25/page, LlamaExtract tiers remain the cost-performance frontier, while coding agents (Opus at $0.41/page, Astra at $0.95/page) score higher but cost more and often time out — the subsequent 10-29 "Max Effort" tier is a direct response to the gap exposed here.

### [2026-10-07](/en/today/2026-10-07)

LlamaIndex releases OpenDocRouter: unifying frontier models (Claude Opus 5.5, GPT-6 Luna, Gemini 3.8 Flash) and open-source models (MinerU2.5-Pro, TeleOCR, PaddleOCR-VL) behind one API for document-to-Markdown conversion; `layout: True` returns layout elements with grounding bounding boxes, normalized across models, billed per token at $0.86-$48.82 per thousand pages depending on model choice; positioned as a lighter routing layer rather than a stronger in-house model — unifying prompt adaptation/rate-limiting/deployment/cost optimization across multiple document models, echoing the 08-31 trend (Cohere Parse V5) of treating cost as its own selection dimension.

### [2026-10-05](/en/today/2026-10-05)

LlamaIndex proposes three principles of Agentic OCR: adaptive strategy (allocating more processing resources to complex elements like tables/charts), evidence-driven correction (a correction must be proven, with evidence, to actually improve the result), and bounded execution (clear goals with hard time/cost ceilings, rejecting open-ended unbounded polishing) — the first systematization of "Agentic OCR" from a described phenomenon into three actionable design principles, giving a concrete yardstick for what counts as agentic OCR.

### [2026-08-31](/en/today/2026-08-31)

Cohere releases Parse V5 and brings it to Microsoft Foundry: a 2.3B-parameter vision-language model specialized for document parsing, converting PDF/PPT/JPEG pages to Markdown with reading order, HTML tables, form key-value pairs, image captions, and bounding-box coordinates; covers finance/insurance/scientific-research document domains, supports 9 major languages, and parses about 4.5 pages/second on a single GPU; not the highest-accuracy model in benchmarks, but wins on cost at $1.50 per thousand pages, now available via the Cohere API, Model Vault, Microsoft Foundry, and AWS SageMaker, with inference staying inside the customer's Azure tenant boundary when deployed through Foundry. Echoes "page-average metrics mask critical-field errors" — putting cost forward as an independently selectable dimension is another concrete sample of the parsing field shifting from pure accuracy-chasing to a multi-objective accuracy-vs-cost trade-off.

### [2026-08-17](/en/today/2026-08-17)

LlamaIndex publishes a detailed account of rebuilding document-processing scheduling with Temporal: migrating from a self-built RabbitMQ setup lacking native durability/fairness primitives to a Workflow+Activity model, using a semaphore workflow for concurrency control and relying on "durable function execution" to eliminate silent task death from machine OOM events; now supports 130+ file types and processes tens of millions of pages daily (see [agent-workflow](/en/topics/agent-workflow)).

### [2026-08-12](/en/today/2026-08-12)

LlamaIndex publishes a post arguing that LLM OCR errors haven't gotten rarer, just harder to spot: breaking down the failure modes of three mainstream architectures (OCR+LLM correction, native VLM transcription, agentic segmentation-and-routing), with the core mechanism being that the model favors linguistic priors over image evidence when visual evidence is ambiguous; also notes that page-average metrics like CER/WER mask critical-field errors — production systems need architecture-level controls like segmentation, routing, verification loops, and pixel-level citations.

### [2026-08-11](/en/today/2026-08-11)

LlamaIndex releases ExtractBench: an open benchmark of 370 real enterprise documents and 14 extraction systems, scored across three dimensions — completeness, grounding, and per-page cost — a reproducible data follow-up to the "OCR won't be commoditized by frontier models" position piece from a week earlier, turning the "specialized parser vs. general large model" selection debate from an argument into a measured comparison.

### [2026-08-05](/en/today/2026-08-05)

LlamaIndex publishes a piece arguing "document OCR won't be commoditized by frontier models": specialized engines lead GPT-5.5 by about 20 points on ParseBench while being cheaper, the spatial-grounding gap (8% vs. 55-80%) is structural, and labs' post-training compute isn't going toward document reading. A position piece (using its own benchmark) but its arguments are worth folding into long-term selection decisions.

### [2026-08-04](/en/today/2026-08-04)

Firecrawl open-sources pdf-inspector (Rust, 8.2K stars total): OCR-free PDF-type classification (text/scanned/image/mixed) in 10-50ms, plus position-aware extraction to Markdown, with WASM support for on-device execution — componentizing the "first triage" step of a parsing pipeline, the same trend as Parse Gateway's page-level routing.

### [2026-07-30](/en/today/2026-07-30)

LlamaIndex releases Parse Gateway: routes each document page to the most suitable parser based on that page's content characteristics — acknowledging that "one parser isn't enough" and offering an engineered solution.

### 2026-07-28

Topic created. State of the field: VLM-plus-semantic-reconstruction has become the mainstream paradigm, with agentic document processing displacing traditional IDP; LlamaParse/Docling/Reducto/Unstructured form the first tier, and schema-based structured extraction has become its own independent product line.

### [2026-07-21](/en/today/2026-07-21)

LlamaIndex argues that the real replacement for template OCR is agentic parsing, not a better template — layout adaptivity is the generational difference.
