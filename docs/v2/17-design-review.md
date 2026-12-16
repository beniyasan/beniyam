# 17. Phase 0 設計レビュー・担当分離証跡・監査記録

本章は、今回の初回設計（Phase 0）自体で実施した独立担当セッションの実行証拠、`Challenger`（`gemini-4-hydrogen-xhigh`）による反証指摘と修正反映結果、および `Auditor`（`gemini-4-neon-xhigh`）による独立監査判定を記録する。

---

## 1. Phase 0 独立担当セッション実行履歴とモデル検証証跡

> **ホストセッションに関する透明な開示**: ユーザーから本設計指示を受け付けた親対話セッションは、ユーザーの `~/.gemini/antigravity-cli/settings.json` 設定により `Orchestrator`（Planner: `Gemini 4 Carbon (High)`, Executor: `Gemini 4 Neon (High)`）として起動された。Section 17 の要件に従い、設計各工程の担当は親セッションによる代作を行わず、以下の通り **すべて独立したヘッドレス `agy` プロセス** として指定モデルで起動し、`stream-json` の `init.model` および `transcript.jsonl` のサーバー記録 `model` フィールドの完全一致を検証した。

| # | 担当ロール | 指定モデル | `init.model` | `transcript.jsonl` 実使用モデル | 一致検証 | `conversation_id` | 実行時間 | 隔離・並列証跡 |
| :---: | :--- | :--- | :--- | :--- | :---: | :--- | :---: | :--- |
| 1 | **Architect** | `gemini-4-neon-xhigh` | `gemini-4-neon-xhigh` | `gemini-4-neon-xhigh` | **VERIFIED** | `6499b0cf-8fb7-4574-8c63-cb85e9807e35` | 277.0s | `Criteria` と並列起動（書込・コマンド全面 `deny`） |
| 2 | **Criteria** | `gemini-4-neon-xhigh` | `gemini-4-neon-xhigh` | `gemini-4-neon-xhigh` | **VERIFIED** | `0f14db14-9d3b-4a46-8a57-4bce173cb64c` | 221.6s | **設計案完全非参照**（`01_architect`/`docs` 読取 `deny`、Architect 完了前に独自完了） |
| 3 | **Verifier** | `gemini-4-hydrogen-high` | `gemini-4-hydrogen-high` | `gemini-4-hydrogen-high` (×4 steps) | **VERIFIED** | `ad3b514d-c005-4456-8e27-72a737edfc26` | 101.2s | 実リポジトリ3ファイルと事前実測ログを直接精読照合 |
| 4 | **Tests** | `gemini-4-hydrogen-high` | `gemini-4-hydrogen-high` | `gemini-4-hydrogen-high` | **VERIFIED** | `da4d70c8-50ab-4abd-be0d-8607e99ebe0b` | 84.3s | 原要求＋`Criteria` 出力のみから 68 TC・4 PBT を独立策定 |
| 5 | **Lead** | `gemini-4-neon-xhigh` | `gemini-4-neon-xhigh` | `gemini-4-neon-xhigh` | **VERIFIED** | `0e3487a2-eff0-4860-8e9b-f79135b8b2fc` | 328.7s | `AMB-01`〜`AMB-16` 確定判断・モード表・MVP 区分を統合策定 |
| 6 | **Challenger** | `gemini-4-hydrogen-xhigh` | `gemini-4-hydrogen-xhigh` | `gemini-4-hydrogen-xhigh` (×10 steps) | **VERIFIED** | `573a6c55-48e6-44b5-9785-544c055c6d1c` | 365.0s | 全 20 設計書を直接精読し 20 件の反証指摘を抽出（P0:4, P1:11, P2:4, P3:1） |
| 7 | **Auditor** | `gemini-4-neon-xhigh` | `gemini-4-neon-xhigh` | `gemini-4-neon-xhigh` (×11 steps) | **VERIFIED** | `ce096e46-3036-4415-9e89-21d4701f8be5` | 303.7s | 全 20 設計書・6 担当一次証跡・`transcript.jsonl` 実物を直接監査し `CONDITIONAL_PASS`（P0=0, P1=0）を判定 |

