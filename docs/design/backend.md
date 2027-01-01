# バックエンド設計書

[設計書の入口へ戻る](../design.md)

マラソン日記 Excel の REST API（[gr003_marathon-diary-excel](https://github.com/KenichiroArai/gr003_marathon-diary-excel)。Spring Boot）の設計書です。
内容は gr003 の `src/main/java` と `src/main/resources` の現状の実装を正として記述しています。実装を変更した場合は、関係する章もあわせて更新してください。

## 目的

マラソン日記の Excel を走査してフォーマットタイプを洗い出し、最新タイプへ揃える REST API を提供します。v0.2.0 からは、日記の行を年月範囲で読み、検索する API（日記一覧）と、列とデータ型ごとに集計する API（日記分析）も提供します。v0.3.0 からは、全期間の日記 Excel の不足と不整合を返す API（日記チェック）も提供します。機能パッケージは `diary`（日記の Excel 全般）で、`infrastructure`（`.env` の読み込み、メッセージ）はルートパッケージ直下の共通部分として置きます。

- 入力はマラソン日記のルート（`MARATHON_DIARY_ROOT_DIR`）配下の Excel と、画面からのリクエストです
- 出力は JSON のレスポンスと、揃えた Excel（原本への上書き）、ルートのバックアップです。一覧・分析・チェックは原本を書き換えません
- Spring MVC の Web サーバー（ポート 8080）として動き、同梱した mk003 の画面（`static/`）も配信します

## 対象範囲

| 対象                  | 説明                                                                     |
| --------------------- | ------------------------------------------------------------------------ |
| `src/main/java/`      | REST API、判別・揃え・入出力のソースコード                               |
| `src/main/resources/` | 設定（`application.yml`）、メッセージ、ログ設定                          |
| `src/test/java/`      | テストと、層のルールを検査する `ArchitectureTest`                        |
| `pom.xml`             | Java、Spring Boot、POI、mk003 のビルドと同梱、JaCoCo、ArchUnit の設定   |

画面は対象外です。[フロントエンド設計書](frontend.md) を参照してください。
判別と揃えのルール、JSON の項目定義は [日記 Excel の判別と揃えの仕様](../diary-format-spec.md)、一覧と分析のルールは [日記一覧・分析の仕様](../diary-record-spec.md)、日記チェックのルールは [日記チェックの仕様](../diary-check-spec.md) を参照してください。

## 技術スタック

| 分類           | 採用技術                                                                                            |
| -------------- | --------------------------------------------------------------------------------------------------- |
| 言語           | Java 25                                                                                             |
| フレームワーク | Spring Boot 4.2.0（`spring-boot-starter-webmvc`。REST API、DI、設定のバインド、メッセージ）         |
| 入力検証       | `spring-boot-starter-validation`                                                                    |
| Excel          | Apache POI 5.4.1（`poi-ooxml`）。POI のログは `log4j-to-slf4j` で SLF4J へ橋渡しする                |
| `.env`         | dotenv-java 3.2.0                                                                                   |
| ログ           | SLF4J + Logback                                                                                     |
| 共通型         | kmg-fund 0.3.1、kmg-core 0.3.2（kmg-fund に無い型だけ直接使う）                                     |
| ビルド         | Maven（`spring-boot-maven-plugin` で実行可能 jar、`frontend-maven-plugin` で mk003 の Next.js をビルド） |
| テスト         | JUnit 5、MockMvc（`spring-boot-starter-webmvc-test`）、JaCoCo 0.8.14（行・分岐 100%）、ArchUnit 1.4.1 |
| 成果物         | `kmg.gr.gr003` : `gr003_marathon-diary-excel` : `0.3.0`                                              |

## 設計書の構成

| 章                                          | 内容                                                                      |
| ------------------------------------------- | ------------------------------------------------------------------------- |
| [01. 全体構成](backend/01-architecture.md)  | ディレクトリ構成、5 層のコンポーネント、処理の流れと依存の向き、起動、DI |
| [02. データ設計](backend/02-data.md)        | 入出力、設定の引き継ぎ、モデル・DTO のクラス図と変換                      |
| [03. 処理設計](backend/03-processing.md)    | REST API、判別のシーケンスとキャッシュ、揃えとバックアップのシーケンス、一覧・分析のシーケンスとキャッシュ、日記チェックのシーケンスとキャッシュ、並列処理 |
| [04. モジュール設計](backend/04-modules.md) | 層ごとのクラス図と役割                                                    |
| [05. 品質・運用](backend/05-quality.md)     | テスト、ArchUnit、メッセージとログ、ビルドと実行、Eclipse                 |

## 全体像

```mermaid
flowchart LR
  screen["画面（/diary/format/）"] -->|"GET /api/diary/types"| controller["DiaryFormatController"]
  screen -->|"POST /api/diary/format/plan・backup・apply"| controller
  properties["application.yml と .env"] --> propertiesModel["DiaryPropertiesModel"]
  controller --> typeService["DiaryTypeServiceImpl"]
  controller --> formatService["DiaryFormatServiceImpl"]
  propertiesModel --> typeService
  propertiesModel --> formatService
  typeService -->|"読み取り"| diaryExcel["マラソン日記の Excel"]
  formatService -->|"揃えて上書き"| diaryExcel
  formatService -->|"コピー"| backupDir["ルート名_backup_日時"]
  recordScreen["画面（/diary/records/・/diary/analysis/）"] -->|"GET /api/diary/records/meta、POST /api/diary/records/search"| recordController["DiaryRecordController"]
  recordScreen -->|"POST /api/diary/analysis"| analysisController["DiaryAnalysisController"]
  recordController --> recordService["DiaryRecordServiceImpl"]
  analysisController --> analysisService["DiaryAnalysisServiceImpl"]
  recordService --> queryLogic["DiaryRecordQueryLogic（読み込みはメモリにキャッシュ）"]
  analysisService --> queryLogic
  queryLogic -->|"読み取り（日シートと「リスト」シート）"| diaryExcel
  checkScreen["画面（/diary/check/）"] -->|"GET /api/diary/check"| checkController["DiaryCheckController"]
  checkController --> checkService["DiaryCheckServiceImpl"]
  checkService --> checkLoad["DiaryCheckLoadLogic（全期間。メモリにキャッシュ）"]
  checkService --> checkLogic["DiaryCheckLogic"]
  checkLoad -->|"読み取り（日シートと「リスト」シート）"| diaryExcel
```

## 関連ドキュメント

- [設計書の入口](../design.md): フロントエンド設計書とバックエンド設計書の案内
- [全体構成](../overview.md): 配信構成、データの流れ、`.env`
- [日記 Excel の判別と揃えの仕様](../diary-format-spec.md): 判別と揃えのルール、JSON の形式
- [日記一覧・分析の仕様](../diary-record-spec.md): 列とデータ型、「リスト」シート、検索条件、分析タイプとグラフ、JSON の形式
- [日記チェックの仕様](../diary-check-spec.md): 対象、データ行、作業中、各列の判定、`24:00` の解釈、JSON の形式
- [gr003 の AGENTS.md](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/AGENTS.md): パッケージ構成、コーディングルール、テストの書き方
- [フロントエンド設計書](frontend.md): 画面が API を呼ぶときの設計
