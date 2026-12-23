# Claude Models

## 概要

Anthropic の Claude モデルファミリー。現在の主なティア：フラッグシップの Opus 系（最新は Opus 5.6）、バランス型の Sonnet（最新は Sonnet 5.6）、Opus の上位に位置する Mythos クラス（最新は Fable 5.2 / Mythos 5.2。両者は同一の基盤モデルだが安全対策のレベルが異なり、Fable は全ユーザー向けに一般提供、Mythos は Cyber/Life Sciences 検証プログラムで認証された信頼済み組織限定）、軽量の Haiku。Claude API、Amazon Bedrock、Google Vertex AI、Microsoft Foundry、Google Cloud（Anthropic 自社運営のホスティング）から利用できる。

## なぜ重要か

Claude はエージェントとコーディング用途における主流のモデル選択肢のひとつ。モデルラインの更新（コンテキストウィンドウ、effort 機構、価格、破壊的変更）はいずれも、LLM アプリケーションのモデル選定・コスト・移行作業量に直結する。

## コアコンセプト

- **Effort レベル**：`low` / `medium` / `high` / `xhigh` / `max` の 5 段階。Opus 5 以降の主要な制御手段で、手作業のプロンプト調整の多くを置き換える。`max` は能力最優先のクリティカルな作業向け。
- **Thinking**：拡張思考。Opus 5 ではデフォルト有効。effort `xhigh`/`max` では無効化不可（400 が返る）；Opus 5.5 以降は常時オンで完全に無効化不可；Sonnet 5.5 以降は effort が `high` 以下の場合、旧来の `"disabled"` の代わりに `thinking: {"type": "between_tools"}` を使用する必要がある——「適応的思考はデフォルトでオン、完全な無効化は不可」が Opus 帯から Opus/Sonnet 両帯の統一方針へと広がりつつある。
- **コンテキストと出力**：Opus 5 は 1M トークンコンテキスト（デフォルト＝最大）、最大出力 128k；Opus 5.5 も同じ仕様を維持。
- **アカウント間の隔離**：Sonnet 5.5 以降、thinking ブロックはそれを生成したアカウントまたは連携アカウント内でのみ機能する——マルチテナント/マルチアカウント編成で注意すべき新しい境界。
- **Fast mode**：Opus 帯モデルを高速出力で動かす（小型モデルへの格下げではない）。対応モデルは世代により変わる（4.7 は廃止——4.8 / 5 を使用）。
- **ローカルセッションのコンプライアンス監査**：Compliance API がユーザー自身のマシン上で動く Cowork / Claude Code セッションの完全な転記を取得可能に（`GET /v1/compliance/apps/sessions/local` 系エンドポイント）。企業側の Agent 可観測性を「推論前ブロック」（Inference Hooks）から「事後監査」まで拡張。
- **導入価格の恒久化**：Sonnet 5 の導入価格（$2/$10・100 万トークンあたり）が長期標準価格となり、予定されていた値上げは取りやめ——安定価格で長期利用のコミットメントを得る定価戦略。

## 関連技術

- Claude Code（未作成）
- Claude Managed Agents（ホスト型エージェントランタイム）
- Amazon Bedrock / Vertex AI / Microsoft Foundry（サードパーティ提供チャネル）

## ベストプラクティス

- Opus 5 への移行時は 2 点を確認：高 effort と `thinking: disabled` の組み合わせ（400 になる）、Opus 4.7 fast mode への依存（廃止済み）。
- 品質/コスト/レイテンシのトレードオフはモデルの切り替えではなく effort で調整する。

## 推奨学習リソース

