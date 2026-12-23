# MCP

## 概要

MCP（Model Context Protocol）：Anthropic が提唱したオープンプロトコルで、AI システムが外部ツール・データベース・データソースに接続する方法を標準化する——「AI の USB-C」。Claude、ChatGPT、Cursor などの主要プロダクトが既に対応しており、現時点でツール接続の事実上の標準になっている。

## なぜ重要か

MCP 以前は、AI アプリケーションがツールに接続するたびにグルーコードを書く必要があった（M×N 問題）；MCP はこれを M+N に変える——ツール側が MCP Server を一度実装すれば、MCP 対応のすべてのクライアントがそのまま使える。現在は「2 層プロトコルスタック」の下層として定着しつつある：**MCP が縦方向のツール接続を、A2A が横方向の Agent 連携を担う**。

## コアコンセプト

- **Server／Client アーキテクチャ**：ツール側が MCP Server を実装し（tools・resources・prompts の 3 種のプリミティブを公開）、AI アプリケーションが Client として接続する。
- **トランスポート**：ローカルの stdio とリモートの HTTP（認証を載せられる）。リモート MCP がエンタープライズ統合の主な形態。
- **ツール発見とオンデマンドロード**：クライアントはツールの schema を検索/遅延ロードでき、大規模なツールセットによるコンテキスト消費を緩和できる。
- **セキュリティ面**：MCP Server は新しい攻撃対象領域——ツール記述へのインジェクション、権限昇格；エンタープライズ導入ではサーバーの許可リスト化と権限の最小化が必要。
- **出典の正しさは独立した検証軸**：MCP Agent が複数のツール呼び出し結果をつなぎ合わせて回答する場合、従来のファクトチェック手法（RAGAS faithfulness、MiniCheck など）は「その主張が証拠プールのどこかで裏付けられているか」しか判定せず、「引用された具体的な出典が、実際にそれを裏付けている出典と一致しているか」は判定しない。この種の「出典の取り違え」エラーは見逃されてしまうため、「主張された出典」と「実際にルーティングされた出典」を突き合わせる専用の検証が必要になる（ProvenanceGuard 方式、詳細は [agent-evaluation](/ja/topics/agent-evaluation)）。

## 関連技術

- [a2a](/ja/topics/a2a)（プロトコルスタックの横方向レイヤー）
- [agent-skills](/ja/topics/agent-skills)（MCP はツールを繋ぎ、skill は使い方を積む）
- [agent-frameworks](/ja/topics/agent-frameworks)（主要フレームワークは既に MCP 対応を内蔵）
- [agentic-safety](/ja/topics/agentic-safety)（ツール権限は Agent 安全性の核心）

## ベストプラクティス

- 企業内ではまず「少数精鋭」な MCP Server を構築する：1 ドメインに 1 サーバー、権限は最小限に収める——社内 API を一度に全部公開するより優れている。
- MCP Server は本番サービスとして扱う：認証・監査ログ・レート制限のどれも欠かせない。

## 推奨学習リソース

