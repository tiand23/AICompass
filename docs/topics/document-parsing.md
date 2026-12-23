# Document Parsing

## 简介

文档解析与结构化：把 PDF、扫描件、表格、图表变成 LLM 可用的结构化数据（Markdown/JSON）。2026 年的主流是 **VLM（视觉语言模型）+ 语义重建的 Agentic 解析**，正在取代模板 OCR 和传统 IDP。代表工具：LlamaParse/LlamaExtract、Docling、Reducto、Unstructured。

## 为什么重要

企业知识 80% 躺在非结构化文档里，解析质量是整个 RAG/知识库管线的天花板——垃圾进垃圾出，解析错了后面全白搭。这一层的技术换代（模板 → 语义理解）正在发生，直接决定文档类应用的可行边界。

## 核心概念

- **Agentic 解析 vs 模板 OCR**：模板按固定版式抽取，遇到新版式就崩；agentic 解析像人一样理解结构（章节层级、表格、图注），对版式变化免疫。
- **语义重建**：不止抽文字，还原文档的逻辑结构——这是 RAG 分块质量的前提。
- **结构化抽取（schema-based）**：定义目标字段 schema，直接产出类型化 JSON（如 LlamaExtract），是拿干净结构化数据最可靠的路径。
- **选型要点**：LlamaParse 对 RAG 栈生产就绪度最高；Docling 适合隐私敏感的自托管（技术/科学文档尤强）；Reducto 在 LongExtractBench 精确率/召回率 99.6% 居首。
- **空间定位（spatial grounding）**：专用解析器与通用大模型的结构性差距——前沿模型在 ParseBench 上的视觉定位仅约 8%，专用引擎 55-80%；Agent 的证据链需要"数据出自哪页哪个位置"，这是"OCR 不会被前沿模型商品化"论点的核心依据。
- **"流畅型"错误比"乱码型"错误更危险**：传统 OCR 出错产出肉眼可辨的乱码，LLM OCR 出错产出流畅、看似合理但内容有误的文本——视觉证据模糊时模型偏向"语言上最可能"而非"图像最支持"的答案，账号/编号等高熵字符串恰恰是语言先验最弱、最易被幻觉污染之处。
- **整页平均指标会掩盖关键字段错误**：字符/词错误率在整页取平均，一页 99% 准确率若错的 1% 是总金额或编号字段，这页数据依然无用——验收应按字段类型（尤其高熵字段）分别测准确率，而非只看整页平均分。
- **持久化工作流作为大规模解析管线的调度底座**：文档处理天然是长任务、多阶段、易失败的场景（单份文档可能需要 OCR+视觉模型+多轮处理）——用 Temporal 一类持久化工作流引擎把"资源协调"本身建模成可观测的工作流实体（如信号量 Workflow 做并发控制），比手写锁/重试计数器更可靠，失败任务能从检查点自动续跑而非从头重来（详见 [agent-workflow](/topics/agent-workflow)）。

## 相关技术

- [rag](/topics/rag)（解析是 RAG 的第一道工序）
- [vector-databases](/topics/vector-databases)（解析产物的存储与检索层）

## 最佳实践

- 先用自己最难的 20 份文档做解析评测再选型——厂商 demo 都很美，你的表格和扫描件才是真考题。
- 复杂表格多的场景优先看结构化抽取（schema-based）路线，别在通用解析结果上二次擦屁股。
- 公开基准排名（ExtractBench Pro、ParseBench 等）衡量的是通用能力，和你自己的文档分布未必一致——条件允许就用 Evaluate 这类基于自有文档构建 ground truth 的工具（或自建等价流程）在真实文档分布上验证，而不是直接照抄榜单结论选型。

## 推荐学习资料

