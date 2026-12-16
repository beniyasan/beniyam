# 00. Poteto Mode v2 全体概要

## 1. プロジェクトの目的と設計思想

**Poteto Mode v2 for Antigravity CLI（`agy`）** は、ユーザーが1回の自然言語による指示を与えることで、複数の独立した AI エージェントが協調し、要求分析から設計・受入条件策定・テスト作成・実装・敵対的反証・回帰テスト・独立監査・最終報告までの **14工程** を自律的に遂行する開発オーケストレーション基盤である。

本プロジェクトの最重要目的は **「開発途中で評価基準が変わることを機械的に防止すること」** である。v1（Claude Code 単独版 4 サイクル検証および Codex × `agy` 版）の検証で露呈した構造的欠陥を踏まえ、v2 では以下の 4 大原則を設計の中核に据える。

1. **Trusted Computing Base（TCB）の分離（AI判断 vs Python機械制御）**
   - 認知・設計・実装・反証・所見作成は独立した AI 担当に委ね、工程順序・モデル検証・権限強制・SHA-256 照合・テスト合否解析・差し戻し上限・完了ゲート・プロセス回収はすべて Python 3.10+ 標準ライブラリの決定論的コードで強制する（詳細：[02-architecture.md](./02-architecture.md)）。
2. **評価基準の事前固定と多層防御**
   - 製品実装前に原要求から独立に受入条件（`Criteria`）と正式テスト（`Tests`）を確定し、ファイル単位の生バイト SHA-256 を記録して 5 時点で自動照合する（詳細：[09-verification.md](./09-verification.md)）。
3. **Antigravity CLI（`agy`）単一基盤への統一**
   - Cursor、Claude Code、Codex CLI、外部従量課金 API キー、外部マルチエージェントサービスに一切依存せず、既存の `agy` 認証および契約利用枠のみで完結する。
4. **既存 v1 環境の完全非破壊保護**
   - 旧 v1 リポジトリ（`https://github.com/beniyasan/poteto-mode-codex-agy`）とは独立した v2 専用リポジトリ（`https://github.com/beniyasan/beniyam`）で開発を進め、稼働中の既存 v1 スキル（例：`/mnt/c/docker/work/.agents/skills/poteto-mode`）にも一切触れない名前空間分離設計とする（詳細：[13-installer.md](./13-installer.md)）。

---

## 2. 既存 Poteto Mode v1 リポジトリ調査と機能分類

### 2.1 参考元 v1 リポジトリの調査結果（事実・実測）

- **v2 開発リポジトリ URL**: `https://github.com/beniyasan/beniyam`（Antigravity CLI 単一基盤専用）
- **参考元 v1 リポジトリ URL**: `https://github.com/beniyasan/poteto-mode-codex-agy`（凍結保管・参考実装）
- **基準ブランチ / コミット**: `main` のみ（`e215c17aaf15cb7ca853531f1e796d0855aef832`、全2コミット、タグなし）
- **ファイル構成**:
  - `.gitattributes`（2行）：`*.py`・`*.md` の LF 固定
  - `README.md`（42行）：導入・利用法・手動削除手順・初版 SHA-256 記載
  - `install_poteto.py`（292行、実測 SHA-256 = `e46d98ede389270c0a7e34549f6630cf3081bd3b5fed7cc679e2ef1e353b3074`、README記載値と一致）：`FILES` 辞書内に `SKILL.md`、`references/roles.md`、`references/routes.md`、`scripts/peer.py`、`agents/openai.yaml` の5ファイルを文字列埋め込み。
- **プロジェクト指示ファイル**: リポジトリ内に `AGENTS.md` / `GEMINI.md` / `.agents/` は未配置。ホスト環境の `agy` 設定は `~/.gemini/antigravity-cli/settings.json` で管理されている。

### 2.2 v1 機能の4分類（維持・改善・廃止候補・新規追加）

