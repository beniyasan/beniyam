# 16. 開発ロードマップ（Phase 0〜Phase 8・MVP区分）

本章は原要求（セクション 2・19）に基づく Git ブランチ運用方針、Phase 0〜Phase 8 の詳細開発計画、および最小実用版（MVP）と将来的拡張機能の明確な区分を定義する。

---

## 1. Git ブランチ構成と保護ルール（`beniyasan/beniyam`）

v2 は専用リポジトリ `https://github.com/beniyasan/beniyam` 上で開発し、旧 v1 リポジトリ（`poteto-mode-codex-agy`）とは完全に分離して保護する。

| ブランチ | 役割 | 保護・運用ルール |
| :--- | :--- | :--- |
| `main` | v2 リリース安定版（初期状態はクリーンなリポジトリ初期化コミットのみ） | **通常開発中の直接変更・push・force push 厳禁**（正式リリース承認時のみ統合） |
| `develop/v2` | v2 の統合開発ブランチ | `main` から分岐済み。各 `feature/v2-*` からの PR レビュー・監査経由でのみ統合 |
| `feature/v2-design` | Phase 0: 要求仕様、技術調査、基本設計 | Draft PR → ユーザー設計承認後に `develop/v2` へ統合 |
| `feature/v2-model-routing` | Phase 1: `agy` 実行基盤とモデルルーティング | モデル選択、`AgyRunner`、Quota 監視、技術未確認項目の実測反映 |
| `feature/v2-agents` | Phase 2: 担当定義とコンテキスト分離 | 9 担当プロンプト/スキーマ、`context_builder`、`--settings` 権限強制 |
| `feature/v2-orchestrator` | Phase 3 & 6: ワークフロー管理・状態保存・異常終了・リソース管理 | FSM、SQLite WAL、`audit.ndjson`、中断/再開、3 区分タイムアウト、プロセス回収・GC |
| `feature/v2-verification` | Phase 4 & 5: テスト管理・品質判定・反証・監査・Carbon 制御 | Dual SHA-256 5 時点照合、テストランナー連携、重大度/深度/差し戻し上限、Auditor、Carbon ゲート |
| `feature/v2-installer` | Phase 7: インストーラー、移行、ドキュメント | `install_poteto_v2.py`、`doctor`、Skill 統合、v1 非破壊共存 |
| `feature/v2-integration` | Phase 8: 統合テスト、実環境検証 | 実 `agy` E2E ドッグフーディング、v1 課題 19 件全検証 |

---

## 2. Phase 0〜Phase 8 詳細計画

全 Phase で標準モデル構成（Lead/Architect/Criteria/Auditor=`gemini-4-neon-xhigh`、Developer=`gemini-4-neon-high`、Challenger=`gemini-4-hydrogen-xhigh`、Tests/Verifier=`gemini-4-hydrogen-high`）を使用し、**Deep Reviewer（`gemini-4-carbon-high`）は全 Phase 通常非参加**（9 条件＋6 項目＋承認時のみ例外起動）とする。

### Phase 0: 技術調査と基本設計（現在フェーズ）
- **目的**: 既存 v1 調査、実環境 `agy` 技術調査、要求仕様・基本設計・受入条件・テスト計画・開発ロードマップの確定とユーザー承認取得。
- **成果物**: `docs/v2/00-overview.md`〜`19-open-questions.md`、Phase 0 担当分離一次証跡、Draft PR。
- **依存関係**: なし。
- **担当 / 使用モデル**: Lead / Architect / Criteria / Auditor（`gemini-4-neon-xhigh`）、Challenger（`gemini-4-hydrogen-xhigh`）、Verifier / Tests（`gemini-4-hydrogen-high`）。Developer 実装なし。
- **対象ブランチ**: `feature/v2-design` → `develop/v2`（Draft PR）。
- **受入条件**: 設計書 20 本完備、必須図表・14 項目比較・サンプル完備、Challenger P0/P1 解消、Auditor 監査 PASS、製品コード無変更、`main` 不変。
- **テスト方法**: 機械的ファイル・リンクチェック、Verifier 実ファイル照合、Challenger 敵対的レビュー、Auditor 独立監査。
- **完了条件**: Draft PR 作成・20 項目最終報告完了およびユーザーによる設計承認・Open Questions 確定。

