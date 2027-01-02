# 04. モジュール設計

[設計書の目次へ戻る](../backend.md)

層ごとのクラスと役割です。パッケージ `kmg.gr.gr003.marathondiaryexcel.diary` 配下は、`diary.` を省いて記載します。

## presentation

```mermaid
classDiagram
  class DiaryFormatController {
    getTypes(boolean refresh) DiaryTypesResponse
    plan(DiaryFormatAlignRequest) DiaryFormatAlignResponse
    backup() DiaryFormatBackupResponse
    apply(DiaryFormatAlignRequest) DiaryFormatAlignResponse
  }
  class DiaryTypeService {
    <<interface>>
    clearCache()
    getTypes() DiaryTypesResponse
    getTypes(boolean refresh) DiaryTypesResponse
  }
  class DiaryFormatService {
    <<interface>>
    plan(DiaryFormatAlignRequest) DiaryFormatAlignResponse
    backup() DiaryFormatBackupResponse
    apply(DiaryFormatAlignRequest) DiaryFormatAlignResponse
  }
  class DiaryPropertiesModel {
    getRootDir() Path
    getRootDirText() String
    getParallelism() int
    getParallelismSetting() int
  }
  DiaryFormatController --> DiaryTypeService
  DiaryFormatController --> DiaryFormatService
```

| クラス                       | パッケージ                  | 役割                                                                         |
| ---------------------------- | --------------------------- | ---------------------------------------------------------------------------- |
| `DiaryFormatController`      | `presentation.controller`   | フォーマット揃え画面の REST コントローラ。サービスを呼んで結果をそのまま返す |
| `DiaryTypeService`           | `presentation.service`      | タイプ洗い出しのサービス（application に求めるインタフェース）               |
| `DiaryFormatService`         | `presentation.service`      | フォーマット揃えのサービス（同上）                                           |
| `DiaryPropertiesModel`       | `presentation.model`        | `gr003.diary.*` の設定。パスと並列度の変換を持つ                             |
| `DiaryTypesResponse` など    | `presentation.dto`          | API の JSON の形（[02. データ設計](02-data.md)）                             |

日記一覧と日記分析の presentation のクラスは次のとおりです。

```mermaid
classDiagram
  class DiaryRecordController {
    getMeta(String fromYearMonth, String toYearMonth) DiaryRecordMetaResponse
    search(DiaryRecordSearchRequest) DiaryRecordSearchResponse
  }
  class DiaryAnalysisController {
    analyze(DiaryAnalysisRequest) DiaryAnalysisResponse
  }
  class DiaryRecordService {
    <<interface>>
    getMeta(String fromYearMonth, String toYearMonth) DiaryRecordMetaResponse
    search(DiaryRecordSearchRequest) DiaryRecordSearchResponse
  }
  class DiaryAnalysisService {
    <<interface>>
    analyze(DiaryAnalysisRequest) DiaryAnalysisResponse
  }
  class DiaryRecordPropertiesModel {
    getDefaultMonthCount() int
    getMaxMonthCount() int
    getPageSize() int
    getMaxPageSize() int
    getFrequencyTopN() int
    getPieMaxSlices() int
    getHistogramBinCount() int
    getTopicDelimiter() String
  }
  DiaryRecordController --> DiaryRecordService
  DiaryAnalysisController --> DiaryAnalysisService
```

| クラス                       | パッケージ                  | 役割                                                                         |
| ---------------------------- | --------------------------- | ---------------------------------------------------------------------------- |
| `DiaryRecordController`      | `presentation.controller`   | 日記一覧画面の REST コントローラ（`/api/diary/records`）                     |
| `DiaryAnalysisController`    | `presentation.controller`   | 日記分析画面の REST コントローラ（`/api/diary/analysis`）                    |
| `DiaryRecordService`         | `presentation.service`      | 日記一覧のサービス（application に求めるインタフェース）                     |
| `DiaryAnalysisService`       | `presentation.service`      | 日記分析のサービス（同上）                                                   |
| `DiaryRecordPropertiesModel` | `presentation.model`        | `gr003.diary.record.*` の設定（月数、ページの件数、分析の設定）              |

