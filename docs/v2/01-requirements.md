# 01. 要求仕様（機能要件・非機能要件・v1課題対応）

本章は Poteto Mode v2 の原要求を機能要件（FR）、非機能要件（NFR）、防止すべき不正評価パターン、および v1 から引き継ぐ 19 件の既知課題として体系化する。各要件の観測可能な受入条件は [15-acceptance-criteria.md](./15-acceptance-criteria.md) を参照する。

---

## 1. 機能要件（Functional Requirements）

| 要件 ID | カテゴリ | 要件概要 | 詳細仕様参照先 |
| :--- | :--- | :--- | :--- |
| **FR-01** | 自律14工程 | ユーザーの1回の自然言語指示から、1.要求分析〜14.最終報告までの工程を状態機械により自律実行する。 | [05-workflow.md](./05-workflow.md) |
| **FR-02** | 9担当体制と独立起動 | `Lead`, `Architect`, `Criteria`, `Tests`, `Developer`, `Challenger`, `Verifier`, `Auditor`（標準最大8担当）および例外専門担当 `Deep Reviewer` を独立セッションとして起動する。 | [03-agent-roles.md](./03-agent-roles.md) |
| **FR-03** | モデル管理と実使用検証 | Gemini 4 Neon / Hydrogen / Carbon の3系列を単一設定ファイルで管理し、空/未知モデルの暗黙フォールバックを禁止し、要求値と独立証跡上の実使用モデル・Effort を照合する。 | [04-model-routing.md](./04-model-routing.md) |
| **FR-04** | Carbon 起動制限ゲート | Carbon（Deep Reviewer）を通常フローから除外し、9条件該当・事前整理6項目・最小コンテキスト・同一問題原則1回上限・回答の独立検証義務を機械強制する。 | [04-model-routing.md](./04-model-routing.md) |
| **FR-05** | 評価基準の事前固定と5時点照合 | 10種管理成果物を管理し、実装前に受入条件・テスト計画・正式テスト・テストデータのファイル単位 SHA-256 を確定、5時点（確定時・実装直後・差し戻し前後・最終検証後・最終監査時）で自動照合する。不一致時の自動基準更新を禁止する。 | [09-verification.md](./09-verification.md) |
| **FR-06** | 正式変更記録プロトコル | 評価基準の変更が必要な場合、必須8項目（変更理由・変更担当・変更内容・既存条件緩和有無・承認者・変更前後ハッシュ・影響範囲・再実行対象）を記録し、既存条件緩和には人間承認と影響範囲再実行を必須化する。 | [09-verification.md](./09-verification.md) |
| **FR-07** | 構造化テスト検証 | 終了コードのみに依存せず、収集件数・実行件数・成功/失敗/エラー件数・無断 skip・欠落・修正前 Red 確認・実利用経路実行を機械検証する。 | [09-verification.md](./09-verification.md) |
| **FR-08** | 敵対的反証と4分類 | `Challenger` が仕様・設計・製品コード・テストコードを反証し、すべての指摘を `仮説` / `再現済み` / `未再現` / `仕様範囲外` に分類する。 | [03-agent-roles.md](./03-agent-roles.md) |
| **FR-09** | 重大度・深度・差し戻し上限 | 重大度 `P0`〜`P4`（P0/P1 未解決完了禁止、重大度引き下げ禁止、P2 条件付き完了）、検証深度 `L1`〜`L4`（標準 L1+L2、L4 上限）、原因ID別の差し戻し上限（原則2回）を機械管理する。 | [10-quality-gates.md](./10-quality-gates.md) |
| **FR-10** | 独立監査 | `Auditor` が起動履歴・実使用モデル・テスト確定時点・5時点ハッシュ・差し戻し履歴・重大度妥当性・未解決事項・Lead 逸脱・完了判定妥当性を独立監査する。 | [03-agent-roles.md](./03-agent-roles.md), [10-quality-gates.md](./10-quality-gates.md) |
| **FR-11** | 5実行モード | `/poteto-mode quick | standard | strict | audit | doctor`（共存既定 `/poteto-mode-v2`）を提供し、モードごとの担当・工程・終了条件・共通終了コード契約を定義する。 | [05-workflow.md](./05-workflow.md) |
| **FR-12** | Quota 監視と中断・再開 | `agy usage --json` による残量監視を行い、上限到達時は証拠保全して安全中断し、再開時に中断時点ハッシュと現行ファイルの整合性を再検証する。 | [04-model-routing.md](./04-model-routing.md), [08-state-management.md](./08-state-management.md) |
| **FR-13** | リソース管理と証拠保全 | 実行単位専用一時領域、3区分タイムアウト、子孫プロセス完全回収、同時実行排他ロック、正常終了時の安全削除と孤立 GC、異常終了時の証拠保全を行う。 | [11-error-handling.md](./11-error-handling.md), [12-resource-management.md](./12-resource-management.md) |
| **FR-14** | 非破壊インストール・移行 | 原子的配置・上書き拒否・symlink 拒否・`--check`・`--upgrade`・`--uninstall`・`--doctor` を提供し、既存 v1 環境を完全に保護する。 | [13-installer.md](./13-installer.md) |

