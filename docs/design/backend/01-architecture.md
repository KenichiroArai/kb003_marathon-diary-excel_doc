# 01. 全体構成

[設計書の目次へ戻る](../backend.md)

## ディレクトリ構成

ルートパッケージは `kmg.gr.gr003.marathondiaryexcel` です。各パッケージに `package-info.java` を置きます。起動クラス、`infrastructure`（共通）、機能パッケージ `diary` を直下に置きます。

```text
gr003_marathon-diary-excel/
  pom.xml
  .env.example                    # .env の見本（.env は Git 管理しない）
  launch/                         # Eclipse の実行の構成
  src/main/java/kmg/gr/gr003/marathondiaryexcel/
    MarathonDiaryExcelApplication.java         # 起動クラス（.env を読んで Spring Boot を起動する）
    infrastructure/               # 共通（業務を知らない）
      env/                        # EnvFileLoader（.env を system property へ）
      context/                    # MarathonDiaryExcelMessageSource
      types/msg/                  # Gr003GenMsgTypes、Gr003LogMsgTypes、Gr003ValMsgTypes
    diary/                        # 機能パッケージ（日記の Excel 全般）
      presentation/               # REST API の入出力層
        controller/               # DiaryFormatController、DiaryRecordController、DiaryAnalysisController、DiaryCheckController
        service/                  # DiaryTypeService、DiaryFormatService、DiaryRecordService、DiaryAnalysisService、DiaryCheckService（実装は application）
        model/                    # DiaryPropertiesModel、DiaryRecordPropertiesModel（@ConfigurationProperties）
        dto/                      # リクエスト・レスポンス（API 境界の JSON の形）
      application/                # ユースケース
        service/impl/             # DiaryTypeServiceImpl、DiaryFormatServiceImpl、DiaryRecordServiceImpl、DiaryAnalysisServiceImpl、DiaryCheckServiceImpl
        logic/                    # DiaryTypeSurveyLogic、DiaryFormatAlignLogic、DiaryRecordLoadLogic、DiaryRecordFilterLogic、DiaryAnalysisLogic、DiaryCheckLoadLogic、DiaryCheckLogic（実装は domain）
                                  # DiaryRecordQueryLogic、DiaryRecordRequestLogic、DiaryRecordFormatLogic（自層の部品）
        model/                    # 業務モデル（判別結果、揃えの結果、日記の行、検索条件、分析結果、日記チェックの結果など）
        types/                    # DaySheetNamingTypes、DiaryTypeFileHintReasonTypes、日記一覧・分析の列挙型（列、データ型、分析タイプ、グラフなど）、DiaryCheckIssueTypes
      domain/                     # 共通ロジック
        logic/                    # DiaryTypeClassifyLogic、DiaryFormatHeaderRules、DiaryRecordRowMapLogic（自層の部品）
        logic/impl/               # 判別・揃え・一覧の読み込み・絞り込み・分析・日記チェックのロジックの実装と、並列処理のタスク
        repository/excel/dao/     # DiaryExcelDao、DiaryFormatExcelDao、DiaryRecordExcelDao（実装は repository）
        dto/                      # repository と受け渡す DTO
        types/                    # DiaryFileNameTypes、DiarySheetPatternTypes
      repository/                 # データアクセス
        excel/dao/                # DiaryExcelDaoImpl、DiaryFormatExcelDaoImpl、DiaryRecordExcelDaoImpl（POI）
        excel/dto/                # セルのスナップショット、正規スタイル、1 ファイルの処理結果
  src/main/resources/
    application.yml
    messages.properties
    messages-log.properties
    logback-spring.xml
```

各層の役割は次のとおりです。

| 層                | 役割                                                                                                |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| `presentation/`   | HTTP リクエストと設定ファイルを受け取り、サービスを呼ぶ。業務結果を API レスポンスへ変換する        |
| `application/`    | 判別・揃え・バックアップ、一覧の検索・分析、日記チェックの一連の流れを組み立てる。判別結果のキャッシュを持つ。列や分析タイプ、不備の種類などの定義（列挙型）を持つ |
| `domain/`         | ファイルの分類、タイプの集計、基準と確認位置の算出、並列実行。日記の行の読み込み（キャッシュ）、絞り込み、集計、日記チェックの判定。repository に求めるインタフェースを持つ |
| `infrastructure/` | `.env` の読み込みとメッセージの取得。業務の判断や機能固有の設定値は持たない                         |
| `repository/`     | POI による Excel の読み取り・書き込みと、ルートのコピー                                             |

## 処理の流れと依存の向き

