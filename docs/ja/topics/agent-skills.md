# Agent Skills

## 概要

Skills：再利用可能なエージェント能力パッケージ——指示とリソースを束ね、エージェントが専門タスク（特定文書の操作、特定手順の実行など）に応じてオンデマンドで読み込む。Anthropic が 2025 年 10 月に Claude とともに公開、2025 年 12 月にオープン標準化。数ヶ月で GitHub が数千の再利用可能パッケージの主要配布チャネルになった。

## なぜ重要か

Skills は「エージェントに仕事を教える」ことをプロンプトエンジニアリングから、配布・バージョン管理可能なソフトウェア成果物に変えた——コード再利用にとってのパッケージマネージャに相当する、エージェント能力エコシステム化の鍵。skill エコシステムの熱度を追うことは「皆がエージェントに何をさせているか」を追うこと。

## コアコンセプト

- **構造**：skill = メタデータ（名前、トリガー記述）+ 指示ドキュメント + 任意のリソース/スクリプト。エージェントがタスク関連性で自動ロード。
- **MCP との分担**：MCP はエージェントに**ツールを繋ぐ**（能力へのインターフェース）、Skill は**知識と手順を積む**（能力の使い方）——競合ではなく補完。
- **配布エコシステム**：GitHub が主チャネル、awesome 系リスト（ComposioHQ/awesome-claude-skills など）が入口。コミュニティランキングはスター・熱度・実測の時間節約を混合。
- **「Skill」という用語が消費者/オフィス向けプロダクトへ拡散**：Google は Gemini app と Workspace で「Skills」を使い「Gems」を置き換え、カスタム AI 指示の新しい方法とした——以前の開発者向け google/skills（Google 自社製品ライン向けの公式コレクション）とは異なり、今回はエンドユーザー向けのプロダクト機能層でこの用語が採用されている；その実装の仕組み（カスタム指示のテンプレート）は Claude/MCP エコシステムの「指示+リソース+スクリプトをパッケージ化した」Agent Skill とは完全には同じものではない——ベンダーによって「Skill」の意味が異なるため、どちらを指しているか明確にする必要がある。
- **ベンダー中立な skill パッケージマネージャ**：これまで各 skill リポジトリは個別に維持され、利用者は各自でインストール方法を探っていた；Vercel の `npx skills` は特定の Agent ベンダーから切り離された初の汎用インストール/管理ツール（`add`/`use`/`list`/`update`、75+ の Agent に対応）——JS パッケージにおける npm に近く、エコシステムが「リポジトリ配布」から「統一パッケージマネージャ」へ向かう兆し。
- **供給側の階層**：標準を定める公式ベンダー（Anthropic——anthropics/skills は自ら維持する参照実装+仕様）→ ハイパースケーラー公式の製品ライン合集（google/skills、自社全製品をカバーする「ドキュメントの実行可能版」）→ 著名な独立エンジニアの個人経験萃取（Addy Osmani、Matt Pocock）→ 垂直領域の全工程知識パッケージ化（OpenMontage が動画制作の専門知識を 700+ の skill ファイルに封装）→ 匿名/コミュニティリポジトリ——階層ごとに信頼性と更新の同期性が異なり、選定時は出典の階層で評価する。

## エコシステム熱度（GitHub ランキング）

Topic 作成時（2026-07）の高スター代表リポジトリ：

