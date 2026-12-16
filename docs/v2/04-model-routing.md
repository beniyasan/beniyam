# 04. モデルルーティング・設定管理・Carbon利用制限

本章は Gemini 4 Neon / Hydrogen / Carbon の 3 系列モデル運用方針、単一設定ファイル仕様、モデル選択および実使用検証フロー、Carbon（Deep Reviewer）起動判定フロー、および Quota 監視設計を定義する。

---

## 1. 3 系列モデル方針と 9 担当の標準初期配置

モデル ID は複数スクリプトへ分散ハードコードすることを厳禁とし、単一の JSON 設定ファイル（既定 `config/default_config.json` → ユーザー `~/.poteto/config.json` → プロジェクト `.poteto/config.json` の階層上書き）で一元管理する。以下の配置は比較検証前の初期標準配置であり、将来のモデル追加や実測ベンチマーク結果に応じてコード無改変で差し替え可能である。

| 担当 | 初期モデル ID | 系列・位置づけ | 役割上の選定根拠（初期仮説） |
| :--- | :--- | :--- | :--- |
| **Lead** | `gemini-4-neon-xhigh` | Neon（主力・最高推論） | 要求整理・矛盾解決・統合判断の総合力重視 |
| **Architect** | `gemini-4-neon-xhigh` | Neon（主力・最高推論） | 全体設計・トレードオフ比較・障害設計の網羅性重視 |
| **Criteria** | `gemini-4-neon-xhigh` | Neon（主力・最高推論） | 原要求の曖昧さ検出・境界値・不変条件の厳密抽出 |
| **Tests** | `gemini-4-hydrogen-high` | Hydrogen（独立検証系列） | Neon 設計・実装と別系列による独立したテスト構築 |
| **Developer** | `gemini-4-neon-high` | Neon（主力・実装バランス） | 確定設計に基づく高品質実装と実行速度の両立 |
| **Challenger** | `gemini-4-hydrogen-xhigh` | Hydrogen（独立反証・最高推論） | Neon 実装に対する別系列・最大推論深度での反例探索 |
| **Verifier** | `gemini-4-hydrogen-high` | Hydrogen（独立検証系列） | 実測値・テスト結果・受入条件の厳格照合 |
| **Auditor** | `gemini-4-neon-xhigh` | Neon（独立監査・最高推論） | 工程全体の証跡整合・Lead 逸脱・完了妥当性の厳密監査 |
| **Deep Reviewer** | `gemini-4-carbon-high` | Carbon（難問限定専門レビュー） | **通常フロー非参加**。9条件＋6項目ゲート通過時のみ例外起動 |

> **注記（実測優先原則）**: 上記配置はモデル名称のみで性能を断定するものではない。各担当のモデル実行時間・トークン消費・反証検出力・修正成功率は `agent_invocations` テーブルに蓄積され、実測データに基づき設定ファイルから継続的に最適化できる。

---

## 2. 設定ファイルのサンプル（`~/.poteto/config.json`）

実測環境 Python `3.10.12`（`tomllib` 未搭載）で標準ライブラリ `json` のみにより読み書き・厳格検証できるよう JSON 形式を採用する。

```json
{
  "schema_version": 2,
  "description": "Poteto Mode v2 model routing, timeout, quota, and Carbon gate configuration",
  "agy": {
    "executable": "agy",
    "verify_transcript_model": true,
    "allow_empty_model_fallback": false
  },
  "models": {
    "Lead": "gemini-4-neon-xhigh",
    "Architect": "gemini-4-neon-xhigh",
    "Criteria": "gemini-4-neon-xhigh",
    "Tests": "gemini-4-hydrogen-high",
    "Developer": "gemini-4-neon-high",
    "Challenger": "gemini-4-hydrogen-xhigh",
    "Verifier": "gemini-4-hydrogen-high",
    "Auditor": "gemini-4-neon-xhigh",
    "Deep Reviewer": "gemini-4-carbon-high"
  },
  "timeouts": {
    "default": {
      "startup_timeout_sec": 45,
      "idle_timeout_sec": 180,
      "total_timeout_sec": 600
    },
    "by_effort": {
      "low": { "idle_timeout_sec": 90, "total_timeout_sec": 180 },
      "medium": { "idle_timeout_sec": 120, "total_timeout_sec": 300 },
      "high": { "idle_timeout_sec": 180, "total_timeout_sec": 480 },
      "xhigh": { "idle_timeout_sec": 300, "total_timeout_sec": 720 }
    },
    "by_role": {
      "Developer": {
        "startup_timeout_sec": 45,
        "idle_timeout_sec": 240,
        "total_timeout_sec": 720
      },
      "Deep Reviewer": {
        "startup_timeout_sec": 60,
        "idle_timeout_sec": 360,
        "total_timeout_sec": 720
      }
    },
    "test_runner": {
      "idle_timeout_sec": 120,
      "total_timeout_sec": 300
    }
  },
  "quota": {
    "mode": "auto",
    "check_before_run": true,
    "check_before_each_stage": true,
    "warn_remaining_fraction": 0.20,
    "stop_remaining_fraction_default": 0.05,
    "stop_remaining_fraction_strict": 0.10
  },
  "carbon_gate": {
    "enabled": true,
    "require_human_approval_first_call": true,
    "max_calls_per_problem": 1,
    "max_context_bytes": 32768,
    "auto_retry_count": 0,
    "forbid_fallback_on_failure": true
  },
  "execution": {
    "default_mode": "standard",
    "parallel_design_and_criteria": true,
    "max_remand_per_cause": 2,
    "max_total_remands": 5,
    "default_max_depth": "L2",
    "hard_max_depth": "L4",
    "workspace_isolation": "direct_serial",
    "strict_require_human_p2_approval": true
  },
  "paths": {
    "developer_allowed_globs": ["src/**", "lib/**", "app/**"],
    "official_test_globs": ["tests/**", "test/**"],
    "protected_config_globs": [
      "conftest.py",
      "**/conftest.py",
      "pytest.ini",
      "pyproject.toml",
      "setup.cfg",
      "package.json",
      ".agents/**"
    ]
  },
  "storage": {
    "poteto_home": "~/.poteto",
    "retain_completed_runs_days": 30
  }
}
```