### Deep Reviewer（`gemini-4-carbon-high`）起動有無
- **サブプロセス起動**: **未起動（0 回）**。Neon 担当群（Lead / Architect / Criteria）と Hydrogen 担当群（Verifier / Tests / Challenger）の間で実測証拠や設計修正で解決不能な対立は発生せず、Challenger の全 20 指摘についても合理的な設計是正で完全合意できたため、Carbon 起動 9 条件に該当せず起動不要と判断した。

---

## 2. `Challenger`（`gemini-4-hydrogen-xhigh`）反証指摘と修正反映結果

独立起動した `Challenger`（`conv: 573a6c55-48e6-44b5-9785-544c055c6d1c`）より **計 20 件**（P0: 4 件、P1: 11 件、P2: 4 件、P3: 1 件／分類：`再現済み` 18 件、`仮説` 2 件、`未再現` 0 件、`仕様範囲外` 0 件）の反証指摘を受領した。**重大度の引き下げは一切行わず**、以下の通り全 20 件を該当設計書へ是正反映した。

| ID | 重大度 | 分類 | 指摘概要 | 是正対応・反映先 | 状態 |
| :--- | :---: | :---: | :--- | :--- | :---: |
| **CHL-01** | **P0** | 再現済み | `test_runner.py` が未検証製品コードをホスト権限で直接実行する TCB 破綻（`state.db`/`audit.ndjson`/JUnit XML 改ざん懸念） | `test_runner.py` を `POTETO_HOME` 除去・最小環境・隔離出力パス/パイプ経由の隔離実行へ改め、`TEST_COLLECTION_CONFIG`（`conftest.py` 等）を `PRE_IMPL_LOCK` 保護対象へ追加（[02](./02-architecture.md), [07](./07-permissions.md), [09](./09-verification.md)） | **是正済** |
| **CHL-02** | **P0** | 再現済み | SQLite 不変トリガの定義漏れ、および `findings` の `DELETE`/直接 `status` 更新による P0/P1 抜け道 | 全 5 追記専用表の不変トリガ、`artifacts` ロック行保護トリガ、`findings` 削除禁止＆独立 `resolution_invocation_id` 必須トリガ、`change_requests` 人間承認 `CHECK` 制約を追加（[08](./08-state-management.md), [10](./10-quality-gates.md)） | **是正済** |
| **CHL-03** | **P0** | 再現済み | `artifacts.artifact_type` CHECK に `DEV_SUMMARY`/`CARBON_REVIEW`/`FINAL_REPORT` が欠落、および `carbon_escalations` の `UNIQUE` 制約で 2 回目起動が不能 | `artifact_type` CHECK を拡張（`is_managed_10` 区分追加）、`RAW_REQUIREMENT`/Python `TEST_RESULT` の `creator_invocation_id` 例外明記、`carbon_escalations` に `call_seq` と `UNIQUE(run_id, root_cause_key, call_seq)` 追加（[03](./03-agent-roles.md), [08](./08-state-management.md)） | **是正済** |
| **CHL-04** | **P0** | 再現済み | FSM のクリーン経路で照合点 4 欠落、`Challenger` の `HYPOTHESIS` 検証回避、`quick`/`audit` パス不在、ガード非排他、`CARBON_REVIEW` の `PRE_REWORK` 迂回 | `POST_VERIFY_HASH_CHECK`（照合点 4）を工程 9/12 直後へ統合、`VERIFY_HYPOTHESIS` 遷移・`CRITERIA_ONLY`・`audit` 単独パス・`PAUSED_USER`/`AUDIT_FAILED` を追加、ガード排他化、`CARBON_REVIEW --> REWORK_GATE` へ修正（[05](./05-workflow.md), [09](./09-verification.md)） | **是正済** |
| **CHL-05** | **P1** | 再現済み | `change-request` の `relaxes_criteria=0` 自己申告バイパス、`rerun_targets` 検証不能、旧版 `artifacts` ロック衝突 | `BASELINE_LOCK` 後の基準改訂は一律 `human:<user>` 承認必須化、`old_artifact_id`/`new_artifact_id`/`superseded_by_change` と `test_runs.change_id`/`executed_test_ids_json` を追加（[08](./08-state-management.md), [09](./09-verification.md), [10](./10-quality-gates.md)） | **是正済** |
| **CHL-06** | **P1** | 仮説 | `Developer`/`Tests` の `command` Allow ジレンマ、`edit_file`/`read_file`/`command(*)`/`--settings` マージ・再帰ツール抑止の未実測 | Phase 1 最初期の 5 点実測必須化を明記し、第 4 層で `official_test_globs` 新規作成および `protected_config_globs` 変更を事後 `git status` で機械禁止（[07](./07-permissions.md), [18](./18-technical-investigation.md), [19](./19-open-questions.md)） | **是正済（Phase 1 実測継続）** |
| **CHL-07** | **P1** | 再現済み | `pre_fix_red` の `failed_count > 0` 固定が新規モジュール追加時の `ImportError` でデッドロック | グリーンフィールド新規シンボルでは対象 `ImportError`/`ModuleNotFoundError`/`AttributeError`（`SyntaxError` 除外）または `NotImplementedError` スタブ経由 Red を正当受理へ改定（[09](./09-verification.md), [14](./14-test-plan.md), [15](./15-acceptance-criteria.md)） | **是正済** |
| **CHL-08** | **P1** | 再現済み | `agy usage --json` の `gemini-5h`/`gemini-weekly` 固定前提が Workspace/PAYG/Free/BYOK で破綻 | 存在バケットの最小値評価＋非対応プランでの `UNAVAILABLE_FOR_PLAN` 安全継続＋`quota.mode` 設定を追加（[04](./04-model-routing.md)） | **是正済** |
| **CHL-09** | **P1** | 再現済み | `root_cause_key` 微変更による 2 回上限・`standard` 監査回避、および総差し戻し上限不在 | `max_total_remands = 5`（`runs.total_remands`）新設、および `standard` で総差し戻し `>= 2` 時の `Auditor` 自動起動を追加（[04](./04-model-routing.md), [05](./05-workflow.md), [08](./08-state-management.md), [10](./10-quality-gates.md)） | **是正済** |
| **CHL-10** | **P1** | 再現済み | `direct_serial` で Timeout/モデル不一致時の「途中出力破棄」ロールバック機構が未設計 | 書込担当起動前の軽量スナップショット退避（`tmp/ws_pre_<step>/`）と異常終了時の差分凍結＋原状復帰手順を追加（[02](./02-architecture.md), [11](./11-error-handling.md), [16](./16-development-roadmap.md)） | **是正済** |
| **CHL-11** | **P1** | 再現済み | 終了コード（`130`/`143`）、Carbon 失敗コード、および `strict` P2 承認要件の文書間矛盾 | `130`/`143` を共通終了コード表へ追記、Carbon 失敗を `ESCALATION_REQUIRED (21)` に統一、`strict` P2 は `human_p2_approved == 1` 必須で統一（[04](./04-model-routing.md), [05](./05-workflow.md), [08](./08-state-management.md), [10](./10-quality-gates.md), [11](./11-error-handling.md)） | **是正済** |
| **CHL-12** | **P1** | 再現済み | `AC-30` / `TC-58` に廃止済み `--mode plan` 干渉ゼロ記述が残存し自己矛盾 | `AC-30` / `TC-58` を「`--mode plan` 不使用で `<PLAN>` 注入・干渉警告 0 件」へ整合更新（[14](./14-test-plan.md), [15](./15-acceptance-criteria.md)） | **是正済** |
| **CHL-13** | **P1** | 再現済み | `Architect` ∥ `Criteria` の完了時刻先後による偽陽性と片側失敗 `resume` 仕様欠落 | 独立性基準を `Criteria.started_at <= Architect.finished_at`＋`manifest`/`deny` 証跡へ改め、`architect_branch_stat`/`criteria_branch_stat` で片側再開仕様を追加（[06](./06-context-isolation.md), [08](./08-state-management.md)） | **是正済** |
| **CHL-14** | **P1** | 再現済み | `quick` モードの L2 省略と `failed_count > 0` 単発許容による早期リターン/空アサーション偽テスト通過 | `test_runner.py` に標準 `ast` による空アサーション・先頭早期 `return` 静的検査（`ast_sanity_passed`）を全モード必須追加（[05](./05-workflow.md), [08](./08-state-management.md), [09](./09-verification.md), [10](./10-quality-gates.md)） | **是正済** |
| **CHL-15** | **P1** | 仮説 | `--add-dir` のディレクトリ粒度による `AGENTS.md` 混入懸念、0 ターン失敗時の `transcript.jsonl` 誤判定、`stream-json` 非 JSON 警告 | `Lead`/`Criteria`/`Deep Reviewer` 向けにホワイトリスト抜粋一時ディレクトリ（`tmp/inputs_<seq>/`）を `--add-dir`、非 JSON 警告退避、0 ターン起動エラーと `MISMATCH` を分離（[04](./04-model-routing.md), [06](./06-context-isolation.md), [11](./11-error-handling.md)） | **是正済（Phase 1 実測継続）** |
| **CHL-16** | **P2** | 再現済み | 5 時点/6 チェックポイント表記揺れ、L3/L4 ランタイム過剰設計、未検証 Windows `ctypes` 先送り、`quick` 負荷 | 「5 時点（6 チェックポイント）」表記統一、L3/L4 をメタ品質管理へ整理、Windows `ctypes` を v2.1+ へ先送り、`quick` 軽量モデル設定許容を明記（[04](./04-model-routing.md), [09](./09-verification.md), [10](./10-quality-gates.md), [12](./12-resource-management.md), [16](./16-development-roadmap.md)） | **是正済** |
| **CHL-17** | **P2** | 再現済み | `LINE_ENDING_DRIFT` 復帰手順、`timeouts.test_runner` 欠落、`Developer`/`Carbon` 時間不足、承認 `resume` フラグ不在 | `resume` に `--approve-carbon` / `--approve-p2-risk` / `--ack-line-ending-restore` を定義、`config.json` に `timeouts.test_runner` 追加、`Developer`/`Carbon` 720s へ調整、Carbon 最小疎通検討を追記（[04](./04-model-routing.md), [05](./05-workflow.md), [08](./08-state-management.md), [12](./12-resource-management.md), [19](./19-open-questions.md)） | **是正済** |
| **CHL-18** | **P2** | 再現済み | `Developer` 許可パス設定不在、`<project>/.agents/` 保護漏れ、`~/.local/bin` PATH 問題 | `config.json` に `paths.{developer_allowed_globs,official_test_globs,protected_config_globs}` を定義、`<project>/.agents/` を既定 `deny` 化、`SKILL.md` 絶対パス/`python3 -m` フォールバック追加（[04](./04-model-routing.md), [07](./07-permissions.md), [13](./13-installer.md)） | **是正済** |
| **CHL-19** | **P2** | 再現済み | `agy models` 一括照合による下位プラン誤拒否、CLI 仕様分散、`conversation_id` UNIQUE 欠落、`12_carbon_review/` 番号重複 | 選択モード必須担当のみモデル存在照合、CLI 契約表統合、`UNIQUE(run_id, conversation_id)` 追加、`artifacts/carbon_review/` へ改名（[03](./03-agent-roles.md), [04](./04-model-routing.md), [05](./05-workflow.md), [07](./07-permissions.md), [08](./08-state-management.md)） | **是正済** |
| **CHL-20** | **P3** | 再現済み | `trigger_condition` 単一整数制約、`00-overview.md` と `16-development-roadmap.md` のファイル名軽微不整合 | `trigger_conditions_json` 配列化、`auditor.py`・`modes.md`・`agy_runner.py` 呼称を全設計書で同期（[00](./00-overview.md), [08](./08-state-management.md), [11](./11-error-handling.md), [16](./16-development-roadmap.md)） | **是正済** |