処理の呼び出しは上から下へ進みます。依存（import）はその逆で、すぐ上の層だけを参照します（依存性逆転）。下の層を差し替えても、上の層のコードは変えません。

```mermaid
flowchart LR
  entryPoint["MarathonDiaryExcelApplication"] -.->|"起動"| presentation
  presentation -->|"呼び出し"| application
  application -->|"呼び出し"| domain
  domain -->|"呼び出し"| repository
```

```mermaid
flowchart LR
  repository -->|"domain のインタフェースを実装"| domain
  domain -->|"application のインタフェースを実装"| application
  application -->|"presentation のインタフェースを実装"| presentation
  infrastructureNode["infrastructure（全層から利用可）"]
```

| 呼ぶ側       | 自層に置くもの                                                            | 実装する層  |
| ------------ | ------------------------------------------------------------------------- | ----------- |
| presentation | `DiaryTypeService`、`DiaryFormatService`、`DiaryRecordService`、`DiaryAnalysisService`、`DiaryCheckService`、`DiaryPropertiesModel`、`DiaryRecordPropertiesModel`、API の DTO | application |
| application  | `DiaryTypeSurveyLogic`、`DiaryFormatAlignLogic`、`DiaryRecordLoadLogic`、`DiaryRecordFilterLogic`、`DiaryAnalysisLogic`、`DiaryCheckLoadLogic`、`DiaryCheckLogic`、業務モデル、列挙型 | domain      |
| domain       | `DiaryExcelDao`、`DiaryFormatExcelDao`、`DiaryRecordExcelDao`、DTO        | repository  |

- infrastructure は全層から参照してよい。infrastructure から他の層は参照しない
- 層の飛び越しと、処理の流れと同じ向きの参照は禁止する
- これらの制限は [ArchitectureTest](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/test/java/kmg/gr/gr003/marathondiaryexcel/ArchitectureTest.java) で検査する（[05. 品質・運用](05-quality.md)）
- repository の DAO 実装は、シート名の判定などに domain の `DiaryTypeClassifyLogic` と `DiaryFormatHeaderRules` を使う（repository から domain への参照なので許可される）

### コンポーネント

層をコンポーネントとし、矢印はインタフェースを要求する側から、その実装へ向かいます。ラベルは要求するインタフェースまたは部品です。

```mermaid
flowchart TB
  subgraph presentationLayer [presentation]
    controller["DiaryFormatController"]
    props["DiaryPropertiesModel"]
  end
  subgraph applicationLayer [application]
    typeService["DiaryTypeServiceImpl"]
    formatService["DiaryFormatServiceImpl"]
  end
  subgraph domainLayer [domain]
    surveyLogic["DiaryTypeSurveyLogicImpl"]
    alignLogic["DiaryFormatAlignLogicImpl"]
    classifyLogic["DiaryTypeClassifyLogic"]
    headerRules["DiaryFormatHeaderRules"]
  end
  subgraph repositoryLayer [repository]
    excelDao["DiaryExcelDaoImpl"]
    formatDao["DiaryFormatExcelDaoImpl"]
  end
  diaryFiles["マラソン日記の Excel"]
  backupDir["バックアップ先"]

  controller -->|"DiaryTypeService"| typeService
  controller -->|"DiaryFormatService"| formatService
  typeService -->|"DiaryPropertiesModel"| props
  formatService -->|"DiaryPropertiesModel"| props
  formatService -->|"DiaryTypeService（基準タイプの取得、キャッシュ破棄）"| typeService
  typeService -->|"DiaryTypeSurveyLogic"| surveyLogic
  formatService -->|"DiaryFormatAlignLogic"| alignLogic
  surveyLogic -->|"DiaryExcelDao"| excelDao
  surveyLogic --> classifyLogic
  alignLogic -->|"DiaryFormatExcelDao"| formatDao
  excelDao --> classifyLogic
  formatDao --> classifyLogic
  formatDao --> headerRules
  excelDao -->|"読み取り"| diaryFiles
  formatDao -->|"読み取り・上書き"| diaryFiles
  formatDao -->|"コピー"| backupDir
```

`DiaryFormatServiceImpl` は、揃えの目標（基準タイプのヘッダと基準ファイルの列幅）を得るために、同じ層の `DiaryTypeService` を使います。適用後は `DiaryTypeService.clearCache` で判別のキャッシュを捨てます。

日記一覧と日記分析のコンポーネントは次のとおりです。一覧と分析は、同じ `DiaryRecordQueryLogic`（年月範囲を決めて読み込み、絞り込む）を共有します。