日記チェックの presentation のクラスは次のとおりです。

```mermaid
classDiagram
  class DiaryCheckController {
    check(boolean refresh, Integer year, String yearMonth, String issueType, String keyword, Integer page, Integer pageSize) DiaryCheckResponse
  }
  class DiaryCheckService {
    <<interface>>
    check(boolean refresh, Integer year, String yearMonth, String issueType, String keyword, Integer page, Integer pageSize) DiaryCheckResponse
  }
  DiaryCheckController --> DiaryCheckService
```

| クラス                       | パッケージ                  | 役割                                                                         |
| ---------------------------- | --------------------------- | ---------------------------------------------------------------------------- |
| `DiaryCheckController`       | `presentation.controller`   | 日記チェック画面の REST コントローラ（`/api/diary/check`）                   |
| `DiaryCheckService`          | `presentation.service`      | 日記チェックのサービス（application に求めるインタフェース）                 |

## application

```mermaid
classDiagram
  class DiaryTypeServiceImpl {
    -DiaryPropertiesModel properties
    -DiaryTypeSurveyLogic surveyLogic
    -DiaryTypesResponse cachedResponse
    clearCache()
    getTypes(boolean refresh) DiaryTypesResponse
  }
  class DiaryFormatServiceImpl {
    -DiaryPropertiesModel properties
    -DiaryTypeService diaryTypeService
    -DiaryFormatAlignLogic alignLogic
    plan(request) DiaryFormatAlignResponse
    apply(request) DiaryFormatAlignResponse
    backup() DiaryFormatBackupResponse
  }
  class DiaryTypeSurveyLogic {
    <<interface>>
    survey(Path rootDir, int parallelism) DiaryTypeSurveyModel
  }
  class DiaryFormatAlignLogic {
    <<interface>>
    align(rootDir, relativePaths, targetHeaders, targetColumnWidths, dryRun, parallelism) DiaryFormatAlignResultModel
    backupRoot(Path rootDir) Path
    readDaySheetColumnWidths(Path absolutePath, int columnCount) List
  }
  DiaryTypeService <|.. DiaryTypeServiceImpl
  DiaryFormatService <|.. DiaryFormatServiceImpl
  DiaryTypeServiceImpl --> DiaryTypeSurveyLogic
  DiaryFormatServiceImpl --> DiaryFormatAlignLogic
  DiaryFormatServiceImpl --> DiaryTypeService
```

| クラス                          | パッケージ                         | 役割                                                                                       |
| ------------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------ |
| `DiaryTypeServiceImpl`          | `application.service.impl`         | ルートの確認、キャッシュ、判別ロジックの呼び出し、レスポンスへの変換、開始・完了のログ     |
| `DiaryFormatServiceImpl`        | `application.service.impl`         | 目標ヘッダと列幅の解決、揃えロジックの呼び出し、適用後のキャッシュ破棄、バックアップ       |
| `DiaryTypeSurveyLogic`          | `application.logic`                | 判別のロジック（domain に求めるインタフェース）                                            |
| `DiaryFormatAlignLogic`         | `application.logic`                | 揃え・バックアップ・列幅の読み取りのロジック（同上）                                       |
| 業務モデル                      | `application.model`                | 判別と揃えの結果（[02. データ設計](02-data.md)）                                           |
| `DaySheetNamingTypes`           | `application.types`                | 日シート名パターン（`Number`、`NumberDay`、`DaiNumberDay`、`Mixed`）                       |
| `DiaryTypeFileHintReasonTypes`  | `application.types`                | 確認位置の理由（`Naming`、`Header`、`Sequence`）。表示名を `reason` に使う                 |

日記一覧と日記分析の application のクラスは次のとおりです。

