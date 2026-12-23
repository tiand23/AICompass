# Voice Agents

## 简介

语音 Agent：以语音为界面的实时对话 Agent——语音客服、语音助理、面试/培训对话等场景的技术形态。两条技术路线并存：**级联式**（STT → LLM → TTS，各环节可独立选型）与**端到端实时语音模型**（speech-to-speech，如 OpenAI GPT-Live，边听边说）。代表框架：livekit/agents、Pipecat。

## 为什么重要

语音是客服、面试、车载、无障碍等场景的自然界面，也是 Agent 渗透企业客服（CX）的主通道。它与文本 Agent 的本质区别在**实时性**：延迟、打断、轮替（turn-taking）直接决定"像不像人"，这一整层工程与评测维度在文本 Agent 里不存在。2026 年实时语音模型（GPT-Live 一类）商用后，语音 Agent 从"能对话"进入"拼体验"阶段。

## 核心概念

- **级联 vs 端到端**：级联式（STT→LLM→TTS）灵活、可控、各环节可换供应商，但延迟叠加且丢失语气信息；端到端 speech-to-speech 延迟低、能保留副语言信息（语气、停顿），但可控性与工具调用成熟度仍在追赶。
- **延迟预算**：人类对话的自然响应间隔约 200-800ms；级联管线需要在 STT 流式化、LLM 首 token、TTS 流式合成三段里抠延迟。
- **打断处理（barge-in）与轮替检测**：用户随时插话，Agent 要停得下来、接得回去；VAD/turn detection 的准确度直接决定对话流畅感。
- **三轴评测**（LangChain 2026-08 提出）：执行（工具调用与流程正确性）、结果（业务目标达成）、体验（延迟/打断/自然度）——语音特有的是第三轴。
- **接入通道**：WebRTC（浏览器/App）与电话（SIP/PSTN）是两类主流接入，框架层（livekit 等）负责抹平。
- **开放权重本地 TTS**：级联路线 STT/LLM/TTS 三环节中 TTS 此前多依赖云端商用 API；权重开放、可完全本地部署的 TTS（如 NVIDIA Magpie TTS）补上了"级联路线全链路本地化"的最后一块，对延迟与数据合规敏感的场景是比端到端语音模型更贴合"可控优先"取向的选择。

## 相关技术

- [agent-evaluation](/topics/agent-evaluation)（三轴评测方法论）
- [openai-models](/topics/openai-models)（GPT-Live 实时语音模型线）
- [enterprise-ai-agents](/topics/enterprise-ai-agents)（CX 客服是语音 Agent 最大落地场景）
- [content-provenance](/topics/content-provenance)（语音克隆滥用与音频水印）

## 最佳实践

- 选路线先看场景对"可控性"的要求：强流程、强合规的客服选级联（每环节可审计可兜底），体验优先的助理类可上端到端。
- 评测不要只测对话质量——延迟分布（P50/P95）、打断恢复成功率要进验收指标。

## 推荐学习资料

- [How to evaluate voice agents（LangChain）](https://www.langchain.com/blog/how-to-evaluate-voice-agents-execution-outcomes-and-experience)
- [livekit/agents](https://github.com/livekit/agents)

## Timeline

### [2026-12-18](/today/2026-12-18)

OpenAI 发布 GPT-Live-1.2：语音通话中途可共享摄像头视频（无需重启通话），新增 10 个内置语音（普通话、西班牙语、土耳其语、韩语、印度英语、埃及阿拉伯语等），Responses 委托下可同时发送通话音频与转写文本，新增 `speech_eagerness` 参数（低/中/高，默认中，控制对话轮转响应延迟）。是本周内 OpenAI 第二次拓展语音交互能力边界（另一次是 12-15 Skydive）。

### [2026-12-15](/today/2026-12-15)

OpenAI 发布 Skydive：由 GPT-6.1 Terra 驱动，让用户直接用语音指挥电脑完成操作，已上线 ChatGPT 桌面版（macOS），Windows 版本开发中。是"语音交互"与"computer-use"两条此前分别发展的能力线第一次在消费级产品里合流——此前 computer-use 大多靠文字指令或截图识别驱动，Skydive 把语音识别直接接到操作执行链路上（详见 [agent-workspaces](/topics/agent-workspaces)）。

### [2026-08-21](/today/2026-08-21)

HuggingFace 发布 ASR 基准"刷分"检测方法论：11 个语音识别模型中 6 个显示"数据集指纹识别"迹象而非单纯提升转录能力——语音识别评估的基准可信度受到系统性质疑（详见 [agent-evaluation](/topics/agent-evaluation)）。

### [2026-08-10](/today/2026-08-10)

NVIDIA 开源 Magpie TTS：面向语音 Agent 的低延迟多语言 TTS，权重开放、可完全本地部署，不依赖云端 API——为延迟预算紧或数据不能出私有环境的语音客服场景补上级联路线最后一块本地化拼图。

### [2026-08-04](/today/2026-08-04)

LangChain 发布语音 Agent 三轴评测方法论（执行/结果/体验）——实时语音模型商用后，语音特有的"体验轴"评测开始方法论化。同期 livekit/agents 登上 GitHub Trending（+432/日），语音 Agent 框架层热度同步上升。
