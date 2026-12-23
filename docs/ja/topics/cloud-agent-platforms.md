# Cloud Agent Platforms

## 概要

4 大クラウドベンダーのマネージド Agent プラットフォーム：AWS **Bedrock AgentCore**、Microsoft **Azure AI Foundry**（Agent365 管理プレーン付き）、Google **Gemini Enterprise Agent Platform**（2026 年 4 月の Cloud Next で Vertex AI を再編、ローコードの Agent Studio とサブ秒コールドスタートの Agent Runtime を含む）、Anthropic **Claude Managed Agents**。加えて Salesforce Agent Fabric のような SaaS 系プレイヤーも存在する。

## なぜ重要か

2026 年、エンタープライズ Agent プラットフォーム市場は統合期に入った——自前でランタイムを構築する必要性は下がり、プラットフォーム選定がアーキテクチャ上の最初の決断になっている。一度選ぶとクラウドに深く結びつき、移行コストは高い。

## コアコンセプト

- **選定の第一法則は既存のクラウドに従うこと**：Azure 利用者 → AI Foundry、AWS → Bedrock AgentCore、GCP → Gemini Enterprise Agent Platform。クロスクラウドの中立性が求められる場合にのみ Anthropic/OpenAI への直接接続を検討する。
- **各社の強み**：AgentCore はモデル面が最も広い（30+ モデルを統一 API 下に集約、Claude/Llama/Mistral を含む）；Foundry は GPT ファミリーと M365/Copilot Studio に深く結びつく；Google は ML 負荷の高いワークロード、ネイティブなマルチモーダル、A2A プロトコルに強い（Gemini API の Managed Agents はフック/予算ガードレール/定期トリガーといった本番運用機能を既に揃えている）；Managed Agents は Claude エコシステムと API レベルのエンジニアリング（effort、webhook、イベントストリーム、セッション予算のハード上限、アドバイザーモデル、データ配置の制御、GitHub からの skill ロード）に強い。
- **ホスト型 Deep Agents が新カテゴリに**：Claude、Gemini に続き、LangSmith の Managed Deep Agents（2026-08 公開ベータ）はオープンソースフレームワークをホスト型ランタイムに包み込んだ——永続実行・サンドボックス・メモリ・可観測性をまとめて提供する。「フレームワークはオープン、ランタイムはホスト型」が各社共通の路線になりつつある。
- **ホスト化が解決すべき 7 種のインフラ課題**：ランタイムの信頼性、ユーザー向けのイベントストリーミング、信頼できない Agent 生成コードの安全な実行、コンテキスト管理、性能評価、メモリシステム、権限管理——LangChain は各製品ページに散在していた「なぜマネージドを使うべきか」という論点を 1 つのチェックリストにまとめ、自前構築 vs マネージドの判断に直接使えるようにした。
- **デプロイ方式は 3 択**：フルマネージドのクラウドサービス／BYOC（Bring Your Own Cloud——顧客自身のクラウドアカウント内のクラスタで稼働し、データがプライベート環境の外に出ない）／完全セルフホスト——BYOC は「ホスティングの利便性」と「データ主権」の中間的な選択肢で、LangSmith は既に AWS 上でこの方式を GA にしている。
- **管理プレーン**：Agent365 のような「Agent 向け MDM」は 2026 年に現れた新しい層——企業は数百〜数千の Agent のアイデンティティ・権限・監査を一元管理する必要がある。
- **現実の主流は「人がレビューしてから実行」**：多くの企業はまだ assisted workflow 段階にあり、完全自律の本番パイプラインは少数派。

## 関連技術

- [enterprise-ai-agents](/ja/topics/enterprise-ai-agents)（デリバリーモデルとエンタープライズ導入の視点）
- [agent-frameworks](/ja/topics/agent-frameworks)（フレームワーク層。プラットフォームとよく組み合わされる：AWS+LangGraph、GCP+ADK）
- [claude-models](/ja/topics/claude-models)（Managed Agents のモデル基盤）
- [a2a](/ja/topics/a2a)（Google プラットフォームがネイティブ対応する Agent 間連携プロトコル）

## ベストプラクティス

- プラットフォームは「データがどこにあるか、アイデンティティ基盤がどこにあるか」で選ぶ。モデルのベンチマークで選ばない。
- Agent の定義とオーケストレーションロジックはフレームワーク層に書く（可搬性を保つ）。プラットフォームは純粋にランタイムとして扱い、ロックインを減らす。

