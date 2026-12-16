# 12. リソース管理（タイムアウト・プロセス回収・一時領域GC・同時実行制御）

本章は過去検証で発生した「一時ディレクトリ 1,348 個残存（課題 9）」「孤児プロセス・タイムアウト後子孫プロセス残存（課題 10・15）」「ハッシュ照合中の同時書き込み（課題 18）」「モデル別推論時間差による早すぎるタイムアウト」を根本解決するリソース管理設計を定義する。

---

## 1. 3 区分タイムアウト設計

単一の総タイムアウトでは「起動直後のハング」と「高推論モデル（`xhigh`/`carbon`）の正常な熟考」を区別できない。Python 標準の **`time.monotonic()`**（時刻巻き戻りに影響されない単調増加クロック）と、OS 非依存の **読取スレッド 2 本（stdout/stderr）＋ `queue.Queue`** により、以下 3 区分を並列監視する。

| 区分 | 設定キー | 計測区間 | 検知対象 |
| :---: | :--- | :--- | :--- |
| **1** | `startup_timeout_sec` | プロセス起動 → `stream-json` 初回イベント（`init` 等）受信まで | 認証停止、RO FS 起動失敗、CLI 初期化ハング |
| **2** | `idle_timeout_sec` | 直近の stdout/stderr イベント受信 → 現在時刻（起動完了後） | 通信途絶、ツール応答ハング、デッドロック |
| **3** | `total_timeout_sec` | プロセス起動 → プロセス終了までの総経過時間 | 低速連続出力や無限ツールループによる占有 |

### モデル・担当別の初期既定値（`config.json` で変更可能）

過去の単発測定値（Neon XHigh 約 170s・本 Phase 0 実測 59〜329s、Hydrogen XHigh 約 79s・本 Phase 0 実測 15s〜365s［全20設計書精読 Challenger］、Carbon High 180s タイムアウト）は単発参考値であり一般性能として断定しないが、高推論モデルの正常完了を妨げない余裕を持った初期値を設定し、運用実測に応じて設定ファイルで調整可能とする。

| 対象プロファイル | `startup_timeout_sec` | `idle_timeout_sec` | `total_timeout_sec` |
| :--- | :---: | :---: | :---: |
| `low` / `medium` モデル | 45s | 90s / 120s | 180s / 300s |
| `high` モデル（`Tests`, `Verifier`） | 45s | 180s | 480s |
| `Developer`（`gemini-4-neon-high`・実装＋ビルド確認） | 45s | 240s | 720s |
| `xhigh` モデル（`Lead`, `Architect`, `Criteria`, `Challenger`, `Auditor`） | 45s | 300s | 720s |
| `Deep Reviewer`（`gemini-4-carbon-high`） | 60s | 360s | 720s |
| Python 隔離テスト実行（`test_runner.py`：`config.json` `timeouts.test_runner`） | — | 120s | 300s |

---

## 2. 子孫プロセスの完全終了と回収（課題 10・15 対策）

`agy` ヘッドレスプロセスは内部で `language_server` やサンドボックス内シェル・テストプロセス等の子孫プロセスを生成する。`subprocess.run(..., timeout=...)` では直接の子 PID のみ終了され子孫が孤児化するため、OS 抽象化層 `platform_ops.py` で以下を強制する。

### 2.1 POSIX（Linux / WSL2 / macOS）
1. **独立プロセスグループ起動**: `subprocess.Popen(..., start_new_session=True)` により `pgid = proc.pid` を割り当て、全子孫プロセスへ同一 `pgid` を継承させる。
2. **段階的回収シーケンス**:
   - Step 1: `stdin` パイプを閉じる。
   - Step 2: `os.killpg(pgid, signal.SIGTERM)` を送出し、最大 5.0 秒間 `proc.poll()` と `os.killpg(pgid, 0)` を監視（`ProcessLookupError` で全滅確認）。
   - Step 3: 猶予後も生存があれば `os.killpg(pgid, signal.SIGKILL)` をプロセスグループ全体へ送出。
   - Step 4: `proc.wait(timeout=5.0)` でゾンビプロセスを完全回収し、結果を `audit.ndjson` へ記録。

