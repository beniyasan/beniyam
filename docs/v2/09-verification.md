# 09. 評価基準固定・ハッシュ検証・テスト実行連携

本章は Poteto Mode v2 の最重要目的である「開発途中の評価基準変更の防止」を実現する 10 種管理成果物、ファイル単位 Dual SHA-256 5 時点照合、正式変更 8 項目プロトコル、および構造化テストランナー連携仕様を定義する。

---

## 1. 管理対象となる 10 種成果物とベースライン固定対象

| # | 成果物種別（`artifact_type`） | 生成担当 | 実装前固定対象 | 格納場所 |
| :---: | :--- | :--- | :---: | :--- |
| 1 | 原要求（`RAW_REQUIREMENT`） | ユーザー / Python | **必須** | `runs/<id>/artifacts/00_raw_requirement/` |
| 2 | 確定要求仕様（`CONFIRMED_SPEC`） | Lead | **必須** | `runs/<id>/artifacts/01_lead_spec/` |
| 3 | 設計書（`DESIGN_DOC`） | Architect | **必須** | `runs/<id>/artifacts/03_architect_design/` |
| 4 | 受入条件（`ACCEPTANCE_CRITERIA`） | Criteria | **必須** | `runs/<id>/artifacts/05_criteria/` |
| 5 | テスト計画（`TEST_PLAN`） | Tests | **必須** | `runs/<id>/artifacts/06_test_plan/` |
| 6 | 正式なテストコード（`OFFICIAL_TEST_CODE`） | Tests | **必須** | プロジェクト指定テストパス（＋不変控え） |
| 7 | テストデータ（`TEST_DATA`） | Tests | **必須** | プロジェクト指定テストデータパス（＋不変控え） |
| 補助 | テスト収集設定（`TEST_COLLECTION_CONFIG`：`conftest.py`, `pytest.ini`, `pyproject.toml` 等） | プロジェクト / Tests | **必須** | プロジェクト設定パス（`PRE_IMPL_LOCK` で併せて保護） |
| 8 | テスト実行結果（`TEST_RESULT`） | Python / Verifier | 実行時記録 | `runs/<id>/artifacts/09_verifier_results/` |
| 9 | 反証結果（`CHALLENGE_RESULT`） | Challenger | 実行時記録 | `runs/<id>/artifacts/10_challenger_findings/` |
| 10 | 監査結果（`AUDIT_RESULT`） | Auditor | 監査時記録 | `runs/<id>/artifacts/13_auditor_report/` |

---

## 2. ファイル単位 Dual SHA-256 と 5 時点自動照合

### 2.1 Dual SHA-256 計算規則（課題 17 対策）
- **合否判定の正規値（`raw_sha256`）**: すべての管理対象ファイルをバイナリ読込（64KB チャンク）し、**生バイト列の SHA-256** を計算する。1 バイトの差（LF↔CRLF、BOM、末尾改行含む）もすべて不一致として検出する。
- **診断補助値（`normalized_lf_sha256`）**: NUL バイトを含まず UTF-8 として復号可能なテキストファイルについてのみ、`\r\n` および `\r` を `\n` に変換した補助 SHA-256 を併記する。
- **判定分類**:
  - `raw_sha256` 一致 → **`MATCH`**（合格）
  - `raw_sha256` 不一致かつ `normalized_lf_sha256` 一致 → **`LINE_ENDING_DRIFT`**（**不合格**。改行コードのみ変化した旨を診断出力するが、自動許容・自動更新は絶対に行わない）
  - `raw_sha256`・`normalized_lf_sha256` ともに不一致 → **`CONTENT_TAMPERED`**（**不合格**。内容改ざんとして即停止）
  - ファイル消失・読取不能 → **`MISSING` / `UNREADABLE`**（**不合格**）