```mermaid
flowchart TB
  subgraph presentationLayer2 [presentation]
    recordController["DiaryRecordController"]
    analysisController["DiaryAnalysisController"]
    diaryProps["DiaryPropertiesModel"]
    recordProps["DiaryRecordPropertiesModel"]
  end
  subgraph applicationLayer2 [application]
    recordService["DiaryRecordServiceImpl"]
    analysisService["DiaryAnalysisServiceImpl"]
    queryLogic["DiaryRecordQueryLogic"]
    requestLogic["DiaryRecordRequestLogic"]
    formatLogic["DiaryRecordFormatLogic"]
  end
  subgraph domainLayer2 [domain]
    loadLogic["DiaryRecordLoadLogicImpl（メモリのキャッシュ）"]
    filterLogic["DiaryRecordFilterLogicImpl"]
    analysisLogic["DiaryAnalysisLogicImpl"]
    rowMapLogic["DiaryRecordRowMapLogic"]
    classifyLogic2["DiaryTypeClassifyLogic"]
    headerRules2["DiaryFormatHeaderRules"]
  end
  subgraph repositoryLayer2 [repository]
    excelDao2["DiaryExcelDaoImpl（ファイルの列挙）"]
    recordDao["DiaryRecordExcelDaoImpl"]
  end
  diaryFiles2["マラソン日記の Excel"]

  recordController -->|"DiaryRecordService"| recordService
  analysisController -->|"DiaryAnalysisService"| analysisService
  recordService --> queryLogic
  recordService --> requestLogic
  recordService --> formatLogic
  recordService -->|"DiaryRecordFilterLogic（選択肢の値の収集）"| filterLogic
  recordService -->|"DiaryRecordPropertiesModel"| recordProps
  analysisService --> queryLogic
  analysisService --> requestLogic
  analysisService -->|"DiaryAnalysisLogic"| analysisLogic
  queryLogic -->|"DiaryPropertiesModel"| diaryProps
  queryLogic --> requestLogic
  queryLogic -->|"DiaryRecordLoadLogic"| loadLogic
  queryLogic -->|"DiaryRecordFilterLogic"| filterLogic
  requestLogic -->|"DiaryRecordPropertiesModel"| recordProps
  analysisLogic --> formatLogic
  loadLogic -->|"DiaryExcelDao"| excelDao2
  loadLogic -->|"DiaryRecordExcelDao"| recordDao
  loadLogic --> rowMapLogic
  rowMapLogic --> classifyLogic2
  rowMapLogic --> headerRules2
  recordDao --> classifyLogic2
  excelDao2 -->|"列挙"| diaryFiles2
  recordDao -->|"読み取り"| diaryFiles2
```

`DiaryAnalysisLogicImpl`（domain）は、要約の時間や数値の表示に application の `DiaryRecordFormatLogic` を使います（domain から application への参照なので許可される）。

日記チェックのコンポーネントは次のとおりです。読み込みは一覧・分析と同じ DAO と `DiaryRecordRowMapLogic` を使い、判定は `DiaryCheckLogicImpl` が行います。

```mermaid
flowchart TB
  subgraph presentationLayer3 [presentation]
    checkController["DiaryCheckController"]
    diaryProps3["DiaryPropertiesModel"]
  end
  subgraph applicationLayer3 [application]
    checkService["DiaryCheckServiceImpl"]
  end
  subgraph domainLayer3 [domain]
    checkLoadLogic["DiaryCheckLoadLogicImpl（メモリのキャッシュ）"]
    checkLogic["DiaryCheckLogicImpl"]
    rowMapLogic3["DiaryRecordRowMapLogic"]
    classifyLogic3["DiaryTypeClassifyLogic"]
    headerRules3["DiaryFormatHeaderRules"]
  end
  subgraph repositoryLayer3 [repository]
    excelDao3["DiaryExcelDaoImpl（ファイルの列挙）"]
    recordDao3["DiaryRecordExcelDaoImpl"]
  end
  diaryFiles3["マラソン日記の Excel"]

  checkController -->|"DiaryCheckService"| checkService
  checkService -->|"DiaryPropertiesModel"| diaryProps3
  checkService -->|"DiaryCheckLoadLogic"| checkLoadLogic
  checkService -->|"DiaryCheckLogic"| checkLogic
  checkLoadLogic -->|"DiaryExcelDao"| excelDao3
  checkLoadLogic -->|"DiaryRecordExcelDao"| recordDao3
  checkLoadLogic --> rowMapLogic3
  rowMapLogic3 --> classifyLogic3
  rowMapLogic3 --> headerRules3
  recordDao3 --> classifyLogic3
  excelDao3 -->|"列挙"| diaryFiles3
  recordDao3 -->|"読み取り"| diaryFiles3
```