### Phase 1: `agy` 実行基盤とモデルルーティング
- **目的**: Phase 0 で未確認として切り出した技術項目（`--settings` による `edit_file`/`run_command` 遮断耐性、スキル読込優先順位等）を実測確定し、Python 3.10.12 標準ライブラリ基盤、`config.py`、`agy_runner.py`、`model_router.py`（Quota 監視・モデル二重検証）を実装する。
- **成果物**: `src/poteto_v2/{config,platform_ops,agy_runner,model_router}.py`（`platform_ops.py` は POSIX ロック・FS種別検知・最小プロセス回収の初期版）、`config/default_config.json`、`tests/harness/mock_agy.py`、単体・モック結合・最小実測テスト、Phase 1 実測追記レポート。
- **依存関係**: Phase 0 設計承認。
- **担当 / 使用モデル**: Lead, Architect（実測反映時）, Criteria, Tests, Developer, Challenger, Verifier（標準構成）。
- **対象ブランチ**: `feature/v2-model-routing` → `develop/v2`。
- **受入条件**: AC-13, AC-14, AC-15, AC-30, AC-31（事前 Quota 検査）。空/未知モデル即拒否、`init.model`＋`transcript.jsonl` 3 者照合一致、非 `--mode plan`＋`--disable-slash-commands` 警告 0 件。
- **テスト方法**: 修正前 Red 確認＋TC-27〜32, TC-57, TC-58, TC-65（モック＋軽量実 `agy` スモーク、Carbon 非使用）。
- **完了条件**: Verifier 独立実測 PASS（0 件/不正 skip 0）、ハッシュ一致、P0/P1=0。

### Phase 2: 担当定義とコンテキスト分離
- **目的**: 全 9 担当のプロンプトテンプレート・出力 JSON スキーマ、ホワイトリスト入力隔離（`context_builder.py`）、役割別 `--settings` 権限生成・越境/symlink 検査（`permissions.py`）を実装する。
- **成果物**: `src/poteto_v2/{context_builder,permissions}.py`、`src/poteto_v2/roles/*`、隔離・権限テスト一式。
- **依存関係**: Phase 1 完了。
- **担当 / 使用モデル**: Lead, Criteria, Tests, Developer, Challenger, Verifier（標準構成）。
- **対象ブランチ**: `feature/v2-agents` → `develop/v2`。
- **受入条件**: AC-03（実行時拒否）, AC-06（Tests 書込拒否）, AC-11（独立起動）, AC-12（Criteria 設計案遮断）, AC-32（越境・symlink・秘密マスク）。
- **テスト方法**: 修正前 Red 確認＋TC-05, TC-11, TC-22, TC-25, TC-26, TC-61〜63（カナリア文字列漏洩 0 件テスト含む）。
- **完了条件**: 全 9 担当隔離・権限テスト Verifier PASS、ハッシュ一致、P0/P1=0。

### Phase 3: ワークフロー管理と状態保存
- **目的**: `~/.poteto/runs/<run_id>/` ストレージ、SQLite WAL＋不変トリガ（`db.py`）、ハッシュチェーン付き `audit.ndjson`（`audit_log.py`）、14 工程 FSM・5 実行モードルーター・中断/再開（`fsm.py`, `cli.py`）を実装する。
- **成果物**: `src/poteto_v2/{db,audit_log,fsm,cli}.py`、FSM/DB/再開/プロパティテスト一式。
- **依存関係**: Phase 1, Phase 2 完了。
- **担当 / 使用モデル**: Lead, Architect, Criteria, Tests, Developer, Challenger, Verifier（標準構成）。
- **対象ブランチ**: `feature/v2-orchestrator` → `develop/v2`。
- **受入条件**: AC-16, AC-24, AC-31（中断・再開）。工程スキップ拒否、`PAUSED_QUOTA` 保全と改変検知時再開拒否、DrvFS/9P 自動フォールバック。
- **テスト方法**: 修正前 Red 確認＋TC-33, TC-34, TC-46, TC-47, TC-59, TC-60＋状態遷移プロパティテスト（500 サンプル）。
- **完了条件**: 全 5 モード遷移・中断再開テスト Verifier PASS、ハッシュ一致、P0/P1=0。

