# Inference Serving

## Overview

Inference serving and deployment: the infrastructure layer that runs trained models efficiently and economically in production — GPU cluster scheduling and utilization, serving architecture, inference cost reduction, and edge deployment. Complementary to [model-efficiency](/en/topics/model-efficiency) (making a single model itself cheaper to run, e.g. quantization/distillation/miniaturization): this topic is about, given a fleet of models and a fleet of hardware, how to schedule, orchestrate, and allocate to maximize hardware utilization and output value.

## Why It Matters

Dharma AI's research finds that enterprise-grade AI clusters commonly run at only 30-50% utilization — "utilization, not model intelligence" is becoming the binding constraint on scaling in production. Two companies with comparable GPU budgets increasingly diverge in actual output based on utilization rather than cluster size. For teams building or procuring GPU capacity, this directly determines whether hardware spend converts into real output, rather than sitting idle or getting consumed by inefficient queuing.

## Core Concepts

- **Utilization vs. intelligence**: GPU financing, depreciation, and power costs accrue continuously on the calendar, regardless of whether the GPU is running useful work; revenue only accrues during genuinely productive compute time — under-utilization is pure cost waste, unrelated to model capability.
- **Scheduling order affects output value independent of occupancy**: at the same hardware occupancy rate, reordering jobs by priority can still meaningfully raise "weighted output value" — the raw utilization number alone doesn't fully capture scheduling quality; you need to look at both "how much is occupied" and "is what's occupied the thing that should be prioritized."
- **Constraint-aware scheduling vs. FIFO**: FIFO allocates resources by arrival order, with static, coarse reservations for real-time-workload peaks; a constraint-aware scheduler models real-time demand as a dynamic curve across a 24-hour horizon and dynamically reallocates batch-job placement by priority — the same jobs, the same hardware, but adjusting only the scheduling logic can substantially raise both utilization and output value.
- **Orchestration layer + model specialization are complementary**: specialization alone (swapping in smaller, task-specific models) without orchestration frees capacity nobody reclaims; orchestration alone without specialization has less capacity worth reclaiming — the two need to advance together.
- **Durable workflows as an orchestration primitive**: modeling "resource coordination" itself as a durable, observable workflow entity (e.g. using Temporal's semaphore Workflow for concurrency control) is more reliable than hand-rolled locks and retry counters in application code — this pattern applies equally to non-agent scenarios like document processing (see [document-parsing](/en/topics/document-parsing)).
- **Custom hardware built around inference-specific bottlenecks**: rather than treating inference as a uniform compute workload, architecting specifically around bottlenecks in the prefill and communication phases to minimize data-movement latency is another way to pursue the "squeeze every unit of compute" goal, this time at the hardware layer instead of the scheduling layer (OpenAI/Broadcom's Jalapeño chip is a concrete instance).

## Related Technologies

- [model-efficiency](/en/topics/model-efficiency) (cost reduction at the model level, complementary to cluster-scheduling-level cost reduction)
- [agent-workflow](/en/topics/agent-workflow) (durable workflow orchestration is a shared infrastructure pattern between the two)
- [diffusion-models](/en/topics/diffusion-models) (image/video generation is likewise constrained by inference cost and VRAM barriers)

## Best Practices

- Examine scheduling order and reservation policy first, before reaching for a more sophisticated scheduling algorithm or procuring more hardware — much utilization loss comes from "reserved but under-reused" capacity, not insufficient hardware.
- Plan resource allocation against a full 24-hour demand curve rather than a static peak reservation; re-optimize on a short cycle (30-60 minutes) to absorb forecast error.
- Build workload-specific demand estimators for different workload types (real-time vs. batch, different task priorities) rather than applying a generic predictor.

## Recommended Resources

- [GPU Management: Why Idle GPUs Are the New Grounded Aircraft (HuggingFace Blog, Dharma-AI)](https://huggingface.co/blog/Dharma-AI/gpu-management)
- [Same Cluster, 33 Points More Utilization: What Changed Was the Order (HuggingFace Blog, Dharma-AI)](https://huggingface.co/blog/Dharma-AI/gpu-management-pt2)

## Timeline

### [2026-12-17](/en/today/2026-12-17)

Azure publishes a disclosure on its Azure-NVIDIA co-designed datacenter architecture: an NVLink switch fabric connects 72 GPUs per rack (supporting cross-GPU MoE expert-sharding); references Azure's first at-scale production cluster built on this design (4,600+ GPUs, live since October 2025); liquid-cooled "Fairwater" datacenters (Wisconsin, Atlanta) are designed to connect hundreds of thousands of GPUs on a flat network; Azure says its datacenters are ready for NVIDIA's upcoming Vera Rubin NVL72 systems. A technical-detail follow-up on the NVIDIA-GPU leg of Azure's "two-legged" infrastructure strategy, alongside its custom silicon (Maia/Cobalt — see this file's 10-13 and 11-18 entries).

### [2026-11-24](/en/today/2026-11-24)

Google's November recap: two new 8th-generation TPU SKUs — **TPU 8tx** (hardware-level confidential inference) and **TPU 8i Max** (targeting very large context windows) — join the existing TPU 8t (training) and TPU 8i (real-time inference), continuing the TPU line's path of splitting further by workload characteristic (confidential compute, long context) rather than simply stacking raw compute specs.

### [2026-11-18](/en/today/2026-11-18)

Microsoft Ignite 2026 infrastructure batch reaches GA: **Azure Cobalt 200 VMs** reach GA — Arm Neoverse V3-class, 132 active cores (two 66-core chiplets on TSMC N3), 3MB L2 per core, 192MB L3, 12-channel DDR5, an on-die Azure Integrated HSM, with Microsoft claiming 50%+ better performance than Cobalt 100 and VMs scaling up to 128 vCPUs — this confirms the 10-13 chip-level disclosure landing in the real world, closing the gap between "chip announced" and "actually rentable"; **HorizonDB** reaches GA — Microsoft's new distributed, Postgres-compatible database, the first database product explicitly positioned around "agent workload scale"; **managed GPU node pools for AKS** reach GA, alongside the launch of Foundry-on-AKS.

### [2026-10-13](/en/today/2026-10-13)

Azure publishes a full infrastructure-stack disclosure: the custom chip Maia 300 delivers 40% more tokens per watt versus leading GPU systems and 7x the rack-scale throughput of Maia 200; the Cobalt 200 CPU improves performance 50%+ over Cobalt 100 and **cuts agent-scenario latency 33%**; on networking, Multipath Reliable Connection scales beyond 100,000 GPUs via a two-tier architecture, and the Optical Compute Interconnect Multi-Source Agreement (OCI MSA) ships as an open spec; on power, an industry shift to 800V DC and the Mt. Diablo high-voltage datacenter architecture; on security, the Tessera Integrated HSM is open-sourced (architecture, specs, protocols, firmware all public). The first time "agent-scenario latency" is put forward as a direct hardware-design metric — a broader version of the same disclosure wave following 10-12's Maia 300 deep-dive, reinforcing that custom-silicon competition keeps sharpening toward serving agent workloads.

### [2026-10-12](/en/today/2026-10-12)

Azure publishes a deep-dive into its custom Maia 300 chip architecture, describing it as a unified platform purpose-built for "cloud-scale agentic inference." Following OpenAI/Broadcom's published Jalapeño benchmarks (08-25), another major cloud vendor explicitly positions its custom inference silicon's design goal around agentic inference specifically, rather than general-purpose training/inference — the competitive narrative around custom silicon is sharpening from "general-purpose compute" toward "serving the specific patterns of agent workloads" (long context, multi-step tool calls, high-concurrency sessions).

### [2026-08-25](/en/today/2026-08-25)

OpenAI and Broadcom publish first results for the custom inference chip Jalapeño: on the InferenceX benchmark (GPT-OSS 120B/DeepSeek R1 670B/Kimi K2.5 1T), it delivers 1.5-1.9x higher peak performance per watt and 1.7-3.6x lower end-to-end latency than NVIDIA Blackwell (GB200/GB300), reaching 2.1-4.1x for highly interactive workloads; small-volume deployment into OpenAI's own compute is planned by end of 2026, scaling up in 2027 — another frontier-model vendor building custom inference silicon, and the first to publish benchmarks directly against industry-standard hardware.

### [2026-08-17](/en/today/2026-08-17)

Topic created. Dharma AI publishes the second installment of its GPU cluster utilization research: across 7 benchmark scenarios, a constraint-aware scheduler lifts utilization 33.4 points over a FIFO baseline in a training-heavy scenario (53.6%→87.0%), corresponding to a 105.1% gain in output value; even at the largest scale tested, where utilization ties, priority-weighted output value still rises 15.9% — scheduling order independently affects output quality. Same day, LlamaIndex publishes details on rebuilding its document-processing orchestration on Temporal durable workflows, now processing tens of millions of pages daily (see [document-parsing](/en/topics/document-parsing)).
