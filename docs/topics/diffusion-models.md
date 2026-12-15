# Diffusion Models

## 简介

扩散模型（图像/视频生成的主流架构）及其推理优化：量化（4-bit 等）、蒸馏、缓存等降本增效技术，以及 Diffusers 等主流库的工程生态。

## 为什么重要

图像/视频生成的落地瓶颈主要在推理成本与显存门槛。量化推理进入主流库意味着消费级硬件可用性提升，直接改变生成 AI 应用的部署选型与单位成本。

## 核心概念

- **低比特量化推理**：4-bit 权重/激活量化在质量损失可控的前提下大幅降低显存与延迟（如 Nunchaku）。
- **Diffusers**：HuggingFace 的扩散模型标准库，新技术并入它即意味着"进入主流"。

## 相关技术

- [world-models](/topics/world-models)（生成式仿真同属生成建模）
- [gemini-models](/topics/gemini-models)（Imagen 系列并入 Gemini 原生多模态能力）

## 最佳实践

- 部署图像生成服务先测 4-bit 量化版本的质量差异，多数场景可显著降本。

## 推荐学习资料

- [Bringing Nunchaku 4-bit Diffusion Inference to Diffusers（HuggingFace Blog）](https://huggingface.co/blog)

## Timeline

### [2026-11-05](/today/2026-11-05)

Google 发布 Gemini Omni 1.2 Flash 正式版：原生视频片段长度从 1.1 版的 10 秒延长到 15 秒，视觉一致性增强，支持多轮对话式编辑；官方称价格降低约 30%（第三方口径约 0.07 美元/秒，720p）。通过 Gemini API 与 Google Cloud 提供，Google Vids 内任意 Google 账号每月可免费生成 3 条 15 秒视频——视频生成的"单条时长"持续小步拉长、同时降价，正逐渐复刻图像生成已走过的成本曲线（详见 [gemini-models](/topics/gemini-models)）。

### [2026-11-04](/today/2026-11-04)

OpenAI 发布 GPT-Image-2.6 "Sunburst" 与 "Flare"：新增可调生成复杂度、SVG 矢量图与动态 GIF 输出、基于标注（markup）引导的图像编辑——主流图像生成模型首次原生支持矢量图/动图格式，不必再依赖后处理转换，拓宽了生成结果可直接用于图标/UI 素材/轻量动效场景的范围。

### [2026-10-06](/today/2026-10-06)

Google 发布 Gemini Nano Banana 2.1：保持 Flash 级速度与成本的图像生成/对话式编辑模型，视觉质量、prompt 遵循度、多轮角色一致性、文字渲染、宽幅/全景画幅生成均有提升——延续"Flash 档高频小步迭代"的打法在图像生成线的应用（详见 [gemini-models](/topics/gemini-models)）。

### [2026-08-17](/today/2026-08-17)

Google 正式关停 Imagen 4 三档生成端点，转向 Gemini 3.1 Flash Image——独立专用生成模型线并入通用多模态旗舰的又一例（继 OpenAI Atlas 并入 ChatGPT/Codex 之后），`generate_images()` 方法整体消失，非无缝替换，需按新 API 重写调用（详见 [gemini-models](/topics/gemini-models)）。

### [2026-07-23](/today/2026-07-23)

Nunchaku 的 4-bit 量化推理并入 Diffusers，高效图像生成进入主流库。