```mermaid
classDiagram
  class DiaryRecordServiceImpl {
    getMeta(fromYearMonth, toYearMonth) DiaryRecordMetaResponse
    search(request) DiaryRecordSearchResponse
  }
  class DiaryAnalysisServiceImpl {
    analyze(request) DiaryAnalysisResponse
  }
  class DiaryRecordQueryLogic {
    query(DiaryRecordSearchRequest) DiaryRecordQueryModel
    findListValues(choiceLists, column)$ List
  }
  class DiaryRecordRequestLogic {
    resolveRange(yearMonths, fromText, toText) DiaryRecordRangeModel
    resolvePage(Integer page, int pageCount) int
    resolvePageSize(Integer pageSize) int
    toCondition(DiaryRecordSearchRequest) DiaryRecordConditionModel
    toAnalysisSettings() DiaryAnalysisSettingsModel
  }
  class DiaryRecordFormatLogic {
    formatMinutes(Long) String
    formatNumber(DiaryColumnDataTypes, long) String
    formatValue(DiaryRecordModel, DiaryRecordColumnTypes) String
  }
  class DiaryRecordLoadLogic {
    <<interface>>
    listYearMonths(Path rootDir) List
    load(Path rootDir, YearMonth from, YearMonth to) DiaryRecordLoadModel
  }
  class DiaryRecordFilterLogic {
    <<interface>>
    collectValues(records, column) List
    filter(records, condition) List
  }
  class DiaryAnalysisLogic {
    <<interface>>
    analyze(records, column, analysisType, granularity, listValues, settings) DiaryAnalysisResultModel
  }
  DiaryRecordService <|.. DiaryRecordServiceImpl
  DiaryAnalysisService <|.. DiaryAnalysisServiceImpl
  DiaryRecordServiceImpl --> DiaryRecordQueryLogic
  DiaryRecordServiceImpl --> DiaryRecordRequestLogic
  DiaryRecordServiceImpl --> DiaryRecordFormatLogic
  DiaryRecordServiceImpl --> DiaryRecordFilterLogic
  DiaryAnalysisServiceImpl --> DiaryRecordQueryLogic
  DiaryAnalysisServiceImpl --> DiaryRecordRequestLogic
  DiaryAnalysisServiceImpl --> DiaryAnalysisLogic
  DiaryRecordQueryLogic --> DiaryRecordRequestLogic
  DiaryRecordQueryLogic --> DiaryRecordLoadLogic
  DiaryRecordQueryLogic --> DiaryRecordFilterLogic
```

