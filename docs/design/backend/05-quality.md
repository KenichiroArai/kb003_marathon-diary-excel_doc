# 05. 品質・運用

[設計書の目次へ戻る](../backend.md)

## テスト

テストは `src/test/java` に、main と同じパッケージ構成で置きます。書き方（メソッド名 `testXxx_normalYyy`、期待値・準備・実行・検証の順、`KmgReflectionModelImpl` による private へのアクセスなど）は [gr003 の AGENTS.md](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/AGENTS.md) のテストのルールに従います。

| 対象                     | 主なテストクラス                                                                                                   | 方法                                 |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------ |
| 起動                     | `MarathonDiaryExcelApplicationTest`                                                                                             | Spring のコンテキストの読み込み      |
| 層のルール               | `ArchitectureTest`                                                                                                 | ArchUnit                             |
| presentation             | `DiaryFormatControllerTest`、`DiaryFormatAlignRequestTest`、`DiaryTypesResponseTest`、`DiaryPropertiesModelTest`   | MockMvc、単体                        |
| application              | `DiaryTypeServiceImplTest`、`DiaryFormatServiceImplTest`、`DaySheetNamingTypesTest`、`DiaryTypeFileHintReasonTypesTest` | 単体                             |
| domain                   | `DiaryTypeSurveyLogicImplTest`、`DiaryTypeFileSurveyTaskTest`、`DiaryTypeFileSurveyOutcomeTest`、`DiaryTypeClassifyLogicTest`、`DiaryFormatAlignLogicImplTest`、`DiaryFormatAlignFileTaskTest`、`DiaryFormatHeaderRulesTest`、`DiaryFileNameTypesTest`、`DiarySheetPatternTypesTest` | 単体（モック、または一時フォルダに作った Excel） |
| repository               | `DiaryExcelDaoImplTest`、`DiaryFormatExcelDaoImplTest`、各 `excel/dto` のテスト                                     | 一時フォルダ（`@TempDir`）に作った Excel |
| infrastructure           | `EnvFileLoaderTest`、`MarathonDiaryExcelMessageSourceTest`、各メッセージの種類のテスト                                          | 単体                                 |

日記一覧・分析のテストは次のとおりです。

| 対象                     | 主なテストクラス                                                                                                   | 方法                                 |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------ |
| presentation             | `DiaryRecordControllerTest`、`DiaryAnalysisControllerTest`、`DiaryRecordPropertiesModelTest`                       | `@WebMvcTest` と `@MockitoBean`、単体 |
| application              | `DiaryRecordServiceImplTest`、`DiaryAnalysisServiceImplTest`、`DiaryRecordQueryLogicTest`、`DiaryRecordRequestLogicTest`、`DiaryRecordFormatLogicTest`、`DiaryRecordModelTest`、各列挙型のテスト | 単体（モック） |
| domain                   | `DiaryRecordLoadLogicImplTest`、`DiaryRecordRowMapLogicTest`、`DiaryRecordFilterLogicImplTest`、`DiaryAnalysisLogicImplTest` | 単体（モック、または一時フォルダに作った Excel） |
| repository               | `DiaryRecordExcelDaoImplTest`                                                                                       | 一時フォルダ（`@TempDir`）に作った Excel（日シートと「リスト」シート） |

日記チェックのテストは次のとおりです。

| 対象                     | 主なテストクラス                                                                                                   | 方法                                 |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------ |
| presentation             | `DiaryCheckControllerTest`、`DiaryCheckDtosTest`                                                                   | `@WebMvcTest` と `@MockitoBean`、単体 |
| application              | `DiaryCheckServiceImplTest`、`DiaryCheckIssueTypesTest`、`DiaryCheckModelsTest`                                     | 単体（モック）                       |
| domain                   | `DiaryCheckLoadLogicImplTest`、`DiaryCheckLogicImplTest`                                                           | 単体（モック、または一時フォルダに作った Excel） |

