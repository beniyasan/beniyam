# Poteto Mode v2 (`beniyam`) for Antigravity CLI (`agy`)

**Antigravity CLI（`agy`）単一基盤** で動作する自律マルチエージェント開発オーケストレーション基盤（Poteto Mode v2）のリポジトリです。

## 特徴

- **評価基準の機械的固定**: 実装前に原要求から独立して受入条件と正式テストを確定し、ファイル単位 SHA-256 の 5 時点自動照合と 4 層権限制御によって開発途中の期待値改変を防止します。
- **Antigravity CLI（`agy`）単一基盤**: Cursor / Claude Code / Codex CLI / 外部従量課金 API キーに一切依存せず、`agy` の既存ログイン認証と契約枠のみで完結します。
- **モデル系列分離**: 主力モデル（`Gemini 4 Neon`）、独立検証・テスト・反証（`Gemini 4 Hydrogen`）、難問限定の専門レビュー（`Gemini 4 Carbon`：通常フロー非参加・厳格ゲート制）を単一 JSON 設定ファイルで管理します。
- **Python 3.10+ 標準ライブラリ優先**: 外部パッケージ依存ゼロで WSL2 Ubuntu（および将来的な Linux / macOS / Windows ネイティブ）上で動作します。

## 現在の開発状況

- **Phase 0（初回設計）**: 設計書一式を `feature/v2-design` ブランチの `docs/v2/`（`00-overview.md`〜`19-open-questions.md`）で整備中。
- 製品コードの本格的な実装は設計承認後（Phase 1 以降）に `develop/v2` 配下の各 `feature/v2-*` ブランチで進めます。

## 参考リポジトリ（旧 v1）

- 旧 v1（Codex × `agy` 併用版）は別リポジトリ `https://github.com/beniyasan/poteto-mode-codex-agy` にてそのまま凍結保管されています。本リポジトリ（`beniyam`）は v2（`agy` 単一基盤）専用です。
