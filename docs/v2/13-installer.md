# 13. インストーラー・アップグレード・既存v1共存および移行計画

本章は PEP 668（Ubuntu / WSL2）環境でも外部依存ゼロで安全に導入・検証・更新・削除できる `install_poteto_v2.py` の仕様、および既存 v1 環境を完全に保護する共存・移行計画を定義する。

---

## 1. 配布・配置アーキテクチャ

v1 の「単一ファイルへの全コード文字列埋め込み」は v2 の規模では保守・テスト不能となるため廃止し、標準ライブラリのみのインストーラ `install_poteto_v2.py` がリポジトリ内の構造化パッケージをユーザー領域へ原子的に配置する（あわせて `pipx` / 専用 `venv` 向けの最小 `pyproject.toml` も同梱する）。

### 配置先（完全名前空間分離）

| 資産種別 | 既定配置先（ユーザー単位） | プロジェクト単位（`--project DIR`） | 備考 |
| :--- | :--- | :--- | :--- |
| **ランタイム本体** | `~/.local/share/poteto-v2/versions/<ver>/` | `~/.local/share/poteto-v2/versions/<ver>/`（共有） | `current` ポインタで原子切替 |
| **CLI ラッパー** | `~/.local/bin/poteto-v2`（`0755`） | 同左 | Python 3.10+ でランタイム起動。`SKILL.md` は `PATH` 未通時のフォールバックとして `~/.local/bin/poteto-v2` 絶対パスまたは `python3 -m poteto_v2` を明示指定する（`CHL-18` 対策） |
| **Antigravity Skill** | `~/.agents/skills/poteto-mode-v2/`（※Phase 1 で `.gemini/skills/` との読込優先順位を実測確定） | `<project>/.agents/skills/poteto-mode-v2/` | 既定で v1 `poteto-mode` と別名共存 |
| **設定・状態ストア** | `~/.poteto/config.json`, `~/.poteto/runs/` | プロジェクト上書き `.poteto/config.json`（任意） | ネイティブ FS・権限 `0700`/`0600` |
| **導入マニフェスト** | `~/.local/share/poteto-v2/install_manifest.json` | `<project>/.agents/skills/poteto-mode-v2/.poteto_manifest.json` | 全配置ファイルの相対パスと SHA-256 を記録 |

---

## 2. `install_poteto_v2.py` サブコマンド・オプション仕様

| コマンド / オプション | 動作仕様 | 安全保証 |
| :--- | :--- | :--- |
| `python3 install_poteto_v2.py [--project DIR]` | 一時ディレクトリへ展開 → 全ファイル SHA-256 検証 → `rename` で原子的配置 → マニフェスト生成 | 既存異版ファイルの上書き拒否、シンボリックリンク配置・追従の拒否、既存 v1 パス絶対非接触 |
| `--check` | マニフェストと配置先実ファイルの全 SHA-256 一致確認、および `agy`/`python3` 検出 | 完全読取専用（非ゼロ終了で差分ファイル特定） |
| `--upgrade` | 新版を `versions/<new_ver>/` へ展開・検証後、旧版を `versions/<old_ver>/` に保持したまま原子切替（失敗時自動ロールバック） | ユーザー編集済み `~/.poteto/config.json` および過去 `runs/` 証跡は一切上書きしない |
| `--uninstall [--purge-data]` | マニフェストの SHA-256 と一致する**自身が配置した未改変ファイルのみ**を安全削除。ユーザーが改変したファイルは退避警告して残置 | 既定では `~/.poteto/runs/` の監査証跡を保護（`--purge-data` 明示時のみ削除） |
| `--doctor`（または `poteto-v2 doctor`） | 環境一括診断：Python 版数（3.10+）、Git、FS 種別（DrvFS/9P 検知）、`agy --version`、`agy login --status`、`agy models` と設定整合、`agy usage --json` Quota、親サンドボックス書込可否、残存一時領域数、既存 v1 保護状態 | 完全非破壊。`--probe-models` 未指定時は推論 0 回（Quota 消費 0）。Carbon は絶対除外 |
| `--smoke-test` | 明示実行時のみ軽量モデル（`gemini-4-hydrogen-low`）で架空質問を 1 回送信し、`init.model` と `transcript.jsonl` 一致を確認 | Quota 消費を事前明示。Carbon は絶対除外 |

---

## 3. v1 から v2 への共存・移行計画

### 3.1 非破壊共存の鉄則
- 既存の稼働中 v1 スキル（例：`/mnt/c/docker/work/.agents/skills/poteto-mode` および `~/.agents/skills/poteto-mode`）および別リポジトリ `poteto-mode-codex-agy` の `main` ブランチには一切書き込み・削除を行わない。
- v2 専用リポジトリ `beniyam` から導入される既定スキル名は **`poteto-mode-v2`**（スラッシュコマンド `/poteto-mode-v2`）、既定 CLI 名は **`poteto-v2`** とし、ローカル環境の v1 `/poteto-mode` と完全無干渉で同居させる。

### 3.2 段階的移行手順（4 ステップ）

| ステップ | 作業内容 | ロールバック方法 |
| :---: | :--- | :--- |
| **Step 1: 並走導入** | `python3 install_poteto_v2.py` で v2 を別名導入し、`poteto-v2 doctor` で環境・認証・モデル・v1 無傷を確認する。 | `python3 install_poteto_v2.py --uninstall`（v1 無影響） |
| **Step 2: 試験プロジェクト検証** | v1 未使用のテストプロジェクトで `/poteto-mode-v2 quick` → `standard` → `strict` → `audit` を実測検証し、`~/.poteto/config.json` のタイムアウト・モデル設定を校正する。 | 対象プロジェクトの作業ツリーを `git checkout`、v2 ラン削除 |
| **Step 3: 既存プロジェクト切替** | プロジェクトごとに v2 を採用。v1 を使用していない新規環境または明示的に切替承認した環境でのみ、`--alias-default`（既存 v1 が無い場合のみ `/poteto-mode` エイリアス登録）または `--migrate-v1`（既存 v1 を `~/.poteto/v1_backup/<timestamp>/` へ SHA-256 検証付き退避した後に切替）を実行可能にする。 | バックアップ `~/.poteto/v1_backup/<timestamp>/` を元の `.agents/skills/poteto-mode/` へ復元（初版 SHA-256 `e46d98ede389270c0a7e34549f6630cf3081bd3b5fed7cc679e2ef1e353b3074` で検証可） |
| **Step 4: v1 凍結保管** | 移行完了後も旧 v1 リポジトリ `poteto-mode-codex-agy` の `main` ブランチに v1 初版を永続保管し、いつでも復元可能な状態を維持する。 | 旧 v1 リポジトリから `install_poteto.py` を取得し再配置 |
