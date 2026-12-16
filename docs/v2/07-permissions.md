# 07. 権限分離とセキュリティ設計

本章は 4 層権限制御モデル、全 9 担当の権限マトリクス、親/子二段サンドボックス問題の解決設計、および認証情報保護仕様を定義する。

---

## 1. 4 層防御アーキテクチャ

プロンプトによる行動抑制のみでは AI の誤操作や逸脱を防げない（v1 課題 1・2）。v2 では以下 4 層の機械的防御を重ねる。

1. **第 1 層: 役割別 `--settings`（`permissions.allow` / `deny`）**
   - 実測確認済み（[18-technical-investigation.md](./18-technical-investigation.md)）の `agy --settings <path>` 機能により、セッションごとに一時生成した権限ポリシーを注入する。`agy` の権限エンジンは **`Deny > Ask > Allow`** の厳格優先順位で評価し、禁止パスへの書込を `Permission denied` で即座に拒否する。
   - あわせて `toolPermission: "request-review"`（非対話実行時は未許可アクションをソフト拒否）と `--disable-slash-commands` を組み合わせ、`--dangerously-skip-permissions` は原則使用しない。
2. **第 2 層: OS 端末サンドボックス（`--sandbox` / `enableTerminalSandbox: true`）**
   - 各子 `agy` プロセスの `run_command` は OS ネイティブサンドボックス（Linux/WSL2: 名前空間、macOS: `sandbox-exec`、Windows: AppContainer）内で実行され、外部ネットワーク遮断・`~/.ssh` / `~/.git-credentials` / `.env` の自動保護・`deny` パスへのアクセス遮断がカーネルレベルで適用される。
3. **第 3 層: 担当別 `cwd` 隔離と再帰起動禁止**
   - 読取専用担当は空ディレクトリを `cwd` とし、全子プロセスへ `POTETO_ROLE_SESSION=1` を注入。さらに子担当からの再委任（`invoke_subagent`, `define_subagent`, `run_workflow`, `swarm`）をプロンプト規約・カスタムエージェント `tools` 制限（Phase 2 実測確認後適用）および `stream-json` の `subagent_info` 監査検知で禁止する。
4. **第 4 層: Python 事後検証（5 時点（6 チェックポイント）SHA-256 ＆ 変更パス監査）**
   - 万一 `edit_file` や許可されたビルド/確認用シェルコマンド経由の迂回書込が試みられても、子プロセス終了直後の静止点で Python がベースライン SHA-256 と `git status --porcelain`（非 Git 時はディレクトリツリー差分）を検査する。特に `Developer` による `paths.official_test_globs` 内への新規ファイル作成、および `paths.protected_config_globs`（`conftest.py`, `pytest.ini`, `pyproject.toml`, `package.json`, `.agents/**` 等）の変更・追加を機械的に禁止し、違反検知時は即座に `HALTED_INTEGRITY`（終了コード `10`）で停止・ロールバックする。
   - あわせて、`test_runner.py` による正式テストの実行自体も未検証の製品コードを実行する境界となるため、ホスト権限の無防備な実行を禁止し、`POTETO_HOME` 変数の除去・専用一時出力ディレクトリ（または pipe）経由のレポート取得・Linux 名前空間/最小環境での隔離実行により、`state.db` や `audit.ndjson`・JUnit XML への製品コードからの改ざん（`CHL-01`）を防御する。

---

## 2. 担当ごとの権限表

