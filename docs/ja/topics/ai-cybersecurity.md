# AI Cybersecurity

## 概要

AI をサイバーセキュリティの攻防そのものに使うこと——[agentic-safety](/ja/topics/agentic-safety) が扱う「Agent の挙動が境界を越えて制御不能になるか」とは異なり、ここで扱うのはモデル/Agent がセキュリティ能力の主体そのものになるケースである：サイバーセキュリティ専門モデル（脆弱性研究、パッチ生成）、自律的な渗透テスト Agent、そして企業向けの「Agent 群でサイバーセキュリティ脅威を防御する」製品。

## なぜ重要か

2026 年第 4 四半期、OpenAI、Google、Microsoft はほぼ同時期に、それぞれモデル層（GPT-6 Cyber、Gemini 4 Carbon）、Agent 層（Microsoft Perception）からこの高感度な領域に参入した。同時にオープンソースコミュニティ（ARTEX）やインフラベンダー（Cloudflare の security-audit-skill）も並行して同種の能力を生み出している。これは「AI のサイバーセキュリティ能力」が単一ベンダーの実験的プロジェクトから、複数の大手ベンダーとコミュニティが同時に賭ける独立した領域へと変わったことを示しており、しかも攻撃側と防御側の両方が急速に製品化を進めている——企業は「AI がどこまで自分を守ってくれるか」と「他者の AI がどこまで自分を攻撃しうるか」の両方を同時に評価する必要がある。

## コアコンセプト

- **リリースのペース：「まず信頼されたテスターに限定し、段階的に開放する」**：Gemini 4 Carbon は当初「サイバー防御者」プログラムの招待ユーザーに限定され、約 2 週間後（11-10）にようやく全有料開発者へ拡大された；GPT-6 Cyber のアクセス権限は "Daybreak Red" 認可済みテストプログラムの審査済み顧客に限定されている——これは OpenAI の従来の Daybreak Blue/Red 階層型アクセスモデル（すでに [agentic-safety](/ja/topics/agentic-safety) に記録済み）と一致しており、個別の事例ではなく高リスク能力モデルのリリースにおける標準的なペースであることを裏付けている。
- **「脆弱性を発見する」ことから「実際に使える攻撃コードを書く」ことへのギャップが縮まりつつある**：GPT-6 Cyber は 81 件の未知の Firefox 高危険度脆弱性を発見しただけでなく、Linux カーネルのテストでは 1,724 件の既知脆弱性のうち 948 件について動作する権限昇格エクスプロイトを構築した——本ナレッジベースがこれまでに記録した中で、「AI が脆弱性発見から使用可能なエクスプロイトまでの全工程を自律的に完了できるか」について最も具体的な実測数字であり、OpenAI 自身の Preparedness Framework の下でこのモデルのリスク格付けを「High」から「Critical」へ直接引き上げた。
- **AI 対 AI の防御姿勢が現れ始めている**：Microsoft Perception は赤/青/緑の Agent「チーム」を運用し、自律的にセキュリティ脅威を発見・調査・修復する；LangChain が開示した Cogent Security の事例では、常時稼働する「Context Engine」Agent 群が防御を担い、同時に 1 時間おきに実行される別層の本番評価器からリアルタイムで監視される——「Agent で Agent のセキュリティリスクを管理する」という自己言及的なガバナンスモデルが、概念から具体的な製品へと移行しつつある。
- **オープンソースの自律渗透テストツールは単一プロジェクトの偶然の人気ではなく、複数同時多発的に流行している**：vxcontrol/pentagi（2026-10-14 時点で既に収録済み、[agentic-safety](/ja/topics/agentic-safety) を参照）と、その後の ARTEX（BaaRai/ARTEX）は、同じレーンで数週間差で流行した 2 つの独立したオープンソース実装であり、いずれも「武器化され得る」デュアルユースリスクで主要セキュリティメディアの注目を集めた——これが形成されつつあるツールカテゴリであり、孤立した現象ではないことを示している。
- **ベンダー自社運営のセキュリティ監査 Skill が登場**：Cloudflare が "security-audit-skill" を再公開し、コーディング Agent を多段階・マルチサブ Agent のセキュリティ監査担当に変えた——インフラベンダー自らがセキュリティ監査 Agent Skill を提供する事例であり、これまでコミュニティ主導（iFixAi のようなビジネス目標監査ツールなど）だった供給構造と対照的である。
- **3 大ベンダーが数週間のうちに「アクセス制限付きのサイバーセキュリティ専門能力」へ一斉に収斂した**：OpenAI（GPT-6 Cyber 11-05、GPT-6.2 Cyber 12-21）、Google（Gemini 4 Carbon 10-28、Gemini Titanium 12-16）、Microsoft（Perception 11-17）はいずれも 2026 年第 4 四半期に数週間差でサイバーセキュリティ専門モデルまたは Agent スイートを発表し、例外なくすべてのローンチが「招待済みパートナー/審査済み組織を優先する」アクセス制限のペースを採用した——これはもはや個別ベンダーの試験的な動きではなく、「AI のサイバーセキュリティ能力をどうリリースすべきか」について業界全体が事実上合意した結果である。

