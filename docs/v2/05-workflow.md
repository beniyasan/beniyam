# 05. ワークフロー設計（14工程 FSM・シーケンス・5実行モード）

本章は Python テーブル駆動有限状態機械（FSM）による 14 工程の遷移制御、正常系・異常系シーケンス、および 5 実行モードの仕様を定義する。品質ゲート詳細（重大度・深度・差し戻し上限）は [10-quality-gates.md](./10-quality-gates.md) を参照する。

---

## 1. 状態遷移図（Mermaid `stateDiagram-v2`）

Python の `fsm.py` は以下の状態遷移テーブルと遷移前ガード（Guard）のみを許可し、前提工程未完了・ハッシュ不一致・モデル検証不一致・P0/P1 未解決のまま先へ進む遷移をすべて機械的に拒否する。

```mermaid
stateDiagram-v2
    [*] --> PREFLIGHT: 開始 (ロック取得・設定/環境/Quota検査)
    PREFLIGHT --> REQ_ANALYZE: 開発モード (quick/standard/strict) プリフライト合格
    PREFLIGHT --> AUDIT: audit モード (読取専用単独監査)
    PREFLIGHT --> PAUSED_QUOTA: Quota 停止しきい値未満
    PREFLIGHT --> FAILED: 環境異常・空/未知モデル

    REQ_ANALYZE --> REQ_CLARIFY: 工程1 Lead 原要求整理完了
    REQ_CLARIFY --> DESIGN_CRITERIA_PARALLEL: standard/strict (工程3-4 Architect ∥ 工程5 Criteria 並列)
    REQ_CLARIFY --> CRITERIA_ONLY: quick モード (Architect省略・工程5 Criteria 独立起動)
    REQ_CLARIFY --> ESCALATION_REQUIRED: 仕様に致命的曖昧さ (人間判断待ち)

    DESIGN_CRITERIA_PARALLEL --> TEST_AUTHORING: Architect & Criteria 並列完了 (ブランチ個別状態永続化)
    CRITERIA_ONLY --> TEST_AUTHORING: Criteria 受入条件確定
    TEST_AUTHORING --> BASELINE_LOCK: 工程6-7 Tests作成 & Criteria適合レビュー & 修正前Red確認完了

    BASELINE_LOCK --> IMPLEMENT: 照合点1(PRE_IMPL_LOCK) 実装前SHA-256確定 & 基準ロック完了
    IMPLEMENT --> POST_IMPL_HASH_CHECK: 工程8 Developer 実装完了

    POST_IMPL_HASH_CHECK --> VERIFY_TEST: 照合点2(POST_IMPL) SHA-256 全一致 & 許可外変更なし
    POST_IMPL_HASH_CHECK --> HALTED_INTEGRITY: SHA-256 不一致 / 許可外変更 (自動更新禁止・即停止)

    VERIFY_TEST --> POST_VERIFY_HASH_CHECK: 工程9 構造化テストPASS & Verifier実利用検証完了
    VERIFY_TEST --> REWORK_GATE: テスト失敗 / 不正skip / Red未達 / AST空テスト検出

    POST_VERIFY_HASH_CHECK --> CHALLENGE: standard/strict & 照合点4(POST_FINAL_VERIFY) 全一致
    POST_VERIFY_HASH_CHECK --> AUDIT_GATE: quick モード & 照合点4(POST_FINAL_VERIFY) 全一致
    POST_VERIFY_HASH_CHECK --> HALTED_INTEGRITY: 照合点4 不一致

    CHALLENGE --> VERIFY_HYPOTHESIS: 工程10 Challenger 未検証 HYPOTHESIS (P0/P1/要修正P2) あり
    CHALLENGE --> REWORK_GATE: 要検証仮説なし & 再現済みP0/P1または要修正P2あり
    CHALLENGE --> AUDIT_GATE: 要検証仮説なし & 再現済みP0/P1なし & 要修正P2なし (P3/P4仮説は記録継続・排他条件)

    VERIFY_HYPOTHESIS --> REWORK_GATE: Verifier 動的再現により REPRODUCED 確定
    VERIFY_HYPOTHESIS --> AUDIT_GATE: 全仮説が NOT_REPRODUCED / OUT_OF_SCOPE 確定

    REWORK_GATE --> REWORK: 同一cause<=2回 & 総差し戻し<=上限 & 照合点3a(PRE_REWORK)一致
    REWORK_GATE --> CARBON_GATE: 同一cause 2回失敗超過 または 総差し戻し上限到達 / 9条件該当
    REWORK_GATE --> HALTED_INTEGRITY: 照合点3a 不一致

    REWORK --> REGRESSION_VERIFY: 工程11 Developer 修正完了 & 照合点3b(POST_REWORK)一致
    REWORK --> HALTED_INTEGRITY: 照合点3b 不一致

    REGRESSION_VERIFY --> POST_VERIFY_HASH_CHECK: 工程12 回帰テストPASS & Verifier再検証完了
    REGRESSION_VERIFY --> REWORK_GATE: 回帰失敗 (原因別・総カウンタ加算)

    CARBON_GATE --> CARBON_REVIEW: 9条件 & 事前6項目 & 32KB & 1回制限 & 人間承認通過
    CARBON_GATE --> ESCALATION_REQUIRED: 条件未達 / 人間承認待ち / 上限到達
    CARBON_REVIEW --> REWORK_GATE: 回答を独立検証後、修正方針確定 (必ず照合点3a経由)
    CARBON_REVIEW --> ESCALATION_REQUIRED: タイムアウト/エラー(代替禁止) または設計/AC要変更・検証棄却

    AUDIT_GATE --> AUDIT: strict / standard高リスク(総差し戻し>=2含む) (照合点5 FINAL_AUDIT)
    AUDIT_GATE --> FINAL_REPORT: quick / standardクリーン通過 (機械ガバナンス検証PASS)

    AUDIT --> FINAL_REPORT: 工程13 Auditor PASS & 照合点5 一致 (開発モード)
    AUDIT --> COMPLETED: audit 単独モード PASS
    AUDIT --> AUDIT_FAILED: audit 単独モード / 開発モード 監査不合格 (Exit 13)
    AUDIT --> HALTED_INTEGRITY: 改ざん・ハッシュ不一致・モデル不一致検出 (Exit 10/11)

    FINAL_REPORT --> COMPLETED: 工程14 Lead最終報告 & CompletionGuard PASS (P0=0, P1=0, P2=0)
    FINAL_REPORT --> COMPLETED_WITH_RISK: P0=0, P1=0, P2残存リスク明示 (strict時は人間承認済)
    FINAL_REPORT --> AUDIT_FAILED: CompletionGuard 監査/代作/モデル不一致違反 (Exit 11/13)
    FINAL_REPORT --> ESCALATION_REQUIRED: CompletionGuard P2人間承認待ち・未解決P0/P1残存 (Exit 12/21)

    COMPLETED --> [*]
    COMPLETED_WITH_RISK --> [*]
    PAUSED_QUOTA --> [*]
    PAUSED_USER --> [*]
    HALTED_INTEGRITY --> [*]
    AUDIT_FAILED --> [*]
    ESCALATION_REQUIRED --> [*]
    FAILED --> [*]
```

