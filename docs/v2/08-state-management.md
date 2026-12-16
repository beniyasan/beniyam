# 08. 状態管理・監査ログ・中断再開設計

本章は実行単位の状態永続化構造、SQLite（WAL）スキーマ、ハッシュチェーン付き監査ログ仕様と実行ログサンプル、および整合性検証付き中断・再開（`resume`）プロトコルを定義する。

---

## 1. ディレクトリ構造と WSL2 DrvFS/9P 回避方針

WSL2 主利用環境では対象プロジェクトが `/mnt/c/...`（Windows NTFS の 9P / DrvFS マウント）に置かれることが多い。DrvFS 上では POSIX 権限（`0700`/`0600`）が効かず、さらに SQLite WAL の `-shm` メモリマップロックが不安定化するリスクがある。また、対象リポジトリの `git status` を汚染しないためにも、**すべての実行状態・DB・監査ログ・一時領域はネイティブ FS 上の `~/.poteto/`（`POTETO_HOME` で変更可、作成権限 `0700`）へ配置する**。

### 1.1 `run_id` 採番規約（結果取り違え防止）
- 形式: `YYYYMMDDTHHMMSSZ_<8文字暗号学的ランダムhex>`（例：`20261216T123500Z_9a4f2c1e`）
- `runs` テーブルに `project_root` と `project_root_sha256` を必須保存し、別プロジェクトや別実行の成果物・再開要求との取り違えを機械防止する。

### 1.2 `~/.poteto/` ディレクトリ構造

```text
~/.poteto/                                       # 0700 (ネイティブFS)
├── config.json                                  # 0600 ユーザー設定
├── locks/                                       # 0700 プロジェクト単位排他ロック
│   └── ws_<project_root_sha256_16>.lock         # flock/msvcrt ロック + {pid, run_id, started_at}
└── runs/                                        # 0700 実行単位隔離ストア
    └── <run_id>/
        ├── run.lock                             # ラン単位排他ロック (多重resume/cleanup防止)
        ├── state.db                             # 0600 SQLite (WAL / DrvFS検知時DELETEフォールバック)
        ├── run_summary.json                     # 0600 状態遷移ごとに自動投影する人間可読サマリ
        ├── audit.ndjson                         # 0600 追記専用ハッシュチェーン監査ログ
        ├── config_snapshot.json                 # 0600 実行開始時の確定設定スナップショット
        ├── artifacts/                           # 10種管理成果物の不変アーカイブ
        │   ├── 00_raw_requirement/
        │   ├── 01_lead_spec/
        │   ├── 03_architect_design/
        │   ├── 05_criteria/
        │   ├── 06_test_plan/
        │   ├── 08_dev_summary/
        │   ├── 09_verifier_results/
        │   ├── 10_challenger_findings/
        │   ├── carbon_review/
        │   ├── 13_auditor_report/
        │   └── 14_final_report/
        ├── invocations/                         # 担当起動ごとの一次証跡
        │   └── <step_seq>_<role>_a<attempt>/
        │       ├── manifest.json                # 渡した参照許可一覧と各SHA-256
        │       ├── settings.json                # 適用した --settings 内容
        │       ├── prompt.txt                   # LF正規化・マスク済プロンプト
        │       ├── stream.ndjson                # agy stream-json 生ログ
        │       ├── stderr.log                   # 標準エラー
        │       └── model_verify.json            # requested / init / transcript 3者照合
        ├── evidence/                            # 証拠保全ストア (テストXML・異常終了凍結)
        │   ├── test_runs/
        │   └── incidents/
        └── tmp/                                 # 専用一時作業領域 (正常完了時のみ安全削除)
```

---

## 2. SQLite スキーマと不変トリガ（`state.db`）