| 担当 | 読取許可範囲（`read_file` Allow） | 書込許可範囲（`write_file` Allow） | 明示的禁止範囲（`deny`） | コマンド実行（`command`） | 外部ネット | 再帰起動 |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **Lead** | 原要求、確定済み公式成果物、公開リポジトリ概要 | `runs/<id>/artifacts/01_lead_spec/`, `14_final_report/` のみ | プロジェクト全域への `write_file`、`command(*)`、認証パス | **禁止** | 禁止 | 禁止 |
| **Architect** | 確定要求仕様、対象プロジェクト（読取専用） | `runs/<id>/artifacts/03_architect_design/` のみ | プロジェクト全域への `write_file`、`05_criteria/` 読取、`command(*)` | **禁止** | 禁止 | 禁止 |
| **Criteria** | 原要求、確定要求仕様、環境実測事実のみ | `runs/<id>/artifacts/05_criteria/` のみ | **プロジェクト全域への `write_file`、`03_architect_design/` 読取、新規実装コード読取、`command(*)`** | **禁止** | 禁止 | 禁止 |
| **Tests** | 確定受入条件、確定要求仕様、公開 I/F、既存テスト | 指定テストディレクトリ（`official_test_globs`）、テストデータ、`06_test_plan/` | **製品コード領域・`<project>/.agents/`・`protected_config_globs` の `write_file`**、受入条件・設計書・`~/.poteto/runs/` 状態 DB、危険コマンド | 構文/テスト収集確認のみ（サンドボックス内限定 Allow） | 禁止 | 禁止 |
| **Developer** | 確定仕様、設計書、製品コード、失敗レポート（契約確認用テスト読取可） | **指定製品コード領域（`developer_allowed_globs`）のみ**、`08_dev_summary/` | **受入条件・テスト計画・正式テスト・テストデータ・テスト収集設定（`conftest.py`/`pytest.ini`/`pyproject.toml` 等）・設計書・`.git`・`<project>/.agents/`・`~/.poteto`・プロジェクト外の `write_file`** | ビルド・単体確認コマンドのみ（サンドボックス内限定 Allow＋事後差分全検査） | 禁止 | 禁止 |
| **Challenger** | 全管理成果物、正式テスト、製品コード、実行ログ | `runs/<id>/artifacts/10_challenger_findings/` のみ | プロジェクト全域の `write_file`、`.poteto` 状態 DB 書込 | 原則禁止（隔離 worktree 内での再現検証のみ限定許可） | 禁止 | 禁止 |
| **Verifier** | 受入条件、テスト計画、正式テスト、製品コード、Python テスト出力 | `runs/<id>/artifacts/09_verifier_results/` のみ | **製品コード・正式テスト・受入条件・テストデータの `write_file`** | 読取専用の実利用経路検証コマンドのみ（サンドボックス内） | 禁止 | 禁止 |
| **Auditor** | 全 10 種成果物、SQLite 読取、`audit.ndjson`、`invocations/`、`transcript.jsonl` | `runs/<id>/artifacts/13_auditor_report/` のみ | **プロジェクト全域および過去証跡の `write_file`、`command(*)`** | **禁止** | 禁止 | 禁止 |
| **Deep Reviewer** | 最小コンテキストバンドル（32KB 以内）のみ | `runs/<id>/artifacts/carbon_review/` のみ | **プロジェクト全域への `read_file`/`write_file`、`command(*)`** | **禁止** | 禁止 | 禁止 |

---

## 3. 親/子二段サンドボックス問題の解決設計（課題 13・14 対策）

実環境技術調査（[18-technical-investigation.md](./18-technical-investigation.md)）で、親 `agy` の端末サンドボックス内（`BypassSandbox: false`）から子 `agy` を起動すると、以下 2 点により初期化が即失敗することを確認した。

1. `~/.gemini/antigravity-cli/installation_id` や `log/` への書き込みが `read-only file system` で失敗する（課題 14）。
2. サンドボックス内のネットワーク名前空間遮断により Antigravity バックエンドへの TCP ソケット生成が拒否される（課題 13）。

### 解決アーキテクチャ（二段分離）
- **親層（Python オーケストレータ）**:
  - 正規経路は WSL2 / ホストシェルからの直接実行（`poteto-v2 run ...`）、または `/poteto-mode-v2` スキル経由でユーザー明示承認済みのホスト権限コマンドとして起動する。
  - オーケストレータ起動直後のプリフライトで、`~/.gemini/antigravity-cli/installation_id` へのアクセスと `agy login --status` の疎通を確認する。親サンドボックス内に閉じ込められていることを検知した場合は、回避ハックや無言ハングを行わず、明確な診断メッセージと対処手順を出力して **終了コード `30`** で即終了する。
- **子層（各担当の独立 `agy` プロセス）**:
  - 親オーケストレータから起動された各子 `agy` 自体は `agy` の正規認証・バックエンド通信を行いつつ、**子 `agy` 自身が `--sandbox` と役割別 `--settings` を適用する**ことで、AI 担当が実行するファイル操作・シェルコマンドを厳密に封じ込める。

---

## 4. 認証情報保護・プロジェクト外変更防止

1. **認証・秘密ファイルの絶対非接触**:
   - `~/.gemini/antigravity-cli/antigravity-oauth-token`、`~/.git-credentials`、`~/.ssh/`、`~/.aws/`、`.env` を読み取り・コピー・ログ出力の対象外とし、全役割の `permissions.deny` に共通保護ルールとして自動挿入する。
2. **秘密情報マスクフィルタ（`audit_log.py` / `context_builder.py`）**:
   - 監査ログ、プロンプト記録、エラー出力、Carbon 入力バンドルの保存前に、Bearer トークン、`ghp_`/`github_pat_`、`AIza`、`sk-`、パスワード URI 形式（`https://user:pass@`）を正規表現で `[REDACTED]` 置換する。
3. **パス境界検証とシンボリックリンク拒否**:
   - Python 側のすべてのファイル読み書き・インストール・一時削除は `Path.resolve(strict=False)` と `os.path.islink()` で親経路を含め検証し、`project_root` または `~/.poteto/runs/<run_id>/` の境界外へのアクセスおよびシンボリックリンク追従を全面拒否する。
4. **既存 v1 スキルの絶対保護**:
   - `~/.agents/skills/poteto-mode` および既存プロジェクト内の `.agents/skills/poteto-mode`（例：`/mnt/c/docker/work/.agents/skills/poteto-mode`）を含む `<project>/.agents/` 一帯を全開発ロールの既定 `deny`・保護対象として認識し、一切の変更・削除を行わない。