- [Docling vs LlamaParse vs Unstructured vs Reducto 对比](https://llms.reducto.ai/document-parser-comparison)
- [2026 文档解析 API 排行（LlamaIndex）](https://www.llamaindex.ai/insights/top-document-parsing-apis)

## Timeline

### [2026-12-20](/today/2026-12-20)

LlamaIndex 发布《VLM 如何学会解析文档》训练方法深度解析：覆盖完整流水线——预训练（图片说明/OCR/图像问答联合或分开训练）、监督微调（只对补全 token 算交叉熵损失，用参考解析结果做标注）、以及用 GRPO 做强化学习（同组采样内部比较取代单独价值模型）。OCRia-1 训练具体数字：10.1 万页监督微调数据、1.12 万页强化学习数据；奖励函数 6 组共 34 项（12 项为惩罚项），设有当某奖励项不再能区分输出好坏时把其权重衰减上限设为 70% 的缓解机制。文中给出具体反例：某表格编辑相似度打分高达 0.999，但 83 个图注里有 82 个被错放到了错误表头——证明单纯用编辑距离做奖励信号是个很差的选择；并对比 Infinity-Parser 的段落匹配、olmOCR-2 的二元单元测试、MO-GRPO 的重新缩放（作者报告 MO-GRPO 在他们场景下失败）等替代奖励设计。是三天前 12-17 发布的 OCRia-1.7 背后的训练方法论依据——"为什么这一代在图表/表格上提升明显"从"又发了个新模型"变成了有具体可复现训练方法支撑的结论。

### [2026-12-17](/today/2026-12-17)

LlamaIndex 发布 OCRia-1.7：Agentic 档由 4B 模型驱动，在 ParseBench-2 上从 87.49 升到 90.09（首次突破 90 分）；Cost Effective 档由 2B 模型驱动，从 86.02 升到 88.22——新一代 Cost Effective 档已经反超上一代 Agentic 档。提升最明显的是图表理解（Agentic +6.27、Cost Effective +7.32），表格/文本/格式/表单也有提升；技术改进包括用 PDF 网格线/坐标轴标签交叉核对图表数值修正坐标偏移、检测并重新识别被错误合并的相邻表格列、4B 模型给出更精确边界框、手写体转录改善。是这条模型迭代弧线（10-22 OCRia-1 → 11-12 ParseBench-2 → 本条）的延续——"新一代低档位反超上一代高档位"再次印证这个细分赛道模型迭代速度之快，选型需要定期重新评估而非一次性锁定档位。

### [2026-12-09](/today/2026-12-09)

LlamaIndex 为 LlamaParse 推出 Evaluate：让客户用自己的文档（而非公开基准）构建 ground truth 并评分 Parse/Extract 输出——上传文档或用内置样例集，Evaluate 起草 ground truth 供人工复核/锁定，运行时只变动一个变量（档位/配置）并给出预估成本，结果含整体评分、逐文档分数、维度细分与源文件/ground truth/输出差异视图（Extract 另报 Value F1）。把"该用自己的文档测，不要直接信榜单"这条长期最佳实践（见上方最佳实践）做成了自助产品功能。

### [2026-11-12](/today/2026-11-12)

LlamaIndex 发布 ParseBench-2：数据集从 2.1K 扩充到 4.3K 样本、330+ 错误类型、6 个评测维度，引入经人工严重度策略校准的确定性评分；横评 41 套配置（18 个解析器、14 个直接 VLM、9 个开源权重模型）。LlamaParse Agentic Plus 综合第一（89.8 分），但最具体的发现是视觉定位（空间定位）维度——VLM 普遍中位数仅 64.5，专用解析器达 83.8，Agentic Plus 87.5——与上方"空间定位"核心概念里 ParseBench 初代的 8% vs 55-80% 差距一脉相承，证明这条结构性差距在更大规模的第二代基准上依然成立。同时发布支撑 LlamaParse 各档位的 OCRia-1.5 模型家族。

### [2026-10-29](/today/2026-10-29)

LlamaExtract 的 `agentic_plus` 档位新增可变算力设置 `effort: "max"`：对高风险复杂文档以更高分辨率检查、按需加重处理，计费随实际算力浮动。在 ExtractBench Pro 上整体 Value F1 从 77.7 升到 94.3，超长密集页从 12.7 飙升到 95.0（单文档成本从 0.075 美元涨到 4.19 美元）、关系图从 49.3 升到 98.7——是对 10-15 ExtractBench Pro 暴露的长尾掉分问题最直接的产品回应：用"按需加算力"而非整体升级模型来补长尾短板。目前为 Beta。

### [2026-10-28](/today/2026-10-28)

LlamaIndex 提出 Document Parsing Protocol（DPP）v0.1：定义"正确解析"应该长什么样的开放规则集，140 条规则覆盖文本/表格/表单/图表/示意图，每条配示例页面与期望输出，脱胎于 ParseBench 标注指南（多级表头用带 colspan 的 HTML 保留、空白表单字段标 `[blank]`、图表转数值表格、示意图能转 Mermaid 则转否则文字描述、不可读文本标 `[illegible]`）。协议开源在 github.com/run-llama/document_parsing_protocol，可通过 Claude Skill 或 ChatGPT 参考文件直接使用；目前无联合发布方，能否被其他厂商采纳是判断它能否成为行业标准的关键观察点。

### [2026-10-22](/today/2026-10-22)

LlamaIndex 发布 OCRia-1：4B 参数专用视觉语言模型，支撑 LlamaParse，10 万+ 页训练数据（VLM 生成+人工复核+合成生成器）先 SFT 后 RLVR；ParseBench 87.4 分（领先第二名 12.1 分）、olmOCR-bench 83.5、PulseBench-Tab 84.1、fr-bench-pdf2md 72.1，四项基准均第一——4B 规模即可在表格/图表/公式这类难点上大幅超越更大的通用模型，印证"专用小模型碾压通用大模型"效率趋势已渗透到文档解析这个具体赛道（详见 [model-efficiency](/topics/model-efficiency)）。

### [2026-10-15](/today/2026-10-15)

LlamaIndex 发布 ExtractBench Pro：在原 370 篇文档的 ExtractBench 基础上新增 100 篇覆盖 6 类长尾难点（解读规则、自定义术语、条件聚合、关系图、图表/地图、超长单页）的合成文档，并引入"完美 Value F1 文档占比"新指标；30 分钟/文档限时下测试 12 套系统。结果：LlamaExtract 各档 Value F1 比原版基准下降 18.5~47.0 分，暴露"标准基准刷分"与"真实长尾抽取能力"的差距；0.25 美元/页以下 LlamaExtract 仍是成本-性能前沿，编码 Agent（Opus 0.41 美元/页、Astra 0.95 美元/页）分数更高但更贵且常超时——后续 10-29 "Max Effort" 档位正是对这里暴露问题的直接回应。

### [2026-10-07](/today/2026-10-07)

LlamaIndex 发布 OpenDocRouter：把前沿模型（Claude Opus 5.5、GPT-6 Luna、Gemini 3.8 Flash）与开源模型（MinerU2.5-Pro、TeleOCR、PaddleOCR-VL）统一到一个 API 下做文档转 Markdown，`layout: True` 输出带定位边界框的版式元素并跨模型标准化，按 token 计费、每千页 $0.86～$48.82（视模型选择）；定位为比 LlamaParse 更轻量的路由层，不是自建更强模型而是统一管理多个文档模型的 prompt 适配/限速/部署/成本优化，呼应 08-31 Cohere Parse V5"成本是独立选型维度"的趋势。

### [2026-10-05](/today/2026-10-05)

LlamaIndex 提出 Agentic OCR 三原则：自适应策略（复杂元素如表格/图表分配更多处理资源）、证据驱动纠错（纠正必须有证据证明确实改善结果）、有界执行（明确目标与时间/成本硬上限，拒绝开放式无限打磨）；首次把"Agentic OCR"从现象描述系统化成三条可操作设计原则，为"是否算得上 Agentic OCR"提供具体标尺。

### [2026-08-31](/today/2026-08-31)

Cohere 发布 Parse V5 并登陆 Microsoft Foundry：23 亿参数视觉语言模型，专用于文档解析，将 PDF/PPT/JPEG 页面转成带阅读顺序的 Markdown、HTML 表格、表单键值对、图像描述与边界框坐标；覆盖财务/保险/科研等领域文档，支持 9 种主要语言，单 GPU 每秒解析约 4.5 页；跑分测试中不是精度最高的模型，但以每千页 1.5 美元的成本取胜，现已通过 Cohere API、Model Vault、Microsoft Foundry、AWS SageMaker 提供，部署进 Foundry 后推理留在客户 Azure 租户边界内。呼应"整页平均指标会掩盖关键字段错误"——把"成本"作为独立可选的选型维度摆上台面，是解析赛道从单一追求准确率转向"准确率 vs 成本"多目标权衡的又一个具体样本。

### [2026-08-17](/today/2026-08-17)

LlamaIndex 发文详解用 Temporal 重构文档处理调度：从缺乏原生持久性/公平性原语的自建 RabbitMQ 方案迁移到 Workflow+Activity 模型，用信号量 Workflow 做并发控制、靠"持久化函数执行"消除机器 OOM 导致的静默任务死亡；现支持 130+ 文件类型，日均处理数千万页（详见 [agent-workflow](/topics/agent-workflow)）。

### [2026-08-12](/today/2026-08-12)

LlamaIndex 发文指出 LLM OCR 的错误不是变少了而是变得更难被发现：拆解三种主流架构（OCR+LLM 纠错、VLM 原生转录、agentic 分割路由）各自的失败模式，核心机制是视觉证据模糊时模型偏向语言先验而非图像证据；并指出 CER/WER 类整页平均指标会掩盖关键字段错误——生产系统需要分割、路由、校验回路、像素级引用等架构级控制手段。

### [2026-08-11](/today/2026-08-11)

LlamaIndex 发布 ExtractBench：370 份真实企业文档、14 套抽取系统的开放横评，按完整性（completeness）、根据性（grounding）、每页成本三维打分——是一周前"OCR 不会被前沿模型商品化"立场文章的可复现数据后续，把"专用解析器 vs 通用大模型"选型辩论从主张变成实测对比。

### [2026-08-05](/today/2026-08-05)

LlamaIndex 发文论证"文档 OCR 不会被前沿模型商品化"：ParseBench 上专用引擎领先 GPT-5.5 约 20 分且更便宜，视觉定位差距（8% vs 55-80%）是结构性的；实验室后训练算力不投文档阅读。带立场（自家基准）但论据值得纳入长期选型判断。

### [2026-08-04](/today/2026-08-04)

Firecrawl 开源 pdf-inspector（Rust，累计 8.2k star）：10-50ms 免 OCR 分类 PDF 类型（文本/扫描/图像/混合）并做位置感知抽取转 Markdown，支持 WASM 端侧运行——解析管线的"第一道分诊"组件化，与 Parse Gateway 的页面级路由同趋势。

### [2026-07-30](/today/2026-07-30)

LlamaIndex 发布 Parse Gateway：按页面内容特征把文档页路由到最合适的解析器——承认"单解析器不够"并给出工程化方案。

### 2026-07-28

建档。现状：VLM + 语义重建成为主流范式，Agentic Document Processing 取代传统 IDP；LlamaParse/Docling/Reducto/Unstructured 构成第一梯队，schema-based 结构化抽取独立成产品线。

### [2026-07-21](/today/2026-07-21)

LlamaIndex 发文论证模板 OCR 的真正替代品是 agentic 解析而非更好的模板——版式自适应是代际差异。