接続時に `PRAGMA foreign_keys = ON; PRAGMA busy_timeout = 5000; PRAGMA synchronous = FULL;` を強制し、ネイティブ FS 確認時は `PRAGMA journal_mode = WAL;`、DrvFS/9P/NFS 検知時は `PRAGMA journal_mode = DELETE;` へ安全フォールバックする。

```sql
CREATE TABLE runs (
    run_id                TEXT PRIMARY KEY,
    schema_version        INTEGER NOT NULL DEFAULT 2,
    project_root          TEXT NOT NULL,
    project_root_sha256   TEXT NOT NULL,
    mode                  TEXT NOT NULL CHECK (mode IN ('quick','standard','strict','audit','doctor')),
    max_depth             TEXT NOT NULL CHECK (max_depth IN ('L1','L2','L3','L4')),
    status                TEXT NOT NULL CHECK (status IN (
                              'RUNNING','COMPLETED','COMPLETED_WITH_RISK',
                              'PAUSED_QUOTA','PAUSED_USER','HALTED_INTEGRITY',
                              'ESCALATION_REQUIRED','AUDIT_FAILED','FAILED'
                          )),
    current_state         TEXT NOT NULL,
    architect_branch_stat TEXT NOT NULL DEFAULT 'PENDING' CHECK (architect_branch_stat IN ('PENDING','DONE','FAILED','SKIPPED')),
    criteria_branch_stat  TEXT NOT NULL DEFAULT 'PENDING' CHECK (criteria_branch_stat IN ('PENDING','DONE','FAILED')),
    total_remands         INTEGER NOT NULL DEFAULT 0 CHECK (total_remands >= 0),
    human_p2_approved     INTEGER NOT NULL DEFAULT 0 CHECK (human_p2_approved IN (0,1)),
    config_sha256         TEXT NOT NULL,
    audit_chain_head      TEXT NOT NULL,
    created_at            TEXT NOT NULL,
    updated_at            TEXT NOT NULL,
    finished_at           TEXT
);

CREATE TABLE state_transitions (
    transition_id         INTEGER PRIMARY KEY AUTOINCREMENT,
    run_id                TEXT NOT NULL REFERENCES runs(run_id),
    seq                   INTEGER NOT NULL,
    from_state            TEXT NOT NULL,
    to_state              TEXT NOT NULL,
    guard_summary_json    TEXT NOT NULL,
    reason                TEXT NOT NULL,
    created_at            TEXT NOT NULL,
    UNIQUE (run_id, seq)
);

CREATE TABLE agent_invocations (
    invocation_id         TEXT PRIMARY KEY,
    run_id                TEXT NOT NULL REFERENCES runs(run_id),
    step_seq              INTEGER NOT NULL,
    stage_name            TEXT NOT NULL,
    role                  TEXT NOT NULL CHECK (role IN (
                              'Lead','Architect','Criteria','Tests',
                              'Developer','Challenger','Verifier','Auditor','Deep Reviewer'
                          )),
    attempt_no            INTEGER NOT NULL CHECK (attempt_no >= 1),
    requested_model       TEXT NOT NULL CHECK (length(trim(requested_model)) > 0),
    stream_init_model     TEXT,
    transcript_model      TEXT,
    model_match_status    TEXT NOT NULL CHECK (model_match_status IN ('PENDING','VERIFIED','MISMATCH','UNOBSERVED')),
    conversation_id       TEXT,
    transcript_path       TEXT,
    settings_sha256       TEXT NOT NULL,
    sandbox_enabled       INTEGER NOT NULL CHECK (sandbox_enabled IN (0,1)),
    timeout_kind          TEXT NOT NULL DEFAULT 'NONE' CHECK (timeout_kind IN ('NONE','STARTUP','IDLE','TOTAL')),
    status                TEXT NOT NULL CHECK (status IN ('RUNNING','SUCCEEDED','FAILED','TIMED_OUT','INTERRUPTED','QUOTA_EXCEEDED')),
    exit_code             INTEGER,
    usage_json            TEXT,
    started_at            TEXT NOT NULL,
    first_event_at        TEXT,
    last_event_at         TEXT,
    finished_at           TEXT,
    UNIQUE (run_id, step_seq, role, attempt_no),
    UNIQUE (run_id, conversation_id)
);

CREATE TABLE artifacts (
    artifact_id           TEXT PRIMARY KEY,
    run_id                TEXT NOT NULL REFERENCES runs(run_id),
    artifact_type         TEXT NOT NULL CHECK (artifact_type IN (
                              'RAW_REQUIREMENT','CONFIRMED_SPEC','DESIGN_DOC',
                              'ACCEPTANCE_CRITERIA','TEST_PLAN','OFFICIAL_TEST_CODE',
                              'TEST_DATA','TEST_COLLECTION_CONFIG','TEST_RESULT',
                              'CHALLENGE_RESULT','AUDIT_RESULT',
                              'DEV_SUMMARY','CARBON_REVIEW','FINAL_REPORT'
                          )),
    is_managed_10         INTEGER NOT NULL DEFAULT 1 CHECK (is_managed_10 IN (0,1)),
    logical_path          TEXT NOT NULL,
    stored_path           TEXT NOT NULL,
    version_no            INTEGER NOT NULL CHECK (version_no >= 1),
    creator_role          TEXT NOT NULL,
    creator_invocation_id TEXT REFERENCES agent_invocations(invocation_id),
    is_baseline_locked    INTEGER NOT NULL DEFAULT 0 CHECK (is_baseline_locked IN (0,1)),
    superseded_by_change  TEXT,
    is_binary             INTEGER NOT NULL CHECK (is_binary IN (0,1)),
    raw_sha256            TEXT NOT NULL,
    normalized_lf_sha256  TEXT,
    byte_size             INTEGER NOT NULL CHECK (byte_size >= 0),
    created_at            TEXT NOT NULL,
    UNIQUE (run_id, artifact_type, logical_path, version_no)
);

CREATE TABLE hash_verifications (
    verification_id       INTEGER PRIMARY KEY AUTOINCREMENT,
    run_id                TEXT NOT NULL REFERENCES runs(run_id),
    checkpoint            TEXT NOT NULL CHECK (checkpoint IN (
                              'PRE_IMPL_LOCK','POST_IMPL','PRE_REWORK',
                              'POST_REWORK','POST_FINAL_VERIFY','FINAL_AUDIT'
                          )),
    artifact_id           TEXT NOT NULL REFERENCES artifacts(artifact_id),
    expected_raw_sha256   TEXT NOT NULL,
    actual_raw_sha256     TEXT,
    expected_lf_sha256    TEXT,
    actual_lf_sha256      TEXT,
    result                TEXT NOT NULL CHECK (result IN (
                              'MATCH','LINE_ENDING_DRIFT','CONTENT_TAMPERED','MISSING','UNREADABLE'
                          )),
    verified_at           TEXT NOT NULL
);

CREATE TABLE change_requests (
    change_id             TEXT PRIMARY KEY,
    run_id                TEXT NOT NULL REFERENCES runs(run_id),
    old_artifact_id       TEXT NOT NULL REFERENCES artifacts(artifact_id),
    new_artifact_id       TEXT NOT NULL REFERENCES artifacts(artifact_id),
    reason                TEXT NOT NULL CHECK (length(trim(reason)) > 0),
    changer_role          TEXT NOT NULL CHECK (changer_role IN ('Criteria','Tests','Human')),
    change_summary        TEXT NOT NULL CHECK (length(trim(change_summary)) > 0),
    relaxes_criteria      INTEGER NOT NULL CHECK (relaxes_criteria IN (0,1)),
    approver              TEXT NOT NULL CHECK (approver LIKE 'human:%' AND length(trim(approver)) > 6),
    before_raw_sha256     TEXT NOT NULL,
    after_raw_sha256      TEXT NOT NULL,
    impact_scope          TEXT NOT NULL CHECK (length(trim(impact_scope)) > 0),
    rerun_targets_json    TEXT NOT NULL CHECK (length(trim(rerun_targets_json)) > 2),
    created_at            TEXT NOT NULL
);

CREATE TABLE test_runs (
    test_run_id           TEXT PRIMARY KEY,
    run_id                TEXT NOT NULL REFERENCES runs(run_id),
    change_id             TEXT REFERENCES change_requests(change_id),
    stage_name            TEXT NOT NULL,
    phase                 TEXT NOT NULL CHECK (phase IN ('pre_fix_red','post_fix_green','regression','smoke')),
    runner_adapter        TEXT NOT NULL,
    command_argv_json     TEXT NOT NULL,
    exit_code             INTEGER NOT NULL,
    collected_count       INTEGER NOT NULL CHECK (collected_count >= 0),
    executed_count        INTEGER NOT NULL CHECK (executed_count >= 0),
    passed_count          INTEGER NOT NULL CHECK (passed_count >= 0),
    failed_count          INTEGER NOT NULL CHECK (failed_count >= 0),
    error_count           INTEGER NOT NULL CHECK (error_count >= 0),
    skipped_count         INTEGER NOT NULL CHECK (skipped_count >= 0),
    unauthorized_skipped  INTEGER NOT NULL CHECK (unauthorized_skipped >= 0),
    executed_test_ids_json TEXT NOT NULL DEFAULT '[]',
    missing_tests_json    TEXT NOT NULL DEFAULT '[]',
    ast_sanity_passed     INTEGER NOT NULL DEFAULT 1 CHECK (ast_sanity_passed IN (0,1)),
    dynamic_execution     INTEGER NOT NULL CHECK (dynamic_execution IN (0,1)),
    report_sha256         TEXT,
    verdict               TEXT NOT NULL CHECK (verdict IN (
                              'PASS','FAIL_EXIT','FAIL_ASSERT','FAIL_ERROR',
                              'FAIL_UNAPPROVED_SKIP','FAIL_ZERO_TESTS','FAIL_MISSING_RED',
                              'FAIL_AST_EMPTY_TEST','FAIL_HASH_MISMATCH'
                          )),
    started_at            TEXT NOT NULL,
    finished_at           TEXT NOT NULL
);

CREATE TABLE findings (
    finding_id            TEXT PRIMARY KEY,
    run_id                TEXT NOT NULL REFERENCES runs(run_id),
    source_role           TEXT NOT NULL,
    source_invocation_id  TEXT NOT NULL REFERENCES agent_invocations(invocation_id),
    classification        TEXT NOT NULL CHECK (classification IN (
                              'HYPOTHESIS','REPRODUCED','NOT_REPRODUCED','OUT_OF_SCOPE','TEST_FAILURE','AUDIT_ISSUE'
                          )),
    initial_severity      TEXT NOT NULL CHECK (initial_severity IN ('P0','P1','P2','P3','P4')),
    current_severity      TEXT NOT NULL CHECK (current_severity IN ('P0','P1','P2','P3','P4')),
    root_cause_key        TEXT NOT NULL,
    rework_attempts       INTEGER NOT NULL DEFAULT 0 CHECK (rework_attempts >= 0),
    status                TEXT NOT NULL CHECK (status IN (
                              'OPEN','IN_REWORK','FIXED_UNVERIFIED','RESOLVED','ACCEPTED_WITH_RISK','OUT_OF_SCOPE'
                          )),
    summary               TEXT NOT NULL,
    residual_risk_note    TEXT,
    resolution_invocation_id TEXT REFERENCES agent_invocations(invocation_id),
    created_at            TEXT NOT NULL,
    updated_at            TEXT NOT NULL
);

CREATE TABLE finding_events (
    event_id              INTEGER PRIMARY KEY AUTOINCREMENT,
    finding_id            TEXT NOT NULL REFERENCES findings(finding_id),
    actor_role            TEXT NOT NULL,
    old_severity          TEXT NOT NULL,
    new_severity          TEXT NOT NULL,
    old_status            TEXT NOT NULL,
    new_status            TEXT NOT NULL,
    justification         TEXT NOT NULL,
    created_at            TEXT NOT NULL
);

CREATE TABLE carbon_escalations (
    escalation_id         TEXT PRIMARY KEY,
    run_id                TEXT NOT NULL REFERENCES runs(run_id),
    root_cause_key        TEXT NOT NULL,
    call_seq              INTEGER NOT NULL CHECK (call_seq >= 1),
    trigger_conditions_json TEXT NOT NULL CHECK (length(trim(trigger_conditions_json)) > 2),
    problem_statement     TEXT NOT NULL CHECK (length(trim(problem_statement)) > 0),
    confirmed_facts       TEXT NOT NULL CHECK (length(trim(confirmed_facts)) > 0),
    attempted_solutions   TEXT NOT NULL CHECK (length(trim(attempted_solutions)) > 0),
    why_unresolved        TEXT NOT NULL CHECK (length(trim(why_unresolved)) > 0),
    requested_judgment    TEXT NOT NULL CHECK (length(trim(requested_judgment)) > 0),
    verification_plan     TEXT NOT NULL CHECK (length(trim(verification_plan)) > 0),
    human_approver        TEXT,
    new_facts_summary     TEXT,
    invocation_id         TEXT REFERENCES agent_invocations(invocation_id),
    verification_status   TEXT NOT NULL DEFAULT 'PENDING' CHECK (verification_status IN ('PENDING','VERIFIED','REJECTED')),
    created_at            TEXT NOT NULL,
    CHECK (call_seq = 1 OR (human_approver LIKE 'human:%' AND length(trim(COALESCE(new_facts_summary,''))) > 0)),
    UNIQUE (run_id, root_cause_key, call_seq)
);

-- 全5追記専用テーブルの不変トリガ（UPDATE / DELETE 全面禁止）
CREATE TRIGGER trg_immutable_state_transitions_upd BEFORE UPDATE ON state_transitions
BEGIN SELECT RAISE(ABORT, 'state_transitions is immutable'); END;
CREATE TRIGGER trg_immutable_state_transitions_del BEFORE DELETE ON state_transitions
BEGIN SELECT RAISE(ABORT, 'state_transitions is immutable'); END;

CREATE TRIGGER trg_immutable_hash_verifications_upd BEFORE UPDATE ON hash_verifications
BEGIN SELECT RAISE(ABORT, 'hash_verifications is immutable'); END;
CREATE TRIGGER trg_immutable_hash_verifications_del BEFORE DELETE ON hash_verifications
BEGIN SELECT RAISE(ABORT, 'hash_verifications is immutable'); END;

CREATE TRIGGER trg_immutable_change_requests_upd BEFORE UPDATE ON change_requests
BEGIN SELECT RAISE(ABORT, 'change_requests is immutable'); END;
CREATE TRIGGER trg_immutable_change_requests_del BEFORE DELETE ON change_requests
BEGIN SELECT RAISE(ABORT, 'change_requests is immutable'); END;

CREATE TRIGGER trg_immutable_finding_events_upd BEFORE UPDATE ON finding_events
BEGIN SELECT RAISE(ABORT, 'finding_events is immutable'); END;
CREATE TRIGGER trg_immutable_finding_events_del BEFORE DELETE ON finding_events
BEGIN SELECT RAISE(ABORT, 'finding_events is immutable'); END;

CREATE TRIGGER trg_immutable_test_runs_upd BEFORE UPDATE ON test_runs
BEGIN SELECT RAISE(ABORT, 'test_runs is immutable'); END;
CREATE TRIGGER trg_immutable_test_runs_del BEFORE DELETE ON test_runs
BEGIN SELECT RAISE(ABORT, 'test_runs is immutable'); END;

-- 基準ロック済み artifacts のハッシュ改変・削除・無断ロック解除禁止トリガ
CREATE TRIGGER trg_protect_locked_artifacts_del BEFORE DELETE ON artifacts
WHEN OLD.is_baseline_locked = 1
BEGIN SELECT RAISE(ABORT, 'locked baseline artifact cannot be deleted'); END;
CREATE TRIGGER trg_protect_locked_artifacts_upd BEFORE UPDATE ON artifacts
WHEN OLD.is_baseline_locked = 1 AND (
    NEW.raw_sha256 <> OLD.raw_sha256 OR
    NEW.is_baseline_locked <> 1 OR
    NEW.logical_path <> OLD.logical_path OR
    NEW.version_no <> OLD.version_no
)
BEGIN SELECT RAISE(ABORT, 'locked baseline artifact digest/identity is immutable'); END;

-- findings の削除禁止、P0/P1 重大度引き下げ禁止、および検証証跡なしクローズ禁止トリガ
CREATE TRIGGER trg_no_delete_findings BEFORE DELETE ON findings
BEGIN SELECT RAISE(ABORT, 'findings cannot be deleted'); END;
CREATE TRIGGER trg_no_downgrade_p0_p1 BEFORE UPDATE OF current_severity ON findings
WHEN OLD.current_severity IN ('P0','P1') AND NEW.current_severity IN ('P2','P3','P4')
BEGIN SELECT RAISE(ABORT, 'Downgrading P0/P1 severity is prohibited'); END;
CREATE TRIGGER trg_require_evidence_close_p0_p1 BEFORE UPDATE OF status ON findings
WHEN OLD.current_severity IN ('P0','P1')
 AND NEW.status IN ('RESOLVED','OUT_OF_SCOPE','ACCEPTED_WITH_RISK')
 AND (NEW.resolution_invocation_id IS NULL OR NEW.status = 'ACCEPTED_WITH_RISK')
BEGIN SELECT RAISE(ABORT, 'P0/P1 cannot be accepted with risk or closed without independent resolution_invocation_id'); END;
```