### Phase 4: テスト管理と品質判定
- **目的**: 10 種成果物管理、Dual SHA-256 5 時点自動照合・正式変更 8 項目（`integrity.py`）、テストランナーアダプタ・JUnit XML/構造化解析・skip/0 件/Red 検証（`test_runner.py`）、重大度 P0〜P4・深度 L1〜L4・原因別差し戻し 2 回上限・`CompletionGuard`（`quality_gates.py`）を実装する。
- **成果物**: `src/poteto_v2/{integrity,test_runner,quality_gates}.py`、改ざん・skip・PBT テスト一式。
- **依存関係**: Phase 3 完了。
- **担当 / 使用モデル**: Lead, Criteria, Tests, Developer, Challenger, Verifier（標準構成）。
- **対象ブランチ**: `feature/v2-verification` → `develop/v2`。
- **受入条件**: AC-01〜09, AC-17〜20, AC-29。5 時点照合・自動更新禁止・8 項目正式変更・改行診断・0 件/無断 skip 即 FAIL・L4 上限・原因別 2 回上限。
- **テスト方法**: 修正前 Red 確認＋TC-01〜04, TC-06〜10, TC-12〜19, TC-35〜40, TC-56＋ハッシュ台帳・差し戻し上限 PBT。
- **完了条件**: 課題 1・2・4・6・7・8・17 全回帰テスト Verifier PASS、P0/P1=0。

### Phase 5: 反証、監査、Carbon の条件付き利用
- **目的**: `Challenger` 4 分類＋`Verifier` 動的再現連携（`VERIFY_HYPOTHESIS`）、`Auditor` 独立監査エンジン＆`audit` モード、および Carbon（Deep Reviewer）厳格ゲート（9 条件・6 項目・32KB・原則 1 回・回答検証義務・暗黙代替禁止）を完成させる。
- **成果物**: `src/poteto_v2/auditor.py`、`Challenger` 連携、Carbon ゲート完全実装、違反注入監査テスト・Carbon PBT。
- **依存関係**: Phase 4 完了。
- **担当 / 使用モデル**: Lead, Criteria, Tests, Developer, Challenger, Verifier, Auditor（標準構成）。
- **対象ブランチ**: `feature/v2-verification` → `develop/v2`。
- **受入条件**: AC-10, AC-11（代作・自己評価検出）, AC-21〜23, AC-25（`audit`）。全 9 観点違反バンドル 100% FAIL 検出、Carbon ゲート 512 通り PBT PASS。
- **テスト方法**: 修正前 Red 確認＋TC-20, TC-21, TC-23, TC-24, TC-41〜45, TC-48＋Carbon ゲート PBT（実 Carbon 非消費）。
- **完了条件**: 全敵対的監査・Carbon ゲートテスト Verifier PASS、独立 Auditor 監査 PASS、P0/P1=0。

### Phase 6: 異常終了とリソース管理
- **目的**: 3 区分タイムアウト監視、POSIX `start_new_session`＋`os.killpg` 完全プロセスツリー回収（非 POSIX 環境は v2.1+ 対象として `NotImplementedError` 抽象化）、`direct_serial` 書込前軽量スナップショット＆異常時ロールバック、2 階層排他ロック、異常終了証拠凍結、安全削除＋孤立一時領域 GC（`platform_ops.py`, `cleanup.py`）を仕上げる。
- **成果物**: `src/poteto_v2/{platform_ops,cleanup}.py` 強化、Tier 4 プロセス回収・同時実行ストレステスト一式。
- **依存関係**: Phase 3, Phase 4 完了。
- **担当 / 使用モデル**: Lead, Criteria, Tests, Developer, Challenger, Verifier（標準構成）。
- **対象ブランチ**: `feature/v2-orchestrator` → `develop/v2`。
- **受入条件**: AC-26, AC-27, AC-28。連続実行一時残存 0、3 区分タイムアウト・`SIGTERM` 後子孫残存 0、100 回同時書込衝突で誤通過 0。
- **テスト方法**: 修正前 Red 確認＋TC-50〜55（実 OS 孫プロセス生成・`ps` 走査・高頻度ロック競合ストレス）。
- **完了条件**: 課題 9・10・15・18 全回帰テスト Verifier PASS、P0/P1=0。

