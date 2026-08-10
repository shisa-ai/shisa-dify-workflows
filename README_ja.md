# Shisa AI Dify ワークフロー

Dify 向け Shisa AI 公式ワークフローと例。

> 本リポジトリは Shisa AI が保守しています。Dify による認定・推奨・サポートを意味するものではありません（Dify が別途明記する場合を除く）。
>
> Shisa AI API・SDK の直接利用が第一の統合経路です。Dify は任意のノーコード／ローコード経路として提供されます。

## ステータス

本リポジトリは現在 **プライベート（プレビュー）** です。実際の Dify へのインポート・実行・再エクスポートで検証が完了したものだけを追加します。

## 構成

| パス | 目的 |
|---|---|
| `workflows/` | **ユーザー向け**の検証済みワークフロー。公式チャットボットの DSL 検証中につき現在は空。 |
| `internal/smoke-test/` | Shisa AI Tools プラグインのノードを検証する内部リリース回帰ワークフロー。**ユーザー向けではありません。** |
| `drafts/` | 未検証の DSL 草案。実際の Dify インポート・再エクスポートを通過するまでインストール可能アプリとして扱わないでください。 |
| `docs/` | セットアップ・貢献ドキュメント。 |

## 関連プラグイン

- [Shisa AI Model Provider for Dify](https://github.com/shisa-ai/dify-plugin-shisa-ai) — LLM・音声認識（ASR）・音声合成（TTS）のモデルプロバイダー。
- [Shisa AI Tools for Dify](https://github.com/shisa-ai/dify-plugin-shisa-ai-tools) — 音声一覧・ネイティブ音声生成・ノード単位 ASR・翻訳ツール。

各プラグインは独立した Dify プラグインで、それぞれ個別の資格情報設定を持ちます。

## はじめに（検証済みワークフロー公開後）

1. GitHub リリースからプラグインパッケージをインストールします（Plugins → Install from GitHub）。
2. [Shisa Platform](https://platform.shisa.ai/) の API キーで資格情報を設定します。
3. `workflows/` の DSL を **Studio → Import DSL** からインポートします。
4. アプリを実行して動作を確認します。

## 貢献ルール

- `workflows/` には、実際の **Dify インポート → 実行 → 再エクスポート** を通過した DSL のみ追加します。
- 手書き・未検証の DSL は `drafts/` に置き、明確にラベル付けします。
- API キー・`.env`・トークン・生成パッケージ・生成 SBOM をコミットしないでください。
- 本リポジトリ内の成果物の公開は、保護タグ駆動とします。

## ライセンス

[Apache-2.0](LICENSE)