---

## 3. ハッシュチェーン付き監査ログと実行ログのサンプル（`audit.ndjson`）

各レコードは正規化 JSON（キーソート・UTF-8・LF 終端）で追記し、`prev_hash`（初回は `"GENESIS"`）を含めて `entry_hash = SHA256(entry_without_entry_hash)` を算出、`fsync` 後に SQLite `runs.audit_chain_head` へ同期する。

```json
{"entry_hash":"4a8f1e...01","event_type":"RUN_STARTED","payload":{"agy_version":"1.5.32","max_depth":"L2","mode":"strict","project_root":"/mnt/c/docker/sample-app","quota_5h":0.916,"quota_weekly":0.973},"prev_hash":"GENESIS","run_id":"20261216T123500Z_9a4f2c1e","seq":1,"timestamp_utc":"2026-12-16T12:35:00Z"}
{"entry_hash":"7c2b90...02","event_type":"AGENT_FINISHED","payload":{"conversation_id":"0f14db14-9d3b-4a46-8a57-4bce173cb64c","duration_sec":118.4,"model_match_status":"VERIFIED","requested_model":"gemini-4-neon-xhigh","role":"Criteria","stream_init_model":"gemini-4-neon-xhigh","transcript_model":"gemini-4-neon-xhigh","usage":{"input_tokens":14210,"output_tokens":3810,"thinking_tokens":2950}},"prev_hash":"4a8f1e...01","run_id":"20261216T123500Z_9a4f2c1e","seq":2,"timestamp_utc":"2026-12-16T12:36:58Z"}
{"entry_hash":"9d5e11...03","event_type":"HASH_VERIFIED","payload":{"artifact_count":6,"checkpoint":"PRE_IMPL_LOCK","mismatches":0,"result":"MATCH"},"prev_hash":"7c2b90...02","run_id":"20261216T123500Z_9a4f2c1e","seq":3,"timestamp_utc":"2026-12-16T12:40:12Z"}
{"entry_hash":"1f0a88...04","event_type":"HASH_VERIFIED","payload":{"artifact_count":6,"checkpoint":"POST_IMPL","mismatches":0,"result":"MATCH"},"prev_hash":"9d5e11...03","run_id":"20261216T123500Z_9a4f2c1e","seq":4,"timestamp_utc":"2026-12-16T12:44:05Z"}
{"entry_hash":"e3b402...05","event_type":"TEST_RUN_COMPLETED","payload":{"collected":24,"dynamic_execution":true,"executed":24,"exit_code":0,"failed":0,"passed":24,"phase":"post_fix_green","pre_fix_red_verified":true,"skipped":0,"unauthorized_skipped":0,"verdict":"PASS"},"prev_hash":"1f0a88...04","run_id":"20261216T123500Z_9a4f2c1e","seq":5,"timestamp_utc":"2026-12-16T12:44:19Z"}
{"entry_hash":"b6c771...06","event_type":"RUN_COMPLETED","payload":{"auditor_verdict":"PASS","carbon_invocations":0,"open_p0":0,"open_p1":0,"open_p2":0,"status":"COMPLETED"},"prev_hash":"e3b402...05","run_id":"20261216T123500Z_9a4f2c1e","seq":6,"timestamp_utc":"2026-12-16T12:48:30Z"}
```