---

## 2. 正常系シーケンス図（Mermaid `sequenceDiagram`）

`Architect` と `Criteria` の並列隔離起動、5 時点 SHA-256 照合、独立テスト実行、敵対的レビュー、独立監査の一連の流れを示す。

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant Py as Python FSM Orchestrator
    participant Lead as Lead (Neon XHigh)
    participant Arch as Architect (Neon XHigh)
    participant Crit as Criteria (Neon XHigh)
    participant Tests as Tests (Hydrogen High)
    participant Dev as Developer (Neon High)
    participant Ver as Verifier (Hydrogen High)
    participant Chal as Challenger (Hydrogen XHigh)
    participant Aud as Auditor (Neon XHigh)

    User->>Py: /poteto-mode-v2 standard "自然言語指示"
    Py->>Py: ロック取得・config検証・agy usage/models確認
    Py->>Lead: 工程1-2 要求分析・不明点整理 (独立起動)
    Lead-->>Py: confirmed_spec.md (モデル二重検証済)

    par 読取専用・完全隔離並列 (設計案をCriteriaへ渡さない)
        Py->>Arch: 工程3-4 基本・詳細設計 (confirmed_specのみ)
        Arch-->>Py: design_doc.md, interfaces.json
    and
        Py->>Crit: 工程5 受入条件策定 (confirmed_specのみ / design遮断)
        Crit-->>Py: acceptance_criteria.json (AC-01..)
    end

    Py->>Tests: 工程6-7 テスト計画・正式テスト作成 (製品コード書込deny)
    Tests-->>Py: test_plan.md, 正式テスト, テストデータ
    Py->>Crit: 実装前適合レビュー (AC↔Test 緩和・欠落検査)
    Crit-->>Py: カバレッジ承認
    Py->>Py: 修正前 Red 確認 (テスト実行) + 照合点1 実装前SHA-256確定

    Py->>Dev: 工程8 製品コード実装 (テスト・基準書込deny)
    Dev-->>Py: 製品コード差分
    Py->>Py: 照合点2 実装直後 SHA-256 自動照合 (一致確認)

    Py->>Py: 工程9 隔離テストランナー直接実行 (JUnit XML/skip/件数/AST解析)
    Py->>Ver: 実利用経路検証・AC実測照合 (コード書込deny)
    Ver-->>Py: verification_report.md (PASS)
    Py->>Py: 照合点4(POST_FINAL_VERIFY) 最終検証後 SHA-256 照合 (クリーン経路でも必須)

    Py->>Chal: 工程10 敵対的レビュー (仕様/設計/コード/テスト反証)
    Chal-->>Py: findings.json (全件4分類・未検証仮説/再現済P0/P1=0)

    opt strict または高リスク条件該当
        Py->>Aud: 工程13 全一次証跡・ハッシュ・モデル・手順監査 (照合点5)
        Aud-->>Py: audit_verdict.json (PASS)
    end

    Py->>Lead: 工程14 最終報告統合 (CompletionGuard検証済データ)
    Lead-->>Py: final_report.md
    Py->>Py: tmp/ 安全削除・ロック解放
    Py-->>User: 最終報告 (Exit 0)