---

## 2. 非機能要件（Non-Functional Requirements）

| 要件 ID | カテゴリ | 要件内容 |
| :--- | :--- | :--- |
| **NFR-01** | AI 基盤統一 | Antigravity CLI（`agy`）の既存ログイン認証・契約範囲のみを利用する。Cursor、Claude Code、Codex CLI、OpenAI API、Anthropic API、Google 従量課金 API キー、外部マルチエージェントサービスに一切依存しない。 |
| **NFR-02** | 実行環境・依存制約 | 主利用環境である Windows 11 + WSL2 Ubuntu + Python `3.10.12` 以上 + Git + GitHub 上で、**Python 標準ライブラリのみ**（外部 pip 依存ゼロ、`tomllib` 等 Python 3.11+ 専用モジュール不使用）で完全動作する。将来対応（macOS / Linux / Windows ネイティブ）に向け OS 依存操作を `platform_ops` 層へ分離する。 |
| **NFR-03** | 機械的改ざん耐性 | 評価基準保護・工程順序・重大度維持・モデル一致確認をプロンプトの努力目標ではなく、CLI 権限拒否（`--settings`）・SQLite 不変トリガ・ハッシュチェーン付き監査ログ・Python 遷移ガードで多層強制する。 |
| **NFR-04** | セキュリティと認証情報保護 | `~/.gemini/antigravity-cli/` 認証情報、`~/.git-credentials`、`.env` 等をログ・成果物・プロンプトへ平文出力しない（`[REDACTED]` マスク）。実行状態ディレクトリは権限 `0700`、重要ファイルは `0600` とし、シンボリックリンク経由の越境アクセスを拒否する。 |
| **NFR-05** | 対象リポジトリ非汚染性 | 実行状態 DB・一時領域・監査ログ・中間成果物は既定で対象リポジトリ外のネイティブ FS（`~/.poteto/runs/<run_id>/`）に配置し、対象プロジェクトの `git status` や製品テストを汚染しない。 |
| **NFR-06** | 保守性・拡張性 | モデル ID・タイムアウト値・Quota しきい値・テストアダプタを外部設定ファイルおよびプラガブル設計に分離し、実測データに基づく将来モデル入れ替えをコード変更なしで行えるようにする。 |
| **NFR-07** | 決定論的テスト容易性 | 製品コードの `agy` 呼出をアダプタ境界に隔離し、モック `agy` ハーネスを用いてオフライン・ゼロ Quota で全状態遷移・障害・改ざん・プロセス回収テストを決定論的に再現可能とする。 |

---

## 3. 防止すべき8つの不正評価パターンと機械的対策

