# 設計書

マラソン日記 Excel（003 シリーズ）の設計書です。
マラソン日記の Excel（年フォルダ配下の `マラソン日記_*.xlsx` / `.xlsm`）を走査してフォーマットタイプを判別し、最新タイプへ揃える Web システムを対象とします。v0.2.0 からは、日記の行の一覧（検索）と分析も対象です。
バックエンド（gr003）とフロントエンド（mk003）は別のリポジトリですが、設計書は本リポジトリ（kb003）の `docs/` にまとめて置きます。

| 設計書                                     | 対象                                                                                                    | 内容                                                                          |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| [フロントエンド設計書](design/frontend.md) | [mk003_marathon-diary-excel_web-next](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next) | 画面。REST API を呼び、判別結果の表示と揃えの手順（ワークフロー）、日記の一覧（検索）と分析（グラフと集計表）を提供する |
| [バックエンド設計書](design/backend.md)    | [gr003_marathon-diary-excel](https://github.com/KenichiroArai/gr003_marathon-diary-excel)                | REST API。Excel を読み取り・分類し、揃え・バックアップを行う。日記の行を年月範囲で読み、検索・集計する |

内容は各リポジトリの現状の実装を正として記述しています。実装を変更した場合は、関係する設計書の章もあわせて更新してください。

## 横断的なドキュメント

| ドキュメント                                       | 内容                                                                             |
| -------------------------------------------------- | -------------------------------------------------------------------------------- |
| [全体構成](overview.md)                            | リポジトリの役割、本番と開発の配信構成、データの流れ、ローカルの配置、`.env`、VBA との役割分担 |
| [日記 Excel の判別と揃えの仕様](diary-format-spec.md) | 対象ファイル、タイプの同一性、基準ファイル、確認位置、揃えの内容、API の JSON 形式 |
| [日記一覧・分析の仕様](diary-record-spec.md)       | 読み込む列とデータ型、日付の作り方、「リスト」シートの読み方、検索条件、分析タイプとグラフの対応、API の JSON 形式 |
| [共通のコーディングルール](coding-rules.md)        | Java と TypeScript に共通するルールの要点                                        |

## ルールの置き場所

| 内容                                                 | 置き場所                                     |
| ---------------------------------------------------- | -------------------------------------------- |
| 設計（構成、データ、処理、モジュール、品質）         | 本ディレクトリ（`docs/`）                    |
| Java の構成ルールとコーディングルール                | [gr003 の AGENTS.md](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/AGENTS.md) |
| 画面の構成ルールと TypeScript のコーディングルール   | [mk003 の AGENTS.md](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/AGENTS.md) |
| 使い方、セットアップ、エンドポイント一覧             | [gr003 の README.md](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/README.md) |
| VBA マクロの使い方                                   | [vba/README.md](../vba/README.md)            |

ルールの本文は各 `AGENTS.md` を正とし、設計書では要点と参照先だけを記述します。