```

---

## 3. 異常系シーケンス図（Mermaid `sequenceDiagram`）

ハッシュ不一致検知時の自動基準更新禁止、同一原因差し戻し 2 回上限超過による Carbon ゲート遷移、および Quota 到達時の安全中断・ハッシュ再照合付き再開を示す。

```mermaid
sequenceDiagram
    autonumber
    actor User as ユーザー
    participant Py as Python FSM Orchestrator
    participant Dev as Developer (Neon High)
    participant Ver as Verifier (Hydrogen High)
    participant Carbon as Deep Reviewer (Carbon High)

    rect rgb(255, 240, 240)
        note over Py,Dev: ケースA: 実装直後の評価基準改ざん検知 (照合点2)
        Py->>Dev: 工程8 実装依頼
        Dev-->>Py: 完了応答 (外部経路等で正式テスト期待値が1文字改変)
        Py->>Py: 照合点2 静止点ロック下で Dual SHA-256 照合
        Py->>Py: raw_sha256 不一致検知 (自動基準更新を厳禁)
        Py->>Py: evidence/incidents/ へ差分・ログ凍結 -> HALTED_INTEGRITY
        Py-->>User: 改ざんファイル名・期待/実測ハッシュ報告 (Exit 10)
    end

    rect rgb(255, 248, 230)
        note over Py,Carbon: ケースB: 同一原因2回失敗超過 -> Carbon 例外ゲート
        Py->>Ver: 工程9 検証 -> CAUSE-01 失敗 (1回目)
        Py->>Dev: 工程11 修正1回目 (照合点3a/3b) -> 工程12 再検証失敗
        Py->>Dev: 工程11 修正2回目 (照合点3a/3b) -> 工程12 再検証失敗
        Py->>Py: CAUSE-01 rework_attempts == 2 到達 -> 3回目通常差し戻しを機械遮断
        Py->>Py: Carbon 9条件(条件7) + 事前6項目 + 32KB上限検証
        Py-->>User: 人間承認要求 (Exit 21 / 承認後再開)
        User->>Py: 承認 + poteto-v2 resume run_id
        Py->>Carbon: 最小コンテキストのみで独立評価 (1回限り・代替禁止)
        Carbon-->>Py: 根本原因分析案
        Py->>Ver: 第6項目の検証方法で回答を独立検証
    end

    rect rgb(235, 245, 255)
        note over Py,User: ケースC: Quota 到達による安全中断と整合性検証付き再開
        Py->>Py: 工程間 agy usage --json < 停止しきい値 -> PAUSED_QUOTA 保存
        Py-->>User: 中断位置・残量・reset_time 報告 (Exit 20)
        User->>Py: Quota 回復後 poteto-v2 resume run_id
        Py->>Py: audit.ndjson チェーン検証 + 全確定基準 SHA-256 再照合
        alt 中断中に外部改変あり
            Py-->>User: 再開拒否 HALTED_INTEGRITY (Exit 10)
        else 全一致
            Py->>Py: チェックポイント次工程からクリーン再開
        end
    end