- 実際のマラソン日記のルートは使いません。Excel はテストの中で POI で作ります
- テストの値（カテゴリ名、内容、チケット番号、パス）はすべて架空の値（`カテゴリA`、`作業X　テスト内容`、`#0001`、`D:\path\to\マラソン日記` など）にし、実データの値を書きません
- ローカルの `.env` の有無にも依存させません。`.env` を読むテストは `@TempDir` に `.env` を作ります
- JaCoCo で行・分岐のカバレッジ 100% を `mvn test` の条件にしています。メソッドの循環的複雑度は 15 以下です（`pom.xml` の `jacoco-maven-plugin` の `check`）
- カバレッジの実行データは `target/jacoco.exec` に出し、Eclipse のカバレッジ表示と共有します。レポートは `target/site/jacoco/index.html` です

## ArchUnit

[ArchitectureTest](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/test/java/kmg/gr/gr003/marathondiaryexcel/ArchitectureTest.java) は本番コード（テストを除く）を対象に、次を検査します。違反があると `mvn test` が失敗します。

| テスト                                              | 検査する内容                                                                                                   |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `testLayerDependencies_normalOnlyNextLayer`         | 層の参照はすぐ上の層だけ。presentation は application から、application は domain から、domain は repository からだけ参照される。起動クラスと repository はどの層からも参照されない。infrastructure は他の層を参照しない |
| `testInjection_normalConstructorInjection`          | Bean のフィールドに `@Autowired` が無い。コンストラクタが 1 つなら `@Autowired` を付けず、2 つ以上なら 1 つだけに付ける |
| `testSettings_normalNoValueAnnotation`              | `@Value` を使わない                                                                                            |
| `testSettings_normalPropertiesOnlyPresentation`     | `@ConfigurationProperties` は presentation にだけ置く                                                          |
| `testJsonAnnotation_normalOnlyAllowedDtoPackages`   | Jackson のアノテーションは presentation と repository の `dto` にだけ置く                                       |
| `testLogic_normalNoServiceDependency`               | ロジック（`logic`）はサービス（`service`）を参照しない                                                         |

## メッセージとログ

メッセージの種類は `infrastructure/types/msg` の列挙型、文面は `src/main/resources` のプロパティに置きます。取得は `MarathonDiaryExcelMessageSource` を使います。

| 種類           | 列挙型             | プロパティ                | コード                |
| -------------- | ------------------ | ------------------------- | --------------------- |
| 一般（使い方、例外） | `Gr003GenMsgTypes` | `messages.properties`     | `GR003_GEN` + 5 桁    |
| ログ           | `Gr003LogMsgTypes` | `messages-log.properties` | `GR003_LOG` + 5 桁    |
| バリデーション | `Gr003ValMsgTypes` | `messages.properties`     | `GR003_VAL` + 5 桁    |

5 桁の採番は、1 桁目が層（`0` 共通、`1` domain、`2` infrastructure、`3` application、`4` presentation、`5` repository）、2 桁目が層内の区分、3〜5 桁目が連番です。詳細は [gr003 の AGENTS.md](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/AGENTS.md) の「文字列（メッセージ）の管理」を参照してください。

現状と目標の差は次のとおりです。メッセージを追加するときは、目標の形へ寄せてください。

| 項目                         | 現状                                                                                       | 目標                                                  |
| ---------------------------- | ------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| メッセージの定義             | 各列挙型とプロパティは `NONE`（指定無し）だけ                                              | 出力箇所ごとに固有のコードを採番する                  |
| ログの文面                   | `DiaryTypeServiceImpl`、`DiaryFormatServiceImpl`、`DiaryRecordServiceImpl`、`DiaryAnalysisServiceImpl`、`DiaryCheckServiceImpl` で文字列リテラルを直接書いている（開始・完了・キャッシュ返却・バックアップ・件数） | `Gr003LogMsgTypes` と `getLogMessage` で取得する      |
| API のエラー文言             | `MARATHON_DIARY_ROOT_DIR が未設定です`、`日シートがありません`、`列「…」では「…」の分析を使えません`、`リストにカテゴリ列がありません` などを文字列リテラルで持つ | `Gr003GenMsgTypes` に定義する                         |
| 揃えの状態                   | `planned` などを各実装クラスの文字列定数で持つ                                             | 列挙型（`XxxTypes`）にする                            |

### ログの設定

