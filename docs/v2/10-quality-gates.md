# 10. 品質ゲート（重大度・検証深度・差し戻し上限・完了判定）

本章は Poteto Mode v2 における重大度分類、検証深度（L1〜L4）の制限、原因別差し戻し回数上限、および Python の `CompletionGuard` による機械的完了判定ルールを定義する。

---

## 1. 重大度定義と完了可否ルール

| 重大度 | 名称 | 定義・具体例 | 完了可否ルール |
| :---: | :--- | :--- | :--- |
| **P0** | Critical | 重大なデータ破損、評価基準改ざん・ハッシュ不一致、代作・自己評価、実使用モデル不一致、認証情報漏洩、評価信頼性喪失 | **未解決で完了絶対禁止**（即時停止または必須修正） |
| **P1** | High | 原要求違反、主要機能の不具合、テスト失敗・0件実行・不正 skip、差し戻し省略、重大な設計矛盾 | **未解決で完了絶対禁止**（必須修正＋回帰テスト） |
| **P2** | Medium | 限定的な問題、境界条件や重要なテスト不足、局所的な非機能劣化 | **影響評価と残存リスクの明示**（`residual_risk_note` 必須）により **条件付き完了（`COMPLETED_WITH_RISK`）を許容**（`strict` 時は Auditor 確認＋**人間明示承認 `--approve-p2-risk` 必須**） |
| **P3** | Low | 軽微な問題、ドキュメント微修正、リファクタリング改善提案 | 最終報告へ記録して完了可能（未記録・隠蔽は不可） |
| **P4** | Info | 参考情報、将来バージョンでの検討事項、仕様範囲外メモ | 最終報告へ記録して完了可能 |

### 重大度引き下げ禁止の機械強制
- 未解決の `P0` または `P1` 指摘について、修正および回帰テスト（または独立検証による `NOT_REPRODUCED` / `OUT_OF_SCOPE` 確定）を経ずに `P2`〜`P4` へ引き下げて完了させる行為を厳禁とする。
- SQLite `findings` テーブルの `BEFORE DELETE` 禁止・`BEFORE UPDATE OF current_severity`（`trg_no_downgrade_p0_p1`）・`BEFORE UPDATE OF status`（`trg_require_evidence_close_p0_p1`：[08-state-management.md](./08-state-management.md)）の 3 トリガにより、P0/P1 の削除・P2 以下への引き下げ・独立検証証跡（`resolution_invocation_id`）なしのクローズを DB レベルでブロックし、状態変更履歴は不変テーブル `finding_events` へ全件追記する。

---

## 2. 検証深度（L1〜L4）の分類と無限拡大防止（課題 8 対策）

「テストのテストが無限に拡大する」問題を根絶するため、検証深度を 4 階層で厳密に定義し、状態機械でハードキャップ（`hard_max_depth = "L4"`）をかける。

| 深度 | 検証対象 | 適用方針 | 昇格トリガー（必須記録） |
| :---: | :--- | :--- | :--- |
| **L1** | 製品コード | **標準・必須**（全開発モード） | 常時適用 |
| **L2** | 製品テストの品質 | **標準・必須**（`standard` / `strict`） | 常時適用（AC カバレッジ・修正前 Red・偽陽性/偽陰性反証） |
| **L3** | 検証補助ツール（モック・パーサ・ハッシュ照合器等） | **必要時限定** | L1/L2 で説明不能な結果不整合、ツール異常終了、または Challenger による補助ツール欠陥の再現指摘を記録した場合のみ |
| **L4** | 検証補助ツールのテスト品質 | **重大問題または明示依頼限定** | L3 で P0/P1 欠陥を検出した場合、またはユーザーが明示的に依頼した場合のみ |
| ~~L5+~~ | 補助ツールテストのさらにメタ検証 | **全面禁止** | 状態機械が機械的に拒否し、`ESCALATION_REQUIRED`（Exit `21`）で人間判断へ移行する |