- [MCP 公式ドキュメント](https://modelcontextprotocol.io/)
- [6 大 Agent プロトコルガイド（MindStudio）](https://www.mindstudio.ai/blog/six-agent-protocols-ai-builders-2026)

## Timeline

### [2026-12-18](/ja/today/2026-12-18)

Anthropic が MCP ツールの画像返却対応を追加（beta）：Claude は MCP ツールが返す画像を、テキスト/構造化データだけでなく受け取れるようになった。同日、Claude Code の「MCP サーバーから Skill をロードする」機能（11-25 に公開ベータとして登場）が正式 GA に移行——「MCP サーバーはツールと対応する Skill の両方を提供する」という配布モデルが十分に成熟したことを裏付けるもので、MCP と Skill という 2 つの配布経路が合流する流れの新たな節目である（詳細は [agent-skills](/ja/topics/agent-skills)）。

### [2026-12-17](/ja/today/2026-12-17)

Claude Code が権限制御を単一の MCP ツールパラメータまで絞り込めるようにした（例：`mcp__github__create_pull_request(repo:acme*)` は特定のリポジトリ接頭辞のみを許可）——MCP ツール呼び出しの権限粒度を「ツール全体の許可/拒否」から「このツールをどのパラメータ条件下でのみ許可するか」へと細分化したもので、「特定リポジトリへの PR のみ許可する」といったエンタープライズガバナンスのシナリオに直接使えるきめ細かな制御能力である（詳細は [coding-agents](/ja/topics/coding-agents)）。

### [2026-11-30](/ja/today/2026-11-30)

Google 公式の **ChromeDevTools/chrome-devtools-mcp**（コーディング Agent に構造化されたブラウザ自動化/デバッグ/パフォーマンスプロファイリング機能を提供する MCP サーバーで、スクリーンショットベースのブラウザ操作ではない）のスター数が 3 月の約 2.8 万から 11 月末には約 5〜6 万まで着実に増加——MCP エコシステムにおける「構造化されたデバッグアクセスがスクリーンショット式の computer-use に置き換わる」という流れがコーディング Agent シナリオで成熟した事例であり、10-14 で紹介済みの CLI-Anything（GUI を構造化 CLI に変換）と同じ発想の延長線上にある（詳細は [coding-agents](/ja/topics/coding-agents)）。

### [2026-11-25](/ja/today/2026-11-25)

Claude Code に「MCP サーバーから Skill をロードする」公開ベータが追加——MCP サーバー自体が Claude Code 向けに Skill 定義を直接公開できるようになり、MCP（ツールプロトコル）と Skill（能力/使い方のパッケージ）というこれまで比較的独立していた 2 つの配布経路を繋いだ。「ツールはあるが組み合わせ方が分からない」というギャップを減らす（詳細は [agent-skills](/ja/topics/agent-skills)）。

### [2026-11-19](/ja/today/2026-11-19)

LangChain が **LangSmith Tool Gateway** を公開ベータで提供：Agent のツール呼び出しの背後にある認証情報・アイデンティティ・アクセス権限を一元管理する——URL で任意の MCP サーバーを登録、または組み込みコネクタ（Google/Microsoft/Salesforce/GitHub/Linear/Exa/Tavily）を使用；「ツールキット」で大量のツールを 1 つの検索可能な MCP URL にまとめる；「ユーザーとして」（Okta/Entra ID 経由）と「Agent として」の 2 種類の認証モード；拒否ポリシーと機微操作の承認ポリシー；呼び出し単位のトレーシング（機微なペイロードは保存しない）。任意の MCP クライアントと互換性があり、10 月の MCP エコシステムの課題（セキュリティ勧告の集中、ホスティング事業者の撤退など）への直接的な製品的回答であり、12-09 の LangSmith Managed Agents のガバナンス層の基盤の 1 つでもある（詳細は [cloud-agent-platforms](/ja/topics/cloud-agent-platforms)）。

### [2026-10-19](/ja/today/2026-10-19)

**MCP エコシステムの 10 月の激動**：MCP 公式 GitHub 組織が 10 月 1〜28 日に 31 件のセキュリティ勧告を公開（MCP Inspector の重大な脆弱性 2 件を含み、1.0.3+ で修正済み）；GitHub 公式の MCP Server が 2.0.0 をリリースし、構造化出力/出力 schema を追加；サードパーティのホスティングサービス Smithery が 10-31 にホスト型サービスを終了。この 3 つの出来事は合わさって、「プロトコルは急速に拡大しているが、実装層のセキュリティ脆弱性の密度が上昇しており、ホスティングのビジネス層はまだ成熟していない」という段階的な特徴を描き出している。

### [2026-10-14](/ja/today/2026-10-14)

HKUDS/CLI-Anything が GitHub Trending 入り（累計約 5.2 万スター）：任意のオープンソース GUI アプリ（GIMP、Blender、Inkscape、OBS Studio など）向けに、REPL モード・JSON 出力・`SKILL.md` を備えた「Agent ネイティブ」な CLI を生成する 7 段階自動化パイプライン——Agent がスクリーンショットから UI を認識する代わりに構造化コマンドを発行し、確定的なフィードバックを読めるようにする；OpenClaw、Claude Code、Codex など SKILL 仕様に対応した Agent と互換性があり、`skills/` ディレクトリに統一されている。「Agent が人間向けに作られたソフトウェアをどう操作するか」という長年の課題に対する、より確定的なもう 1 つの道筋——スクリーンショット+クリック型の computer-use を構造化 CLI インターフェースで置き換える（詳細は [agent-skills](/ja/topics/agent-skills)）。

### [2026-10-09](/ja/today/2026-10-09)

`rea`（MCP server + CLI）が 1 日で +54,706 スター急増、2 日間で累計約 18.6 万に到達——Ghidra や IDA Pro といった専門的な逆向工程ツールをコーディング Agent の背後に接続し、ソースコードなしにネイティブバイナリ/Electron/.NET/APK/Web サイトを解析し、機能の実装を証拠チェーンと再現手順付きで説明する。MCP が「データソース/API」だけでなく「専門的なツールチェーン」を Agent に接続する高熱度の事例（詳細は [agent-skills](/ja/topics/agent-skills)）。

### [2026-09-29](/ja/today/2026-09-29)

ある論文が ProvenanceGuard を提案：安定したツール ID/出典 ID/生の出力を伴う MCP の呼び出し記録を入力とし、回答を原子的な主張に分解し、それぞれを裏付けるべき具体的な証拠にルーティングした上で、「主張された出典」と「実際にルーティングされた出典」が一致しているかを照合する——各主張ごとの判定と全体の合格/ブロック結論を出力する。「引用が正しい出典を指しているか」を独立した検証軸として体系化した初めての手法であり、MCP の普及によってこれまで見過ごされてきたこの盲点が拡大することになる（詳細は [agent-evaluation](/ja/topics/agent-evaluation)）。

### [2026-08-29](/ja/today/2026-08-29)

three.ws がオープンソース化：公式レジストリには 72 の MCP server が含まれ、「マルチエンドポイント配布」機能の一環となっている——同一の Agent インスタンス（3D の身体性とオンチェーン決済アイデンティティを含む）を MCP クライアント経由で直接利用できるようにする、MCP プロトコルの配布層における大規模な適用事例（詳細は [agent-frameworks](/ja/topics/agent-frameworks)）。

### [2026-08-03](/ja/today/2026-08-03)

Agent-Reach が Trending 入り（日次 +659、累計 6.47 万）：MCP のプロトコルベースのアプローチを補完する「CLI 能力層」路線——既存の CLI ツールの再利用 + 主要手法/フォールバックリストによるルーティングで、アンチスクレイピングやインターフェース変更の中でもツールの可用性運用を解決する。

### 2026-07-28

Topic 作成。現状：MCP はツール接続の事実上の標準となり、主要クライアント（Claude/ChatGPT/Cursor）と主要フレームワークが全面的に対応；「MCP+A2A の 2 層スタック」がエンタープライズ Agent アーキテクチャのデフォルトになっている。
