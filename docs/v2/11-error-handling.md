# 11. エラーハンドリングと異常終了時証拠保全

本章は Poteto Mode v2 で発生し得るすべての障害分類、フェイルクローズ原則に基づく処理方針、リトライ制限、および異常終了時の証拠保全仕様を定義する。

---

## 1. 障害分類とフェイルクローズ動作表

いかなる異常時においても、**「成功とみなして続行」「基準ハッシュの自動更新」「空/未知モデルや障害時の暗黙モデルフォールバック」** を一切禁止する。

| 障害カテゴリ | 代表的事象 | 検知手段 | 機械的動作 | リトライ可否 | 終了状態 / コード |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **事前設定・引数異常** | JSON 構文/スキーマ不正、空モデル `""`/`null`、未知モデル ID | `config.py` バリデータ、`agy models` 照合 | ワークスペース無変更で即停止 | 不可 | `FAILED` / `2` |
| **環境・サンドボックス異常** | 親サンドボックス RO FS（`installation_id` 書込不可）、TCP 拒否、未ログイン、ロック競合、v1 衝突 | `doctor` / プリフライト、`stderr` 検査 | 回避ハックせず原因と対処案内を出力し即停止 | 不可 | `FAILED` / `30` |
| **Quota 枯渇** | `agy usage --json` 停止しきい値未満、実行中の利用上限エラー | 事前/工程間チェック、`stream-json` error | プロセス回収、現在チェックポイントと基準ハッシュを保全し安全中断 | 不可（回復後 `resume`） | `PAUSED_QUOTA` / `20` |
| **タイムアウト** | `STARTUP` / `IDLE` / `TOTAL` のいずれか超過 | `AgyRunner` 3 区分単調クロック監視 | プロセスツリー完全回収、書込担当時は事前スナップショットから作業ツリー原状復帰、証拠凍結（Carbon は `ESCALATION_REQUIRED / 21`） | 原則不可（※起動一過性障害のみ最大 1 回、Carbon は 0 回固定） | `FAILED` / `1`（Carbon 時は `ESCALATION_REQUIRED` / `21`） |
| **出力・スキーマ不正** | `stream-json` に `result` 欠落、`status != "SUCCESS"`、0 ターン起動エラー、必須 JSON スキーマ違反 | `AgyRunner` 警告耐性パーサ・バリデータ | 非 JSON 警告行は退避記録。成果物不採用＋ロールバック、生ログ保全、設定上限（最大 1 回、Carbon 0 回）でクリーン再試行または停止 | 1 回のみ（Carbon 不可） | `FAILED` / `1`（Carbon 時は `ESCALATION_REQUIRED` / `21`） |
| **モデル検証不一致** | 1 ターン以上応答後に `requested_model` ≠ `init.model` または ≠ `transcript.jsonl` `model`、証跡欠損 | `agy_runner.py` モデル 3 者照合 | 当該成果物を全面破棄・作業ツリー原状復帰し即時停止（※0 ターン起動失敗は環境障害 `1`/`30` として分離） | 不可 | `HALTED_INTEGRITY` / `11` |
| **評価基準改ざん・越境書込** | 5 時点（6 チェックポイント）SHA-256 不一致、許可外ファイル変更、`audit.ndjson` 破損、symlink 検出 | `integrity.py`、`audit_log.py` | **即時停止・自動基準更新禁止**、インシデント証拠凍結＋書込ロールバック | 不可（人間確認または 8 項目変更のみ） | `HALTED_INTEGRITY` / `10` |
| **テスト・品質ゲート不合格** | テスト失敗、0 件実行、無断 skip、AST 空テスト、Red 未確認、P0/P1 未解決 | `test_runner.py`、`quality_gates.py` | 原因別差し戻し（上限 2 回・総上限 5 回）、上限超過でエスカレーション | 差し戻し上限内 | テスト/P0/P1 不合格 `12` / 上限・承認待ち `ESCALATION_REQUIRED` `21` |
| **ユーザー中断** | `SIGINT` (Ctrl+C) / `SIGTERM` | 親シグナルハンドラ | 全実行中子孫プロセス一括回収、`PAUSED_USER` 記録 | 後日 `resume` 可 | `PAUSED_USER` / `130` or `143` |

---

## 2. 異常終了時の証拠保全バンドル（`evidence/incidents/`）

`FAILED` / `HALTED_INTEGRITY` / `PAUSED_QUOTA` / `AUDIT_FAILED` / `ESCALATION_REQUIRED` のいずれかで停止した場合、オーケストレータは **`tmp/` を含め自動削除を抑止** し、`~/.poteto/runs/<run_id>/evidence/incidents/<timestamp_utc>_<reason>/` 配下に以下の証拠一式を凍結保存する。

1. **`incident_report.json`**: 異常種別、発生時刻、発生工程（`current_state`）、終了コード、影響担当 `invocation_id`、推奨復旧コマンド。
2. **`hash_diff.json`**（ハッシュ不一致時）: 対象ファイル別の `expected_raw_sha256`、`actual_raw_sha256`、`expected_lf_sha256`、`actual_lf_sha256`、判定分類（`LINE_ENDING_DRIFT` / `CONTENT_TAMPERED` / `MISSING`）。
3. **`workspace_diff.patch` および `git_status.txt`**: Git 管理下であれば作業ツリーの現在差分（秘密マスク適用）。
4. **`invocation_snapshot/`**: 失敗した担当起動の `settings.json`、`stream.ndjson`、`stderr.log`、`model_verify.json`。
5. **`process_reap.json` および `usage_snapshot.json`**: プロセス回収時のシグナル・残存確認結果および停止時点の `agy usage --json` スナップショット。

### 2.1 `direct_serial` 実行時の書込ロールバック手順（`CHL-10` 対策）
- ワークスペース書込担当（`Tests`, `Developer`）の起動直前に、対象許可領域のファイル一覧・SHA-256・事前バックアップ（`runs/<id>/tmp/ws_pre_<step>/`）を取得する（ユーザーの事前未コミット変更もそのまま保全する）。
- 当該担当が `TIMED_OUT`、`MISMATCH`（不正モデル実行）、`INTERRUPTED`、または `HALTED_INTEGRITY` で異常終了した場合、まず異常差分を `evidence/incidents/` へ凍結保存した上で、変更されたファイルを事前バックアップから原状復帰し、当該ステップで新規作成されたファイルのみを削除する。これにより未検証・別モデルの書きかけコード残留を防止する。

---

## 3. リトライの厳格制限

- **許可される自動リトライ**: CLI 起動直後（`STARTUP` 前）の一過性ネットワーク/プロセス起動失敗、または出力 JSON フォーマット崩れに対し、同一ステップ最大 1 回のみクリーン再起動（`attempt_no = 2`）を許容する。
- **絶対禁止されるリトライ**:
  - **Deep Reviewer（Carbon）の自動リトライ**（`auto_retry_count = 0` 固定、コスト・レイテンシ保護）。
  - **別モデルへのフォールバックリトライ**（Neon 失敗時に Hydrogen へ逃げる等）。
  - **ハッシュ不一致・権限拒否・モデル不一致・Quota 枯渇の自動リトライ**。