> **過剰設計回避の整理（`CHL-16` 反映）**: ユーザー開発タスクのランタイム FSM には複雑な L3/L4 昇格分岐を持ち込まず、設定上の `max_depth` 上限キャップ（既定 `L2`、上限 `L4`、L5 拒否）のみを保持する。L3/L4 の詳細検証手順は Poteto Mode v2 自体のテスト品質階層（[14-test-plan.md](./14-test-plan.md)）として分離管理する。

---

## 3. 原因別（`root_cause_key`）およびラン全体総差し戻し上限（`CHL-09` 対策）

- 差し戻し回数は一意の原因キー **`root_cause_key`**（根本原因カテゴリ＋対象 AC-ID 群＋再現シグネチャ）ごとの `findings.rework_attempts` に加え、ラン全体の総差し戻し回数 **`runs.total_remands`**（既定上限 `max_total_remands = 5`）の二軸で管理する。
- **同一原因に対する通常差し戻しは原則 2 回まで**とする：
  - `rework_attempts == 0 → 1`（1回目修正）：許可
  - `rework_attempts == 1 → 2`（2回目修正）：許可
  - 2回目修正後も同一原因が未解決、または `runs.total_remands >= max_total_remands` に到達：3回目の通常差し戻し／追加ループを **FSM ガードが機械的に遮断** し、Carbon 起動条件 7 の評価または人間エスカレーション（`ESCALATION_REQUIRED` / Exit `21`）へ強制遷移する。
- `standard` モードでも **総差し戻し回数 `>= 2` に達した時点で自動的に `Auditor` を起動** し、原因キー分割（`CAUSE-01a`/`01b`/`01c`）による 2 回上限および監査の回避を構造的に封じる。

---

## 4. Python `CompletionGuard`（機械的最終完了条件）

`Lead` AI が「完了」と報告しても、Python の `CompletionGuard.evaluate(run_id)` が以下すべてを満たさない限り `COMPLETED` / `COMPLETED_WITH_RISK` へ遷移させない。

| # | 必須チェック項目 | 判定条件 | 違反時の終了コード |
| :---: | :--- | :--- | :---: |
| 1 | 必須工程完了 | 選択モード（`quick`/`standard`/`strict`）の全必須工程が `state_transitions` に順序通り完了記録済み | `13` |
| 2 | 独立起動・代作不在 | 全必須担当に一意の `conversation_id` が紐付き、作成担当と検証/監査担当のセッション ID が異なる | `13` |
| 3 | 実使用モデル一致 | 全起動担当で `requested_model == stream_init_model == transcript_model` かつ `model_match_status == 'VERIFIED'` | `11` |
| 4 | 5 時点（6 チェックポイント）SHA-256 一致 | 該当モードの必須照合点すべてで `result == 'MATCH'`、正式変更がある場合は 8 項目完備（`human:<user>` 承認済）かつ `test_runs.change_id` / `executed_test_ids_json` で全 `rerun_targets` 実行済み確認 | `10` |
| 5 | テスト実測 PASS | 最新 `test_runs` が `verdict == 'PASS'`（`collected > 0`, `executed == collected`, `failed == 0`, `errors == 0`, `unauthorized_skipped == 0`, `ast_sanity_passed == 1`, `dynamic_execution == 1`, `pre_fix_red` 確認済） | `12` |
| 6 | 重大度ゲート | 未解決 `P0 == 0`・未解決 `P1 == 0`・未検証 `HYPOTHESIS`（P0/P1/要修正P2）`== 0`。未解決 `P2 > 0` なら全件に非空 `residual_risk_note` あり（かつ `strict` 時は `runs.human_p2_approved == 1` 必須）で `COMPLETED_WITH_RISK`。`P3`/`P4`（未検証仮説含む）は最終報告へ記録済み | `12` / `21` |
| 7 | Carbon 検証完了 | Carbon 起動が 0 回、または起動済み全件の `verification_status IN ('VERIFIED', 'REJECTED')`（`PENDING` 残存不可） | `13` |
| 8 | 独立監査 PASS | `strict` および `standard` 高リスク条件該当時に `Auditor` の判定が `PASS`（または条件付き合意）かつ `audit.ndjson` ハッシュチェーン完全一致 | `13` |