[logback-spring.xml](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/resources/logback-spring.xml) はコンソールだけに出力します。

- 形式: 日時、起動からの経過ミリ秒、レベル、アプリ名、呼び出し元（クラス・メソッド・行）、スレッド名、メッセージ
- ルートのレベルは `INFO` です
- POI の `PackageRelationshipCollection` のログは `OFF` にします（不正なハイパーリンクを含む Excel で大量のエラーが出るため）
- 日記の中身は秘匿するため、ログには件数、相対パス、経過時間だけを出し、行の値（内容、カテゴリ名など）は出しません

## ビルドと実行

```bash
# mk003 のビルド + テスト（JaCoCo 100% チェック）+ 実行可能 jar の作成（gr003 で実行）
mvn clean package

# mk003 のビルドと同梱を省略してテストだけ実行
mvn test -Dskip.frontend=true

# 起動（http://localhost:8080/）
java -jar target/gr003_marathon-diary-excel-0.3.0.jar
```

Maven のフェーズとプラグインの関係は次のとおりです。

| フェーズ             | プラグイン                 | 内容                                                                             |
| -------------------- | -------------------------- | -------------------------------------------------------------------------------- |
| `generate-resources` | `frontend-maven-plugin`    | `target/frontend-tools/` に Node v26.2.0 を取得し、兄弟ディレクトリの mk003 で `npm ci`、`npm run build` を実行する |
| `process-resources`  | `maven-resources-plugin`   | mk003 の `out/` を `target/classes/static` へコピーする                          |
| `test`               | `maven-surefire-plugin`、`jacoco-maven-plugin` | `**/*Test.java` を実行し、カバレッジを検査する                |
| `package`            | `spring-boot-maven-plugin` | 実行可能 jar を作る                                                              |

`-Dskip.frontend=true` は `frontend-maven-plugin` と mk003 の `out/` のコピーの両方を省略します。mk003 の場所は `pom.xml` の `frontend.directory`（既定 `../mk003_marathon-diary-excel_web-next`）です。

kmg-core と kmg-fund は GitHub Packages から取得するため、`~/.m2/settings.xml` に認証情報（`github-kmg-core`、`github-kmg-fund`）が必要です。

## Eclipse

- 「ファイル」→「インポート」→「Maven」→「既存 Maven プロジェクト」で読み込みます。JDK 25 を実行環境 `JavaSE-25` に割り当てます
- 初回は `launch/` の「marathon-diary-excel（mvn clean package）」を実行し、画面を `target/classes/static` に置きます（Eclipse の自動ビルドでは npm は実行されません）
- 起動は [launch/](https://github.com/KenichiroArai/gr003_marathon-diary-excel/tree/main/launch) の「marathon-diary-excel（起動）」です。デバッグ起動し、画面を直しながら確認するときは mk003 で `npm run dev` を併用します
- `.project`、`.classpath`、`.settings/` は Git で管理します。`pom.xml` を変えたら「Maven」→「プロジェクトの更新」で反映し、差分を確認します。`bin/` は管理しません

## 機能の追加手順

1. 画面を足すときは、`presentation/controller/` に画面ごとのコントローラを追加し、API のパスを `/api/diary/<画面>/...` にする
2. ユースケースごとに `presentation/service/` にインタフェース、`application/service/impl/` に実装を置く
3. domain に求めるロジックを `application/logic/` に、実装を `domain/logic/impl/` に置く。Excel などへのアクセスは `domain/repository/<用途>/dao/` にインタフェース、`repository/<用途>/dao/` に実装を置く
4. データの型は呼ぶ側の層の `model/`・`dto/`、固定の文字列は使う層の `types/` に置く。Excel の中身の定義（列、データ型など）は列挙型、調整できる値は `application.yml` の設定にし、ロジックに書かない。Excel の中で管理する値（「リスト」シートの選択肢など）はコードにも設定にも書かず、データとして読む
5. テストを追加し、`mvn test` で ArchUnit とカバレッジ 100% を通す
6. API の形を変えたら mk003 の `model/` を合わせ、[gr003 の README.md](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/README.md) のエンドポイント一覧と、本設計書の関係する章を更新する
