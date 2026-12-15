# AI Cybersecurity

## 概要

AI をサイバーセキュリティの攻防そのものに使うこと——「Agent の挙動が境界を越えて制御不能になっていないか」を扱う [agentic-safety](/ja/topics/agentic-safety) とは異なり、ここではモデル/Agent がセキュリティ能力の主体となる場合を扱う：サイバーセキュリティ専門モデル（脆弱性研究、パッチ生成）、自律的侵入テスト Agent、そして「Agent 群でサイバーセキュリティの脅威を防御する」エンタープライズ級プロダクト。

## なぜ重要か

2026 年第 4 四半期、OpenAI・Google・Microsoft がほぼ同時期に、モデル層（GPT-6 Cyber、Gemini 4 Carbon）と Agent 層（Microsoft Perception）からそれぞれこの高感度な領域に参入した。同時にオープンソースコミュニティ（ARTEX）やインフラベンダー（Cloudflare の security-audit-skill）も並行して同種の能力を生み出している。これは「AI のサイバーセキュリティ能力」が単一ベンダーの実験的プロジェクトから、複数の大手ベンダーとコミュニティが同時に賭ける独立した領域へと変わったことを示しており、しかも攻撃側・防御側の両方が急速に製品化されている。企業は「AI がどこまで防御を助けてくれるか」と「他者の AI がどこまで自分への攻撃に使われうるか」の両方を評価する必要がある。

## コアコンセプト

- **リリースの手順：「まず信頼できるテスターに限定し、段階的に開放する」**：Gemini 4 Carbon は初期には「サイバー防御者」プログラムに招待されたユーザーに限定され、約 2 週間後（11-10）になって初めて全ての有料開発者へ拡大された；GPT-6 Cyber のアクセス権限は "Daybreak Red" 認可テストプログラムの審査済み顧客に限定されている——これは以前の OpenAI Daybreak Blue/Red の段階的アクセス制御パターン（[agentic-safety](/ja/topics/agentic-safety) に既に記録済み）と一致しており、個別の事例ではなく高リスク能力モデルをリリースする際の標準的な手順である。
- **「脆弱性を発見する」ことと「使える攻撃コードを書く」ことの差が縮まりつつある**：GPT-6 Cyber は 81 件の未知の Firefox 高危険度脆弱性を発見しただけでなく、Linux カーネルのテストでは複現した 1,724 件の既知脆弱性のうち 948 件について使用可能な権限昇格エクスプロイトを構築した——これは本ナレッジベースがこれまでに記録した中で、「AI が脆弱性の発見から使用可能なエクスプロイトまでの全工程を独力で完了できるか」について最も具体的な実測数字であり、OpenAI 自身の Preparedness Framework の下でこのモデルのリスク評価を "High" から "Critical" へ直接押し上げた。
- **AI 対 AI の防御姿勢が現れ始めている**：Microsoft Perception は赤/青/緑の「Agent チーム」を用いてセキュリティ脅威を自律的に発見・調査・修復する；LangChain が開示した Cogent Security の事例では、常駐稼働する「Context Engine」Agent 群が防御を担当する一方で、毎時実行される別の本番採点層によってリアルタイムに監督されている——「Agent で Agent のセキュリティリスクを管理する」という自己言及的なガバナンスのパターンが、概念から具体的な製品へと移行しつつある。
- **オープンソースの自律侵入テストツールは単一プロジェクトの偶然の人気ではなく、複数が並行して流行している**：vxcontrol/pentagi（2026-10-14 に記録済み、詳細は [agentic-safety](/ja/topics/agentic-safety)）と、その後の ARTEX（BaaRai/ARTEX）は、同じレーンでほぼ同時期に流行した 2 つの独立したオープンソース実装であり、いずれも「武器化されうる」というデュアルユースのリスクで主流セキュリティメディアの注目を集めた——これは形成されつつある 1 つのツールカテゴリであることを示している。
- **ベンダー自営のセキュリティ監査 Skill が登場**：Cloudflare が "security-audit-skill" を再公開し、コーディング Agent を多段階・多子 Agent 構成のセキュリティ監査員に変える——インフラベンダー自身がセキュリティ監査系の Agent Skill を直接供給するようになったことは、これまで主にコミュニティ（iFixAi などの業務目標監査ツール）が供給してきた構図との対照をなす。

## 関連技術

- [agentic-safety](/ja/topics/agentic-safety)（Agent の行動安全性——本トピックの姉妹編で、「セキュリティ能力そのもの」ではなく「挙動」に焦点を当てる；pentagi と rea はすでにそちらに記録済み）
- [agent-skills](/ja/topics/agent-skills)（security-audit-skill や Anthropic-Cybersecurity-Skills など、セキュリティ系 Skill の配布の受け皿）
- [mcp](/ja/topics/mcp)（MCP サーバー自体が新たな攻撃面であり、セキュリティツールの標準的な接続プロトコルでもある）
- [enterprise-ai-agents](/ja/topics/enterprise-ai-agents)（Cogent Security のエンタープライズ向け提供アーキテクチャの観点はこちらを参照）