| 分類 | 対象機能・要素 | v1 の実態（観測事実） | v2 での方針 |
| :--- | :--- | :--- | :--- |
| **維持すべき機能** | Python 標準ライブラリ優先・外部 API 非依存 | 標準ライブラリのみで動作し、外部従量 API 不要。 | Python 3.10.12+ 標準ライブラリのみで完全実装する。 |
| **維持すべき機能** | 受入条件の事前確定・ブラックボックス原則 | `SKILL.md` で実装前の期待値固定と逆算禁止を規定。 | Python 状態機械とコンテキスト隔離で機械強制へ昇格する。 |
| **維持すべき機能** | 原子的配置・上書き拒否・symlink 拒否・`--check` | `install_poteto.py` が同一親ディレクトリの一時作成→検証→`rename` を実装。 | インストーラ v2 の中核安全契約として継承し、マニフェスト照合へ拡張する。 |
| **維持すべき機能** | `/poteto-mode` 1回自然言語指示 UX | Skill 起動により自然言語から開発フローを開始。 | `/poteto-mode-v2`（共存既定）および CLI 直接実行の両経路で維持する。 |
| **維持すべき機能** | `stream-json` 通信・再帰呼び出し防止・LF 固定 | `peer.py` の NDJSON 通信、`POTETO_PEER` 環境変数、`.gitattributes`。 | 警告耐性パーサ・環境変数＋ツール拒否による多層再帰防止・LF 規約拡充として維持する。 |
| **改善すべき機能** | 担当分離・実行基盤 | `peer.py` は空一時ディレクトリでツール無しの文章意見取得のみ（5役）。 | Python オーケストレータから全9担当を独立ヘッドレス `agy` で起動し、実工程を実行する（[02-architecture.md](./02-architecture.md)）。 |
| **改善すべき機能** | 権限分離・ツール制限 | `agy` 側はプロンプト文面のみで制限（`roles.md` L141 で非保証明記）。 | `--settings`（`permissions.allow`/`deny`）＋`--sandbox`＋事後ハッシュ差分の4層防御へ改善する（[07-permissions.md](./07-permissions.md)）。 |
| **改善すべき機能** | ハッシュ照合（`peer.py guard`） | 複数ファイル合成の単一ハッシュのみ、AI の記憶依存で手動実行。 | 10種成果物のファイル単位 Dual SHA-256 台帳、排他ロック下5時点自動照合、8項目正式変更記録へ刷新する（[09-verification.md](./09-verification.md)）。 |
| **改善すべき機能** | モデル指定と実使用確認 | 環境変数分散、空指定時 CLI 既定へフォールバック、実使用確認なし。 | 単一 JSON 設定ファイル一元化、空/未知モデル即拒否、`init.model`＋`transcript.jsonl` 二重検証へ刷新する（[04-model-routing.md](./04-model-routing.md)）。 |
| **改善すべき機能** | タイムアウトと子孫プロセス回収 | `subprocess.run(timeout=...)` のみで子孫プロセス孤児化。 | 3区分タイムアウト（起動/応答/総実行）＋POSIX `killpg` / Windows Job Object 完全回収へ刷新する（[12-resource-management.md](./12-resource-management.md)）。 |
| **改善すべき機能** | 環境診断（`doctor`）と導入パス | `shutil.which` のみ、Windows PowerShell 前提・`.agents/skills/` 固定。 | WSL2/Linux ファースト＋多項目診断（認証・モデル・Quota・サンドボックス・v1保護）へ拡張する（[13-installer.md](./13-installer.md)）。 |
| **廃止候補** | Codex CLI 連携・`agents/openai.yaml` | `peer.py` 内の `codex exec` 分岐、Codex 用メタデータ。 | `agy` 単一基盤化に伴い完全廃止する。 |
| **廃止候補** | 子 `agy` への `--mode plan` 固定付与 | Verifier 実測で `<PLAN>` 指示衝突・思考トークン暴騰および `--disable-slash-commands` 競合を確認。 | 完全廃止し、`--disable-slash-commands`＋`--settings` 権限制御へ移行する（[18-technical-investigation.md](./18-technical-investigation.md)）。 |
| **廃止候補** | 単一ファイルへの全コード文字列埋め込み | `install_poteto.py` 内に 5 ファイルを直書き。 | 通常パッケージ構造（`src/poteto_v2/`＋`tests/`）へ移行し保守性・テスト性を確保する。 |
| **廃止候補** | 空モデル時の暗黙フォールバック・手動削除のみのアンインストール | `flags = []` による暗黙既定使用、`README.md` の手動削除案内のみ。 | 起動前バリデーション即拒否、およびマニフェスト照合 `--uninstall` へ置換する。 |
| **新規追加すべき機能** | 9担当体制・14工程 FSM・5実行モード | 未実装（プロンプト手順書のみ）。 | `quick`/`standard`/`strict`/`audit`/`doctor` と Python 状態機械を新設する（[03-agent-roles.md](./03-agent-roles.md), [05-workflow.md](./05-workflow.md)）。 |
| **新規追加すべき機能** | Carbon 起動制限ゲート（9条件・6項目・最小コンテキスト・原則1回） | 未実装。 | Deep Reviewer 例外ゲートと回答検証義務を新設する（[04-model-routing.md](./04-model-routing.md)）。 |
| **新規追加すべき機能** | テスト結果構造解析・不正 skip 検出・重大度 P0〜P4・深度 L1〜L4・原因別差し戻し2回上限 | 未実装。 | 終了コード偏重排除と機械的品質ゲートを新設する（[09-verification.md](./09-verification.md), [10-quality-gates.md](./10-quality-gates.md)）。 |
| **新規追加すべき機能** | SQLite WAL 状態永続化・ハッシュチェーン監査ログ・Quota 中断/再開・一時領域 GC | 未実装。 | ネイティブ FS 上の `~/.poteto/runs/<run_id>/` ストアと再開・自動 GC を新設する（[08-state-management.md](./08-state-management.md), [12-resource-management.md](./12-resource-management.md)）。 |

