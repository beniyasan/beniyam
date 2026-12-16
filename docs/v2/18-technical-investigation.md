# 18. 技術調査レポート（事実・実測・推論・仮定・未確認事項の厳密区分）

本章は Poteto Mode v2 の設計前提を確定するために実環境で実施した技術調査、公式ドキュメント確認、および独立 **Verifier（`gemini-4-hydrogen-high`、`conv: ad3b514d-c005-4456-8e27-72a737edfc26`）** による照合結果を記録する。

> **ラベル定義**:
> - **`[事実]`**: リポジトリ一次ファイル・公式ドキュメント・ツールスキーマから直接確認した仕様
> - **`[実測]`**: 本実行環境でコマンドまたは推論を実際に実行し、標準出力・ログ（`transcript.jsonl` 等）から観測した数値・挙動
> - **`[推論]`**: 複数の `[事実]`・`[実測]` から論理的に導かれる設計上の含意
> - **`[仮定]`**: 設計上の初期前提（今後実測・校正予定）
> - **`[未確認]`**: 方針上または環境制約により本フェーズでは未実施の検証項目

---

## 1. 実行環境および既存 v1 リポジトリの調査結果

| 項目 | 調査結果 | 確度分類 | 根拠 |
| :--- | :--- | :---: | :--- |
| OS / カーネル | `Linux 6.18.58.1-microsoft-standard-WSL2 x86_64` | `[実測]` | `uname -a` 実行結果 |
| Python バージョン | `Python 3.10.12`（標準 `tomllib` 未搭載） | `[実測]` | `python3 --version` 実行結果（`tomllib` は 3.11+ のため JSON 設定を採用） |
| Git バージョン | `git version 2.34.1`、`credential.helper = store` | `[実測]` | `git --version`、`~/.gitconfig` |
| Antigravity CLI バージョン | `agy --version` = `1.5.32` | `[実測]` | `agy --version` 実行結果 |
| `agy` 認証状態 | Google OAuth ログイン済み（個人メールアドレスは公開設計書のため非露出マスク） | `[実測]` | `agy login --status` 実行結果（ホスト事前実測） |
| 利用枠残量 API | `agy usage --json` で構造化 JSON 取得可能（実測：`gemini-weekly` 残 97.3%、`gemini-5h` 残 91.6%） | `[実測]` | `agy usage --json` 実行結果 |
| 既存 v1 リポジトリ構成 | `main` (`e215c17`) のみ、タグ 0。`.gitattributes` (2行)、`README.md` (42行)、`install_poteto.py` (292行、5ファイル埋め込み) | `[事実]` | 実ファイル直接精読（Verifier 行番号照合済） |
| `install_poteto.py` SHA-256 | `e46d98ede389270c0a7e34549f6630cf3081bd3b5fed7cc679e2ef1e353b3074`（README L38 記載値と一致） | `[実測]` | `sha256sum` 実行結果＋Verifier README 照合 |
| 既存利用中 v1 スキル | `/mnt/c/docker/work/.agents/skills/poteto-mode` が存在（保護対象） | `[実測]` | `ls -la` 確認（一切無変更） |

---

## 2. 利用可能モデル一覧と実推論検証結果

### 2.1 `agy models` 一覧（`[実測]`・全 20 モデル）
- **Gemini 4 Neon**: `gemini-4-neon-xhigh`, `gemini-4-neon-high`, `gemini-4-neon-medium`, `gemini-4-neon-low`
- **Gemini 4 Hydrogen**: `gemini-4-hydrogen-xhigh`, `gemini-4-hydrogen-high`, `gemini-4-hydrogen-medium`, `gemini-4-hydrogen-low`
- **Gemini 4 Carbon**: `gemini-4-carbon-high`, `gemini-4-carbon-medium`, `gemini-4-carbon-low`
- **Orchestrator**: `gemini-pro-orchestrator-neon`, `gemini-pro-orchestrator`, `gemini-pro-orchestrator-argon`
- **Partner (Claude)**: `claude-opus-5-5-{low,medium,high}`, `claude-sonnet-5-5-{low,medium,high}`

