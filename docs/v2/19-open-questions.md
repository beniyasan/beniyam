# 19. 未解決リスク一覧・未確認技術事項・ユーザー判断事項

本章は Phase 0 設計時点で残存する未解決リスク、Phase 1 以降で実測確認が必要な技術的課題、および Phase 1 着手前にユーザーへ判断・承認を仰ぐ事項（Open Questions）を整理する。

---

## 1. 未解決リスク一覧

| リスク ID | 事象・内容 | 影響度 | 発生確率 | 緩和策（設計上の対策） | 検知方法 |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **R-01** | `Developer` が `write_file` 以外のツール（`edit_file` や `run_command` のリダイレクト等）で保護対象テストへの書込を迂回するリスク | **高 (P0)** | 低〜中 | `--settings` で `write_file` 拒否＋`--sandbox` 適用に加え、第 4 層（実装直後の静止点 Dual SHA-256 照合＆`git status` 検査）で 100% 検知・即停止。Phase 1 で迂回耐性を実測確認。 | 照合点 2（`POST_IMPL`）ハッシュ照合および Phase 1 実測試験 |
| **R-02** | `agy` CLI 将来バージョンアップによる `stream-json` イベント構造や `transcript.jsonl` パス/スキーマ変更 | **高 (P1)** | 中 | `agy` 呼び出し・パースを `agy_runner.py` 単一アダプタへ隔離。`doctor` 起動時に `agy --version` とスキーマ互換を検査。証跡取得不能時は暗黙通過させず `UNOBSERVED` で即停止。 | `doctor` 診断、Tier 5 実 `agy` スモークテスト |
| **R-03** | 高推論モデル（`neon-xhigh`, `carbon-high`）の長時間推論によるタイムアウト頻発または待ち時間増大 | **中 (P2)** | 中 | 3 区分タイムアウト（起動/応答/総実行）を `config.json` でモデル/担当別設定可能とし、`xhigh`/`carbon` に余裕を持たせた初期値を採用。Phase 8 実測で再校正。 | `agent_invocations.timeout_kind`・実行時間統計 |
| **R-04** | 大規模タスクでの 5 時間枠・週次 Quota 枯渇による途中中断 | **中 (P2)** | 中 | 工程間 `agy usage --json` 監視と `PAUSED_QUOTA` チェックポイント保全、回復後のハッシュ検証付き `resume` により進捗ロスを最小化。 | `agy usage --json` しきい値警告・中断ログ |
| **R-05** | `agy --settings` がユーザー既存の `~/.gemini/antigravity-cli/settings.json` の `permissions.allow` とマージされ意図しない許可が残るリスク | **高 (P1)** | 中 | `agy` の評価優先順は `Deny > Ask > Allow` のため、保護対象は必ず明示的 `deny` リストへ列挙して上書き優位を保つ。Phase 1 でマージ挙動を実測確定。 | Phase 1 `--settings` マージ実測テスト |
| **R-06** | Google Workspace / Enterprise アカウント環境で `auto` モードや特定モデルが利用不可となるリスク | **中 (P2)** | 低〜中 | `auto` モードに依存せず `toolPermission: "request-review"`＋明示的 `permissions.allow`/`deny` を使用。モデル不在時は `doctor` / 起動前照合で明示エラー出力。 | `doctor` 診断、`agy models` 事前照合 |
| **R-07** | Windows ネイティブ（非 WSL2）環境でのパス正規化・AppContainer サンドボックス・Job Object の実機挙動差 | **中 (P2)** | 中 | MVP（v2.0.0）は WSL2 Ubuntu を第一ターゲットとし、OS 依存処理を `platform_ops.py` へ隔離。Windows ネイティブは Phase 8+ で実機検証してから正式サポート化。 | クロスプラットフォームテストスイート |
| **R-08** | テストランナーの言語・フレームワーク多様性により `collected` や `skipped` の自動解析が漏れるリスク | **高 (P1)** | 低〜中 | JUnit XML 標準出力を第一優先とし、未対応フレームワークでは構造化件数が取得できない限り `FAIL`（フェイルクローズ）とする。 | 構造化テスト結果スキーマ検証 |
| **R-09** | `Challenger` や `Auditor` の判定精度ばらつきによる偽陽性・差し戻し遅延 | **低〜中 (P2)** | 中 | `Challenger` の 4 分類（`仮説` を `Verifier` で動的検証）と同一原因 2 回上限により無駄なループを防止。 | 差し戻し履歴・偽陽性率ログ |
| **R-10** | ユーザーによる中断中の手動ファイル編集と `resume` 時のハッシュ不一致による運用戸惑い | **低 (P3)** | 中 | 不一致時に変更ファイル名と原因（内容改変 vs 改行差異）を明示し、原状復帰または `change-request` 正式変更の手順を案内する。 | `resume` 前整合性照合エラーメッセージ |