```

---

## 4. 5 実行モード比較マトリクスと終了コード契約

### 4.1 実行モード別仕様表

すべての開発系モード（`quick` 含む）で、**評価基準不変・他担当代作禁止・実テスト実行（0件/不正skip禁止）・実使用モデル検証・P0/P1 未解決完了禁止** の中核不変条件は絶対に緩和しない。

| 項目 | `quick` | `standard`（既定） | `strict` | `audit` | `doctor` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **想定用途** | 局所的・軽微な変更（※設計変更・セキュリティ・並行処理・整合性領域は `standard` へ自動/手動昇格） | 通常の開発・機能追加・バグ修正・リファクタリング | 重要開発・高リスク変更・リリース前・完全独立監査 | 既存実行（`--run-id`）または既存プロジェクト証跡の読取専用監査 | CLI・モデル・認証・Quota・サンドボックス・権限・v1保護の環境診断 |
| **必須起動担当** | **5役**: Lead, Criteria, Tests, Developer, Verifier | **7役**: Lead, Architect, Criteria, Tests, Developer, Challenger, Verifier（※高リスク条件時は **Auditor 自動追加**） | **全8役**: Lead, Architect, Criteria, Tests, Developer, Challenger, Verifier, **Auditor**（Carbon は必須でない） | **1役**: Auditor（直接起動） | **0役**（Python 決定論的診断のみ。`--probe-models` 時のみ軽量検証、Carbon 除外） |
| **実行工程** | 1, 2, 5, 6(軽量), 7, 8, 9, 11(要時), 12(要時), 14 | 1〜10, 11-12(要時), 14（＋高リスク条件時 13） | **条件付き修正工程（11-12）を除き全工程必須（1〜10, 13, 14 必須＋不具合時 11-12 必須）** | 工程 13（監査報告）のみ | 14工程外（非破壊診断） |
| **省略可能な工程** | 工程 3-4（Architect）、10（Challenger）、13（AI Auditor）。※機械ガバナンス検証・AST空テスト検査・Criteria適合レビューは省略不可 | 通常クリーン通過時の工程 13（AI Auditor）。※正式変更・**総差し戻し>=2回または同一原因2回失敗**・Carbon起動・L3/L4昇格・P2残存のいずれか発生時は省略不可 | **なし**（工程 11-12 は不具合発生時のみ実行、Carbon は 9条件該当時限定の例外工程） | 工程 1〜12（開発・修正なし） | 14工程すべて非対象 |
| **SHA-256 照合** | 必須（確定・実装直後・差し戻し前後・完了前機械照合） | 必須（全5時点） | 必須（全5時点＋Auditor 独立再計算） | 必須（保存マニフェスト＋現存ファイル再計算） | インストール・設定整合性のみ |
| **テスト検証** | L1＋AC-Test 照合、修正前 Red、不正 skip 0 | L1＋L2（反証含む）、修正前 Red、不正 skip 0 | L1＋L2 強化（境界/異常/回帰/PBT）、実利用経路 E2E、不正 skip 0 | 一次証跡（Red/実行数/skip/実測）の妥当性監査 | 非対象 |
| **Carbon 起動可否** | **不可**（該当時は `standard` 以上へ昇格） | 条件付き可（9条件＋6項目＋承認、通常非参加） | 条件付き可（**必須でない**、9条件＋6項目＋承認） | **不可** | **不可（絶対禁止）** |
| **終了条件** | P0=0, P1=0, 全 AC 実測合格, 不正 skip=0, ハッシュ全一致, 5役モデル一致 | `quick` 条件＋L2 反証完了（未検証仮説0・再現済 P0/P1=0）, P2 残存リスク明示, 該当時 Auditor PASS | `standard` 条件＋**独立 Auditor PASS**, 全8役モデル一致, P2 残存時は影響評価＋**人間明示承認（`--approve-p2-risk`）** | 全監査観点 PASS で Exit `0`、違反検知で Exit `13`（対象 run 無効化） | 全必須診断 PASS で Exit `0`、不備ありで非ゼロ＋対処指針 |

### 4.2 共通終了コード契約

| 終了コード | 意味 |
| :---: | :--- |
| `0` | 正常完了（全必須ゲート・テスト・監査・診断 PASS） |
| `1` | 一般実行エラー／予期しない例外 |
| `2` | CLI 引数・JSON 設定スキーマ・事前バリデーションエラー（空モデル・未知モデル等） |
| `10` | ハッシュ不一致・基準改ざん・許可外パス書込・再開時整合性不一致（`HALTED_INTEGRITY`） |
| `11` | 要求モデル/Effort と実使用モデル不一致・一次証跡欠損（`HALTED_INTEGRITY`） |
| `12` | テスト失敗・0件実行・無断 skip・修正前 Red 未確認・P0/P1 未解決 |
| `13` | 独立監査不合格（`AUDIT_FAILED`：代作・差し戻し省略・重大度引き下げ・Lead 逸脱等） |
| `20` | Quota しきい値未満／実行中 Quota 上限到達による安全中断（`PAUSED_QUOTA`） |
| `21` | 人間承認待ち／同一原因2回失敗・総差し戻し上限エスカレーション／Carbon 失敗・承認待ち／L4 上限到達（`ESCALATION_REQUIRED`） |
| `30` | 環境不備・親サンドボックス RO FS/TCP 制約・ロック競合・既存 v1 配置衝突 |
| `130` | ユーザー中断（`SIGINT` / Ctrl+C、`PAUSED_USER`、全子孫プロセス回収済） |
| `143` | 終了シグナル受信（`SIGTERM`、`PAUSED_USER`、全子孫プロセス回収済） |

### 4.3 CLI サブコマンド・主要オプション契約一覧

| サブコマンド | 主要オプション | 用途 |
| :--- | :--- | :--- |
| `poteto-v2 run <prompt>` | `--mode quick\|standard\|strict`, `--config PATH`, `--serial`, `--worktree`, `--allow-carbon-once`, `--export-report PATH` | 新規自律開発ランを開始 |
| `poteto-v2 resume <run_id>` | `--approve-carbon`, `--approve-p2-risk`, `--ack-line-ending-restore`, `--config PATH` | 中断・承認待ちランを整合性検証付きで再開 |
| `poteto-v2 audit` | `--run-id ID` または `--bundle PATH` | 完了/中断ランの読取専用独立監査 |
| `poteto-v2 doctor` | `--probe-models`（軽量モデルのみ、Carbon 除外）, `--config PATH` | 環境・認証・モデル・Quota・サンドボックス・v1 保護診断 |
| `poteto-v2 change-request` | `--run-id ID`, `--artifact PATH`, `--reason`, `--changer`, `--summary`, `--relaxes 0\|1`, `--approver human:<user>`, `--impact`, `--rerun` | 確定済み評価基準の必須 8 項目正式変更登録 |
| `poteto-v2 status` | `[--run-id ID]` | ラン状態・残課題・差し戻し回数の読取表示 |
| `poteto-v2 cleanup` | `--older-than DAYS`, `--include-failed`, `--dry-run` | 期限切れ・残存一時領域の安全 GC |