## 関連技術

- [agentic-safety](/ja/topics/agentic-safety)（Agent の行動安全性——本トピックの姉妹編で、「セキュリティ能力そのもの」ではなく「挙動」に焦点を当てる。pentagi、rea などは既にそちらに収録されている）
- [agent-skills](/ja/topics/agent-skills)（security-audit-skill、Anthropic-Cybersecurity-Skills などセキュリティ系 Skill の配布媒体）
- [mcp](/ja/topics/mcp)（MCP server 自体が新たな攻撃面であり、同時にセキュリティツールの標準的な接続プロトコルでもある）
- [enterprise-ai-agents](/ja/topics/enterprise-ai-agents)（Cogent Security のエンタープライズ向けデリバリーアーキテクチャの観点はこちらを参照）

## ベストプラクティス

- サイバーセキュリティ専門モデル/Agent のアクセス申請を評価する際は、現在公開されている能力の説明だけでなく、そのリスク格付け（Preparedness Framework など）の変化履歴も合わせて確認する。
- 「Agent 群による防御」型の製品を導入する前に、防御 Agent 自体とは独立した本番監視層（1 時間おきに実行される評価器など）が存在するかを確認し、防御システム自体が単一障害点になったり、気づかれずに回避されたりすることを防ぐ。
- オープンソースの自律渗透テストフレームワーク（pentagi、ARTEX など）は、社内利用前に隔離されたサンドボックスと認可済みのテスト範囲に明確に限定し、そのデュアルユース/武器化リスクに留意する。

## 推奨学習リソース