### Phase 7: インストーラーと移行
- **目的**: PEP 668 非抵触の原子的インストーラ `install_poteto_v2.py`（導入・`--check`・`--upgrade`・`--uninstall`・`--migrate-v1`）、`doctor` 診断（`doctor.py`）、`/poteto-mode-v2` スキル定義、およびユーザー向けドキュメントを実装する。
- **成果物**: `install_poteto_v2.py`、`pyproject.toml`、`skills/poteto-mode-v2/SKILL.md`、`skills/poteto-mode-v2/references/modes.md`、`src/poteto_v2/doctor.py`、利用・移行ガイド。
- **依存関係**: Phase 5, Phase 6 完了。
- **担当 / 使用モデル**: Lead, Criteria, Tests, Developer, Challenger, Verifier, Auditor（標準構成）。
- **対象ブランチ**: `feature/v2-installer` → `develop/v2`。
- **受入条件**: AC-25（`doctor`）, AC-32（v1 完全非破壊・symlink 拒否）。隔離環境で導入→確認→アップグレード→アンインストール完走、既存 v1 衝突時非破壊停止。
- **テスト方法**: 修正前 Red 確認＋TC-49, TC-61, TC-62, TC-64（模擬 v1 スキル保護・ハッシュ不変検証）。
- **完了条件**: インストーラ・`doctor` テスト Verifier PASS、既存 `/mnt/c/docker/work/.agents/skills/poteto-mode` 無傷確認、P0/P1=0。

### Phase 8: 統合テストと実環境検証
- **目的**: 検証用ミニリポジトリに対し実 `agy` CLI で全 5 モード（`doctor` → `quick` → `standard` → `strict` → `audit`）の E2E ドッグフーディングを実施し、v1 既知課題 19 件すべての実測解消を最終実証する。
- **成果物**: 実 `agy` E2E 証跡一式、v1 課題 19 件解消検証マトリクス、タイムアウト実測校正レポート、v2.0.0 リリース判定書。
- **依存関係**: Phase 7 完了。
- **担当 / 使用モデル**: Lead, Challenger（最終破壊試験）, Verifier（実 E2E 実測）, Auditor（最終独立監査）, Developer（発見欠陥修正時のみ）。
- **対象ブランチ**: `feature/v2-integration` → `develop/v2`（ユーザー最終承認後のみリリース判断）。
- **受入条件**: AC-01〜AC-32 全項目および INV-01〜INV-10 全項目が実環境 E2E＋回帰スイートで PASS、一時残存 0・孤児 0・v1 無傷・全担当 `transcript.jsonl` モデル完全一致。
- **テスト方法**: TC-65〜TC-68 を含む全 Tier 1〜5 実行および独立 Auditor による一次証跡監査。
- **完了条件**: 独立 Auditor 最終判定 `PASS`、P0=0、P1=0、P2 残存リスク明示合意、ユーザー承認。

---

## 3. MVP（最小限の実用版）と将来的拡張機能の区分

| 領域 | MVP（v2.0.0 必須：Phase 1〜8 の核） | 将来的拡張機能（v2.1+） |
| :--- | :--- | :--- |
| **対象 OS** | Windows 11 + WSL2 Ubuntu（Linux） | Windows ネイティブ（PowerShell＋Job Object 実機最適化）、macOS フル検証 |
| **エージェント実行・隔離** | 独立ヘッドレス `agy` 起動、9 担当分離、`Architect` ∥ `Criteria` 読取並列、`--settings` 権限強制、モデル二重検証 | 複数独立実装タスクの高度な並列 worktree 自動統合 |
| **工程・品質・監査** | 14 工程 FSM、5 モード、Dual SHA-256 5 時点照合、正式変更 8 項目、P0〜P4・L1〜L4・原因別 2 回上限、独立 Auditor、Carbon 厳格ゲート | 複数 run 横断の監査統計・コンプライアンスダッシュボード |
| **テストランナー連携** | Python `unittest` / `pytest`（JUnit XML）構造化アダプタ＋汎用契約 | JS（Vitest/Jest）・Go（`go test -json`）・Rust（`cargo test`）専用パーサ標準同梱、自動ミューテーションテスト |
| **モデル・タイムアウト最適化** | JSON 中央設定による手動差し替え、3 区分タイムアウト、Quota 安全中断/再開 | 実測履歴に基づくモデル別タイムアウト自動校正・ベンチマーク比較 CLI |
| **配布・UI** | 標準ライブラリ原子的インストーラ、`--upgrade`/`--uninstall`/`doctor`、`/poteto-mode-v2` スキル | 対話的 TUI/Web 承認コンソール、CI/CD（GitHub Actions）監査プラグイン |
