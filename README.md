# kb003_marathon-diary-excel_doc

マラソン日記 Excel のフォーマットを判別し、最新形式へ揃える Web システム（003 シリーズ）の、設計書と横断的なドキュメントです。
手元の Excel 上で使う VBA マクロも置いています。

## ドキュメント

| ドキュメント                                              | 内容                                                                                 |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| [全体構成](docs/overview.md)                              | リポジトリの役割と関係、配信構成、データの流れ、ローカルの配置、`.env`、VBA との役割分担 |
| [日記 Excel の判別と揃えの仕様](docs/diary-format-spec.md) | 対象ファイル、タイプの同一性、基準ファイル、確認位置、揃えの内容、API の JSON 形式   |
| [共通のコーディングルール](docs/coding-rules.md)          | Java と TypeScript に共通するルール                                                  |
| [設計書](docs/design.md)                                  | フロントエンドとバックエンドの設計書への入口                                         |
| [フロントエンド設計書](docs/design/frontend.md)          | 画面の全体構成、データ、画面、モジュール、品質・運用                                 |
| [バックエンド設計書](docs/design/backend.md)              | REST API の全体構成、データ、処理、モジュール、品質・運用                            |
| [VBA マクロ](vba/README.md)                               | 手元の Excel 上でフォルダ単位に整理・変換するマクロと、その取り込み方               |

## 関連リポジトリ

ローカルでは、次の 3 つを同じフォルダの下に兄弟ディレクトリとして置きます。

| リポジトリ                                                                                                    | 役割                                                         |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| [gr003_marathon-diary-excel](https://github.com/KenichiroArai/gr003_marathon-diary-excel)                     | バックエンド（Java。REST API。画面を jar に同梱して配信する） |
| [mk003_marathon-diary-excel_web-next](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next)   | 画面（Next.js + TypeScript）                                 |
| kb003_marathon-diary-excel_doc（本リポジトリ）                                                                | 設計書、横断的なドキュメント、VBA マクロ                     |

作業のルールは [AGENTS.md](AGENTS.md) を参照してください。

## ライセンス

[MIT License](./LICENSE)
