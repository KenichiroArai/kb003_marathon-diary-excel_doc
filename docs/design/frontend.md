# フロントエンド設計書

[設計書の入口へ戻る](../design.md)

マラソン日記 Excel の画面（[mk003_marathon-diary-excel_web-next](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next)。Next.js）の設計書です。
内容は mk003 の `src/` の現状の実装を正として記述しています。実装を変更した場合は、関係する章もあわせて更新してください。

## 目的

マラソン日記の Excel のフォーマットタイプを判別した結果を表で確認し、最新タイプへ揃える手順（判別、対象選択、予定確認、バックアップ、適用、再判別）を画面から実行できるようにします。
v0.2.0 からは、日記の行を条件で検索する一覧と、列とデータ型ごとにグラフと集計表で見る分析の画面も提供します。
v0.3.0 からは、日記 Excel の不足と不整合を確認する日記チェックの画面も提供します。

- ルートは `/`（機能ハブ）、`/diary/format/`（日記フォーマット揃え）、`/diary/records/`（日記一覧）、`/diary/analysis/`（日記分析）、`/diary/check/`（日記チェック）です
- 日記一覧と日記分析は検索条件を URL クエリで共有し、同じ条件のまま行き来できます
- 表示するデータは REST API（`/api/diary/...`）のレスポンスです。Excel の読み書きはすべてバックエンドが行います
- 静的エクスポートした画面を gr003（Spring Boot）の jar に同梱し、API と同じオリジンで配信します

## 対象範囲

| 対象                         | 説明                                                         |
| ---------------------------- | ------------------------------------------------------------ |
| mk003 の `src/`              | 画面のソースコード（ルーティング、機能、共通部品）           |
| mk003 直下の設定ファイル     | Next.js、TypeScript、ESLint、Prettier、Vitest の設定、npm スクリプト |

REST API と Excel の処理は対象外です。[バックエンド設計書](backend.md)、[日記 Excel の判別と揃えの仕様](../diary-format-spec.md)、[日記一覧・分析の仕様](../diary-record-spec.md)、[日記チェックの仕様](../diary-check-spec.md) を参照してください。

## 技術スタック

| 分類           | 採用技術                                                                          |
| -------------- | --------------------------------------------------------------------------------- |
| フレームワーク | Next.js 16（App Router。本番は `output: 'export'` の静的エクスポート）            |
| 言語・UI       | TypeScript 5、React 19                                                            |
| スタイル       | CSS Modules、`styles/globals.css`                                                    |
| グラフ         | Recharts 3（日記分析の縦棒・横棒・円・折れ線グラフ）                              |
| 静的解析・整形 | ESLint 9（`eslint-config-next` の core-web-vitals と typescript）、Prettier       |
| テスト         | Vitest、Testing Library                                                           |
| 実行環境       | Node.js 26 以降（gr003 の Maven ビルドは `target/frontend-tools/` に v26.2.0 を取得） |
| 公開           | gr003（Spring Boot）の jar の `static/`                                           |

## 設計書の構成

| 章                                           | 内容                                                                          |
| -------------------------------------------- | ----------------------------------------------------------------------------- |
| [01. 全体構成](frontend/01-architecture.md)  | ディレクトリ構成、依存の向き、静的エクスポートと開発時の転送                  |
| [02. データ設計](frontend/02-data.md)        | API の呼び出し、レスポンスの型、エラーの表示                                  |
| [03. 画面設計](frontend/03-screen.md)        | 画面一覧、ワークフローの手順と状態遷移、各手順の表示と操作                    |
| [04. モジュール設計](frontend/04-modules.md) | コンポーネント、フック、`lib/` の純粋関数、状態                               |
| [05. 品質・運用](frontend/05-quality.md)     | 静的解析、コーディングルール、npm スクリプト、ビルド、機能の追加手順          |

## 全体像

```mermaid
flowchart LR
  browser["ブラウザ"] --> home["/（HomeMenu）"]
  home --> formatPage["/diary/format/（DiaryFormatWorkflow）"]
  home --> recordPage["/diary/records/（DiaryRecordList）"]
  home --> analysisPage["/diary/analysis/（DiaryAnalysisView）"]
  recordPage <-->|"URL クエリで条件を引き継ぐ"| analysisPage
  formatPage -->|"GET /api/diary/types"| api["gr003 の REST API"]
  formatPage -->|"POST /api/diary/format/plan・backup・apply"| api
  recordPage -->|"GET /api/diary/records/meta、POST /api/diary/records/search"| api
  analysisPage -->|"GET /api/diary/records/meta、POST /api/diary/analysis"| api
  home --> checkPage["/diary/check/（DiaryCheckView）"]
  checkPage -->|"GET /api/diary/check"| api
  api --> excel["マラソン日記の Excel"]
```

## 関連ドキュメント

- [設計書の入口](../design.md): フロントエンド設計書とバックエンド設計書の案内
- [全体構成](../overview.md): 配信構成、データの流れ
- [日記 Excel の判別と揃えの仕様](../diary-format-spec.md): 画面が表示する項目の意味と JSON の形式
- [日記一覧・分析の仕様](../diary-record-spec.md): 検索条件、URL クエリ、分析タイプとグラフの対応、JSON の形式
- [日記チェックの仕様](../diary-check-spec.md): 判定の規則と JSON の形式
- [mk003 の AGENTS.md](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/AGENTS.md): 画面の構成ルールと TypeScript のコーディングルール
- [バックエンド設計書](backend.md): REST API の設計