---

## 3. 想定ディレクトリ構成（v2 実装完了時）

v2 専用リポジトリ（`beniyam`）では旧 v1 の Codex 連携資産を混在させず、以下の保守・テスト容易な構造を採用する。

```text
beniyam/
├── .gitattributes                      # LF 改行固定（*.py, *.md, *.json, *.sh）
├── .gitignore                          # Python/OS 一時ファイル除外
├── README.md                           # v2 概要・導入・共存ガイド（agy 専用）
├── pyproject.toml                      # pipx / venv 互換メタデータ（外部依存ゼロ）
├── install_poteto_v2.py                # 標準ライブラリのみ原子的インストーラ（ローカル v1 非上書き）
├── config/
│   └── default_config.json             # 9担当初期モデル・3区分タイムアウト・Quota既定設定
├── skills/
│   └── poteto-mode-v2/
│       ├── SKILL.md                    # /poteto-mode-v2 薄いエントリスキル定義
│       └── references/
│           └── modes.md                # 5実行モード・終了コード早見表
├── src/
│   └── poteto_v2/
│       ├── __init__.py
│       ├── __main__.py                 # python3 -m poteto_v2 エントリポイント
│       ├── cli.py                      # サブコマンド・5モード解決
│       ├── config.py                   # JSON設定ローダ・スキーマ検証・空/未知モデル拒否
│       ├── platform_ops.py             # OS抽象化（ロック、プロセスグループ/Job Object回収、FS種別検知）
│       ├── agy_runner.py               # ヘッドレス agy 起動・3区分タイムアウト・モデル二重検証
│       ├── model_router.py             # モデル解決・agy usage --json Quota監視・Carbonゲート
│       ├── context_builder.py          # 9担当ホワイトリスト入力隔離・機密マスク
│       ├── permissions.py              # 役割別 --settings 生成・越境/symlink検査
│       ├── db.py                       # SQLite WAL 状態ストア・不変トリガ
│       ├── audit_log.py                # ハッシュチェーン付き audit.ndjson 追記・検証
│       ├── integrity.py                # Dual SHA-256 5時点照合・正式変更8項目管理
│       ├── test_runner.py              # テストランナーアダプタ・JUnit XML/構造化解析・skip検出
│       ├── quality_gates.py            # P0〜P4 重大度・L1〜L4 深度上限・原因別/総差し戻し上限・CompletionGuard
│       ├── auditor.py                  # 独立監査エンジン・9観点一次証跡突合・audit モード実行
│       ├── fsm.py                      # 14工程有限状態機械・遷移ガード・中断/再開
│       ├── roles/                      # 9担当プロンプトテンプレート・出力JSONスキーマ
│       ├── doctor.py                   # 環境・認証・モデル・サンドボックス・v1保護診断
│       └── cleanup.py                  # 安全削除・異常証拠保全・孤立一時領域GC
├── tests/
│   ├── harness/                        # モック agy ハーネス（障害・タイムアウト・モデル偽装注入）
│   ├── unit/                           # Tier 1 単体テスト・プロパティベーステスト
│   ├── integration/                    # Tier 2〜4 状態機械・権限・改ざん・プロセス回収テスト
│   └── e2e/                            # Tier 5 実 agy スモークテスト（Carbon 非使用）
└── docs/
    └── v2/                             # 本設計書群（00〜19）
```

