# 03. エージェント担当定義と情報受け渡し契約

本章は Poteto Mode v2 を構成する全 9 担当の責務・入出力契約・禁止事項、担当間のホワイトリスト情報受け渡し表、Challenger の問題分類、および代作防止メカニズムを定義する。担当別のアクセス権限制御は [07-permissions.md](./07-permissions.md)、モデル配置は [04-model-routing.md](./04-model-routing.md) を参照する。

---

## 1. 全 9 担当の責務と禁止事項

| 担当 | 初期モデル | 主な責務 | 厳禁事項 | 必須出力（構造化＋Markdown） |
| :--- | :--- | :--- | :--- | :--- |
| **Lead** | `gemini-4-neon-xhigh` | ユーザー原要求の整理、スコープ管理、不明点の整理（工程2）、タスク分解、各担当への依頼ブリーフ生成、矛盾解決、成果物統合、最終報告構成（工程14）。 | **他担当を起動せずに回答を代作すること**。未解決 P0/P1 の隠蔽・重大度引き下げ。差し戻しの省略。既存条件緩和の自己承認。 | `confirmed_spec.md`、`task_plan.json`、`final_report.md` |
| **Architect** | `gemini-4-neon-xhigh` | 基本設計・詳細設計（工程3〜4）、技術選定、責務分離、データモデル、I/F 契約、障害時動作、非機能要件、保守性・拡張性の設計。 | 原要求の無断変更・縮小。プロジェクトの製品コードや正式テストへの書込。 | `design_doc.md`、`interfaces.json` |
| **Criteria** | `gemini-4-neon-xhigh` | 原要求・確定要求仕様のみからブラックボックス受入条件（工程5）を作成。仕様の曖昧さ検出、異常系・境界値・不変条件、原要求との対応付け。実装前確定時の AC↔テスト適合レビュー。 | **未確定の設計案や実装案・製品コードを参照して期待値を逆算すること**。製品コード・テストコードへの書込。 | `acceptance_criteria.md`、`acceptance_criteria.json`、`ambiguities.json` |
| **Tests** | `gemini-4-hydrogen-high` | 受入条件と公開 I/F からテスト計画（工程6）・正式テストコード・テストデータ（工程7）を作成（正常系・境界値・異常系・回帰・必要に応じプロパティベーステスト）。 | **製品コードの作成・変更**。受入条件の勝手な解釈緩和・削除。実装内部詳細に依存した過結合テスト。 | `test_plan.md`、`ac_test_map.json`、正式テストコードおよびテストデータ |
| **Developer** | `gemini-4-neon-high` | 確定した設計書と仕様に基づく製品コード実装（工程8）、差し戻し不具合の修正（工程11）、性能・保守性改善。 | **受入条件・テスト計画・正式テストコード・テストデータ・期待値の変更**。許可外パスへの書込。 | 製品コード差分、`implementation_summary.json` |
| **Challenger** | `gemini-4-hydrogen-xhigh` | 仕様・設計・製品コード・テストコードの敵対的反証（工程10）、具体的反例の探索、偽陽性・偽陰性の検討、L2 テスト品質の弱点指摘。 | 製品コード・テストコードの直接変更。根拠なき推測を「再現済み」と断定すること。 | `challenge_report.md`、`findings.json`（全指摘に4分類＋P0〜P4必須） |
| **Verifier** | `gemini-4-hydrogen-high` | 正式テストの独立実行結果（Python テストランナー出力）の検証、実利用経路（CLI/API/I/O）による動的検証（工程9・12）、終了コード・skip・欠落・未実施の検出、Challenger 反例の動的再現、受入条件と実測値の照合。 | 製品コード・正式テストの変更。**Developer 自己申告の流用**。静的解析のみでの合格判定。未実施・実行不能の合格扱い。 | `verification_report.md`、`ac_verdict.json` |
| **Auditor** | `gemini-4-neon-xhigh` | 開発工程全体の独立監査（工程13・`audit` モード）：担当起動履歴、要求/実使用モデル一致、テスト確定時点、5時点ハッシュ照合、差し戻し履歴、重大度妥当性、未解決事項、Lead 逸脱、完了判定妥当性の監査。 | 成果物の改変。欠陥や手順逸脱の黙認。自身が作成に関与した成果物の自己監査。 | `audit_report.md`、`audit_verdict.json`（`PASS`/`CONDITIONAL_PASS`/`FAIL`） |
| **Deep Reviewer** | `gemini-4-carbon-high` | 9条件該当かつ6項目完備の難問に限定した専門レビュー、複数案の厳密比較、未解決障害の根本原因分析、不可逆設計判断の独立評価。 | **通常フローへの参加**。プロジェクト全文の受け取り。ファイル変更。無検証での最終確定。 | `deep_review_report.md`、`decision_options.json`（必ず検証対象扱い） |

---

## 2. 担当ごとの情報受け渡し表（ホワイトリスト制御）

Python の `context_builder.py` が以下の表に基づき各担当専用の `manifest.json` を生成する。**「意図的に遮断する情報」** はプロンプトに含めず、さらに `--settings` の `permissions.deny` で `read_file` 自体も機械的に遮断する（詳細：[06-context-isolation.md](./06-context-isolation.md)）。

