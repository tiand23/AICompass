# Diffusion Models

## 概要

拡散モデル（画像/動画生成の主流アーキテクチャ）とその推論最適化：量子化（4-bit など）、蒸留、キャッシュ等のコスト削減・効率化技術、および Diffusers など主要ライブラリのエンジニアリングエコシステム。

## なぜ重要か

画像/動画生成の実装ボトルネックは推論コストと VRAM。量子化推論が主要ライブラリに入ることはコンシューマーハードウェアでの実用性向上を意味し、生成 AI アプリのデプロイ選定とユニットエコノミクスを直接変える。

## コアコンセプト

- **低ビット量子化推論**：4-bit の重み/活性化量子化により、品質劣化を抑えつつ VRAM とレイテンシを大幅に削減（例：Nunchaku）。
- **Diffusers**：HuggingFace の拡散モデル標準ライブラリ。ここに統合されることは「主流入り」を意味する。

## 関連技術

- [world-models](/ja/topics/world-models)（生成シミュレーションも生成モデリングの一種）
- [gemini-models](/ja/topics/gemini-models)（Imagen 系列が Gemini のネイティブなマルチモーダル能力に統合）

## ベストプラクティス

- 画像生成サービスのデプロイ前に 4-bit 量子化版の品質差を測る——多くのシナリオで大幅なコスト削減が可能。

## 推奨学習リソース

- [Bringing Nunchaku 4-bit Diffusion Inference to Diffusers（HuggingFace Blog）](https://huggingface.co/blog)

## Timeline

### [2026-11-05](/ja/today/2026-11-05)

Google が Gemini Omni 1.2 Flash の正式版をリリース：ネイティブな動画クリップの長さが 1.1 版の 10 秒から 15 秒に延長され、視覚的一貫性が向上、複数ターンにわたる対話的編集にも対応；Google は価格が約 30% 低下したとしている（サードパーティの試算では 720p で秒あたり約 $0.07）。Gemini API と Google Cloud から利用可能で、Google Vids では任意の Google アカウントが毎月 3 本まで 15 秒動画を無料生成できる——動画生成の「1 本あたりの長さ」は少しずつ延び続けながら値下げも続いており、画像生成がすでにたどったコスト曲線を徐々に再現しつつある（詳細は [gemini-models](/ja/topics/gemini-models)）。

### [2026-11-04](/ja/today/2026-11-04)

OpenAI が GPT-Image-2.6「Sunburst」と「Flare」をリリース：可変の生成複雑度、SVG ベクター画像とアニメーション GIF 出力、マークアップ主導の画像編集を新たにサポート——主流の画像生成モデルが初めてベクター画像/アニメーション形式をネイティブにサポートし、後処理での変換に頼る必要がなくなった。アイコン/UI 素材/軽量アニメーションなど、生成結果をそのまま使える場面の幅が広がった。

### [2026-10-06](/ja/today/2026-10-06)

Google が Gemini Nano Banana 2.1 を発表：Flash レベルの速度とコストを維持したまま、視覚品質・prompt への忠実度・複数ターンのキャラクター一貫性・テキストレンダリング・ワイド/パノラマアスペクト比生成を改善した画像生成/対話的編集モデル——「Flash 帯の高頻度小刻みイテレーション」という打法を画像生成ラインに適用した継続（詳細は [gemini-models](/ja/topics/gemini-models)）。

### [2026-08-17](/ja/today/2026-08-17)

Google が Imagen 4 生成エンドポイントを正式終了し、Gemini 3.1 Flash Image へ移行——独立した専用生成モデルラインが旗艦マルチモーダルモデルへ統合される、また 1 つの事例（OpenAI が Atlas を ChatGPT/Codex に統合したのに続く）。`generate_images()` メソッドは完全に消滅し、シームレスな置き換えではなく、呼び出し元は新 API に合わせて書き直す必要がある（詳細は [gemini-models](/ja/topics/gemini-models)）。

### [2026-07-23](/ja/today/2026-07-23)

Nunchaku の 4-bit 量子化推論が Diffusers に統合——効率的な画像生成が主流ライブラリ入り。