---

## 3. モデル選択および実使用検証フロー（Mermaid）

空文字・空白・`null`・未登録モデル ID を起動前に即遮断し、実行後に `stream-json` の `init.model` と `transcript.jsonl` の `model` フィールドを突き合わせることで、課題 12・16・19 を根絶する。

```mermaid
flowchart TD
    Start["担当起動要求 (role, step_seq)"] --> LoadCfg["config.json から requested_model 解決"]
    LoadCfg --> EmptyChk{"空文字 / 空白 / null か?"}
    EmptyChk -->|"Yes"| FailCfg["起動前拒否 (Exit 2 / 暗黙フォールバック禁止)"]
    EmptyChk -->|"No"| ListChk{"選択モードで起動する必須担当のモデルが agy models 一覧に存在するか?"}
    ListChk -->|"No"| FailUnknown["未知モデル拒否 (Exit 2 / 暗黙フォールバック禁止)"]
    ListChk -->|"Yes"| QuotaChk["agy usage --json 残量確認 (プラン耐性パーサ)"]
    QuotaChk --> QuotaLow{"残量 < 停止しきい値 か?"}
    QuotaLow -->|"Yes"| PauseQ["安全中断 PAUSED_QUOTA (Exit 20 / 再開可能保存)"]
    QuotaLow -->|"No"| Spawn["独立 agy 起動 (--disable-slash-commands --model requested_model --settings ...)"]
    Spawn --> TurnChk{"応答ターンが 1 以上完了したか?"}
    TurnChk -->|"No (0ターン起動/認証失敗)"| FailStart["起動・環境障害として停止 (Exit 1/30 / 改ざん誤認防止)"]
    TurnChk -->|"Yes"| ReadStream["stream-json 受信・init.model と conversation_id 抽出 (非JSON警告行退避)"]
    ReadStream --> ReadTr["brain/conversation_id/.../transcript.jsonl の model 抽出"]
    ReadTr --> MatchChk{"requested == init.model == 全 transcript model か?"}
    MatchChk -->|"No (モデル/Effort不一致または証跡欠損)"| HaltModel["HALTED_INTEGRITY (Exit 11 / 成果物破棄・ロールバック・監査記録)"]
    MatchChk -->|"Yes"| Verified["model_match_status = VERIFIED (成果物受理)"]
```

> **重要区分・プラン耐性**:
> - `agy models` にモデル ID が一覧表示されること（存在確認）と、実際に推論が成功すること（推論確認）は厳密に区別する。
> - `PREFLIGHT` における `agy models` 存在照合は、**選択された実行モードで実際に起動する必須担当（Carbon を除く）のみを対象**とする（空文字・不正構文のバリデーションは全ロール対象）。これにより Free / AI Plus 等の下位プラン環境で Carbon や未使用モデルが一覧になくても `doctor` や利用可能モデルへ差し替えた実行が不当拒否されない。
> - `quick` モードでは所要時間最適化のため、ユーザーが `config.json` のモード別オーバーライドにより軽量モデル（例：`gemini-4-neon-medium` / `gemini-4-hydrogen-high`）を設定可能とする（ただし独立起動・モデル実測検証・不変ハッシュ・構造化テスト実測は一切緩和しない）。

---

## 4. Carbon（Deep Reviewer）起動判定フロー（Mermaid）

Carbon は通常開発フロー（`quick`, `standard`, `strict` の通常経路）では一切起動しない。以下の 9 条件・事前 6 項目・最小コンテキスト・同一問題原則 1 回上限のすべてを満たす例外時のみ起動を検討する。

### 4.1 Carbon 起動検討の 9 条件

