# A2A

## 概要

A2A（Agent-to-Agent Protocol）：Google 主導の Agent 間連携オープンプロトコル——メッセージ形式、タスク調整、能力発見を標準化し、独立に開発された Agent 同士がタスクを委任し合えるようにする。既に 50+ ベンダー（Salesforce、MongoDB、ServiceNow など）がサポートしており、Agent 間の支払いを扱う拡張 **AP2**（Agent Payments Protocol）もある。

## なぜ重要か

単一の Agent では複雑な業務を支えきれず、マルチ Agent 連携には横断的な標準が必要——A2A はこの層をリードしている。MCP と組み合わさった「2 層プロトコルスタック」（MCP は縦方向でツールに接続し、A2A は横方向で Agent 同士を繋ぐ）が企業導入のアーキテクチャ上のデフォルトになりつつある。プロトコルに賭けることは、エコシステムの相互運用性の未来に賭けることでもある。

## コアコンセプト

- **Agent Card／能力発見**：Agent は標準形式で自分にできることを宣言し、他の Agent はそれをもとに発見・委任する。
- **タスクライフサイクル**：Agent をまたぐタスクの提出・進行・成果物の受け渡しに統一されたステータスの意味論があり、長時間タスクにも対応する。
- **MCP と競合せず補完関係にある**：単一の Agent は MCP でツールを呼び出し、複数の Agent は A2A で互いに調整する——本番システムでは通常その両方が同時に稼働する。
- **AP2 支払い拡張**：Agent 間の安全な取引のためのプロトコル層で、Agent エコノミーの基盤の原型。

## 関連技術

- [mcp](/ja/topics/mcp)（プロトコルスタックの縦方向レイヤー）
- [cloud-agent-platforms](/ja/topics/cloud-agent-platforms)（Google のプラットフォームが A2A をネイティブサポート）
- [enterprise-ai-agents](/ja/topics/enterprise-ai-agents)（組織横断の Agent 連携というエンタープライズシナリオ）

## ベストプラクティス

- 組織内のマルチ Agent はまずフレームワーク内蔵のオーケストレーション（同一プロセス／同一プラットフォーム）から始める。組織や企業の境界を越える場面こそが A2A の本当の出番——プロトコルのためのプロトコルにしない。

## 推奨学習リソース

- [MCP vs A2A 比較ガイド](https://pickaxe.co/post/mcp-vs-a2a-protocol)
- [Agent 相互運用プロトコル 2026：MCP、A2A、ACP と収斂への道（Zylos Research）](https://zylos.ai/research/2026-03-26-agent-interoperability-protocols-mcp-a2a-acp-convergence/)

## Timeline

### [2026-10-19](/ja/today/2026-10-19)

Microsoft Foundry の一括 GA アップデートに A2A プロトコル対応が正式に加わり、Routines（定期実行 Agent）や Tool Search と同時にリリースされた——Google 自社プラットフォームでのネイティブ対応に続き、A2A がもう 1 つの主要クラウドベンダーのホスト型 Agent プラットフォームのデフォルト機能セットにさらに浸透した、「50+ ベンダーが賛同」という発表がプラットフォーム層での実際の実装へと移行した具体的な事例（詳細は [cloud-agent-platforms](/ja/topics/cloud-agent-platforms)）。

### 2026-07-28

Topic 作成。現状：50+ ベンダーが賛同、AP2 支払い拡張がリリース、MCP との 2 層スタックがアーキテクチャ上のコンセンサスに。プロトコルの収斂（A2A/ACP など）は 2026 年も進行中のテーマ。