### 2.2 Windows ネイティブ（v2.1+ 将来拡張範囲：`CHL-16` 整理）
- MVP（v2.0.0）のサポート対象は WSL2 Ubuntu（Linux）の POSIX 実装に限定し、未実測の 64bit Win32 `ctypes` 構造体実装を v2.0.0 へ混入させない（`platform_ops.py` は非 POSIX 環境で明確な `NotImplementedError` を送出する）。
- v2.1+ で Windows ネイティブ実機検証環境が整った段階で、`CreateJobObjectW` ＋ `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` ＋ `CREATE_NEW_PROCESS_GROUP | CREATE_SUSPENDED` → `AssignProcessToJobObject` → `ResumeThread`（フォールバック `taskkill /PID <pid> /T /F`）を実装する。

### 2.3 親中断（`SIGINT` / `SIGTERM`）時の一括回収
- オーケストレータは稼働中の全 `pgid` / `hJob` をスレッドセーフなレジストリに保持し、`SIGINT`/`SIGTERM` または並列実行（`Architect` ∥ `Criteria`）の片側失敗時に共有 `cancel_event` を発火して全アクティブワーカーのプロセスグループを一括回収する。

---

## 3. 一時領域の安全な削除と孤立 GC（課題 9 対策）

v1 で `/tmp` に一時ディレクトリが 1,348 個残存した教訓から、OS 共有 `/tmp` への無秩序な一時ディレクトリ生成を廃止する。

1. **実行単位の集約**: すべての一時作業領域・担当別空 `cwd` は `~/.poteto/runs/<run_id>/tmp/` 配下のみに生成する。
2. **正常完了時の安全削除**: `COMPLETED` / `COMPLETED_WITH_RISK` 遷移直後に `cleanup.py` が以下 3 条件を検証した上で `runs/<run_id>/tmp/` のみを削除する（永続証跡 `state.db`, `audit.ndjson`, `artifacts/`, `evidence/` は保持）：
   - ① `Path.resolve()` が `runs/<run_id>/tmp` 配下であること
   - ② 自身および親経路にシンボリックリンクが含まれないこと
   - ③ `project_root` と一切重複しないこと
3. **異常終了時の保全と明示 GC**:
   - 異常終了時は証拠保全のため `tmp/` を自動削除しない。
   - 古いランや残存 `tmp/` を安全に掃除するため `poteto-v2 cleanup --older-than <days> [--include-failed] [--dry-run]` を提供し、`poteto-v2 doctor` 実行時に残存一時領域数・容量を警告表示する。

---

## 4. 同時実行制御（2 階層ロック＋静止点保証：課題 18 対策）

1. **ワークスペース排他ロック（`~/.poteto/locks/ws_<project_root_sha256_16>.lock`）**:
   - 開発・再開モード（`quick`/`standard`/`strict`/`resume`）は OS カーネル管理の非ブロッキング排他ロック（POSIX `fcntl.flock(LOCK_EX | LOCK_NB)`、※Windows ネイティブ `msvcrt.locking` は v2.1+ 拡張対象）を取得し、同一プロジェクトへの多重起動を即拒否（Exit `30`、稼働中 `pid`/`run_id` 表示）する。
   - 読取専用コマンド（`doctor`/`audit`/`status`）は共有ロック（`LOCK_SH`）で競合なく参照可能。プロセス強制終了時は OS がロックを自動解放するためステールロックによる永久停止が起きない。
2. **ラン単位ロック（`~/.poteto/runs/<run_id>/run.lock`）**: 同一 `run_id` に対する多重 `resume` や `cleanup` 競合を防止する。
3. **静止点アサート（Quiescence）**: 5 時点ハッシュ照合、テスト実行、書込担当起動、最終監査の直前にアクティブ子プロセス数 `== 0` をコード上でアサートし、照合中の同時書き込みを構造的に排除する。