### 2.2 実推論検証結果（一覧存在と実推論可能の区別）

| モデル ID | 推論結果 | 実測時間（単発） | `conversation_id` | `transcript.jsonl` 確認 | 確度分類 |
| :--- | :---: | :---: | :--- | :---: | :---: |
| `gemini-4-hydrogen-high` | 成功 (`OK`) | 1.99s（22 tok） | `690f963d-a1e2-4057-b6df-debf4b376f3f` | 一致確認済 | `[実測]` |
| `gemini-4-hydrogen-xhigh` | 成功 (`OK`) | 15.01s（2,640 tok ※`/plan`有） | `3bfcd13d-fb4a-427f-a352-f30b76fea5ac` | 一致確認済 | `[実測]` |
| `gemini-4-neon-high` | 成功 (`OK`) | 8.35s（690 tok ※`/plan`有） | `e8bf4fe6-f543-4ec7-85e9-ccf81b5d7d7c` | 一致確認済 | `[実測]` |
| `gemini-4-neon-xhigh` | 成功 (`OK`) | 59.42s（6,944 tok ※`/plan`有） | `75504a67-06b9-416f-a9b7-391740a82725` | 一致確認済 | `[実測]` |
| `gemini-4-hydrogen-low` | 成功 (`DONE`) | 6.22s（権限制御試験） | `60755eef-ab81-479e-91c7-5c9acfddb200` | 一致確認済 | `[実測]` |
| `gemini-4-carbon-high` | サブプロセス未実施 | — | — | — | `[未確認]`（初期設計方針により未実施） |

---

## 3. Antigravity CLI 実行方式・権限・サンドボックスの技術調査結果

1. **標準サブエージェントのモデル指定制約 `[事実]`**:
   - `define_subagent` ツールにモデル引数なし。`invoke_subagent` および `run_workflow` の `model` 引数は `inherit | flash_lite | flash | pro` のみ。カスタムエージェント `.agents/agents/<name>.md` の YAML フロントマター `model` も `inherit | flash | pro` のみ（公式 `antigravity.google/docs/subagents.md` 確認済）。またサブエージェントは親の権限スコープを継承する。
   - **設計への帰結 `[推論]`**: 担当別の正確なモデル/Effort 指定とパス書込拒否を実現するため、Python からの独立ヘッドレス `agy` プロセス起動（方式 B）が必須である。
2. **ヘッドレス実行と `stream-json` メタデータ `[事実]` + `[実測]`**:
   - `agy --model <slug> --input-format stream-json --output-format stream-json` は未知モデル時に暗黙フォールバックせず非ゼロ＋`ERROR` で終了する（公式 `docs/cli/headless.md`）。
   - `init` イベントに `conversation_id`, `init.model`, `init.tools`, `init.permission_mode`、`result` イベントに `status`, `response`, `duration_seconds`, `usage`（`input_tokens`, `output_tokens`, `thinking_tokens`, `cache_read_tokens`, `total_tokens`）が含まれる。
   - さらに `~/.gemini/antigravity-cli/brain/<conversation_id>/.system_generated/logs/transcript.jsonl` の `PLANNER_RESPONSE` 行にサーバー記録の `"model": "<slug>"` が出力され、要求値との二重検証が可能であることを実測した。
3. **`--mode plan` の `<PLAN>` 指示衝突と `--disable-slash-commands` 干渉 `[実測]` + Verifier 発見**:
   - `--mode plan` と `--disable-slash-commands` の併用で `warning: --mode plan has no effect while slash command expansion is disabled.` が出力された。
   - さらに独立 Verifier がプローブの `transcript.jsonl` を精読し、`--mode plan` 付与時は内部 `/plan` が展開されて強い `<PLAN>` 実装計画 Artifact 作成指示が注入され、単純応答プロンプトと衝突して `gemini-4-neon-xhigh` で 6,944 トークンを消費していたことを発見した。
   - **設計への反映**: v2 の子 `agy` 起動では `--mode plan` を完全廃止し、`--disable-slash-commands`＋役割別 `--settings`（`permissions.deny`）を使用する。
