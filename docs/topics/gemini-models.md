# Gemini Models

## 简介

Google DeepMind 的 Gemini 模型家族。当前迭代主线是 Flash 档（最新 3.6 Flash），辅以 Flash-Lite（成本最优）与受管控的领域特化版本（如 3.5 Flash Cyber）；通过 Gemini API / Vertex AI 提供。

## 为什么重要

Gemini 是 Claude / GPT 之外的第三个主流选型，Flash 档"更便宜 + 更省 token"的迭代策略直接影响成本敏感型生成 AI 应用的模型选择；Google 的发布节奏（跳过 3.5 Pro 直接推 3.6 Flash）也反映了行业从"堆能力"转向"提效率"的趋势。

## 核心概念

- **Flash / Flash-Lite / Pro 档位**：能力—成本阶梯；Flash 是 Google 定义的"主力模型"档。
- **Token 效率**：3.6 Flash 相比前代 token 用量最多降 17%，等效于变相降价。
- **高频小步迭代**：Flash 档发布节奏明显加快（3.6→3.7 Flash 仅间隔 3 周），编码/Agent 类基准跳升幅度大于通用对话类基准，引入价格再降——"高频迭代、Agent 场景优先、持续降价"是 Flash 档的固定打法。
- **受管控特化模型**：Flash Cyber 仅向政府与可信伙伴限量开放——"能力受管控发布"模式的样本。
- **Gemini 4 系列（多变体并行）**：Gemini 4 一代内并行多个代号变体而非单一型号——Argon（10-13 GA，综合旗舰）、Carbon（10-28 发布，网络安全专精，初期限"网络防御者"受邀访问，11-10 起扩大到全体付费开发者）、Hydrogen（11-12 发布，快速日常编码/Agent 工作流，支持与 Carbon 组成"编排者/执行者"配对）、Neon（11-18 发布，速度与推理兼顾，面向编码/深度研究/科学工作流）——结构上类似 Claude 的 Opus/Sonnet/Haiku 分层，但 Google 用独立代号而非统一版本号区分定位。

## 相关技术

- [claude-models](/topics/claude-models)（竞品模型线）
- Vertex AI（企业托管渠道）

## 最佳实践

- 成本敏感场景把 Flash 档纳入基准测试对比，注意用 token 效率（而非单价）算实际成本。

## 推荐学习资料

- [Google 发布三个 Gemini 新模型（TechCrunch）](https://techcrunch.com/2026/07/21/google-releases-three-new-gemini-models-but-no-3-5-pro/)
- [Google AI Blog](https://blog.google/technology/ai/)

## Timeline

### [2026-11-18](/today/2026-11-18)

Gemini 4 Neon 发布：100 万 token 上下文窗口可在同一窗口内处理文本、电子表格、PDF、高分辨率图像、音频、视频；API 定价约 3/15 美元每百万 token（输入/输出，缓存输入 0.15 美元，缓存折扣约 95%——本阶段几家模型厂商里幅度最大）。经 Gemini API/AI Studio、Gemini for Workspace、Gemini app、面向 AI Pro/Ultra 订阅用户的 Google Antigravity 提供。

### [2026-11-12](/today/2026-11-12)

Gemini 4 Hydrogen 发布：取代 Gemini 3.8 Flash 档位，定位快速高效，面向日常编码与 Agent 工作流；四档可配置"思考等级"（low/medium/high/xhigh，默认 high），100 万 token 上下文，支持实时调试与网页原型搭建；既可独立使用，也可与 Carbon 组成"编排者/执行者"配对模式——按角色分工而非仅按任务难度分档的新用法。

### [2026-11-10](/today/2026-11-10)

Gemini 4 Carbon 扩大开放：从"仅网络防御者受邀用户"扩展到经 Gemini API（Google AI Studio）与"Gemini for Business"面向全体付费开发者/企业开放，并接入 Android Studio——从公告到扩大开放历时约两周。

### [2026-10-28](/today/2026-10-28)

Google 发布 Gemini 4 Carbon：定位当时最强模型，重点强化网络安全能力——官方宣称生成高质量安全补丁的水平是其他公开模型的"10 倍"（Google 自有基准口径），Artificial Analysis Intelligence Index v5 排名第一。首发阶段仅限"网络防御者"项目受邀用户，无公开 API、无定价（详见 [ai-cybersecurity](/topics/ai-cybersecurity)）。

### [2026-10-13](/today/2026-10-13)

Gemini 4 Argon 面向开发者与企业正式 GA（09-30 预告）：输入/思考/输出共享 105 万 token 上下文窗口，开发者 API 默认同步输出 6.4 万 token；DeepSWE v1.1 得分 77.9%，Google 自家 19 项基准对比表里 13 项领先 GPT-6 Astra 与 Claude；定价 $2/$10 每百万 token（11 月 30 日前，12 月起涨至 $4/$20），经 Gemini API 付费层/AI Studio/Gemini 平台/Gemini app/搜索 AI Mode 同步提供——继 GPT-6 Astra（09-03）、Claude Opus/Sonnet 5.5（09-22/09-28）之后，三大厂商一个半月内相继完成旗舰换代，Google 这次直接给出逐项碾压前两家的自家基准对比。

### [2026-08-17](/today/2026-08-17)

Google 正式关停 Gemini API 侧的 Imagen 4 三档生成端点（standard/fast/ultra），引导迁移至 Gemini 3.1 Flash Image；Vertex AI 侧已于 3 月弃用。`generate_images()` 方法整体消失，非无缝替换，需按 Gemini 原生图像 API 重写调用（详见 [diffusion-models](/topics/diffusion-models)）。

### [2026-08-13](/today/2026-08-13)

Gemini 3.7 Flash 发布，距 3.6 Flash 仅 3 周：编码/Agent 基准大幅跳升（AutomationBench 17.0%→30.4%、DeepSWE v1.1 49.0%→65.3%、WebDev Arena Elo 1538→1588），引入价较 3.6 Flash 发布价再降一半（$0.75/$3.75 每百万 token）；未发 3.5 Pro。

### [2026-07-21](/today/2026-07-21)

Gemini 3.6 Flash（主力档，token 用量最多降 17%、比 3.5 Flash 便宜）、3.5 Flash-Lite（同级最低成本）、3.5 Flash Cyber（安全漏洞特化，政府/可信伙伴限量）同日发布；未发 3.5 Pro。