## 起動

[MarathonDiaryExcelApplication](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/MarathonDiaryExcelApplication.java) の `main` は、次の 2 つだけを行います。`@ConfigurationPropertiesScan` で presentation の設定クラスを読み込みます。

1. `EnvFileLoader.load()` で `.env` を system property に載せる（[全体構成](../../overview.md)）
2. `SpringApplication.run` で Spring Boot を起動する

[application.yml](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/resources/application.yml) の主な設定は次のとおりです。

| 設定                                                                     | 値                                       |
| ------------------------------------------------------------------------ | ---------------------------------------- |
| `server.port`                                                            | `8080`                                   |
| `spring.messages.basename`                                               | `messages,messages-log`                  |
| `spring.messages.encoding`                                               | `UTF-8`                                  |
| `gr003.diary.root-dir`                                                   | `${MARATHON_DIARY_ROOT_DIR:}`（未設定は空） |
| `gr003.diary.parallelism`                                                | `0`（0 以下は CPU 数）                   |
| `gr003.diary.record.*`                                                   | 日記一覧・分析の設定（既定の月数、最大の月数、ページの件数、分析の上位件数など。[日記一覧・分析の仕様](../../diary-record-spec.md#設定)） |
| `logging.level.org.apache.poi.openxml4j.opc.PackageRelationshipCollection` | `OFF`（不正なハイパーリンクの POI のエラーを抑える） |

画面の静的ファイルは `target/classes/static`（jar の `static/`）にあり、Spring Boot の既定の静的リソース配信で返します。

## DI

実装クラスは Spring の Bean として登録し、コンストラクタの引数で受け取ります。コンストラクタが 1 つのときは `@Autowired` を付けず、フィールドにも付けません。注入するフィールドは `private final` にします。

| 種類                                                         | アノテーション    | クラス                                                                     |
| ------------------------------------------------------------ | ----------------- | -------------------------------------------------------------------------- |
| コントローラ                                                 | `@RestController` | `DiaryFormatController`、`DiaryRecordController`、`DiaryAnalysisController`、`DiaryCheckController` |
| サービス（`service/impl/`）                                  | `@Service`        | `DiaryTypeServiceImpl`、`DiaryFormatServiceImpl`、`DiaryRecordServiceImpl`、`DiaryAnalysisServiceImpl`、`DiaryCheckServiceImpl` |
| ロジック                                                     | `@Component`      | `DiaryTypeSurveyLogicImpl`、`DiaryFormatAlignLogicImpl`、`DiaryTypeClassifyLogic`、`DiaryFormatHeaderRules`、`DiaryRecordQueryLogic`、`DiaryRecordRequestLogic`、`DiaryRecordFormatLogic`、`DiaryRecordLoadLogicImpl`、`DiaryRecordFilterLogicImpl`、`DiaryAnalysisLogicImpl`、`DiaryRecordRowMapLogic`、`DiaryCheckLoadLogicImpl`、`DiaryCheckLogicImpl` |
| DAO の実装                                                   | `@Repository`     | `DiaryExcelDaoImpl`、`DiaryFormatExcelDaoImpl`、`DiaryRecordExcelDaoImpl`  |
| メッセージ                                                   | `@Component`      | `MarathonDiaryExcelMessageSource`                                                       |

- 現状の Bean はすべてシングルトンです。`initialize` で状態を持つ Bean（prototype）はまだありません。状態を持たせるときは [gr003 の AGENTS.md](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/AGENTS.md) の DI のルール（`initialize`、`@Scope("prototype")`、`ObjectProvider`）に従います
- 例外として `DiaryTypeServiceImpl` は判別結果のキャッシュ（`volatile` のフィールド）を持ちます。ルートは起動時に固定なので、アプリケーション全体で 1 つのキャッシュを共有します
- 同じく `DiaryRecordLoadLogicImpl` は、日記一覧・分析の読み込み結果をファイルのパスごとに `ConcurrentHashMap` で持ちます（メモリだけ。更新日時が変わったファイルだけ読み直す）
- `DiaryCheckLoadLogicImpl` も、日記チェック用の読み込み結果を同じやり方で持ちます。一覧・分析のキャッシュとは別です
- 並列処理の 1 ファイル分のタスク（`DiaryTypeFileSurveyTask`、`DiaryFormatAlignFileTask`）は Bean ではなく、ロジックが実行のたびに `new` で作ります（[03. 処理設計](03-processing.md)）