| # | 防止すべき問題 | v2 での機械的防止策 | 対応 AC |
| :---: | :--- | :--- | :--- |
| 1 | 実装担当が自身の実装に都合のよいテストを作成する | `Tests` と `Developer` の独立起動・権限分離（`Developer` はテスト領域書込 `deny`）、実装前テスト確定と修正前 Red 確認強制。 | AC-03, AC-09, AC-11 |
| 2 | テストが失敗した際に期待値を変更する | 実装前基準ロック＋5時点生バイト SHA-256 照合＋不一致時即時停止（自動更新禁止）＋正式変更8項目・緩和時人間承認必須。 | AC-02, AC-03, AC-04, AC-05 |
| 3 | 実装済みコードから仕様を逆算する | `Architect` と `Criteria` の読取専用並列起動および `Criteria` 入力からの設計案・実装コードのホワイトリスト遮断＋`read_file` 拒否。 | AC-12 |
| 4 | テストを実行せずに成功と報告する | Python テストランナーアダプタの直接実行＋構造化結果（`collected > 0`, `executed == collected`, `unauthorized_skipped == 0`, `pre_fix_red`）必須化。 | AC-07, AC-08, AC-09, AC-10 |
| 5 | 担当を起動せずに回答を代作する | Python オーケストレータが全担当を独立プロセスで直接起動し、一意の `conversation_id` と `transcript.jsonl` 一次証跡が紐付かない成果物を無効化。 | AC-11 |
| 6 | 未解決の問題を隠して完了扱いにする | 指摘の SQLite 永続管理、P0/P1 未解決時の `CompletionGuard` 遮断、DB トリガによる P0/P1→P2 以下への重大度引き下げ禁止、独立 `Auditor` 監査。 | AC-17, AC-18 |
| 7 | 検証対象を際限なく増やす | 検証深度 `L1`〜`L4` のハードキャップ（既定 L1+L2、L5 全面禁止）および原因ID別差し戻し回数上限（最大2回）による機械的停止。 | AC-19, AC-20 |
| 8 | 同じ担当が自身の成果物を最終評価する | 作成担当と検証/監査担当のロール・セッションID分離（`creator_invocation_id != verifier/auditor_invocation_id`）と Neon/Hydrogen 系列分離。 | AC-11, AC-16, AC-24, AC-25 |

---

## 4. v1 および Codex+agy 版から引き継ぐ既知課題（19件）対応表

### 4.1 Claude Code 単独版（4サイクル検証）の課題 1〜12

| 課題# | 既知課題 | v2 での具体的対策 | 主担当文書 | 対応 AC |
| :---: | :--- | :--- | :--- | :--- |
| 1 | 受入条件を実装担当が変更するリスク | `Developer` 起動時 `--settings` の `permissions.deny` で評価基準・テスト領域書込を機械拒否＋実装直後 SHA-256 照合。 | [07-permissions.md](./07-permissions.md), [09-verification.md](./09-verification.md) | AC-03, AC-04 |
| 2 | テスト担当による受入条件の解釈変更 | 実装前確定ゲートにて `Criteria` による AC↔テスト適合レビューと構造化 AC-Test カバレッジ機械検証を必須化。 | [06-context-isolation.md](./06-context-isolation.md), [09-verification.md](./09-verification.md) | AC-06 |
| 3 | 静的解析による誤検出と見逃し | 静的解析単独完了を禁止し、`Verifier` の動的実利用経路実行と `Challenger` の 4 分類（`仮説`/`再現済み`/`未再現`/`仕様範囲外`）で切り分け。 | [03-agent-roles.md](./03-agent-roles.md), [09-verification.md](./09-verification.md) | AC-10 |
| 4 | 実装直後のハッシュ照合漏れ | FSM 状態遷移に `POST_IMPL_HASH_CHECK` を必須状態として組み込み、通過記録なしでは `VERIFY_TEST` へ遷移不可とする。 | [05-workflow.md](./05-workflow.md), [09-verification.md](./09-verification.md) | AC-02 |
| 5 | Lead による差し戻しの省略 | テスト失敗または再現済み P0/P1 が存在する状態で完了方向への FSM 遷移を Python ガードが機械拒否し、`Auditor` が Lead 逸脱を監査。 | [05-workflow.md](./05-workflow.md), [10-quality-gates.md](./10-quality-gates.md) | AC-16 |
| 6 | skip されたテストを正常と誤認 | JUnit XML / 構造化出力から `skipped`/`xfail` を抽出し、実装前承認リストにない skip が 1 件でもあれば即 `FAIL`。 | [09-verification.md](./09-verification.md) | AC-08 |
| 7 | 終了コードだけによる誤判定 | `exit_code == 0` かつ `collected > 0` かつ `executed == collected` かつ `failed == 0` かつ `errors == 0` かつ `unauthorized_skipped == 0` かつ Red 確認済の複合 AND 条件を強制。 | [09-verification.md](./09-verification.md) | AC-07, AC-09 |
| 8 | テストのテストが無限に拡大 | 検証深度 `L1`〜`L4` の明示管理と `max_depth = 4` ハードキャップ（標準 L1+L2、L5 全面禁止・人間エスカレーション）。 | [10-quality-gates.md](./10-quality-gates.md) | AC-20 |
| 9 | 一時ディレクトリが 1,348 個残存 | `~/.poteto/runs/<run_id>/tmp/` に集約し正常終了時に検証付き安全削除、加えて `doctor` / `cleanup` で孤立一時領域 GC を実行。 | [12-resource-management.md](./12-resource-management.md) | AC-26 |
| 10 | 孤児プロセスの発生 | POSIX `start_new_session=True` + `os.killpg`、Windows Job Object（`KILL_ON_JOB_CLOSE`）により全子孫プロセスを確実に回収。 | [12-resource-management.md](./12-resource-management.md) | AC-27 |
| 11 | 利用上限による担当の途中終了 | `agy usage --json` による事前/工程間チェック、上限到達時の `PAUSED_QUOTA` 証拠保全中断、ハッシュ再照合付き `resume`。 | [04-model-routing.md](./04-model-routing.md), [08-state-management.md](./08-state-management.md) | AC-31 |
| 12 | 実使用モデルと Effort の確認不足 | 要求モデル（Effort 含む）と `stream-json` `init.model` および `transcript.jsonl` `model` の 3 者照合を必須化、欠損・不一致は即 `FAIL`。 | [04-model-routing.md](./04-model-routing.md) | AC-14 |