---

## 4. 設計書一覧と相互参照マップ

各ドキュメントは責務を分離し、内容の重複を避けて相互参照する。

| ファイル | 主な責務 |
| :--- | :--- |
| [00-overview.md](./00-overview.md) | 全体ビジョン、v1 調査と 4 分類、想定ディレクトリ構成（本書） |
| [01-requirements.md](./01-requirements.md) | 機能要件・非機能要件、防止すべき 8 問題、v1 既知課題 19 件対応表 |
| [02-architecture.md](./02-architecture.md) | 全体構成図（Mermaid）、AI vs Python 責務境界、設計比較検討 14 項目 |
| [03-agent-roles.md](./03-agent-roles.md) | 全 9 担当定義、入出力契約、担当ごとの情報受け渡し表、代作防止 |
| [04-model-routing.md](./04-model-routing.md) | 3 系列モデル配置、JSON 設定サンプル、モデル選択・Carbon 起動判定フロー |
| [05-workflow.md](./05-workflow.md) | 14 工程 FSM、状態遷移図、正常系/異常系シーケンス図、5 実行モード表 |
| [06-context-isolation.md](./06-context-isolation.md) | セッション独立性、`Criteria` 遮断、プロンプトインジェクション対策、worktree 基準 |
| [07-permissions.md](./07-permissions.md) | 4 層防御、担当ごとの権限表、親/子二段サンドボックス解決、認証情報保護 |
| [08-state-management.md](./08-state-management.md) | `~/.poteto/runs/<run_id>/`、SQLite DDL、監査ログサンプル、中断・再開 |
| [09-verification.md](./09-verification.md) | 10 種成果物、Dual SHA-256 5 時点照合、正式変更 8 項目、テストランナー連携 |
| [10-quality-gates.md](./10-quality-gates.md) | 重大度 P0〜P4、検証深度 L1〜L4、原因別差し戻し上限、`CompletionGuard` |
| [11-error-handling.md](./11-error-handling.md) | 障害分類、フェイルクローズ動作、リトライ方針、異常終了時の証拠保全 |
| [12-resource-management.md](./12-resource-management.md) | 3 区分タイムアウト、子孫プロセス完全回収、一時領域 GC、同時実行ロック |
| [13-installer.md](./13-installer.md) | 原子的インストーラ・アップグレード・アンインストール、v1 共存・移行計画 |
| [14-test-plan.md](./14-test-plan.md) | 5 階層テスト戦略、モック `agy`、AC↔TC 対応表、19 課題回帰テスト、PBT |
| [15-acceptance-criteria.md](./15-acceptance-criteria.md) | 独立 `Criteria` 策定の AC-01〜AC-32、不変条件 INV-01〜10、曖昧さ AMB-01〜16 |
| [16-development-roadmap.md](./16-development-roadmap.md) | Phase 0〜8 開発計画、ブランチ戦略、MVP vs 将来拡張の区分 |
| [17-design-review.md](./17-design-review.md) | Phase 0 担当分離証跡、`Challenger` 反証指摘と修正、`Auditor` 独立監査結果 |
| [18-technical-investigation.md](./18-technical-investigation.md) | 実環境技術調査、`Verifier` 照合結果（事実・実測・推論・仮定・未確認区分） |
| [19-open-questions.md](./19-open-questions.md) | 未解決リスク一覧、技術的未確認事項、Phase 1 着手前のユーザー判断事項 |