| リポジトリ | Star | 位置づけ |
|---|---|---|
| ECC | ~226k | Claude Code エコシステムツール |
| hermes-agent | ~209k | エージェントフレームワーク/ツール |
| cc-switch | ~113k | Claude Code 設定切替 |
| ui-ux-pro-max-skill | ~101k | UI/UX 専門 skill |
| awesome-claude-skills | ~67k | 精選リスト（50+ skills） |
| book-to-skill | 新登場（2026-07-29 Trending 入り） | PDF → Claude Code skill 自動変換 |
| superpowers | 新登場（2026-07-30 Trending 入り、08-05 再登場 +653） | Agentic skills フレームワーク + 開発方法論 |
| last30days-skill | 新登場（2026-07-31 Trending 入り、08-03 まで継続在榜） | クロスプラットフォーム「直近 30 日」調査 skill |
| reverse-skill | 新登場（2026-08-01 Trending 入り、08-04/05 は 2 日連続で日次 +2,300 前後の高熱） | リバース/ペンテスト/セキュリティ研究 skill ルーターパック |
| addyosmani/agent-skills | 新登場（2026-08-06 Trending 入り、累計 8.2 万スター） | 開発ライフサイクル全体をカバーする 24 のプロフェッショナル工学 skill |
| mattpocock/skills | 新登場（2026-08-07 Trending 入り、累計約 20.7 万スター——現時点で skill エコシステム単体最高熱） | 個人の `.agents` ディレクトリから精製した工学規律 skill（面談式プランニング/TDD/アーキテクチャ評価） |
| google/skills | 新登場（2026-08-08 Trending 入り、累計 1.62 万スター、Google 公式） | GKE/BigQuery/Gemini API など Google 全製品ラインをカバーする公式 skill 集 |
| agency-agents | 新登場（2026-08-09 Trending 入り、累計約 14 万スター） | 230+ の分野横断エキスパートペルソナによるエージェントチームテンプレート、8+ プラットフォーム向け変換スクリプト |
| anthropics/skills | 新登場（2026-08-12 Trending 入り、累計 16.8 万スター、Anthropic 公式） | 標準策定者による公式参照実装：仕様 + サンプル skill + テンプレート。Claude のネイティブ文書処理能力の背後にあるのと同じ実装 |
| Anthropic-Cybersecurity-Skills | 新登場（2026-08-18 Trending 入り、累計 2.85 万スター） | 817 件のサイバーセキュリティ実務者 skill、MITRE ATT&CK/ATLAS/D3FEND、NIST CSF/AI RMF、MITRE F3 の六大フレームワークにマッピング |
| archify | 新登場（2026-08-31 Trending 入り、累計約 3.6 万スター） | 自然言語/Mermaid 入力からアーキテクチャ・ワークフロー・シーケンス・データフロー・ライフサイクル図を生成、自己完結型 HTML 出力 |
| scientific-agent-skills | 新登場（2026-08-31 Trending 入り、累計約 3〜4 万スター） | 科学研究向け検証済み skill 165 件 + 100 以上の科学データベース、生物学・化学・医学・創薬をカバー |
| academic-research-skills | 新登場（2026-09-01 Trending 入り、累計約 4.4 万スター） | 学術研究全工程 skill スイート：調査→執筆→レビュー→修正→仕上げ、Codex ネイティブ版も提供 |
| ponytail | 新登場（2026-09-03 Trending 入り、9 日間で約 12.2 万スターに到達、直近で最も増加速度が速い） | 強制的な「意思決定のはしご」で AI 生成コード量を圧縮、公式ベンチマークで平均 54% のコード出力削減 |
| mattpocock/skills | 2026-12-22 時点で累計 355,436 スター（同週だけで約 +7,815、skill エコシステム単体最高熱を維持——10-08 時点の約 28.1 万からさらに上昇） | 個人の `.agents` ディレクトリから精製した工学規律 skill で、「フレームワークではなくスキルである」と明確に自己位置づけし、開発フロー全体を乗っ取る Spec-Kit/GSD/BMAD のようなフレームワーク型ツールに異を唱える |
| google-gemini/gemini-skills | 新登場（2026-12-22 Trending 入り、累計 7,760 スター） | Google 公式リリース、Gemini API/SDK およびモデル-Agent インタラクション向けの公式 Skill 集——Google 全製品ラインをカバーする既存の google/skills と並行するもう 1 つの Google 公式 Skill 供給ライン |
| rea | 2026-10-09 にさらに日次 +54,706（初登場の 10-08 時点は +7,744）、2 日間で累計約 18.6 万スター——直近の skill/Agent ツール系リポジトリの中で最速の増加速度 | Ghidra/IDA Pro 級の逆向工程ツールを Agent の背後に接続する MCP server + CLI、ネイティブバイナリ/Electron/.NET/APK/Web サイトを証拠付きで解析し再現手順を提示 |
| vercel-labs/skills | 新登場（2026-10-09 Trending 入り、`npx skills`） | Vercel 公式のベンダー中立な skill パッケージマネージャ、Claude Code/OpenCode/Codex/Cursor など 75+ の Agent に対応 |
| HKUDS/CLI-Anything | 新登場（2026-10-14 Trending 入り、累計約 5.2 万スター） | 任意の GUI ソフトウェア向けに Agent ネイティブな CLI（REPL+JSON+SKILL.md）を生成する 7 段階自動化パイプライン、`skills/` ディレクトリに統一 |
| vxcontrol/pentagi | 新登場（2026-10-14 Trending 入り、累計約 2.88 万スター） | 隔離 Docker サンドボックス + 20 以上の内蔵セキュリティツールを備えた全自主渗透テスト Agent システム |
| ifixai-ai/iFixAi | 新登場（2026-10-14 Trending 入り、累計約 2.37 万スター） | 120 秒以内に Agent が実際に業務目標を達成しているか（技術的能力だけでなく）を独立監査、EU AI Act/ISO 42001/NIST AI RMF/OWASP LLM Top 10 に対するスコアを算出 |
| cloudflare/security-audit-skill | 新登場（2026-12-09 に再発表、以前のバージョンは報道によれば累計 8 万スターを突破） | Cloudflare 公式リリース。6 段階・マルチサブ Agent のセキュリティ監査 skill で、Claude Code や Copilot などのコーディング Agent をコードベースのセキュリティ監査担当に変える |
| knowledge-work-plugins | 新登場（2026-10-08 Trending 入り、累計約 2.73 万スター） | ナレッジワーカー向けのオープンソースプラグインリポジトリ、主に Claude Cowork との併用を想定 |
| superpowers | 2026-10-01 に再び Trending 入り（日次 +888） | Agentic skills フレームワーク + 開発方法論 |
| OpenShell（NVIDIA） | 新登場（2026-10-01 Trending 入り、日次 +2,503——当日最も増加速度が速い） | Rust で書かれた自律 AI Agent 向けの「安全でプライベートな」ランタイム——大手ハードウェアベンダーが Agent 実行隔離インフラを自ら提供する事例 |