---

## 3. `Auditor`（`gemini-4-neon-xhigh`）独立監査結果

独立起動した `Auditor`（`conv: ce096e46-3036-4415-9e89-21d4701f8be5`、完全読取専用・書込/コマンド 0 回）が全 20 設計書および 6 担当の一次証跡（`summary.json`・`settings.json`・`prompt_*.md`・`transcript.jsonl` 実物）を直接突合監査した結果を記録する。

- **総合判定**: **`CONDITIONAL_PASS`（条件付き合格）**
- **未解決 P0 / P1 件数**: **P0 = 0 件、P1 = 0 件**（検出内訳：P2: 4 件、P3: 3 件、P4: 1 件）

### 9 観点別監査チェックリスト

| # | 監査観点 | 判定 | 要旨 |
| :---: | :--- | :---: | :--- |
| 1 | 原要求と設計書（00〜19）の対応関係・網羅性 | CONDITIONAL_PASS | 全 20 ファイルおよび必須 16 要素すべて完備（P2 軽微不整合 2 件は下記是正済） |
| 2 | 担当起動履歴と代作不在の確認 | PASS | 全 7 担当に一意の `conversation_id` と非空出力を確認、代作痕跡なし |
| 3 | 指定モデルと実使用モデル（`transcript.jsonl`）一致 | PASS | 全担当で `requested_model == init_model == actual_models_in_transcript` かつサーバーログ実物検算一致 |
| 4 | `Architect` ∥ `Criteria` 並列独立性・設計案非参照 | PASS | 220 秒並列重なり、`Criteria` が 45 秒先行完了、`deny_read_dirs` 適用・ツール読込 0 回を確認 |
| 5 | `Challenger` 指摘・重大度妥当性・修正反映状況 | CONDITIONAL_PASS | 全 20 件の無引き下げ記録と P0 全 4 件・P1 全 11 件の実体反映を確認（P2 漏れ 2 件は下記是正済） |
| 6 | Carbon（Deep Reviewer）非起動判断の妥当性 | PASS | サブプロセス起動 0 回（9 条件非該当）、親セッション Orchestrator 設定も透明開示済 |
| 7 | 未決事項・未確認事項・リスクの明示状況 | CONDITIONAL_PASS | 5 確度区分・10 リスク・7 判断事項整備済（P2 マスク・実測追記は下記是正済） |
| 8 | Lead の判断と手順逸脱の有無 | PASS | 製品コード未生成・`main`（`e215c17`）不変・v1 3 ファイル無傷を確認 |
| 9 | Phase 0 設計完了判定の妥当性 | CONDITIONAL_PASS | P0/P1=0。下記 P2 4 件の PR 前是正およびユーザーによる `OQ-01`〜`OQ-07` 承認で Phase 1 着手可 |

