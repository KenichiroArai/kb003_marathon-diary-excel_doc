# AGENTS.md — marathon-diary-excel（ドキュメント）

AI コーディングエージェント向けの作業ガイド。
Cursor / Codex / Claude Code など複数ツールで共通利用する。

本ドキュメントは、マラソン日記 Excel（003 シリーズ）の設計書と横断的なドキュメント、VBA マクロを扱うときのルールをまとめる。

## プロジェクト概要

- **役割**: マラソン日記 Excel のフォーマットを判別し、最新形式へ揃え、一覧・検索・分析する Web システム（KMG シリーズの第 3 弾）のドキュメントと VBA マクロを管理する
- **現在のバージョン**: v0.3.0（gr003 の `pom.xml`、mk003 の `package.json` と揃える）。指定がなければ、この版の作業として扱う。設計書の成果物バージョンや jar 名もこの版で書く
- **対象**: バックエンド（[gr003_marathon-diary-excel](https://github.com/KenichiroArai/gr003_marathon-diary-excel)）とフロントエンド（[mk003_marathon-diary-excel_web-next](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next)）に関係するもの、およびそれらに横断的なもの。手元の Excel 上で使う VBA マクロ（`vba/`）も本リポジトリで管理する
- **対象外**: マラソン日記の Excel そのもの（ローカルの原本）

## ディレクトリ構成

```text
docs/
  overview.md          # 全体構成（リポジトリの役割と関係、配信構成、データの流れ、ローカルの配置、.env、VBA との役割分担）
  diary-format-spec.md # 日記 Excel の判別と揃えの仕様（対象ファイル、タイプの同一性、基準ファイル、確認位置、揃え、API の JSON 形式）
  diary-record-spec.md # 日記一覧・分析の仕様（列とデータ型、日付、「リスト」シート、検索条件、分析タイプとグラフ）
  diary-check-spec.md  # 日記チェックの仕様（対象、データ行、作業中、各列の判定、24:00 の解釈、JSON）
  coding-rules.md      # Java と TypeScript に共通するコーディングルール
  project-rules.md     # GitHub プロジェクトの日付と、コミット・プッシュの扱い
  design.md            # 設計書の入口（フロントエンドとバックエンドへの案内）
  design/frontend.md   # フロントエンド設計書の入口（目次）
  design/frontend/     # フロントエンド設計書の各章（01-architecture.md 〜 05-quality.md）
  design/backend.md    # バックエンド設計書の入口（目次）
  design/backend/      # バックエンド設計書の各章（01-architecture.md 〜 05-quality.md）
vba/                   # ローカル Excel 用の VBA マクロ（ビルド・配信の対象外。使い方は vba/README.md）
  convert/             # .xls / .xlsx → .xlsm
  focus/               # 各シートを A1 に揃える
  formula/             # 連番列へ COUNTIF 式を設定する
  organize/            # 日・月シートの整理と数式の補完
```

## ドキュメントの置き場所

- 複数のリポジトリにまたがる内容（全体構成、日記 Excel の判別と揃えの仕様、API の JSON 形式、共通ルール、GitHub プロジェクトの日付、コミットとプッシュ）と設計書は本リポジトリに置く
- 言語ごとの作業ルール（Java のパッケージ構成、TypeScript の構成ルールなど）は、各リポジトリの `AGENTS.md` に置く
- 同じ内容を複数の場所に書かない。詳細はどちらか一方に書き、もう一方からはリンクする

## 書き方のルール

- Markdown で書き、日本語の文章は「です・ます」調にする（`AGENTS.md` と `vba/README.md` は「である」調）
- 設計書は各リポジトリの現状の実装を正として記述する。実装と食い違う箇所を見つけたら更新する
- 他のリポジトリのファイルへのリンクは、GitHub の URL（`https://github.com/KenichiroArai/<リポジトリ>/blob/main/<パス>`）で書く。本リポジトリ内のリンクは相対パスで書く
- 図は Mermaid で書く。ノードの ID に空白を入れず、色やスタイルは指定しない
- 新しい章を追加した場合は、関係する設計書の目次（`design/frontend.md` または `design/backend.md`）と `README.md` の一覧も更新する

## GitHub プロジェクトの日付

- プロジェクトに載せた Issue には開始日を入れる。指定がなければ当日とする
- Issue をクローズするときは、期日と完了日を入れる。期日は完了日と同じでよい
- 親 Issue のクローズは手動で行う
- 詳細は [docs/project-rules.md](docs/project-rules.md) に従う

## コミットとプッシュ

- コミットコメントは日本語で作成する。詳細で長くてもよい
- コミットとプッシュは、指示があった場合だけ行う
- 特定の指示がある場合は、その特定の指示を優先する
- 詳細は [docs/project-rules.md](docs/project-rules.md) に従う

## 日記データの秘匿性

- 日記データ（Excel・CSV のファイル、内容の文言、チケット番号、カテゴリ名などの値）と実際のデータフォルダのパスは、ドキュメントにも Git にも入れない。`.gitignore` で `*.xls`、`*.xlsx`、`*.xlsm`、`*.csv`、`.env` を除外している
- 例を書くときは、架空の値（`カテゴリA`、`作業X　テスト内容`、`#0001`、`D:\path\to\マラソン日記` など）だけを使う

## VBA マクロのルール

- `.bas` は Shift-JIS（VBE の標準）のまま保存する。UTF-8 に変換しない（`.gitattributes` で `*.bas` を `-text` にしている）
- 原本を書き換えるマクロは、実行前にバックアップを取る前提で使う。大規模な揃えやバックアップ付きの適用は gr003（Java）を優先する
- マクロを追加・変更したら `vba/README.md` と、必要なら `docs/overview.md` の「VBA との役割分担」を更新する

## 更新のきっかけ

| 変更                                                    | 更新するドキュメント                                                        |
| ------------------------------------------------------- | --------------------------------------------------------------------------- |
| 判別・揃えのルール、API の JSON の形式（gr003）         | `docs/diary-format-spec.md`、必要なら `docs/design/backend/` と `docs/design/frontend/02-data.md` |
| 一覧・分析の列、データ型、検索条件、分析タイプ、URL クエリ、API の JSON の形式 | `docs/diary-record-spec.md`、必要なら `docs/design/backend/` と `docs/design/frontend/` |
| 日記チェックの判定、データ行、24:00 の解釈、API の JSON の形式 | `docs/diary-check-spec.md`、必要なら `docs/design/backend/` と `docs/design/frontend/` |
| バックエンドのコード・設定（gr003）                     | `docs/design/backend.md` と `docs/design/backend/` の関係する章を見直す     |
| 画面のコード・設定（mk003）                             | `docs/design/frontend.md` と `docs/design/frontend/` の全章を見直す         |
| ビルド・配信の構成、リポジトリの構成                    | `docs/overview.md`、`docs/design/frontend/05-quality.md`、`docs/design/backend/05-quality.md` |
| 共通のコーディングルール                                | `docs/coding-rules.md` と各リポジトリの `AGENTS.md`                         |
| GitHub プロジェクトの日付、コミットとプッシュ           | `docs/project-rules.md`                                                     |
| VBA マクロ                                              | `vba/README.md`、必要なら `docs/overview.md`                                |

## やってはいけないこと

- Java や TypeScript のソースコード、マラソン日記の Excel（原本やバックアップ）を本リポジトリに置くこと
- 実装を確認せずに設計書を書き換えること
- シークレット、ローカルのパス（`MARATHON_DIARY_ROOT_DIR` の実際の値など）、日記データの値をドキュメントに書くこと
- `.bas` の文字コードを UTF-8 に変えること

## 順守

以上の内容を順守し、タスクを遂行してください。