---

## 2. Phase 1 以降で実測が必要な技術的未確認事項

1. `--settings` の `permissions.deny` が `edit_file` / `replace_file_content` / `sed_file` / `read_file` / `command(*)` / `--sandbox` 内シェル間接書込を完全に遮断できるかの実測。
2. `--settings` とユーザー既存 `settings.json` のマージ仕様（配列置換か結合か）および子担当の再帰ツール（`invoke_subagent` 等）抑止手段の実測。
3. `agy` 1.5.32 における `~/.agents/skills/` と `~/.gemini/skills/` のスキル検出優先順位、および `--add-dir` 時の `AGENTS.md` 自動読込挙動の実測。
4. `stream-json` 実行時に CLI 警告文が `stdout` ではなく `stderr` のみへ出力されるかどうかの網羅確認。
5. WSL2 Ubuntu 環境で非特権 Linux 名前空間（`unshare` 等、AppArmor 制約含む）により `test_runner.py` の子プロセスから `~/.poteto/` への直接アクセスを実際に遮断できるかの実測（`CHL-01`/`AUD-04`）。
6. `gemini-4-carbon-high` の実推論時間・`transcript.jsonl` 形式の事前 1 回最小疎通（緊急本番時の初見失敗リスク回避のため、ユーザー明示承認のもと Phase 1 または 8 で実施するか判断）。
7. Windows ネイティブ・macOS 環境での `platform_ops` 実機動作検証（v2.1+）。

---

## 3. Phase 1 開始前にユーザーの判断・承認が必要な事項（Open Questions）

| 優先度 | ID | 判断事項 | 推奨案（案A） | 代替案（案B） |
| :---: | :--- | :--- | :--- | :--- |
| **P0（最優先）** | **OQ-01** | **ローカル環境での既存 v1 スキルとの共存スキル名・コマンド名**（※リポジトリ自体は `beniyasan/beniyam` へ分離確定済） | ローカル導入時の衝突を物理防止するため、既定スキル名を **`poteto-mode-v2`**（`/poteto-mode-v2`）、CLI 名を **`poteto-v2`** とし、v1 未使用環境向けに `--alias-default`（`/poteto-mode`）を提供する。 | スキル名を当初から `/poteto-mode` のみとし、ローカルに既存 v1 が検出された環境では導入を拒否する。 |
| **P0（最優先）** | **OQ-02** | **親 `agy` サンドボックス制約下での正規起動経路** | ホスト側シェルからの `poteto-v2 run ...` を正規の信頼境界とし、`/poteto-mode-v2` スキル経由も「ユーザーの明示的サンドボックス外実行承認」を前提に同コマンドを起動する二段構成とする。 | スキル経由起動のみを主経路とし、都度ユーザーにサンドボックス外実行承認を求める。 |
| **P0（最優先）** | **OQ-03** | **Carbon（Deep Reviewer）初回起動時の人間承認方式** | 既定は**初回起動から毎回一時停止して人間承認必須**とし、自律バッチ向けに明示オプション `--allow-carbon-once`（9 条件＋6 項目完備時の初回のみ自律許可、2 回目以降は常に人間承認必須）を用意する。 | 初回起動も含め、オプトインなしに常に人間承認必須とする。 |
| **P1（高）** | **OQ-04** | **`standard` モードの条件付き Auditor 方針と `quick` の最小 5 役構成** | `quick`＝最小 5 役独立＋機械検証、`standard`＝7 役＋機械検証＋高リスク条件時 Auditor 自動起動、`strict`＝全 8 役常時必須とする。 | `standard` でも AI Auditor を常時必須とする（所要時間・Quota 消費増）。 |
| **P1（高）** | **OQ-05** | **10 種成果物・状態 DB・監査証跡の既定保存先** | 既定を対象リポジトリ外のネイティブ FS（`~/.poteto/runs/<run_id>/`）とし、WSL2 DrvFS 問題と Git 汚染を完全回避する（任意で `--export-report` 出力）。 | 対象リポジトリ直下の `.poteto-runs/`（`.gitignore` 管理）を既定保存先とする。 |
| **P1（中）** | **OQ-06** | **Quota しきい値および 3 区分タイムアウト初期値** | Quota 警告 20%・停止 5%（`strict` 10%）、`total_timeout` 180s〜720s（`Developer`/`xhigh`/`Carbon` いずれも 720s）を初期値とし、設定ファイル変更可能＋実測校正する。 | ユーザー指定の別しきい値・タイムアウト値を初期採用する。 |
| **P2（低）** | **OQ-07** | **`strict` モードにおける P2（Medium）残存リスクの完了要件** | `standard` は影響評価＋残存リスク明示＋監査確認で条件付き完了可、`strict` ではさらに人間の明示承認を要求する。 | `strict` でも影響評価＋残存リスク明示＋Auditor 合意で自律完了可とする。 |