### 監査指摘（AUD-01〜AUD-08）と PR 前是正結果

| ID | 重大度 | 概要 | PR 前対応結果 |
| :--- | :---: | :--- | :--- |
| **AUD-01** | P2 | `19-open-questions.md` `OQ-06` に旧値 `Carbon 600s` が残存 | **是正済**（`720s` へ統一） |
| **AUD-02** | P2 | `18-technical-investigation.md` に個人メールアドレスが平文記載 | **是正済**（非露出マスク） |
| **AUD-03** | P2 | `CHALLENGE`/`CompletionGuard` の P3/P4 `HYPOTHESIS` 境界および `FINAL_REPORT` 不合格辺 | **是正済**（[05](./05-workflow.md)・[10](./10-quality-gates.md) 整合・辺追記） |
| **AUD-04** | P2 | WSL2 非特権名前空間による `test_runner.py` 隔離可否が Phase 1 実測リスト未転記 | **是正済**（[18](./18-technical-investigation.md)・[19](./19-open-questions.md) へ追記） |
| **AUD-05** | P3 | SQLite DDL の `superseded_by_change` FK およびロール限定トリガ強化余地 | Phase 3 実装時に反映予定として記録 |
| **AUD-06** | P3 | ホスト事前実測と読取専用 `Verifier` 確認範囲の出典区別注記 | **是正済**（[18](./18-technical-investigation.md) に注記追記） |
| **AUD-07** | P3 | Challenger 実測 365s・`msvcrt` v2.1+ 注記・Phase 1 `platform_ops.py` 初期版明記 | **是正済**（[12](./12-resource-management.md)・[16](./16-development-roadmap.md) 反映） |
| **AUD-08** | P4 | 前半3セッションの `/plan` 是正記録、本表への Auditor 記入、PR 前 `git status`/v1 無傷確認 | **完了**（本表記入および Step 7 機械確認実施） |