| クラス                          | パッケージ                         | 役割                                                                                       |
| ------------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------ |
| `DiaryRecordServiceImpl`        | `application.service.impl`         | 一覧の情報（列、選択肢、使える分析タイプ）と検索結果（ページ分の行）の組み立て、件数のログ |
| `DiaryAnalysisServiceImpl`      | `application.service.impl`         | 列と分析タイプの対応の確認、分析ロジックの呼び出し、レスポンスへの変換、件数のログ         |
| `DiaryRecordQueryLogic`         | `application.logic`                | 一覧と分析で共通の「年月範囲を決めて読み込み、絞り込む」。ルート未設定と走査失敗のエラー   |
| `DiaryRecordRequestLogic`       | `application.logic`                | リクエストを年月範囲、ページ、件数、検索条件、分析の設定にする（設定の範囲に収める）       |
| `DiaryRecordFormatLogic`        | `application.logic`                | 値を表示用の文字列にする（日付、`H:mm`、整数）                                             |
| `DiaryRecordLoadLogic`          | `application.logic`                | 年月範囲の読み込み（domain に求めるインタフェース）                                        |
| `DiaryRecordFilterLogic`        | `application.logic`                | 絞り込み・並び替えと、列の値の収集（同上）                                                 |
| `DiaryAnalysisLogic`            | `application.logic`                | 列と分析タイプでの集計（同上）                                                             |
| 業務モデル                      | `application.model`                | 日記の行、読み込み結果、検索条件、分析結果（[02. データ設計](02-data.md)）                 |
| 日記一覧・分析の列挙型          | `application.types`                | 列、データ型、分析タイプ、グラフ、選択肢の出どころ、並び順、粒度、要約の項目名（[列挙型](#列挙型)） |

日記チェックの application のクラスは次のとおりです。

```mermaid
classDiagram
  class DiaryCheckServiceImpl {
    -DiaryCheckResultModel cachedResult
    check(boolean refresh, Integer year, String yearMonth, String issueType, String keyword, Integer page, Integer pageSize) DiaryCheckResponse
  }
  class DiaryCheckLoadLogic {
    <<interface>>
    clearCache()
    load(Path rootDir) DiaryCheckLoadModel
  }
  class DiaryCheckLogic {
    <<interface>>
    check(DiaryCheckLoadModel load) DiaryCheckResultModel
  }
  DiaryCheckService <|.. DiaryCheckServiceImpl
  DiaryCheckServiceImpl --> DiaryCheckLoadLogic
  DiaryCheckServiceImpl --> DiaryCheckLogic
```

| クラス                          | パッケージ                         | 役割                                                                                       |
| ------------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------ |
| `DiaryCheckServiceImpl`         | `application.service.impl`         | ルートの確認、再読込時のキャッシュと判定結果の破棄、読み込みと判定、キャッシュ済み判定の再利用、年・年月・種類の集計と絞り込み、一覧の検索、ページの切り出し、レスポンスへの変換、件数のログ |
| `DiaryCheckLoadLogic`           | `application.logic`                | 全期間の読み込みとキャッシュ破棄（domain に求めるインタフェース）                          |
| `DiaryCheckLogic`               | `application.logic`                | 読み込んだ日記の判定（同上）                                                               |
| 業務モデル                      | `application.model`                | 読み込み結果、不備、判定結果（[02. データ設計](02-data.md)）                               |
| `DiaryCheckIssueTypes`          | `application.types`                | 不備の種類。画面の絞り込みと理由の文言に使う                                               |

## domain

```mermaid
classDiagram
  class DiaryTypeSurveyLogicImpl {
    survey(Path rootDir, int parallelism) DiaryTypeSurveyModel
  }
  class DiaryFormatAlignLogicImpl {
    align(...) DiaryFormatAlignResultModel
    backupRoot(Path rootDir) Path
    readDaySheetColumnWidths(Path, int) List
  }
  class DiaryTypeClassifyLogic {
    isTargetExcelFileName(String) boolean
    normalizeSheetName(String) String
    isDaySheet(String) boolean
    isIgnoredSheet(String) boolean
    resolveNaming(List) DaySheetNamingTypes
    filterHeaderLabels(List) List
    canonicalizeFormulaHeader(String) String
    createFingerprint(List, DaySheetNamingTypes) String
    extractYear(String) Integer
  }
  class DiaryFormatHeaderRules {
    isFormulaHeader(String) boolean
    isIgnoredMappingLabel(String) boolean
    normalizeLabel(String) String
    toNumberSheetName(String) String
  }
  class DiaryTypeFileSurveyTask {
    call() DiaryTypeFileSurveyOutcome
  }
  class DiaryFormatAlignFileTask {
    call() DiaryFormatAlignFileResultModel
  }
  class DiaryTypeAccumulator {
    add(relativePath, extension, year, sequenceFormulaMissing, snapshot)
    getSnapshots() List
    toGroup(String id) DiaryTypeGroupModel
  }
  class DiaryTypeLatestFileCandidate {
    offer(relativePath, year, fingerprint)
    hasValue() boolean
  }
  class DiaryExcelDao {
    <<interface>>
    listExcelFiles(Path rootDir) List
    readExcelFile(Path rootDir, Path file) DiaryExcelFileDto
  }
  class DiaryFormatExcelDao {
    <<interface>>
    alignFile(absolutePath, relativePath, targetHeaders, targetColumnWidths, dryRun) DiaryFormatAlignFileResultDto
    backupRoot(Path rootDir) Path
    readDaySheetColumnWidths(Path, int) List
  }
  DiaryTypeSurveyLogic <|.. DiaryTypeSurveyLogicImpl
  DiaryFormatAlignLogic <|.. DiaryFormatAlignLogicImpl
  DiaryTypeSurveyLogicImpl --> DiaryExcelDao
  DiaryTypeSurveyLogicImpl --> DiaryTypeClassifyLogic
  DiaryTypeSurveyLogicImpl ..> DiaryTypeFileSurveyTask : new
  DiaryTypeSurveyLogicImpl ..> DiaryTypeAccumulator : new
  DiaryTypeSurveyLogicImpl ..> DiaryTypeLatestFileCandidate : new
  DiaryFormatAlignLogicImpl --> DiaryFormatExcelDao
  DiaryFormatAlignLogicImpl ..> DiaryFormatAlignFileTask : new
```

| クラス                           | パッケージ                      | 役割                                                                                           |
| -------------------------------- | ------------------------------- | ---------------------------------------------------------------------------------------------- |
| `DiaryTypeSurveyLogicImpl`       | `domain.logic.impl`             | 判別の全体。並列実行、集計、ID の付与、基準、確認位置                                          |
| `DiaryFormatAlignLogicImpl`      | `domain.logic.impl`             | 揃えの並列実行と状態ごとの件数集計。バックアップと列幅の読み取りは DAO へ委ねる               |
| `DiaryTypeFileSurveyTask`        | `domain.logic.impl`             | 1 ファイルの判別（読み取り、日シート名パターン、ヘッダ、指紋、年）                             |
| `DiaryTypeFileSurveyOutcome`     | `domain.logic.impl`             | 1 ファイルの判別結果（成功またはエラー）                                                       |
| `DiaryTypeAccumulator`           | `domain.logic.impl`             | 1 タイプ分の集計（件数、年の範囲、拡張子、所属ファイル、連番の欠落、確認位置用の控え）         |
| `DiaryTypeLatestFileCandidate`   | `domain.logic.impl`             | 最新ファイルの候補（年が大きい、同年ならパスが後）                                             |
| `DiaryFormatAlignFileTask`       | `domain.logic.impl`             | 1 ファイルの揃えを DAO に依頼し、結果をモデルにする                                            |
| `DiaryTypeClassifyLogic`         | `domain.logic`                  | 対象ファイル・日シートの判定、パターン、ヘッダの抽出、指紋、年。repository からも使う部品      |
| `DiaryFormatHeaderRules`         | `domain.logic`                  | 揃えのヘッダの読み替え、削除する見出し、数式見出し、シート名の数字化。repository から使う部品 |
| `DiaryExcelDao`                  | `domain.repository.excel.dao`   | 判別用の Excel 読み取り（repository に求めるインタフェース）                                   |
| `DiaryFormatExcelDao`            | `domain.repository.excel.dao`   | 揃え用の Excel 読み書きとバックアップ（同上）                                                  |
| `DiaryFileNameTypes`             | `domain.types`                  | 固定のファイル名・接頭辞・拡張子・シート名（`管理.xlsx`、`マラソン日記_`、`リスト` など）       |
| `DiarySheetPatternTypes`         | `domain.types`                  | シート名と年の正規表現。`getCompiled()` でコンパイル済みの `Pattern` を返す                    |

`DiaryTypeClassifyLogic` と `DiaryFormatHeaderRules` は、自層の中だけで使う部品なのでインタフェースを作らず、`domain.logic` に具象クラスとして置いています。

日記一覧と日記分析の domain のクラスは次のとおりです。

```mermaid
classDiagram
  class DiaryRecordLoadLogicImpl {
    -Map cache
    listYearMonths(Path rootDir) List
    load(Path rootDir, YearMonth from, YearMonth to) DiaryRecordLoadModel
    extractYearMonth(String fileName)$ YearMonth
  }
  class DiaryRecordFilterLogicImpl {
    collectValues(records, column) List
    filter(records, condition) List
  }
  class DiaryAnalysisLogicImpl {
    analyze(records, column, analysisType, granularity, listValues, settings) DiaryAnalysisResultModel
  }
  class DiaryRecordRowMapLogic {
    resolveColumnIndexes(List headers) Map
    resolveDate(YearMonth, String sheetName) LocalDate
    toRecords(relativePath, yearMonth, sheet) List
  }
  class DiaryAnalysisBucket {
    String label
    Boolean inList
    long count
    long totalMinutes
    add(long minutes)
    addAll(DiaryAnalysisBucket)
  }
  class DiaryRecordExcelDao {
    <<interface>>
    readRecordFile(Path file) DiaryRecordFileDto
  }
  DiaryRecordLoadLogic <|.. DiaryRecordLoadLogicImpl
  DiaryRecordFilterLogic <|.. DiaryRecordFilterLogicImpl
  DiaryAnalysisLogic <|.. DiaryAnalysisLogicImpl
  DiaryRecordLoadLogicImpl --> DiaryExcelDao
  DiaryRecordLoadLogicImpl --> DiaryRecordExcelDao
  DiaryRecordLoadLogicImpl --> DiaryRecordRowMapLogic
  DiaryRecordRowMapLogic --> DiaryTypeClassifyLogic
  DiaryRecordRowMapLogic --> DiaryFormatHeaderRules
  DiaryAnalysisLogicImpl ..> DiaryAnalysisBucket : new
  DiaryAnalysisLogicImpl --> DiaryRecordFormatLogic
```

| クラス                           | パッケージ                      | 役割                                                                                           |
| -------------------------------- | ------------------------------- | ---------------------------------------------------------------------------------------------- |
| `DiaryRecordLoadLogicImpl`       | `domain.logic.impl`             | 年月範囲のファイルを並列に読み、ファイルごとにメモリへキャッシュする。「リスト」シートの値を見出しごとに合わせる |
| `DiaryRecordFilterLogicImpl`     | `domain.logic.impl`             | 日付、時間、キーワード、選択肢での絞り込みと、列での並び替え（空は後ろ）。列の値の収集         |
| `DiaryAnalysisLogicImpl`         | `domain.logic.impl`             | 分析タイプごとの集計（基本統計、値ごと、分布、推移、曜日別、時間帯別、作業名ごと）とグラフの種類の決定 |
| `DiaryAnalysisBucket`            | `domain.logic.impl`             | 集計表の 1 区分（名前、「リスト」シートの値か、件数、時間の合計）                              |
| `DiaryRecordRowMapLogic`         | `domain.logic`                  | 日シートの見出しを列に対応付け、日付を作り、セルを日記の行の値にする                           |
| `DiaryRecordExcelDao`            | `domain.repository.excel.dao`   | 一覧・分析用の Excel 読み取り（repository に求めるインタフェース）                             |

日記チェックの domain のクラスは次のとおりです。Excel の読み取りは一覧・分析と同じ `DiaryRecordExcelDao` と `DiaryRecordRowMapLogic` を使います。

```mermaid
classDiagram
  class DiaryCheckLoadLogicImpl {
    -Map cache
    clearCache()
    load(Path rootDir) DiaryCheckLoadModel
  }
  class DiaryCheckLogicImpl {
    check(DiaryCheckLoadModel load) DiaryCheckResultModel
    interpretEnd(Long, Long)$ Long
  }
  DiaryCheckLoadLogic <|.. DiaryCheckLoadLogicImpl
  DiaryCheckLogic <|.. DiaryCheckLogicImpl
  DiaryCheckLoadLogicImpl --> DiaryExcelDao
  DiaryCheckLoadLogicImpl --> DiaryRecordExcelDao
  DiaryCheckLoadLogicImpl --> DiaryRecordRowMapLogic
```

| クラス                           | パッケージ                      | 役割                                                                                           |
| -------------------------------- | ------------------------------- | ---------------------------------------------------------------------------------------------- |
| `DiaryCheckLoadLogicImpl`        | `domain.logic.impl`             | 年月がある全ファイルを並列に読み、ファイルごとにメモリへキャッシュする。カテゴリと最大日を持つ |
| `DiaryCheckLogicImpl`            | `domain.logic.impl`             | データ行の認識、時系列、各列の判定。最新の最終シートでは開始がある行だけをデータにする         |

## repository

```mermaid
classDiagram
  class DiaryExcelDaoImpl {
    listExcelFiles(Path rootDir) List
    readExcelFile(Path rootDir, Path file) DiaryExcelFileDto
  }
  class DiaryFormatExcelDaoImpl {
    alignFile(...) DiaryFormatAlignFileResultDto
    backupRoot(Path rootDir) Path
    readDaySheetColumnWidths(Path, int) List
  }
  class DiaryFormatCellSnapshotDto {
    CellType type
    String stringValue
    double numericValue
    boolean booleanValue
    String formula
    isBlankLike() boolean
  }
  class DiaryFormatCanonicalStylesDto {
    CellStyle header
    CellStyle headerTotalTime
    CellStyle dataLeft
    CellStyle dataCenter
    CellStyle dataCenterTime
  }
  class DiaryFormatAlignOutcomeDto {
    String status
    String message
  }
  DiaryExcelDao <|.. DiaryExcelDaoImpl
  DiaryFormatExcelDao <|.. DiaryFormatExcelDaoImpl
  DiaryExcelDaoImpl --> DiaryTypeClassifyLogic
  DiaryFormatExcelDaoImpl --> DiaryTypeClassifyLogic
  DiaryFormatExcelDaoImpl --> DiaryFormatHeaderRules
  DiaryFormatExcelDaoImpl ..> DiaryFormatCellSnapshotDto
  DiaryFormatExcelDaoImpl ..> DiaryFormatCanonicalStylesDto
  DiaryFormatExcelDaoImpl ..> DiaryFormatAlignOutcomeDto
  class DiaryRecordExcelDaoImpl {
    readRecordFile(Path file) DiaryRecordFileDto
  }
  DiaryRecordExcelDao <|.. DiaryRecordExcelDaoImpl
  DiaryRecordExcelDaoImpl --> DiaryTypeClassifyLogic
```

| クラス                            | パッケージ                 | 役割                                                                                                   |
| --------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------ |
| `DiaryExcelDaoImpl`               | `repository.excel.dao`     | 対象ファイルの列挙、シート名・日シートの見出し・連番の数式の欠落の読み取り（POI、読み取り専用）       |
| `DiaryFormatExcelDaoImpl`         | `repository.excel.dao`     | 日シートの揃え（シート名、列の再構成、数式、書式、AutoFilter、列幅）、保存、バックアップ、列幅の読み取り |
| `DiaryFormatCellSnapshotDto`      | `repository.excel.dto`     | 列を組み直す前のセルの値（型、文字列、数値、真偽、エラー、数式）                                       |
| `DiaryFormatCanonicalStylesDto`   | `repository.excel.dto`     | 1 つの Workbook に作る正規のセルスタイル一式                                                           |
| `DiaryFormatAlignOutcomeDto`      | `repository.excel.dto`     | 1 ファイルの処理結果（状態とメッセージ）                                                               |
| `DiaryRecordExcelDaoImpl`         | `repository.excel.dao`     | 日シートの見出しと空でない行、「リスト」シートの見出しごとの値の読み取り（POI、読み取り専用。列の意味は解釈しない） |

どの DAO も、POI の Zip bomb 判定の下限比率を static 初期化子で `0.001` に緩めています。

## infrastructure

| クラス               | パッケージ                      | 役割                                                                                             |
| -------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------ |
| `EnvFileLoader`      | `infrastructure.env`            | `.env` を探して、未設定のキーだけ system property に載せる。起動クラスから static に呼ぶ        |
| `MarathonDiaryExcelMessageSource` | `infrastructure.context`        | kmg-fund の `KmgMessageSource` を継承したメッセージソース（追加のロジックは持たない）           |
| `Gr003GenMsgTypes`   | `infrastructure.types.msg`      | 一般メッセージ（使い方、例外）の種類。コードは `GR003_GEN` + 5 桁                               |
| `Gr003LogMsgTypes`   | `infrastructure.types.msg`      | ログメッセージの種類。コードは `GR003_LOG` + 5 桁                                               |
| `Gr003ValMsgTypes`   | `infrastructure.types.msg`      | バリデーションメッセージの種類。コードは `GR003_VAL` + 5 桁                                     |

メッセージの種類は、現状 `NONE` だけを定義しています（[05. 品質・運用](05-quality.md)）。

## 列挙型

列挙型は `KmgCmnTypes<String>` を実装し、先頭に `NONE`（指定無し）を置きます。コンストラクタの引数は `displayName`、`key`、`detail` の順で、実際に使う文字列がある場合はその後ろに置きます。

| 列挙型                          | 実際に使う値          | 主な定数                                                                      |
| ------------------------------- | --------------------- | ----------------------------------------------------------------------------- |
| `DaySheetNamingTypes`           | `key`                 | `NUMBER`、`NUMBER_DAY`、`DAI_NUMBER_DAY`、`MIXED`                             |
| `DiaryTypeFileHintReasonTypes`  | `displayName`         | `NAMING`、`HEADER`、`SEQUENCE`                                                |
| `DiaryFileNameTypes`            | `fileName`            | `MANAGEMENT`、`DIARY_FILE_PREFIX`、`LIST_SHEET`、`EXT_XLSX`、`EXT_XLSM`       |
| `DiarySheetPatternTypes`        | `pattern`（`getCompiled`） | `DAY_NUMBER`、`DAY_NUMBER_DAY`、`DAY_DAI_NUMBER_DAY`、`MONTH`、`YEAR_IN_PATH`、`YEAR_MONTH_IN_FILE_NAME` |

日記一覧・分析の列挙型は、Excel の中身の定義（列とデータ型）と、分析・表示の定義をロジックから分けるために置きます。列の値（カテゴリ名など）は列挙型に持たず、Excel の「リスト」シートと日シートから読みます。

| 列挙型                          | 実際に使う値                                                | 主な定数                                                                      |
| ------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `DiaryRecordColumnTypes`        | `key`、`label`（見出し名）、`dataType`、検索での扱いの真偽  | `DATE`、`NUMBER`、`START`、`END`、`DURATION`、`TICKET_NUMBER`、`CATEGORY`、`SEQUENCE`、`CONTENT`、`TICKET_STATUS` |
| `DiaryColumnDataTypes`          | `key`、`analysisTypes`（先頭が既定）                        | `DATE`、`INTEGER`、`TIME`、`DURATION`、`CATEGORY`、`TEXT`                     |
| `DiaryAnalysisTypes`            | `key`、`displayName`、`detail`、`chartType`（既定のグラフ） | `STATISTICS`、`FREQUENCY`、`HISTOGRAM`、`TREND`、`WEEKDAY`、`HOUR_OF_DAY`、`TOPIC` |
| `DiaryChartTypes`               | `key`                                                       | `BAR`、`HORIZONTAL_BAR`、`PIE`、`LINE`、`TABLE`                               |
| `DiaryChoiceSourceTypes`        | `key`                                                       | `LIST`、`DATA`                                                                |
| `DiarySortOrderTypes`           | `key`                                                       | `ASC`、`DESC`                                                                 |
| `DiaryTrendGranularityTypes`    | `key`、`displayName`                                        | `DAY`、`MONTH`、`YEAR`                                                        |
| `DiaryAnalysisLabelTypes`       | `displayName`                                               | `BLANK`、`OTHER`、`COUNT`、`TOTAL_DURATION`、`BLANK_COUNT`、`MIN`、`MAX`、`AVERAGE`、`MEDIAN`、`DISTINCT_COUNT`、`NOT_IN_LIST_COUNT`、`PERIOD_COUNT`、`HOUR_SUFFIX`、`RANGE_SEPARATOR` |

日記チェックの列挙型は次のとおりです。

| 列挙型                          | 実際に使う値                                                | 主な定数                                                                      |
| ------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `DiaryCheckIssueTypes`          | `key`、`displayName`、`detail`                              | `NUMBER_MISSING`、`NUMBER_NOT_FROM_ONE`、`NUMBER_NOT_SEQUENTIAL`、`START_MISSING`、`START_AFTER_END`、`START_BEFORE_PREVIOUS`、`END_MISSING`、`END_BEFORE_START`、`DURATION_MISMATCH`、`TICKET_NUMBER_MISSING`、`CATEGORY_MISSING`、`CATEGORY_NOT_IN_LIST`、`SEQUENCE_MISSING`、`SEQUENCE_MISMATCH`、`CONTENT_MISSING`、`TICKET_STATUS_NOT_DONE` |

キーは画面と API でやり取りするため、PascalCase の英字（`Category`、`Frequency`、`HorizontalBar`、`TicketStatusNotDone` など）にしています。