### 4.2 Codex＋agy 版の課題 13〜19

| 課題# | 既知課題 | v2 での具体的対策 | 主担当文書 | 対応 AC |
| :---: | :--- | :--- | :--- | :--- |
| 13 | サンドボックスによる TCP ソケット生成拒否 | 親オーケストレータをホスト側権限で実行し、各子 `agy` プロセス側で `--sandbox` と `--settings` を適用する二段構造を採用。親サンドボックス内実行時は事前検知して明示停止。 | [07-permissions.md](./07-permissions.md), [18-technical-investigation.md](./18-technical-investigation.md) | AC-30 |
| 14 | 読み取り専用ファイルシステムによる CLI 初期化失敗 | `~/.gemini/antigravity-cli/installation_id` 書込不可（RO FS）を `doctor` および起動前プリフライトで即時検知し、原因と対処手順を明示して非ゼロ終了。 | [07-permissions.md](./07-permissions.md), [11-error-handling.md](./11-error-handling.md) | AC-30 |
| 15 | タイムアウト後の子孫プロセス残存 | 3区分タイムアウト（起動待ち/応答待ち/総実行時間）超過時に `SIGTERM`（猶予5s）→`SIGKILL` をプロセスグループ全体へ送出し残存 0 を確認。 | [12-resource-management.md](./12-resource-management.md) | AC-27 |
| 16 | 空のモデル指定による意図しないフォールバック | 設定読込時および起動前バリデーションで `""` / 空白 / `null` / 未知モデル ID を即拒否（終了コード `2`）し、CLI を起動しない。 | [04-model-routing.md](./04-model-routing.md) | AC-15 |
| 17 | 標準入力とファイル入力の改行差異 | ハッシュ合否は常に生バイト `raw_sha256` で厳密判定しつつ、補助診断 `normalized_lf_sha256` で改行差異（`LINE_ENDING_DRIFT`）と内容改ざん（`CONTENT_TAMPERED`）を切り分け。入出力は明示 UTF-8/LF で統一。 | [09-verification.md](./09-verification.md) | AC-29 |
| 18 | ハッシュ照合中の同時書き込み | ワークスペース単位・ラン単位排他ロック（`flock`/`msvcrt`）＋アクティブ子プロセス数 0 の静止点アサート＋計算前後 `stat`（size/mtime_ns/ino）一致確認。 | [08-state-management.md](./08-state-management.md), [09-verification.md](./09-verification.md) | AC-28 |
| 19 | モデルの要求値と実使用値の区別不足 | DB および監査ログで `requested_model` と `stream_init_model` / `transcript_model` を完全別カラムとし、要求値のコピー穴埋めを禁止。 | [04-model-routing.md](./04-model-routing.md), [08-state-management.md](./08-state-management.md) | AC-14 |