## 推奨学習リソース

- [3 大クラウド Agent プラットフォーム比較決定ガイド（AgentMarketCap）](https://agentmarketcap.ai/blog/2026/04/07/azure-ai-foundry-enterprise-agent-platform-2026)
- [AWS Bedrock vs Microsoft Foundry vs Vertex AI 2026](https://www.epcgroup.net/blog/aws-bedrock-vs-microsoft-foundry-vs-vertex-ai-2026)

## Timeline

### [2026-12-21](/ja/today/2026-12-21)

OpenAI の GPT-Ada が Microsoft Foundry のプライベートプレビューを通じて利用可能に（申請審査が必要）、同日 GPT-6.3 Astra が Foundry 上で本番 Agent 向けに正式 GA に——OpenAI のモデルが発表から短期間で Foundry に登場するというペースの継続（モデル自体の詳細は [openai-models](/ja/topics/openai-models)）。

### [2026-12-09](/ja/today/2026-12-09)

LangChain が **LangSmith Managed Agents** を正式ローンチ：Deep Agents harness と LangSmith Agent Server（メモリ・スケジューリング・認証を内蔵）を束ね、常駐・目標追求型 Agent 向けの完全なホスト型製品にした——目標追求、常駐運用（アイドル時のスケールダウン／クラッシュ復旧／途中での人手介入）、自己学習（スコープ付きメモリ+「夢見る」レビュー）、マルチチャネル対応、ガバナンス（モデル/ツールゲートウェイ、送信許可リスト、キルスイッチ、監査ログ）を備え、LangSmith Cloud／BYOC／セルフホストの 3 通りでデプロイ可能。Claude Managed Agents、Gemini Enterprise Agent Platform に続き、「常駐 Agent 向けホスト型ランタイム」を独立した戦略製品ラインとして確立したもう 1 社となった（完全なアーキテクチャの流れは [deep-agents](/ja/topics/deep-agents) を参照）。

### [2026-12-01](/ja/today/2026-12-01)

Anthropic の Managed Agents が Amazon Bedrock に対応（ベータ）。これまで主に Claude API への直接接続経由で提供されていた——Claude モデルとホスト型機能が複数クラウドへ同時展開されてきたペースの継続で、既に Bedrock エコシステムにいる企業は直接チャネルに切り替えずに Managed Agents のフル機能を利用できるようになった。

### [2026-11-19](/ja/today/2026-11-19)

LangChain が **LangSmith Tool Gateway** を公開ベータで提供開始：Agent のツール呼び出しの背後にある認証情報・アイデンティティ・アクセス権限を 1 つのゲートウェイ URL に集約する（URL で任意の MCP サーバーを登録、または組み込みコネクタを使用、大量のツールを「ツールキット」にまとめる、2 種類のアイデンティティモード、拒否/承認ポリシー、呼び出し単位のトレーシング）。任意の MCP クライアントと互換性があり、既存の LLM Gateway を補完するとともに、LangSmith Managed Agents のガバナンス層の基盤の 1 つとなる（プロトコル/ツール側の詳細は [mcp](/ja/topics/mcp) を参照）。

### [2026-10-22](/ja/today/2026-10-22)

Anthropic が Google Cloud 上で自社ホストの「Claude Models on Google Cloud」を提供開始、GCP Marketplace 経由で課金される——これまでの Vertex AI 経由の統合とは別の、マルチクラウド展開戦略におけるもう 1 つのチャネル（詳細は [claude-models](/ja/topics/claude-models)）。

### [2026-10-19](/ja/today/2026-10-19)

Microsoft Foundry が一括で 3 つの機能を GA：**Routines**（タイマー／GitHub／Teams イベントでトリガーされる定期実行 Agent）、**Tool Search**、**A2A プロトコル対応**；GPT-6 Astra／GPT-6.1 Sol／GPT-6 Luna の全ラインが統一 105 万トークンのコンテキストウィンドウで参入；音声 Agent が公開ベータに入る。Routines と A2A 対応は、4 大クラウド Agent プラットフォーム競争における Foundry の弱点補強の重要な一手（詳細は [a2a](/ja/topics/a2a)）。

### [2026-10-16](/ja/today/2026-10-16)

OpenAI の Agents API サンドボックスに Artifact SDK（対話可能な成果物の生成）と、表計算／プレゼンテーション／文書向けの組み込み skill が追加され、「Ultrafast」実行モードも登場——同時期の LangChain Deep Agents、Anthropic Managed Agents の機能拡張と方向性が一致しており、3 社とも「より速く、既存ツールをより上手く使う」方向へ収斂している（詳細は [deep-agents](/ja/topics/deep-agents)）。

### [2026-10-13](/ja/today/2026-10-13)

LangSmith が AI Search を公開ベータで提供（LangSmith Cloud、米国/EU/APAC の GCP リージョンで無料）：キーワードではなく自然言語で探したい「振る舞い」を記述して Agent の実行トレースを検索する。専用の高速判定モデルがトレースを読み、該当するセッションを返す（例：「ユーザーは不満を示したか」「PII の漏洩はあったか」「Agent はタスクを完了したと主張したが実際はしていなかったか」）。trajectories でトレースを正規化・圧縮しクエリを高速化する——「イベントのキーワード検索」から「意味的な振る舞い検索」への可観測性のアップグレード（詳細は [agent-evaluation](/ja/topics/agent-evaluation)）。

### [2026-10-06](/ja/today/2026-10-06)

Gemini Enterprise に Antigravity 管理コントロールが追加：管理者は Boost（複雑なアルゴリズム/深いデバッグタスク向けの階層型マルチ Agent アーキテクチャ、既に GA）と Teamwork（大規模・長時間プロジェクトで自律サブ Agent を調整、プレビュー段階）の利用可否を一元管理できるようになった——Google 版「エンタープライズ Agent 機能にガバナンススイッチを付ける」の実装。

### [2026-09-24](/ja/today/2026-09-24)

Microsoft Foundry に音声 Agent の公開ベータが追加（サブ秒レイテンシ、80+ 言語/140+ 地域、Web/Teams/Teams Phone/Twilio へのデプロイに対応、プロンプト方式とホスト方式の両方をサポート）、モデル選択肢が拡大（GPT-6 系 SKU と Claude Opus 5.5 を追加）、継続的最適化機能が追加（本番トレースから品質/レイテンシ/コストに向けて Agent を継続的にチューニング）——音声 Agent は Google Gemini Live に対抗する最後のピースを埋めた（詳細は [voice-agents](/ja/topics/voice-agents)）。同日 LangChain が LangSmith の 5 つの更新を発表：Engine v2（Agent の障害を自動診断する Engine にレッドチーム検証と自動テストを追加）、**Managed Deep Agents v0.8**（アイデンティティ認証・メモリ管理・メッセージチャネルを追加——09-09 の Connections に続くホスト型ランタイムのさらなる拡張）、Trajectories（Agent セッション全体を可読化したビュー）、LangSmith Fine-Tuning（プラットフォーム内蔵のファインチューニング）、LangSmith Custom Apps（Agent データを中心にしたカスタム UI の構築）——LangSmith はツール集合から統合 Agent 生産プラットフォームへ収斂しつつある（詳細は [deep-agents](/ja/topics/deep-agents)）。

### [2026-09-22](/ja/today/2026-09-22)

GPT-6 Astra/Sol/Luna の全ラインと発表直後の Claude Opus 5.5 が同日に Microsoft Foundry の本番 Agent 向けに参入し、統一されたモデル評価/デプロイ/ガバナンス管理プレーンに組み込まれた——新モデルのリリースからプラットフォーム掲載までの間隔が縮まっており、2 つのモデルラインを同じ場で直接比較して選定できるようになった（詳細は [openai-models](/ja/topics/openai-models) ・ [claude-models](/ja/topics/claude-models)）。

### [2026-09-05](/ja/today/2026-09-05)

Microsoft Foundry に GPT-6 Astra が登場（09-03 リリース）：Limited Access Program を通じて段階的に開放され、現時点では Global と米国データリージョンでのみ購入可能——**EU データリージョンは非対応**；料金は Global 標準層で 100 万トークンあたり 10～75 ドル（コンテキスト長で階層化）、米国リージョンにはプレミアムが上乗せされる；Standard（従量課金）と Provisioned Throughput（専用スループット）の 2 通りの購入方式；Microsoft Entra のアイデンティティ管理、暗号化、専用ネットワーク、全操作ログと統合。08-31 の xAI Grok 4.6 統合から続く「マルチベンダー・モデルマーケットプレイス」戦略を継続しているが、今回は初めて明確な地域制限と段階的アクセスを伴う——Critical レベルのサイバーセキュリティ格付けが、クラウドベンダー側のアクセスポリシーに直接波及している（詳細は [openai-models](/ja/topics/openai-models)）。

### [2026-08-31](/ja/today/2026-08-31)

Microsoft Foundry（旧 Azure AI Foundry）が xAI Grok 4.6 を公開プレビューで導入：1.5T 規模のモデルファミリーで、長時間推論と複雑なワークフローに重点を置き、コードエンジニアリング・オフィス生産性・科学研究・推論最適化タスクをカバー、Foundry の統一モデル評価/デプロイ/ガバナンス管理プレーンに組み込まれる。「マルチベンダー・モデルマーケットプレイス」戦略（既に GPT/Cohere/Llama/Mistral を統合済み）を継続しており、「モデルより先にプラットフォームを選ぶ」という考え方をさらに裏付ける——既に Azure エコシステムに結びついた企業は、ベンダー契約を切り替えずにより多くのフロンティアモデルを評価できる。同日 Foundry Agent Service が Azure Cosmos DB による長期メモリのリファレンス実装を公開（詳細は [agent-memory](/ja/topics/agent-memory)）。

### [2026-08-19](/ja/today/2026-08-19)

Claude Managed Agents にネットワークツールのドメイン許可/拒否リストが追加：Agent の `web_search`/`web_fetch` ツールに `allowed_domains` または `blocked_domains` を設定可能になり、`web_fetch` は `max_content_tokens` にも対応——ホスト型 Agent のネットワークアクセスにおける最小権限原則のさらなる具体化。同じバッチで Agent Skills API が正式 GA（詳細は [agent-skills](/ja/topics/agent-skills)）、Claude API のブラウザ/コンピュータツールやセルフホスト型サンドボックスへのメモリストアのマウントも同時にリリース（詳細は [agent-sandboxes](/ja/topics/agent-sandboxes) ・ [agent-memory](/ja/topics/agent-memory)）。

### [2026-08-12](/ja/today/2026-08-12)

LangChain が「Why managed agents are the next big thing in agent building」を公開：Agent を本番投入する際に解決すべき 7 種のインフラ課題（ランタイムの信頼性、イベントストリーミング、信頼できないコードの安全な実行、コンテキスト管理、性能評価、メモリシステム、権限管理）を体系的に列挙し、マネージドサービスがこれらのインフラをまとめて提供することで開発者はビジネスロジックに集中できると主張。同日、LangSmith の BYOC デプロイ方式が AWS 上で正式 GA——企業は自社の AWS アカウント内のクラスタで LangSmith を稼働させ、データをプライベート環境の外に出さずに済む。ホスティングの利便性とデータ主権の中間にある第 3 のデプロイ選択肢（詳細は [deep-agents](/ja/topics/deep-agents)）。

### [2026-08-07](/ja/today/2026-08-07)

Claude Managed Agents が一度に 4 つの機能をリリース：セッション予算のハード上限（`budget_reached` で自動一時停止）、Advisor アドバイザーモデル（メインスレッドの途中でより強力なモデルに戦略的助言を求める）、`inference_geo` 推論地理制御（データ配置のコンプライアンス）、マウントされた GitHub リポジトリから skill を自動発見してロードする機能。同日、LangSmith が Managed Deep Agents を公開ベータでリリースし、Deep Agent のホスト化を製品ラインとして打ち出した 3 社目となった（詳細は [deep-agents](/ja/topics/deep-agents)）。

### [2026-08-01](/ja/today/2026-08-01)

Claude Managed Agents：Dreams（research preview）が Opus 5 に対応——新モデルのリリースから 1 週間でホスト型製品ラインに浸透した。

### [2026-07-28](/ja/today/2026-07-28)

Google が Gemini API Managed Agents を拡張：デフォルトモデルが Gemini 3.6 Flash にアップグレード；サンドボックス内の pre/post 実行フック（ツール呼び出しのインターセプト/lint/監査）；`max_total_tokens` 予算ガードレール、cron 定期トリガー、Environments API、無料枠——本番運用機能が Claude Managed Agents に肩を並べた。

同日に Topic 作成。現状：4 大クラウドプラットフォームすべてが本番利用可能になり、市場は統合期に入った——Google は Vertex AI を Gemini Enterprise Agent Platform に再編（2026 年 4 月）、Microsoft は Agent365 管理プレーンを立ち上げ、AWS AgentCore は大規模本番運用段階に入り、Salesforce は Agent Fabric を再始動した。