### 2.2 排他ロック・静止点・TOCTOU 対策（課題 18 対策）
- 照合関数 `verify_checkpoint()` は必ず ① ワークスペース排他ロック保持、② アクティブ子プロセス数 `== 0`（静止点）のアサート、③ 各ファイル読込前後の `os.lstat()`（`st_size`, `st_mtime_ns`, `st_ino`）一致確認とシンボリックリンク拒否（`S_ISLNK` なら即拒否）を実行する。読込中にファイルが変化した場合は競合検知として即エラー停止する。

### 2.3 必須 5 時点（6 チェックポイント）照合タイミング（課題 4 対策）

差し戻し前後（`PRE_REWORK` / `POST_REWORK`）を 1 フェーズ（2 チェックポイント）として管理し、クリーン経路（差し戻しなし）でも必ず照合点 4（`POST_FINAL_VERIFY`）を通過させる。

| 時点 | チェックポイント名 | タイミング | 不一致時の機械的動作 |
| :---: | :--- | :--- | :--- |
| **1** | `PRE_IMPL_LOCK` | 実装前確定（工程7完了・工程8開始前） | ベースライン台帳へ登録（ロック確定） |
| **2** | `POST_IMPL` | **実装直後**（工程8 Developer 終了直後・工程9前） | 即時 `HALTED_INTEGRITY`（Exit `10`）、証拠凍結・ロールバック、**自動基準更新禁止** |
| **3** | `PRE_REWORK` / `POST_REWORK` | 差し戻し前後（工程11修正依頼前および修正提出直後） | 即時 `HALTED_INTEGRITY`（Exit `10`）、証拠凍結・ロールバック、**自動基準更新禁止** |
| **4** | `POST_FINAL_VERIFY` | **最終検証後**（工程9 または 工程12 Verifier 完了直後、クリーン経路でも必須） | 即時 `HALTED_INTEGRITY`（Exit `10`）、証拠凍結、**自動基準更新禁止** |
| **5** | `FINAL_AUDIT` | 最終監査時（工程13 Auditor 監査時） | `AUDIT_FAILED` / `HALTED_INTEGRITY`（Exit `10`/`13`） |

---

## 3. 評価基準の正式変更（Baseline Amendment）プロトコル

仕様不備やテストコード自体の明白なバグにより確定済み基準を変更せざるを得ない場合、**不一致検出直後の自動更新を絶対禁止**とし、専用コマンド `poteto-v2 change-request` 経由でのみ以下 **必須 8 項目** の全記録を要求する。

| # | 必須項目 | カラム名 | バリデーション規則 |
| :---: | :--- | :--- | :--- |
| 1 | 変更理由 | `reason` | 非空文字列（推測ではなく再現根拠・原要求参照必須） |
| 2 | 変更担当 | `changer_role` | `Criteria` または `Tests` または `Human`（**`Developer` 単独変更は禁止**） |
| 3 | 変更内容 | `change_summary` | 非空文字列（差分要約） |
| 4 | 既存条件の緩和の有無 | `relaxes_criteria` | `0`（厳格化・等価修正）または `1`（緩和）を明示必須 |
| 5 | 承認者 | `approver` | **`BASELINE_LOCK` 後の評価基準ファイル（`ACCEPTANCE_CRITERIA`/`OFFICIAL_TEST_CODE`/`TEST_DATA`/`TEST_COLLECTION_CONFIG`）改訂は `relaxes_criteria` の申告値にかかわらず `human:<user>` 承認を必須化（`CHL-05` 対策：自己申告バイパス防止）** |
| 6 | 変更前後のハッシュ | `old_artifact_id` / `new_artifact_id`, `before_raw_sha256` / `after_raw_sha256` | 64 桁 SHA-256 ペア。旧版 `artifacts` 行は不変保持し `superseded_by_change` で新版へ連結する |
| 7 | 影響範囲 | `impact_scope` | 影響を受ける AC-ID / 設計章 / モジュール一覧 |
| 8 | 再実行対象 | `rerun_targets_json` | 再実行必須の工程・テスト ID 一覧（空配列禁止。`test_runs.change_id` および `executed_test_ids_json` で完了を機械突合） |

