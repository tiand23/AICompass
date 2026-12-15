# Diffusion Models

## Overview

Diffusion models (the dominant architecture for image/video generation) and their inference optimization: quantization (4-bit etc.), distillation, caching, and the engineering ecosystem around mainstream libraries like Diffusers.

## Why It Matters

The bottleneck for deploying image/video generation is inference cost and VRAM. Quantized inference landing in mainstream libraries raises consumer-hardware viability and directly changes deployment choices and unit economics for generative AI applications.

## Core Concepts

- **Low-bit quantized inference**: 4-bit weight/activation quantization cuts VRAM and latency substantially with controllable quality loss (e.g. Nunchaku).
- **Diffusers**: HuggingFace's standard diffusion library — a technique merging into it means "going mainstream".

## Related Technologies

- [world-models](/en/topics/world-models) (generative simulation is also generative modeling)
- [gemini-models](/en/topics/gemini-models) (the Imagen line folded into Gemini's native multimodal capability)

## Best Practices

- Before deploying an image generation service, benchmark the 4-bit quantized variant's quality delta — most scenarios can cut costs significantly.

## Recommended Resources

- [Bringing Nunchaku 4-bit Diffusion Inference to Diffusers (HuggingFace Blog)](https://huggingface.co/blog)

## Timeline

### [2026-11-05](/en/today/2026-11-05)

Google launches the full Gemini Omni 1.2 Flash release: native video clip length extends from 1.1's 10 seconds to 15 seconds, visual consistency improves, and multi-turn conversational editing is supported; Google says pricing drops roughly 30% (third-party estimates put it around $0.07/second at 720p). Available via the Gemini API and Google Cloud, with any Google account getting 3 free 15-second generations per month in Google Vids — video generation's "per-clip length" keeps inching up while prices keep falling, gradually retracing the cost curve image generation already went through (see [gemini-models](/en/topics/gemini-models)).

### [2026-11-04](/en/today/2026-11-04)

OpenAI releases GPT-Image-2.6 "Sunburst" and "Flare": adds adjustable generation complexity, SVG vector and animated GIF output, and markup-guided editing — the first time a mainstream image-generation model has natively supported vector/animated formats, without needing post-processing conversion, widening the range of scenarios (icons, UI assets, lightweight animation) where generated output can be used directly.

### [2026-10-06](/en/today/2026-10-06)

Google launches Gemini Nano Banana 2.1: an image-generation/conversational-editing model keeping Flash-level speed and cost while improving visual quality, prompt adherence, multi-turn character consistency, text rendering, and wide/panoramic aspect-ratio generation — continuing the "frequent, incremental Flash-tier iteration" playbook applied to the image-generation line (see [gemini-models](/en/topics/gemini-models)).

### [2026-08-17](/en/today/2026-08-17)

Google formally shuts down the Imagen 4 generation endpoints, shifting to Gemini 3.1 Flash Image — another instance of a standalone specialized generation model line folding into a flagship multimodal model (following OpenAI's Atlas folding into ChatGPT/Codex); the `generate_images()` method disappears entirely, not a seamless replacement, requiring callers to rewrite against the new API (see [gemini-models](/en/topics/gemini-models)).

### [2026-07-23](/en/today/2026-07-23)

Nunchaku's 4-bit quantized inference merged into Diffusers — efficient image generation goes mainstream.