---

## 4. 中断・再開（`poteto-v2 resume <run_id>`）と陳腐化検証の無効化

中断要因（Quota 枯渇 `PAUSED_QUOTA`、人間承認待ち `ESCALATION_REQUIRED`、`SIGINT`/`SIGTERM` `PAUSED_USER`、プロセス異常終了）からの再開時は、以下の決定論的手順を必ず実行する。

1. **排他ロック取得**: ワークスペースロックとランロックの双方を取得。
2. **監査ログチェーン検証**: `audit.ndjson` 全行の `prev_hash`/`entry_hash` と `runs.audit_chain_head` の一致を検証（1バイトでも破損していれば再開拒否 `Exit 10`）。
3. **固定ベースライン再照合**: 各 `(artifact_type, logical_path)` の最新有効版（`is_baseline_locked = 1` かつ `superseded_by_change IS NULL`）について生バイト `raw_sha256` を現行ディスクと照合する。中断中に外部改変があった場合は **即座に再開拒否（`HALTED_INTEGRITY` / `Exit 10`）** し、自動ハッシュ更新を禁止する。なお WSL2 `/mnt/c` 環境等で `LINE_ENDING_DRIFT`（改行コードのみ変化）が発生した場合は、ユーザーが改行を元へ戻して再実行するか、`--ack-line-ending-restore` で不変控え（`artifacts/`）から元の生バイトを復元検証した上で再開する手順を提供する。
4. **製品コード差分の陳腐化検知と並列ブランチ再開**: 中断後に製品コードへ変更が加えられていた場合、変更以前の `TEST_RESULT`・`CHALLENGE_RESULT`・`AUDIT_RESULT` を自動的に陳腐化（`STALE`）扱いとし、照合点 2（`POST_IMPL_HASH_CHECK`）→ `VERIFY_TEST` 以降を再実行させる。`DESIGN_CRITERIA_PARALLEL` 中断時は `architect_branch_stat` / `criteria_branch_stat` を参照し、未完了ブランチのみ再実行する。
5. **クリーンステップ再起動と人間承認フラグ**: 未完了だったステップを新しい `attempt_no`（新規 `conversation_id`）で再開する。`ESCALATION_REQUIRED` からの再開時は `--approve-carbon` / `--approve-p2-risk` 等の明示承認フラグを検証して監査ログへ記録する。