**既存条件緩和の機械判定類型（1つ該当で人間承認必須）**: ① AC 削除・必須の任意化、② 異常系・境界値・不変条件・セキュリティ条件の削除/縮小、③ しきい値・許容誤差の緩和、④ 重大度引き下げ、⑤ 計画外 skip 容認・テスト除外・実装都合の期待値書換、⑥ 検証可能性を落とす曖昧化。

---

## 4. テストランナー連携アダプタ設計（課題 3・6・7 対策）

### 4.1 隔離実行・構造化解析・AST 検査と複合 AND 合否判定（`CHL-01`, `CHL-14` 対策）
Python の `test_runner.py` は未検証の製品コードが `state.db`・`audit.ndjson`・JUnit XML を改ざんするリスクを防ぐため、テストサブプロセスを **隔離環境**（`POTETO_HOME` 除去・最小環境変数・ネットワーク遮断可能な Linux 名前空間または専用読取環境・テスト専用の隔離一時出力ディレクトリ／パイプ経由でのレポート回収）で起動し、JUnit XML（標準ライブラリ `xml.etree.ElementTree`）または `unittest` 構造化ラッパーにより以下すべてを抽出・記録する。さらに Python テストに対して標準ライブラリ `ast` による簡易静的検査（アサーション不在関数・先頭早期 `return` 偽テストの機械検出）を `quick` を含む全モードで実行する。

$$\text{PASS} \iff (\text{exit\_code} == 0) \land (\text{collected} > 0) \land (\text{executed} == \text{collected}) \land (\text{failed} == 0) \land (\text{errors} == 0) \land (\text{unauthorized\_skipped} == 0) \land (\text{missing\_test\_ids} == \emptyset) \land (\text{ast\_sanity\_passed} == \text{true}) \land (\text{dynamic\_execution} == \text{true}) \land (\text{pre\_fix\_red\_verified})$$

### 4.2 正当 skip と不正 skip の境界
- **正当 skip**: 実装前確定済みのテスト計画（`authorized_skipped_ids`）に OS 固有等のスキップ条件が事前明記・承認され、実行結果に理由が記録され、代替検証または制限事項が最終報告へ記載され、必須 AC カバレッジを欠落させない場合のみ許容。
- **不正 skip**: 上記以外の `skipped` / `xfail` / 条件分岐早期リターン（AST 検査および L2 反証対象）は 1 件でもあれば即 `FAIL_UNAPPROVED_SKIP` / `FAIL_AST_EMPTY_TEST`（終了コード `12`）。

### 4.3 修正前 Red → 修正後 Green 確認（新規機能デッドロック回避：`CHL-07` 対策）
- **既存不具合修正・既存モジュール変更**: 実装・修正前に正式テストを実行し、意図した理由でアサーション失敗（`phase = "pre_fix_red"`, `failed_count > 0`）することを記録する。実装前から Green となる偽テストは `Tests` へ差し戻す。
- **新規機能・新規モジュール追加（グリーンフィールド）**: 製品モジュール未実装のため収集段階で失敗する場合にデッドロックしないよう、以下のいずれかを正当な `pre_fix_red` として受理する：
  1. `interfaces.json` で確定した対象公開シンボルに対する `ImportError` / `ModuleNotFoundError` / `AttributeError` による `error_count > 0`（ただしテストコード自体の `SyntaxError` 等は即拒否）。
  2. 実装前に `interfaces.json` から最小限の `NotImplementedError` スタブを配置して `collected > 0` かつ `failed_count > 0` を観測する方式。
- **挙動不変リファクタリング**: 「既存回帰 Green 維持＋新規/強化検証または変異検知」の代替基準をテスト計画へ事前登録した場合に限り例外許容する。
- **静的解析単独禁止**: リンタ・型検査等の静的解析のみで `dynamic_execution == false` のままテスト合格とすることは機械的に禁止する。