- [Introducing GPT-6 Cyber（OpenAI）](https://openai.com/index/introducing-gpt-6-cyber/)
- [Introducing Gemini 4 Carbon（Google）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/)

## Timeline

### [2026-12-21](/ja/today/2026-12-21)

OpenAI が GPT-6.2 Cyber を発表：コード/バイナリの脆弱性調査とパッチ検証を対象とし、11-05 の GPT-6 Cyber の後継。Responses API を通じて審査済み組織に提供される（12-01 の AWS re:Invent で「近く Bedrock に対応予定」と事前発表済み）；現時点で公開価格/ベンチマークはなし。今週 3 件目のサイバーセキュリティ専門モデルの発表となる（他の 2 件は同時期の Google Gemini Titanium と、それ以前の Microsoft Perception）。

### [2026-12-16](/ja/today/2026-12-16)

Google が Gemini Titanium を発表：サイバー防御向けのフロンティアモデルで、"Fairwind" サイバー防御プログラムの一部、より厳格な "Fairwind Beacon" 層の招待パートナーに限定されており、CrowdStrike、Palo Alto Networks、Zscaler が初期テスターとして名を連ねる；Google はベンチマークでの優位性を主張しているが、独立して検証可能な数値は未公開。Gemini 4 Carbon（10-28）に続く Google のサイバー防御モデルへの 2 度目の本格投入で、アクセスは業界標準の「招待パートナー優先」というペースを踏襲している。

### [2026-12-09](/ja/today/2026-12-09)

Cloudflare がオープンソースの "security-audit-skill" を再公開：コーディング Agent（Claude Code、Copilot など）を多段階・マルチサブ Agent のセキュリティ監査担当に変える、6 段階の監査パイプラインでコードベースのセキュリティスキャンをカバーする；以前のバージョンは報道によれば累計 8 万スターを突破していた。既に収録されている iFixAi（ビジネス目標の監査）や ARTEX/pentagi（渗透テスト）と合わせて、「Agent で Agent/コードのセキュリティを監査する」という分野でベンダー主導とコミュニティのオープンソースが並行して発展している構図を描いている（詳細は [agent-skills](/ja/topics/agent-skills)）。

### [2026-12-08](/ja/today/2026-12-08)

LangChain が Cogent Security の事例を公開：AI ネイティブなサイバーセキュリティベンダーが「General Agent」（対話型の調査/報告/起票）、定時/イベント/webhook トリガーの自動化、常時稼働する「Context Engine」Agent 群（wiki + グラフデータベースを基盤に攻撃経路分析を支援）、そして 2 つの後訓練されたオープンなセキュリティ調査/修復モデル（VR-1、VR-1.1）を構築。LangSmith を中心とした階層的評価：オフラインでの複数ベンダー judge によるリリース前テスト、1 時間おきに実行される 4 基準の本番評価器（幻覚、根拠性、ツール処理、セキュリティ）、失敗事例がコーディング Agent の改善を駆動する爬坡式ループ。規模：週 5 万件超のトレース、110 万回のモデル呼び出し、135 万回のツール呼び出し；Engine は抽出した 494 件のトレースのうち 99 件でツール引数の不一致を検出し、稼働初週に独自に 3 件の本番問題を発見した。エンタープライズ向けデリバリーアーキテクチャの観点は [enterprise-ai-agents](/ja/topics/enterprise-ai-agents) を参照。

### [2026-11-26](/ja/today/2026-11-26)

オープンソースのマルチ Agent 自律渗透テストフレームワーク **ARTEX**（BaaRai/ARTEX、Go 言語、AGPL-3.0、Autumn-27/ArtexSuite の派生）が GitHub Trending で引き続き人気を集めている。スター数の報告は情報源によりばらつくが、概ね 2.5 万〜3.8 万以上の範囲；その二重グラフ（dual-graph）のプランナー/ワーカーアーキテクチャ——プランナーが渗透目標をタスクに分解し、ワーカー Agent が実際のツールを実行、進捗は関連するアセット/探索グラフに記録され、証拠に裏付けられた発見を生み出す——は Dark Reading などの主要セキュリティメディアから「武器化され得る」デュアルユースリスクとして注目を集めており、既に収録されている pentagi（[agentic-safety](/ja/topics/agentic-safety) の 2026-10-14 の項を参照）に続き、同じレーンで 2 件目に流行したオープンソース実装である。

### [2026-11-17](/ja/today/2026-11-17)

Microsoft Ignite 2026：**Perception**（AI セキュリティ Agent スイート）が GA に——赤/青/緑の Agent「チーム」を運用し、自律的にセキュリティ脅威を発見・調査・修復する、「Agent で Agent のセキュリティリスクを管理する」という自己言及的なガバナンスモデルを初めてエンタープライズ級製品に落とし込んだ事例。エンタープライズ Agent ガバナンスの観点は同日の [enterprise-ai-agents](/ja/topics/enterprise-ai-agents) の項を参照。

### [2026-11-05](/ja/today/2026-11-05)

OpenAI が GPT-6 Cyber を発表：認可済みのテスト環境での脆弱性研究向けサイバーセキュリティ専門モデル。OpenAI 社内の ExploitGym ベンチマークで 48.5% を記録（GPT-5.6 Cyber は 32.1%）；81 件の未知の Firefox 高危険度脆弱性を発見し、Linux カーネルのテストでは 1,724 件の既知脆弱性を再現、そのうち 948 件について動作する権限昇格エクスプロイトを構築した。能力の向上により、OpenAI 自身の Preparedness Framework の下でこのモデルのリスク格付けは「High」から「Critical」へ引き上げられた；アクセス権限は "Daybreak Red" 認可済みテストプログラムの審査済み顧客に限定されている。これまでに開示された「AI を攻撃的セキュリティに使う」事例の中で、実際の脆弱性発見/悪用の数字が最も具体的なものであり、この種のモデルに対するアクセス制御の現実的な緊急性を直接押し上げた（詳細は [agentic-safety](/ja/topics/agentic-safety)）。

### [2026-10-28](/ja/today/2026-10-28)

Google が Gemini 4 Carbon を発表：サイバーセキュリティ能力を前面に押し出した新しい旗艦モデルで、高品質なセキュリティパッチを生成する能力は他の公開モデルの「10 倍」であると公式に主張（Google 自社基準による）、Artificial Analysis Intelligence Index v5 で首位にランク。発表当初のアクセスは「サイバー防御者」プログラムの招待ユーザーに限定され、公開 API/価格/消費者向けアクセスはなし；2026-11-10 から Gemini API/AI Studio/Gemini for Business の有料開発者および Android Studio へ拡大された。