1. Neon と Hydrogen が異なる判断を示し、実測証拠だけでは解決できない
2. 重大な設計上の問題
3. 複雑な数学的または統計的問題
4. 重大なデータ整合性の問題
5. 複雑な並行処理や競合状態
6. 重大な障害の根本原因が特定できない
7. 同一原因に対する修正が 2 回失敗した
8. 不可逆的で影響範囲が大きい設計判断
9. 重大なレビュー指摘について判断が分かれる

### 4.2 Carbon 起動前の必須整理 6 項目

1. 解決したい問題（`problem_statement`）
2. すでに確認した事実（`confirmed_facts`）
3. 試した解決策（`attempted_solutions`）
4. 解決できない理由（`why_unresolved`）
5. Carbon に求める判断（`requested_judgment`）
6. 回答を検証する方法（`verification_plan`）

### 4.3 Carbon 起動判定フロー図

```mermaid
flowchart TD
    Req["例外エスカレーション発生 (root_cause_key)"] --> ModeChk{"モードは standard または strict か?"}
    ModeChk -->|"No (quick/audit/doctor)"| DenyMode["起動拒否 (必要なら standard 以上へ昇格)"]
    ModeChk -->|"Yes"| CondChk{"9条件のいずれか1つ以上に該当するか?"}
    CondChk -->|"No"| DenyCond["起動拒否 (通常担当で解決)"]
    CondChk -->|"Yes"| BriefChk{"事前整理6項目すべて非空・構造化済か?"}
    BriefChk -->|"No"| DenyBrief["起動拒否 (6項目完備を要求)"]
    BriefChk -->|"Yes"| CtxChk{"最小コンテキスト基準内か? (32KB以内・無関係全文/秘密情報なし)"}
    CtxChk -->|"No"| DenyCtx["起動拒否 (抜粋圧縮・秘密マスク必須)"]
    CtxChk -->|"Yes"| CountChk{"同一 root_cause_key の既起動回数 == 0 か?"}
    CountChk -->|"No (2回目以降)"| ExApprove{"新規確認済事実 + 人間明示承認あり?"}
    ExApprove -->|"No"| DenyDup["起動拒否 (原則1回制限・人間判断へ)"]
    ExApprove -->|"Yes"| Approval
    CountChk -->|"Yes (初回)"| Approval{"人間承認済 or --allow-carbon-once 許可?"}
    Approval -->|"No"| WaitHuman["一時停止 ESCALATION_REQUIRED (Exit 21 / 人間承認待ち)"]
    Approval -->|"Yes"| RunCarbon["Deep Reviewer 起動 (gemini-4-carbon-high / 自動リトライ0 / 代替禁止)"]
    RunCarbon --> CarbonOK{"推論成功 & モデル検証一致か?"}
    CarbonOK -->|"No (Timeout/Error)"| FailCarbon["暗黙代替禁止・証拠保全し人間判断へ ESCALATION_REQUIRED (Exit 21)"]
    CarbonOK -->|"No (Quota枯渇)"| PauseCarbon["暗黙代替禁止・証拠保全 PAUSED_QUOTA (Exit 20)"]
    CarbonOK -->|"Yes"| VerifyPlan["第6項目の検証方法で独立検証を実施 (Verifier/Challenger)"]
    VerifyPlan --> VerResult{"検証で妥当性を実証できたか?"}
    VerResult -->|"Yes"| Adopt["検証根拠付きで採用 (verification_status = VERIFIED)"]
    VerResult -->|"No"| Reject["検証根拠付きで棄却 (verification_status = REJECTED)"]
```

---

## 5. Quota（利用上限）監視設計（マルチプラン耐性）

- 実測確認済みの `agy usage --json` を開始前および各工程境界で呼び出し、`command.data.groups` から対象モデル系列に該当するバケット群を走査する。
- **プラン別スキーマ耐性（`CHL-08` 対策）**:
  - **個人 Google AI Pro / Ultra**: `gemini-5h` および `gemini-weekly` の `remaining_fraction` の最小値（`min(remaining_fraction)`）を評価する。
  - **Free / AI Plus**: 存在するバケット（週次等）の `remaining_fraction` のみを評価し、5h バケット不在でクラッシュしない。
  - **Google Workspace Team / PAYG / BYOK**: 消費者向け `remaining_fraction` バケットが存在しない場合は `quota_status = "UNAVAILABLE_FOR_PLAN"` を監査ログへ記録し、事前停止せず続行する（実行中に Quota エラーを検知した場合は通常どおり `PAUSED_QUOTA` へ遷移）。`config.json` の `quota.mode`（`"auto"` | `"strict"` | `"disabled"`）で挙動を制御可能とする。
- `remaining_fraction < warn_remaining_fraction`（既定 20%）で警告を監査ログへ記録する。
- `remaining_fraction < stop_remaining_fraction`（既定 5%、`strict` 時は 10%）に達した場合、または担当実行中に利用上限エラーを検知した場合、直ちに新規起動を抑止し、実行済みチェックポイントと全ベースラインハッシュを保存して `PAUSED_QUOTA`（終了コード `20`）で安全停止する（再開手順：[08-state-management.md](./08-state-management.md)）。