- [Claude プラットフォーム リリースノート](https://platform.claude.com/docs/en/release-notes/overview)
- [What's new in Claude Opus 5](https://platform.claude.com/docs/en/about-claude/models/whats-new-opus-5)
- [モデル概要](https://platform.claude.com/docs/en/about-claude/models/overview)

## Timeline

### [2026-12-22](/ja/today/2026-12-22)

Messages API に Resumable Messages（beta）を追加：`max_tokens`、タイムアウト、一時停止によって途中で切れたレスポンスを、リクエスト全体をやり直すことなく再開トークンで続きから受け取れるようになった——12-09 の非同期ツール呼び出しを直接補完するもので、両者合わせて長時間稼働する Agent リクエストがネットワーク/タイムアウト面でより堅牢になる。

### [2026-12-21](/ja/today/2026-12-21)

Claude Opus 5.6（`claude-opus-5-6`、100 万トークンあたり 4/20 ドル）と Claude Sonnet 5.6（`claude-sonnet-5-6`、100 万トークンあたり 2/10 ドル）が発表。両モデルとも 100 万トークンのコンテキストウィンドウを持ち、Claude API、Bedrock、AWS/GCP 上の Claude Platform（両方のマネージド方式）、Microsoft Foundry から利用可能（Bedrock の Mantle エンドポイントにはまだ未対応）。Opus 5.6 は 30 日間のデータ保持を要求する（ZDR 適格組織を除く）。**Sonnet 5.6 はデフォルトの思考強度を `medium` に変更（5.5 のデフォルトは `high` だった）——本ナレッジベースが記録した中で初めて、フラッグシップモデルのデフォルト思考強度が引き上げや維持ではなく「引き下げ」られた事例**であり、Sonnet 帯の能力がデフォルトで思考強度を最大にしなくても基準を満たせる水準まで向上したことを意味するのか、それともコスト/レイテンシと品質の新たなトレードオフなのかは、今後の世代でこの方向が続くかどうか引き続き注視する価値がある。新しい stop reason `schema_enforcement_failed`（構造化出力/厳格なツール呼び出しの失敗時）を追加。**破壊的変更**：system prompt/ツールリスト/過去のメッセージを編集するコードや、thinking 要約のタイミング情報を読み取るコードは、アップグレード後に動作しなくなる可能性がある。Google Cloud 上の Opus 5.6 は Fast mode（プレミアム課金）に対応。同日、Claude Code v2.1.354 は Opus 5.6/Sonnet 5.6 を多くのプラン/プロバイダーでデフォルトモデルに設定した（Enterprise は管理者の有効化操作が必要。詳細は [coding-agents](/ja/topics/coding-agents)）。

### [2026-12-18](/ja/today/2026-12-18)

TLS は P-384 鍵へ移行予定で、将来的には TLS 1.3 が必須になる——P-384 未対応で TLS 1.2 に固定されたクライアントは前もってアップグレードが必要で、典型的な「見落とされがちで、期限切れ後は突然接続できなくなる」類のインフラ破壊的変更。同日、MCP ツールの画像返却が beta に入った（詳細は [mcp](/ja/topics/mcp)）。

### [2026-12-17](/ja/today/2026-12-17)

Anthropic が Claude Conjectures を発表：Claude Agent が Anthropic の分子生物学チームと協力して生成した数百件の AI 生成生物学仮説（公開ゲノミクスデータに基づき、約 2 か月かけて数万件の候補から選定）を収録したオープンカタログで、外部の科学者による検証に向け最大 1 億ドルの助成（1 プロジェクトあたり現金約 12 万ドル＋ Claude クレジット約 10 万ドル）を提供する；すでに 4 件の仮説が予備的な実験室的証拠を得ている。同じ週に登場した 12-15 の LangChain Deep Agents のタンパク質設計事例と並び、「AI 駆動の科学研究」の 2 つの並行する着地モード——仮説生成＋検証資金提供 vs 候補案の直接生成——として比較できる（詳細は [deep-agents](/ja/topics/deep-agents)）。

### [2026-12-16](/ja/today/2026-12-16)

Anthropic が同日に複数のプラットフォーム/ツール更新を発表：Rust SDK ベータ版（`cargo add anthropic`、型付きリクエスト/ストリーミング/構造化出力/OTel トレーシングに対応、1.0 前は破壊的変更の可能性あり）；OpenTelemetry エクスポートが正式 GA に（beta ヘッダー不要）；「Sign in with Claude」ベータ版（サードパーティアプリ/コネクタ向けの OAuth 方式サインイン）。同日、Claude Code のデフォルトサブエージェント並行実行数上限が 20 から 64 に引き上げられた（メモリ 4GB 以下のマシンでは引き続き 32、`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` で上書き可能）——マルチ Agent Team モードを多用するワークフローでは、同時に実行できるサブエージェント数に直接影響する（詳細は [coding-agents](/ja/topics/coding-agents)）。

### [2026-12-09](/ja/today/2026-12-09)

Messages API が非同期ツール対応を追加：時間のかかるツール呼び出しはまずリクエスト全体を保留するのではなく `status: "running"` を返せるようになった——同期的なツール呼び出しモデルへの基本的な拡張で、本当に時間のかかる処理（長時間バッチ処理、外部システムの承認フローなど）をポーリングやクライアント側でのリクエスト分割を使って疑似的に非同期化する必要がなくなる。同日 Admin API に IP 許可リスト管理が追加、Security Center がエンタープライズ向けに正式 GA に。

### [2026-11-23](/ja/today/2026-11-23)

Claude Opus 4.5 の退役を発表、2027-01-22 にサービス終了——Sonnet 4.5 の退役時と同様、約 2 か月の移行期間というペースを踏襲。同日、Claude Code の Code Mode（[coding-agents](/ja/topics/coding-agents) の 11-12 の項目を参照）が Bedrock/Vertex/Foundry/AWS 上の Claude Platform に拡大。

### [2026-11-09](/ja/today/2026-11-09)

Claude Fable 5.2 と Claude Mythos 5.2 が登場：Opus 5.5 の上位に位置づけられ、Fable は一般提供、Mythos は引き続き Cyber/Life Sciences 検証プログラムで認証された信頼済み組織限定。価格は 100 万トークンあたり $8/$40 を維持；fast mode（出力最大 2.5 倍高速化）は $16/$80。出力速度は 5.1 世代より約 30% 向上。主要ベンチマーク：FrontierCode 2.0 で 49.1%（Fable 5.1 の 32.4%、Opus 5.5 の 45.5%、GPT-6 Astra の 42.8%、Gemini 4 Carbon の 41.1% と比較）；OSWorld 2.1 で 89.3%；Humanity's Last Exam（ツールあり）で 74.2%。High effort では、Fable 5.2 のコーディングスコアが Opus 5.5 の最高成績に匹敵し、コストは約半分——モデル切り替えではなく effort ティアで選択するという戦略の継続。**破壊的変更**：`prefix_mismatch_behavior` が未設定の場合、失敗したプレフィックスチェックは直接 400 を返すようになった；旧版の `computer_20251124` ツールは Bedrock 以外では 400 を返す；Advisor ツールは Fable/Mythos 5.2 のみを相談対象として受け付ける；thinking ブロックはモデル切り替えをまたいで破棄される；30 日間のデータ保持が必須。

### [2026-10-22](/ja/today/2026-10-22)

Claude モデルが Google Cloud に登場（「Claude Models on Google Cloud」）：Anthropic 自社運営のホスティングで、GCP Marketplace 経由で課金される。これまでの Vertex AI 経由の統合とは別物——Bedrock、Vertex AI、Microsoft Foundry に続く「マルチクラウド展開」戦略のもう一つのチャネル（詳細は [cloud-agent-platforms](/ja/topics/cloud-agent-platforms)）。

### [2026-10-21](/ja/today/2026-10-21)

Anthropic が新しい API メジャーバージョン `2026-10-21` を発表、全クライアント SDK のメジャーバージョンアップが同時に実施された——Python 2.0.0、TypeScript 1.0.0、C# 13.0.0、Go 2.0.0、Java 3.0.0、PHP 1.0.0（新規）、Ruby 2.0.0、`ant` CLI 2.0.0——いずれも MIT ライセンスから Apache 2.0 へ再ライセンスされた。Apache 2.0 には明示的な特許許諾条項があり、企業の法務レビューに有利；ほぼ全言語の SDK が同日にメジャーバージョンを上げたということは、背後に複数言語にまたがる破壊的なインターフェース変更があることを意味し、アップグレード前に各言語 SDK の changelog を個別に確認する必要がある。

### [2026-10-09](/ja/today/2026-10-09)

Claude Managed Agents が Dynamic Workflows をプレビュー公開（`managed-agents-2026-04-01` beta header が必要）：数百件の文書レビューのような「同種の項目を大量に処理する」タスク向けに、Agent 自身がワークフロープログラムを書けるようになった——複数の Agent を段階的にスケジューリングして並行作業させ、各段階の結果を統合する；ワークフローはサーバー側でバックグラウンドの workflow run として実行され、`workflow_run.*` イベントで追跡できる。`multiagent` を `{"type": "multiagent_20261001", "workflows": {"type": "enabled"}}` に設定して有効化。Managed Agents が「ツールを持つ単一の Agent」から「自らマルチ Agent 編成プログラムを生成しホスト実行する Agent」へ進化する一歩——編成ロジックの生成自体を Agent に委ねている（詳細は [deep-agents](/ja/topics/deep-agents)）。

### [2026-10-07](/ja/today/2026-10-07)

Claude Haiku 5.5 発表：100 万トークンのコンテキストウィンドウ、12.8 万の最大出力、effort パラメータで駆動する適応的思考、Claude API・Amazon Bedrock・AWS/Google Cloud 上の Claude Platform・Microsoft Foundry で提供。Haiku 4.5 からの破壊的変更：手動の思考予算（`budget_tokens`）指定が 400 エラーを返す、適応的思考がデフォルトで有効になり応答が `thinking` ブロックから始まることがある。Claude の 3 階層（Opus/Sonnet/Haiku）すべてが 1 か月以内に 5.5 世代への刷新を完了。同日：Sonnet 5.5 のプロンプトキャッシュ読み取り価格が $0.20 から $0.10/百万トークンに低下（基礎入力価格の 0.05 倍、以前は 0.1 倍）；Python/TypeScript SDK にブラウザ使用ツールとコンピュータ使用ツールのベータ版ラッパークラスを追加；Max/Team サブスクリプションに毎月の API クレジットを追加；Managed Agents に `allowed_hosts` ネットワーク許可リストとデータ漏洩対策の URL 出典制限を追加——`web_fetch` は本セッションのユーザーメッセージ本文に既に出現した URL のみを取得できるようになった（詳細は [agentic-safety](/ja/topics/agentic-safety)）。

### [2026-09-30](/ja/today/2026-09-30)

Claude Sonnet 4.5（`claude-sonnet-4-5-20250929`）の退役を発表、2026-11-30 にサービス終了、発表されたばかりの Sonnet 5.5 への移行を推奨——2 か月の移行期間は最近のモデル退役の典型的なペース。

### [2026-09-28](/ja/today/2026-09-28)

Claude Sonnet 5.5 発表：effort が `high` 以下の場合、旧来の `"disabled"` の代わりに `thinking: {"type": "between_tools"}` を使用する必要がある；`tool_choice` の `any`/`tool` は 400 を返すようになった；旧版の `computer_20251124` コンピュータ使用ツールは Claude API/Google Cloud で受け付けなくなった；Advisor ツールは Opus 4.8、4.7、Sonnet 5 を相談対象として受け付けなくなった；thinking ブロックはそれを生成したアカウントまたは連携アカウントに限定される。09-22 の Opus 5.5 に続き、1 週間のうちに Opus と Sonnet 両階層の同世代アップグレードが完了した。

### [2026-09-22](/ja/today/2026-09-22)

Claude Opus 5.5 発表：デフォルトかつ最大となる 100 万トークンのコンテキストウィンドウ、12.8 万の最大出力、適応的思考が常時オンで無効化不可（`thinking: disabled` は 400 エラー）；価格は 100 万トークンあたり $4/$20；Claude API、Amazon Bedrock、AWS/Google Cloud 上の Claude Platform、Microsoft Foundry で同時提供。破壊的変更：`tool_choice` の `any`/`tool` は 400 を返す；コンピュータ使用ツールはアップグレード版の `computer_toolset_20260801` が必須。同日、Fast Mode のリサーチプレビュー（Opus 5.5 専用）と Inline Tools のベータ（会話途中の system メッセージでツールを定義可能）も公開、同日 Microsoft Foundry にも登場（詳細は [cloud-agent-platforms](/ja/topics/cloud-agent-platforms)）。

### [2026-09-17](/ja/today/2026-09-17)

Anthropic が Life Sciences Verification Program（LSVP）のベータを開始：検証済みチームは Fable 系列の薬物発見/研究生物学/臨床開発/製造に関するデフォルトのブロックを、チーム単位で年次更新される Standard Use と、プロジェクト単位で 6 か月間の High-risk Use（Opus 5/Sonnet 5 のライフサイエンス関連ブロックを完全に解除）の 2 段階で解除できる；執行方式は個別リクエストのリアルタイムブロックからオフラインの行動パターン監視へ移行し、データは 30 日間保持される——08-27 に予告されていたライフサイエンスアクセスプログラムの正式な製品化（詳細は [agentic-safety](/ja/topics/agentic-safety)）。

### [2026-09-01](/ja/today/2026-09-01)

Claude Fable 5.1 と Claude Mythos 5.1 を発表：Terminal-Bench-Science 0.1 は Fable 5 の 24.7% から 52.6% へ倍増以上に上昇；Terminal-Bench 4.0 コーディングベンチマークでは Fable 5.1 が 55.8%（Fable 5 は 42.0%、Opus 5 は 52.3%）、Mythos 5.1 はより緩やかな安全対策の下で 60.9% に到達；GDPval-AA v2 知識労働ベンチマークのスコアは 1,853（Opus 5 は 1,824）。キャッシュ読み取りコストは 75% 削減され、通常のワークロードで総コストが約 25%、高度に Agentic なワークロードでは最大 45% 削減、基本料金は $10/$50（100万トークンあたり）を維持；サイバーセキュリティの誤検知は 60% 減少。デフォルトで 100 万トークンのコンテキストウィンドウ、最大出力 12.8 万トークン、常時オンの適応的思考；生成コンテンツには電子透かしと C2PA コンテンツクレデンシャルが付与され、両モデルとも 30 日間のデータ保持が必須。同日 Enterprise Frontier Safeguards も発表（詳細は [agentic-safety](/ja/topics/agentic-safety)）。

### [2026-08-27](/ja/today/2026-08-27)

Anthropic が Model Hardware Standard（MHS）をプレビュー：Agent が実験室/製造機器を並行して安全に操作できる共有規格で、モデルに依存せず MCP などの標準プロトコル経由でアクセスでき、機器統合を数週間/数か月から数時間に圧縮する（詳細は [agentic-safety](/ja/topics/agentic-safety)）。同日、科学者向けに Claude Team の無料/割引席を 1 万席開放すると発表——Claude Science（06-30 発表）を土台とし、生命科学研究者に Mythos 級モデルを開放する政府提携アクセスプログラムも伴う——科学研究がエンタープライズ Agent と並ぶ第 2 の重点製品ラインになりつつある。

### [2026-08-26](/ja/today/2026-08-26)

Compliance API のセッション関連エンドポイント（Cowork、Claude Code）が正式 GA に；ローカルセッション取得が Claude Science と Claude for Microsoft 365（Excel/PowerPoint/Word/Outlook）セッションの完全な転記もカバーするようになった。Claude Enterprise 向け beta——コンプライアンス監査能力が Claude の製品面の拡大に合わせて広がっている。

### [2026-08-20](/ja/today/2026-08-20)

Claude Python SDK v1.0 をリリース：HTTP 層を `httpx` から保守された API 互換フォーク `httpx2` へ移行；legacy Text Completions API など長期間廃止予定だったインターフェースを削除；Python 3.10+ が必須——大型版の負債整理リリースで、旧来のパターンに依存する統合にとっては破壊的変更となる。

### [2026-08-19](/ja/today/2026-08-19)（補漏）

Claude API がブラウザ使用ツール（`browser_toolset_20260801`、ブラウザのビューポート内で動作しスクリーンショットではなく無障害ツリーを読む）を追加、コンピュータ使用ツールが GA に、Managed Agents の自托管サンドボックスが記憶ストアの接続に対応（詳細は [agent-sandboxes](/ja/topics/agent-sandboxes) ・ [agent-memory](/ja/topics/agent-memory)）。

### [2026-08-11](/ja/today/2026-08-11)

Compliance API にローカルセッション取得エンドポイントが追加：ユーザー自身のマシン上で動く Cowork / Claude Code セッションの完全な転記を取得可能に。Claude Enterprise 向け beta。08-05 に導入された Inference Hooks と合わせ、推論前ブロックと事後監査の完全な閉ループが形成される（詳細は [agentic-safety](/ja/topics/agentic-safety)）。

### [2026-08-10](/ja/today/2026-08-10)

Claude Sonnet 5 の導入価格（$2/$10・100 万トークンあたり）が長期標準価格に。2026-09-01 に予定されていた $3/$15 への値上げは取りやめ——主力モデルの価格に関する不確実性が収束したシグナル。

### [2026-08-07](/ja/today/2026-08-07)

Fable 5 の生物学安全性分類器を再学習：分類「憲法」を書き直し、良性用途の例外規定を追加、専門家フィードバックと更新データで再学習——生物学関連の誤ブロックが約 85% 減少；ウイルス学/毒物学/分子設計は引き続きブロックされ Opus 5 へルーティング。デュアルユースガードレールが一律制限から「規則の精緻化 + データフィードバック」の精緻な較正へ移行。同日 Managed Agents がセッション予算ハード上限、アドバイザーモデル、`inference_geo` データ所在地制御、GitHub リポジトリからの skill 読み込みを公開（詳細は [cloud-agent-platforms](/ja/topics/cloud-agent-platforms)）。

### [2026-08-05](/ja/today/2026-08-05)

Claude Enterprise が Inference Hooks（beta）を導入：管理対象 prompt が推論前に組織のセキュリティサーバーからリアルタイムで allow/deny 裁定を受ける。claude.ai/Cowork/Claude Code 対象（詳細は [agentic-safety](/ja/topics/agentic-safety)）。同日、Claude Opus 4.1 が正式に廃止——リクエストはエラーを返すようになり、Opus 5 への移行が推奨される。

### [2026-08-01](/ja/today/2026-08-01)

Managed Agents の Dreams（research preview）が Opus 5 に対応（詳細は [cloud-agent-platforms](/ja/topics/cloud-agent-platforms)）。

### [2026-07-24](/ja/today/2026-07-24)

Claude Opus 5 リリース：1M コンテキスト（デフォルト＝最大）、128k 出力、thinking デフォルト有効、価格は Opus 4.8 と同じ $5/$25。5 段階の effort が主要制御手段に。破壊的変更——高 effort での thinking 無効化不可、Opus 4.7 fast mode 廃止。同日、mid-conversation tool changes が beta に（prompt cache を維持したままターン間でツール変更）、`fallbacks` に `"default"` モード追加。

### [2026-07-22](/ja/today/2026-07-22)

Claude Managed Agents 更新：モデル設定での effort 指定、environment / memory store ライフサイクルの webhook、`initial_events` によるセッション初期化と同時起動、更新時 `version` のオプション化（楽観的並行性制御）、スレッド単位イベントストリームの event deltas 対応。