## ベストプラクティス

- サイバーセキュリティ専門モデル/Agent のアクセス申請を評価する際は、現在公開されている能力の説明だけでなく、リスク等級（Preparedness Framework など）の変化の履歴も併せて確認する。
- 「Agent 群による防御」型のプロダクトを導入する前に、防御 Agent 自身から独立した本番監督層（毎時実行される採点器など）が存在するかを確認する——存在しない場合、防御システム自体が単一障害点になったり、気づかれないまま回避されたりする恐れがある。
- オープンソースの自律侵入テストフレームワーク（pentagi、ARTEX など）については、社内利用を隔離されたサンドボックスと認可されたテスト範囲に明確に限定し、そのデュアルユース/武器化リスクに留意する。

## 推奨学習リソース

- [Introducing GPT-6 Cyber（OpenAI）](https://openai.com/index/introducing-gpt-6-cyber/)
- [Introducing Gemini 4 Carbon（Google）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/)

## Timeline

### [2026-12-09](/ja/today/2026-12-09)

Cloudflare がオープンソースの "security-audit-skill" を再公開：コーディング Agent（Claude Code、Copilot など）を多段階・多子 Agent 構成のセキュリティ監査員に変える、6 段階の監査パイプラインでコードベースのセキュリティスキャンをカバーする；旧バージョンは報道によれば既に 8 万スターを超えていた。既に記録済みの iFixAi（業務目標監査）や ARTEX/pentagi（侵入テスト）と合わせて、「Agent で Agent/コードのセキュリティを監査する」という方向でベンダー自営とコミュニティのオープンソースが並行して発展する構図を形づくっている（詳細は [agent-skills](/ja/topics/agent-skills)）。

### [2026-11-26](/ja/today/2026-11-26)

オープンソースのマルチ Agent 自律侵入テストフレームワーク **ARTEX**（BaaRai/ARTEX、Go 言語、AGPL-3.0、Autumn-27/ArtexSuite から派生）が GitHub Trending で流行を続けている。スター数の報告はソースによってばらつきがあるが、概ね 2.5 万〜3.8 万以上の範囲；双方向グラフ（dual-graph）のプランナー/ワーカーアーキテクチャ——プランナーが侵入テストの目標をタスクに分解し、ワーカー Agent が実際のツールを実行、進捗は関連する資産/探索グラフに記録され、証拠に裏付けられた発見を生み出す。Dark Reading などの主流セキュリティメディアがその「武器化されうる」デュアルユースリスクに注目し、既に追跡している pentagi（[agentic-safety](/ja/topics/agentic-safety) の 2026-10-14 の項を参照）に続き、同じレーンで 2 番目に流行した独立したオープンソース実装となった。

### [2026-11-17](/ja/today/2026-11-17)

Microsoft Ignite 2026：**Perception**（AI セキュリティ Agent スイート）が GA——赤/青/緑の「チーム」Agent を運用してセキュリティ脅威を自律的に発見・調査・修復する、「Agent で Agent のセキュリティリスクを管理する」という自己言及的なガバナンスのパターンを初めてエンタープライズ級の製品で実現したもの。エンタープライズ Agent ガバナンスの観点は同日の [enterprise-ai-agents](/ja/topics/enterprise-ai-agents) の項も参照。

### [2026-11-05](/ja/today/2026-11-05)

OpenAI が GPT-6 Cyber を発表：認可されたテスト環境における脆弱性研究向けのサイバーセキュリティ専門モデル。内部の ExploitGym ベンチマークで 48.5% を記録（GPT-5.6 Cyber は 32.1%）；実測では 81 件の未知の Firefox 高危険度脆弱性を発見し、Linux カーネルのテストでは複現した 1,724 件の既知脆弱性のうち 948 件について使用可能な権限昇格エクスプロイトを構築した。この能力向上により、OpenAI 自身の Preparedness Framework の下でこのモデルのリスク評価は "High" から "Critical" へ引き上げられた；アクセス権限は "Daybreak Red" 認可テストプログラムの審査済み顧客に限定されている。これまでに公開された「AI を攻撃的セキュリティに使う」事例の中で、具体的な脆弱性発見/悪用の数字が最も充実しているものであり、この種のモデルへのアクセス制御の現実的な緊急性を直接高めるものだ（詳細は [agentic-safety](/ja/topics/agentic-safety)）。

### [2026-10-28](/ja/today/2026-10-28)

Google が Gemini 4 Carbon を発表：サイバーセキュリティ能力を主軸とする新しい旗艦モデルで、高品質なセキュリティパッチを生成する水準は他の公開モデルの「10 倍」であると Google 自身のベンチマークで主張、Artificial Analysis Intelligence Index v5 で第 1 位にランクされた。初期段階では「サイバー防御者」プログラムに招待されたユーザーに限定され、公開 API・価格設定・コンシューマー向けアクセスはなし；2026-11-10 以降、Gemini API/AI Studio/Gemini for Business を通じて有料開発者に、また Android Studio にも拡大された。