> このランキングは skill 系リポジトリが GitHub Trending に登場した際に `/update` が自動更新する。

## 関連技術

- [mcp](/ja/topics/mcp)（ツール接続層、補完関係）
- [agent-frameworks](/ja/topics/agent-frameworks)
- [ai-code-review](/ja/topics/ai-code-review)（レビューは最も一般的な skill シナリオのひとつ）

## ベストプラクティス

- skill の核心は**トリガー記述**——エージェントはそれで読み込み時機を判断する。記述が曖昧な skill は存在しないのと同じ。
- チーム内ではまず「AI に繰り返し説明している手順」を skill の素材にする——最も直接的なリターン。

## 推奨学習リソース

- [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)
- [Claude Code リポジトリのスターランキング](https://githublb.vercel.app/topic/claude-code)

## Timeline

### [2026-12-22](/ja/today/2026-12-22)

GitHub Trending：**mattpocock/skills** が今週も「反フレームワーク」の姿勢で引き続きスターを集める（約 +7,815、累計 355,436）——Spec-Kit（既に収録済み、11-30 に 15 万スターを突破）のように開発フロー全体を乗っ取るフレームワークではなく、組み合わせ可能な工学的スキル群として自らを位置づけている；同じ週に **google-gemini/gemini-skills**（7,760 スター）が登場、Gemini API/SDK 向けの「Agent Skill パッケージ化」競争への Google 公式の参入である。「Skill は組み合わせ可能な小さな能力パックであるべきか、それともプロセス全体を所有するフレームワークであるべきか」という対立が、GitHub Trending の熱度数字上で初めて直接比較可能になった；Google の公式参入は「Skill パッケージ化がコミュニティ主導から公式ベンダー供給へ移行する」という流れも継続している（10-13、11-25、12-09 の各項目を参照）。

### [2026-12-09](/ja/today/2026-12-09)

Cloudflare がオープンソースの **security-audit-skill** を再公開：Claude Code や Copilot などのコーディング Agent を多段階のセキュリティ監査担当に変える、6 段階・マルチサブ Agent のセキュリティ監査 skill で、コードベースのセキュリティスキャンをカバーする；以前のバージョンは報道によれば累計 8 万スターを突破していた。既に取り上げた iFixAi（ビジネス目標の監査）や pentagi/ARTEX（渗透テスト）と合わせて、「Agent でコード/Agent のセキュリティを監査する」という分野でベンダー主導とコミュニティのオープンソースが並行して発展している構図を描いている——インフラベンダー自らがセキュリティ監査 skill を発表することは、この種のツールが純粋なコミュニティプロジェクトから公式ベンダー供給へと移行しつつあることを示唆している（新設された [ai-cybersecurity](/ja/topics/ai-cybersecurity) を参照）。

### [2026-11-25](/ja/today/2026-11-25)

Claude Code に「MCP サーバーから Skill をロードする」公開ベータが追加——MCP サーバー自体が Claude Code 向けに Skill 定義を直接公開できるようになり、Skill の配布経路が「リポジトリ/awesome リスト」から「MCP サーバーと一緒に配布される」形へと拡張された。Skill エコシステムの配布チャネルのさらなる拡大（プロトコル側の詳細は [mcp](/ja/topics/mcp)）。

### [2026-10-14](/ja/today/2026-10-14)

方向性の異なる 3 つの Agent ツールが同日に GitHub Trending 入り：**HKUDS/CLI-Anything**（累計 5.2 万スター）は任意のオープンソース GUI アプリ向けに「Agent ネイティブ」な CLI（REPL+JSON+SKILL.md）を生成し、Agent がスクリーンショットから UI を認識する代わりに構造化コマンドを発行できるようにする、`skills/` ディレクトリに統一され `npx skills add` でインストール可能；**ifixai-ai/iFixAi**（累計 2.37 万スター）は 120 秒以内に Agent が実際に業務目標を達成しているか（技術的能力だけでなく）を独立監査し、EU AI Act/ISO 42001/NIST AI RMF/OWASP LLM Top 10 に対するスコアを算出；**vxcontrol/pentagi**（累計 2.88 万スター）は隔離 Docker サンドボックスと 20 以上の内蔵セキュリティツールを備えた全自主渗透テスト Agent システム。3 つはそれぞれ「Agent が GUI ソフトウェアを操作する」「Agent が本当に業務目標を達成しているか監査する」「自律的な攻防テスト」という、これまで十分にカバーされていなかった能力の隙間を埋める（詳細は [mcp](/ja/topics/mcp) ・ [agent-evaluation](/ja/topics/agent-evaluation) ・ [agentic-safety](/ja/topics/agentic-safety)）。

### [2026-10-13](/ja/today/2026-10-13)

Google が Gemini app と Workspace に Skills を導入、Gems を置き換え：モジュール化され再利用可能な形でカスタム指示を対話やワークフローに適用、11 月中旬までに全展開完了予定、共有機能と Google Drive 連携が今後追加される——「Skill」という名称/メンタルモデルが開発者ツールから消費者/オフィス向けプロダクトへ広がっているシグナルだが、その実装は Claude/MCP エコシステムの Agent Skill とは同じものではない（詳細は上記コアコンセプト）。

### [2026-10-09](/ja/today/2026-10-09)

`rea`（MCP 逆向工程ツール、10-08 に初登場）が 1 日でさらに +54,706 スター急増、2 日間で累計約 18.6 万に達し当日の Trending 首位に——Ghidra や IDA Pro などの専門ツールを Agent の背後に接続し、ソースコードなしに機能の実装原理を説明し証拠チェーン・確信度・再現手順を提示する、Claude Code/Codex/Cursor/Gemini CLI など主要コーディング Agent に対応。同日 Vercel が `vercel-labs/skills`（`npx skills`）を発表：`skills add/use/list/update` などのコマンド、Claude Code、OpenCode、Codex、Cursor など 75 以上の Agent に対応、公式 v1.1.1 で対話的な skill 発見機能（`npx skills find`）も追加——特定の Agent ベンダーから切り離された初の汎用 skill パッケージマネージャ（詳細は [mcp](/ja/topics/mcp) ・ [coding-agents](/ja/topics/coding-agents)）。

### [2026-10-08](/ja/today/2026-10-08)

GitHub Trending のスナップショット：`mattpocock/skills` が累計約 28.1 万スターに成長し先頭を維持；`rea`（アプリケーションやネイティブバイナリの挙動解析から低レベル検査までをカバーする、Agent ベースのリバースエンジニアリングツール）が日次 +7,744 で急伸——直近の skill/Agent ツール系リポジトリの中で最速の増加速度であり、reverse-skill が示した「セキュリティ研究系の Agent ツールへの需要が旺盛である」という観察を裏付ける；`knowledge-work-plugins`（ナレッジワーカー向け、主に Claude Cowork との併用を想定したオープンソースプラグインリポジトリ、累計約 2.73 万スター）が新規に登場。

### [2026-10-01](/ja/today/2026-10-01)

GitHub Trending のスナップショット：`mattpocock/skills` が累計約 27.3 万スターに成長し skill エコシステムの最高熱を維持；`superpowers` が日次 +888 で再び Trending 入り；NVIDIA がオープンソース化した **OpenShell**（Rust 製、自律 AI Agent 向けの「安全でプライベートな」ランタイム）が 1 日で 2,503 スターを獲得——Google・Anthropic の公式 skill コレクションに続き、大手ベンダーが Agent 基盤をオープンソースで提供するもう 1 つの事例。同時にトレンド入りした `pi`（統一 LLM API + Agent ループ + TUI + コーディング Agent CLI、累計 11 万超スター）、`context-mode`（コーディング Agent 向けコンテキストウィンドウ最適化とツールサンドボックス、累計 2.47 万スター）、`openrig`（共有コンテキストを持つ永続的な Agent チーム構築、累計 3,405 スター）。NVIDIA の参入は 09-23 の「Agent ファースト・プラットフォーム」記事が主張する「実行環境には専用の隔離インフラが必要」という論点と呼応している（詳細は [agent-sandboxes](/ja/topics/agent-sandboxes)）。

### [2026-09-03](/ja/today/2026-09-03)

ponytail が登場（GitHub Trending、9 日間で約 12.2 万スターに到達、直近の skill リポジトリの中で最も増加速度が速い）：Claude Code/Codex/Copilot CLI など 15+ プラットフォームに対応する汎用 skill で、核心はコードを書く前の強制的な「意思決定のはしご」——本当に新しいコードが必要か、コードベース/標準ライブラリ/プラットフォームのネイティブ機能/既存の依存関係でできないか、を段階的に自問し、すべて「否」の場合にのみ着手する；公式ベンチマークでは平均でコード出力を 54% 削減、最大で 94% 削減。「Agent の手抜き・過剰実装を防ぐ」という流れの継続（以前 Addy Osmani の agent-skills が「手抜きの言い訳への反論」を提唱していた）であり、「コードを書かない」こと自体を提唱ではなく強制フローにした、この流れのさらなる先鋭化。「制約系」skill の市場需要が「能力拡張系」に劣らない可能性も裏付ける。

### [2026-09-01](/ja/today/2026-09-01)

academic-research-skills が GitHub Trending 入り（累計約 4.4 万スター）：学術研究の全工程（調査→執筆→レビュー→修正→仕上げ）を Claude Code skill スイートとしてパッケージ化し、Codex ネイティブ版も提供。「汎用的なエンジニアリング規律 skill → 垂直領域の全工程知識パッケージ化」という流れの継続であり、動画制作・科学研究に続く高スターの垂直領域パッケージ化事例。

### [2026-08-31](/ja/today/2026-08-31)

archify（累計約 3.6 万スター）と scientific-agent-skills（累計約 3〜4 万スター）が同日 GitHub Trending 入り：前者はアーキテクチャ図・ワークフロー図・シーケンス図・データフロー図・ライフサイクル図の生成を skill としてパッケージ化し、自然言語または貼り付けられた Mermaid 入力を受け付けて自己完結型の HTML（モーション付き）や PNG/SVG/WebM・共有カードを出力する；後者は科学研究向けで、生物学・化学・医学・創薬をカバーする検証済み skill 165 件と 100 以上の科学データベースを提供し、Claude Code・Cursor・Codex などに対応する。「汎用的なエンジニアリング規律 skill → 垂直領域の全工程知識パッケージ化」という流れの継続であり、scientific-agent-skills は動画制作（OpenMontage）に続く、より大規模な垂直領域パッケージ化の事例。

### [2026-08-19](/ja/today/2026-08-19)

Claude Platform の Agent Skills と Skills API（`/v1/skills`）が正式 GA に、`skills-2025-10-02` beta header が不要になった。`container` パラメータ経由で Messages API に Skill を読み込むリクエストも含む——2025 年 10 月以来急速に拡大してきた skill エコシステムに、ついに公式 API レベルでの本番運用の裏付けが与えられた（詳細は [cloud-agent-platforms](/ja/topics/cloud-agent-platforms)）。

### [2026-08-18](/ja/today/2026-08-18)

Anthropic-Cybersecurity-Skills が登場（累計 2.85 万スター）：29 のセキュリティ領域にわたる実際の実務者ワークフロー由来の 817 件の skill を、MITRE ATT&CK v19.1、NIST CSF 2.0、MITRE ATLAS、MITRE D3FEND、NIST AI RMF、MITRE F3 の六大業界フレームワークに体系的にマッピング；「frontmatter の軽量スキャン（1 件約 30 token）+ 一致時のみ完全な内容をロード」という段階的開示で token コストを抑制、Claude Code など 20+ プラットフォームに対応（詳細は [agentic-safety](/ja/topics/agentic-safety)）。

### [2026-08-12](/ja/today/2026-08-12)

Anthropic 公式の anthropics/skills が初めて公式の立場で GitHub Trending 入り（累計 16.8 万スター）：標準策定者自らが維持する参照実装（仕様 `/spec` + サンプル skill + テンプレート）で、供給チェーンの最上流の一段を埋める——開発者は他の出所の skill パッケージを公式仕様と直接照らし合わせて評価できるようになった。同日 OpenMontage がオープンソース化（累計 4.73 万スター）：700+ の skill/制作知識ファイルが動画制作の全工程専門知識を Agent が読み込める知識レイヤーとしてパッケージ化——skill エコシステムが「汎用的なエンジニアリング規律」から「全工程の領域専門知識」へ拡張している事例（詳細は [deep-agents](/ja/topics/deep-agents)）。

### [2026-08-09](/ja/today/2026-08-09)

agency-agents が登場（累計約 14 万スター）：エンジニアリング/デザイン/マーケティング/セールス/ゲーム開発/GIS など 15+ 大分類にまたがる 230+ の分野横断エキスパートペルソナ。Claude Code にネイティブ対応し、変換スクリプトで Copilot/Cursor/Aider など 8+ プラットフォームをサポート——「既製のエキスパートペルソナチーム」という配布形態への需要は巨大で、Agent 能力エコシステムがエンジニアツールから汎用的な職場ロールプレイへ拡張しているサンプル。

### [2026-08-08](/ja/today/2026-08-08)

Google が公式に google/skills を公開（累計 1.62 万スター）：GKE、BigQuery、Gemini API、Well-Architected Framework など自社全製品ラインをカバー——2 人の独立エンジニアの高スター skill パックに続き、自社製品の skill 集を公式にメンテナンスする初のハイパースケーラー。「skill は製品ドキュメントの実行可能版」という位置づけがプラットフォームベンダーに正式採用され始めた。

### [2026-08-07](/ja/today/2026-08-07)

Matt Pocock が skills を公開（累計約 20.7 万スター——エコシステム単体最高熱を交代）：個人の `.agents` ディレクトリから精製、着手前に反問して意図を確認する「面談式プランニング」など整合系 skill が中心——Addy Osmani から 1 日後にまた別の著名な独立エンジニアが個人の経験を高スター skill パックへ精製。「個人経験の蓄積を公開する」ことが再現可能なパターンになりつつあり、手順規範より難しい「コミュニケーションの整合」にも手が届き始めた。

### [2026-08-06](/ja/today/2026-08-06)

Addy Osmani が agent-skills を公開（累計 8.2 万スター——現時点でエコシステム単体最高熱）：開発ライフサイクル全体（Define/Plan/Build/Verify/Review/Ship）をカバーする 24 のプロフェッショナル工学 skill。「Agent が手順を飛ばすために使いそうな言い訳」を明示的に列挙し反論——skill の書き方が「Agent に何をすべきか教える」から「Agent の手抜きを防ぐ」へ深化した、コンテンツ品質の顕著な成熟。

### [2026-08-05](/ja/today/2026-08-05)

compound-engineering-plugin が Trending 入り（累計 23.9k、日次 +40）：また 1 つの方法論系 skill パックで、しかも真のクロスプラットフォーム配布（Claude Code/Cursor/Codex/Cline/Devin CLI に同時掲載）——配布が「単一ツール専用」から「一度書けば複数ツールで再利用」へ移行。

### [2026-08-03](/ja/today/2026-08-03)

テンセントクラウドの TencentDB-Agent-Memory が「エージェントの対話から skill を抽出しレビュー後にチーム共有」を記憶パイプラインに組み込む（詳細は [agent-memory](/ja/topics/agent-memory)）——skill の生産がインフラ化され始めた。同日の Stripe Kai 事例はエンタープライズ側のサンプル：1,000+ の skills を各事業チームが連邦自治で生産し動的ロード、500+ の社内ツールをカバー——中央プラットフォーム + 連邦生産が skill スケール化の現実的分業。reverse-skill は加速継続（日次 +1,141）。

### [2026-08-01](/ja/today/2026-08-01)

reverse-skill が Trending 入り（日次 +612）：初の「skill router」形態——ルーティング + オンデマンドツールチェーン + 自動進化する経験ベース。単一領域の skill ライブラリが内部構造を持ち始めた。openwork（日次 +796）は skills/MCP 設定をツール横断の可搬資産にする（詳細は [agent-workspaces](/ja/topics/agent-workspaces)）。

### [2026-07-31](/ja/today/2026-07-31)

last30days-skill が Trending 入り（日次 +378）：クロスプラットフォーム調査の skill 化——1 週間で 3 件目。「定期調査と総括」が標準化された能力に。

### [2026-07-30](/ja/today/2026-07-30)

superpowers が Trending 入り（日次 +616 スター）：skills フレームワーク + 開発方法論——skill が単発の能力パッケージから開発フローを組織する第一級単位へ。

### [2026-07-29](/ja/today/2026-07-29)

book-to-skill が Trending 入り（1 日 +423 スター）：PDF を skill パッケージへ自動コンパイル——「知識 → skill」ツールチェーン化のシグナル。

### 2026-07-28

Topic 作成。エコシステム現状：オープン標準化から約半年で GitHub 配布が定着、トップリポジトリは 20 万スター規模、awesome リストが主要な発見入口に。