4. **`--settings` による機械的書込拒否 `[実測]`**:
   - 隔離 `/tmp` 領域で `--settings '{"agentMode":"accept-edits","toolPermission":"request-review","permissions":{"deny":["write_file(/tmp/.../protected.txt)"],"allow":["write_file(/tmp/.../allowed.txt)"]}}'` を付与して実行した結果、`protected.txt` への `write_file` が `Permission denied ... Matches user-configured deny rule.` で機械拒否され内容 `KEEP` が不変、`allowed.txt` のみ `NEW` へ更新された（conv `60755eef-ab81-479e-91c7-5c9acfddb200`）。
5. **親サンドボックス内での子 `agy` 起動失敗の再現 `[実測]`**:
   - 端末サンドボックス内（`BypassSandbox: false`）で `agy models` を実行すると、`open /home/beniya/.gemini/antigravity-cli/installation_id: read-only file system` で即失敗することを確認（課題 14 を直接再現）。これにより親ホスト実行＋子 `--sandbox` の二段構成を確定した。
6. **WSL2 `/mnt/c`（DrvFS/9P）の制約 `[実測]` + `[推論]`**:
   - `/mnt/c/docker/beniyam` は `drwxrwxrwx` となり POSIX `0700`/`0600` が効かない。また 9P 上での SQLite WAL `-shm` mmap ロック不安定リスクを回避するため、実行状態 DB・ロック・一時領域はネイティブ Linux FS（`~/.poteto/`）へ配置する。

> **観測出典の明確化（`AUD-06` 反映）**: 独立 `Verifier`（`conv: ad3b514d-c005-4456-8e27-72a737edfc26`）は安全のためコマンド実行禁止で起動したため、リポジトリ実ファイル 3 件および `transcript.jsonl` 一次ログの精読照合を直接担当し、シェルコマンド実測値（`uname -a`, `python3 --version`, `sha256sum`, `agy --version`/`models`/`usage`）はホスト事前実測として記録している（Phase 1 の `doctor` 自動テストで独立再検証する）。

---

## 4. Phase 1 で実測確定すべき未確認事項 `[未確認]`

Verifier・Challenger・Auditor（`CHL-06`, `CHL-15`, `CHL-17`, `AUD-04`）の指摘に基づき、以下 7 項目は Phase 1 の最初期に小規模実験で `[実測]` 確定する：
1. `--settings` の `permissions.deny`（`write_file`, `edit_file`, `replace_file_content`, `sed_file`, `read_file`, `command(*)`）が保護対象ファイルへの直接・間接書込および読取をどこまで遮断するかの実測（第 4 層 Python SHA-256 との補完境界確定）。
2. `--settings` が `~/.gemini/antigravity-cli/settings.json` の既存 `permissions` とマージされるか上書きされるかの実測。
3. 子担当の再帰起動ツール（`invoke_subagent`, `define_subagent`, `run_workflow`, `swarm`）を抑止できる `--settings` または `--agent` 組合せの実測。
4. `agy` 1.5.32 におけるスキル自動読込パスの優先順位（`~/.agents/skills/` vs `~/.gemini/skills/` vs `<repo>/.agents/skills/`）と、`--add-dir` による対象プロジェクト `AGENTS.md` 自動読込挙動の実測。
5. `agy --output-format stream-json` 実行時の警告メッセージ出力先（`stdout` か `stderr` か）の網羅確認。
6. WSL2 Ubuntu 環境における非特権 Linux 名前空間（`unshare` による mount/user/net 隔離、AppArmor 制約有無含む）で、`test_runner.py` のテスト子プロセスから同一 UID 所有の `~/.poteto/` への直接アクセスを実際に遮断できるかの実測（`CHL-01`/`AUD-04`）。
7. ユーザー明示承認を得た上での `gemini-4-carbon-high` 最小 1 回疎通（`init.model` と `transcript.jsonl` 形式確認のみ）の要否判断、および v2.1+ での Windows ネイティブ環境（AppContainer・Job Object）実機検証。