| 起動担当 | 入力元（前工程） | 渡す情報（参照必須／許可） | 意図的に遮断する情報（参照禁止） | 出力先（書込許可） |
| :--- | :--- | :--- | :--- | :--- |
| **Lead** | ユーザー / Python / 全工程確定成果物 | 原要求、既存公開仕様、各担当の確定済み公式成果物・検証結果・監査結果 | 進行中の未確定他担当作業ディレクトリ（代作誘導防止） | `artifacts/01_lead_spec/`, `artifacts/14_final_report/` |
| **Architect** | Lead | 原要求、確定要求仕様、既存コードベース構造（読取専用）、環境実測事実 | `Criteria` の並列作成中一時出力（相互汚染防止） | `artifacts/03_architect_design/` |
| **Criteria** | Lead（※`Architect` とは並列隔離） | **原要求、確定要求仕様、公開外部契約、環境観測事実のみ** | **`Architect` の設計書・設計案、`Developer` の実装案・新規製品コード（絶対遮断）** | `artifacts/05_criteria/` |
| **Tests** | Criteria, Architect（公開I/Fのみ） | 確定受入条件、確定要求仕様、公開 I/F 契約（入力/出力/エラー型）、既存テスト規約 | 製品コードの内部実装詳細、`Developer` の実装メモ・提案期待値 | `artifacts/06_test_plan/`、指定正式テスト・テストデータパス |
| **Developer** | Lead, Architect, Verifier/Challenger（修正時） | 確定要求仕様、確定設計書、公開 I/F、既存製品コード、修正時は失敗テスト出力・再現済み指摘 | 受入条件・正式テスト・テストデータの**書込権限**（読取は契約確認に限定可、期待値変更厳禁） | 指定製品コードパス、`artifacts/08_dev_summary/` |
| **Challenger** | Lead, Architect, Criteria, Tests, Developer, Verifier | 原要求、確定仕様、設計書、受入条件、テスト計画、正式テストコード、製品コード、テスト実行結果 | 成果物の書込権限、`Developer` の「問題なし」という主観的自己評価文言 | `artifacts/10_challenger_findings/` |
| **Verifier** | Criteria, Tests, Python テストランナー, Challenger | 受入条件、テスト計画、正式テスト・テストデータ、対象作業ツリー、Python 実行ログ・JUnit XML、Challenger 反例手順 | 製品コード・テストの書込権限、`Developer` 自己申告テスト結果の無検証流用 | `artifacts/09_verifier_results/` |
| **Auditor** | Python TCB（全一次証跡） | 10種管理成果物、SQLite 全履歴、5時点ハッシュ台帳、全担当 `invocations/`（`stream.ndjson`・`transcript.jsonl` モデル照合）、`audit.ndjson`、差し戻し・正式変更記録 | すべてのファイル書込権限（完全読取専用） | `artifacts/13_auditor_report/` |
| **Deep Reviewer** | Lead / Python Carbon ゲート | **事前整理6項目＋対象問題に直結する最小限の抜粋（既定上限 32KB）のみ** | プロジェクト全文、無関係ログ、認証・秘密情報、結論を誘導するバイアス記述、書込権限 | `artifacts/carbon_review/` |

---

## 3. Challenger の問題分類体系と偽陽性・偽陰性管理

`Challenger` が発見したすべての問題は、以下の 4 分類および重大度（`P0`〜`P4`：[10-quality-gates.md](./10-quality-gates.md)）を必須フィールドとして `findings.json` に記録する。

| 分類コード | 日本語ラベル | 定義 | 後続の必須アクション |
| :--- | :--- | :--- | :--- |
| `HYPOTHESIS` | **仮説** | 静的精読・論理分析で疑われたが、動的実行による反例再現がまだ完了していない問題。 | `Verifier` による動的再現検証へ回付。未再現のまま無根拠に P0/P1 確定や黙殺をしてはならない。 |
| `REPRODUCED` | **再現済み** | 具体的な入力・操作・期待値・実測値により要件違反または欠陥が再現確認された問題。 | P0/P1 であれば必須差し戻し対象（工程11→12）。P2 は修正または影響評価＋残存リスク明示。 |
| `NOT_REPRODUCED` | **未再現** | 提示された反例手順を独立環境で検証した結果、問題が発生しなかった（偽陽性または前提誤り）。 | 反証と実測ログを紐付けてクローズ記録（削除せず履歴保全）。 |
| `OUT_OF_SCOPE` | **仕様範囲外** | 原要求・確定要求仕様のスコープ外であり、本タスクの合否対象外と確認された指摘。 | 原要求との対応根拠を明記して記録（将来課題 `P4` 等として保全）。 |

---

## 4. 代作防止・自己評価防止メカニズム

1. **プロセス起動の独占**: 9 担当を起動できるのは Python オーケストレータの `AgyRunner` のみであり、各子 `agy` の `--settings` および `POTETO_ROLE_SESSION=1` により子担当からの再委任（`invoke_subagent` / `define_subagent` / `run_workflow` / `swarm`）を禁止する。
2. **一次証跡の必須紐付け**: SQLite `artifacts` テーブルの `creator_invocation_id` は `agent_invocations(invocation_id)` への外部キー制約を持ち、`conversation_id` および `transcript.jsonl` 検証（`model_match_status = 'VERIFIED'`）が完了していない起動に紐づく AI 成果物は FSM 遷移ガードが受理しない（※ユーザー/Python が直接生成する `RAW_REQUIREMENT`・`TEST_COLLECTION_CONFIG`・Python 直接実行の `TEST_RESULT` のみ `creator_invocation_id IS NULL` を許容する）。
3. **自己評価禁止制約**: `Verifier` および `Auditor` の `invocation_id` / `conversation_id` は、同一 `run_id` 内の `Developer`・`Tests`・`Lead` のいずれの `invocation_id` / `conversation_id` とも厳密に異なることを Python と `Auditor` が二重検証する。
4. **起動不能時の正直報告**: 指定モデルや独立担当を起動できない場合、オーケストレータは即座に失敗／中断として理由と影響を報告し、Lead が他担当を演じて続行することを機械的に禁止する。
