# 02. データ設計

[設計書の目次へ戻る](../backend.md)

## 入出力

| 種類       | 場所                                              | 読み書き       | 内容                                                                 |
| ---------- | ------------------------------------------------- | -------------- | -------------------------------------------------------------------- |
| 設定       | `src/main/resources/application.yml`              | 読み取り       | ポート、メッセージ、`gr003.diary.*`                                  |
| 環境       | `.env`、環境変数、system property                 | 読み取り       | `MARATHON_DIARY_ROOT_DIR`                                            |
| 日記 Excel | `<ルート>/**/マラソン日記_*.xlsx`、`*.xlsm`       | 読み取り・上書き | 判別で読み、適用で日シートを揃えて上書き保存する。一覧・分析では年月範囲のファイルの日シートと「リスト」シートを読む（書き換えない）。日記チェックでは年月がある全ファイルの日シートと「リスト」シートを読む（書き換えない） |
| バックアップ | `<ルートの親>/<ルート名>_backup_yyyyMMdd_HHmmss/` | 書き込み       | ルート配下の全フォルダ・全ファイルのコピー                           |
| リクエスト | HTTP（JSON、クエリ）                              | 読み取り       | 揃える対象の相対パス、再走査の指定、年月範囲と検索条件、分析の列と種類、日記チェックの再読込・年・年月・種類・一覧の検索語・ページの指定 |
| レスポンス | HTTP（JSON）                                      | 書き込み       | 判別結果、揃えの結果、バックアップ先、一覧の情報と検索結果、分析結果、日記チェックの結果 |

データベースは使いません。判別結果は `DiaryTypeServiceImpl`、一覧・分析の読み込み結果は `DiaryRecordLoadLogicImpl`、日記チェックの読み込み結果は `DiaryCheckLoadLogicImpl` のメモリ上にだけキャッシュします（再起動で消えます。ファイルには書き出しません）。
Excel の判別・揃えのルールと JSON の項目は [日記 Excel の判別と揃えの仕様](../../diary-format-spec.md)、一覧・分析のルールと JSON の項目は [日記一覧・分析の仕様](../../diary-record-spec.md)、日記チェックのルールと JSON の項目は [日記チェックの仕様](../../diary-check-spec.md) を参照してください。

## 設定の引き継ぎ

設定ファイルは presentation だけが読みます。[DiaryPropertiesModel](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/presentation/model/DiaryPropertiesModel.java) が `gr003.diary.*` をコンストラクタでバインドし、型の変換をコンストラクタで 1 回だけ行います。サービスはこのモデルから値を取り、下の層へはメソッドの引数（`Path rootDir`、`int parallelism`）で渡します。

| 設定キー                  | オリジナル（フィールド） | 変換後（ゲッター）                                    |
| ------------------------- | ------------------------ | ----------------------------------------------------- |
| `gr003.diary.root-dir`    | `rootDir`（`String`。`null` は空文字） | `getRootDir()`: `Path`。空白だけのときは `null`（未設定） |
| `gr003.diary.parallelism` | `parallelism`（`int`）   | `getParallelism()`: 0 以下なら CPU 数（最低 1）       |

```mermaid
flowchart LR
  yml["application.yml / .env"] --> model["DiaryPropertiesModel"]
  model -->|"getRootDir / getParallelism"| typeService["DiaryTypeServiceImpl"]
  model -->|"getRootDir / getParallelism"| formatService["DiaryFormatServiceImpl"]
  typeService -->|"survey(rootDir, parallelism)"| surveyLogic["DiaryTypeSurveyLogic"]
  formatService -->|"align(rootDir, ..., parallelism)"| alignLogic["DiaryFormatAlignLogic"]
```

日記一覧・分析の設定は [DiaryRecordPropertiesModel](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/presentation/model/DiaryRecordPropertiesModel.java) が `gr003.diary.record.*` をバインドします。`DiaryRecordRequestLogic` が年月範囲、ページ、件数を決めるときに使い、分析の設定（上位件数、円グラフの最大の項目数、階級数、作業名の区切り文字）は `DiaryAnalysisSettingsModel` にまとめて domain へ渡します。設定キーと既定値は [日記一覧・分析の仕様](../../diary-record-spec.md#設定) を参照してください。列の値（カテゴリ名など）は設定に置きません。

```mermaid
flowchart LR
  yml2["application.yml"] --> recordModel["DiaryRecordPropertiesModel"]
  recordModel --> requestLogic["DiaryRecordRequestLogic"]
  requestLogic -->|"resolveRange、resolvePage、resolvePageSize"| queryLogic["DiaryRecordQueryLogic・DiaryRecordServiceImpl"]
  requestLogic -->|"toAnalysisSettings"| settings["DiaryAnalysisSettingsModel"]
  settings --> analysisLogic["DiaryAnalysisLogic"]
```

## 層ごとのデータの型

| 層           | パッケージ                   | 型                                                                                                                                                                         |
| ------------ | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| presentation | `presentation/dto/`          | `DiaryTypesResponse`、`DiaryTypeItemDto`、`DiaryTypeFileHintDto`、`DiaryTypeErrorDto`、`DiaryTypeBaselineDto`、`DiaryFormatAlignRequest`、`DiaryFormatAlignResponse`、`DiaryFormatAlignFileResultDto`、`DiaryFormatBackupResponse` |
| presentation | `presentation/model/`        | `DiaryPropertiesModel`                                                                                                                                                     |
| application  | `application/model/`         | `DiaryTypeSurveyModel`、`DiaryTypeGroupModel`、`DiaryTypeFileHintModel`、`DiaryTypeErrorModel`、`DiaryTypeBaselineModel`、`DiaryTypeFileSnapshotModel`、`DiaryExcelFileModel`、`DiaryExcelDaySheetModel`、`DiaryFormatAlignResultModel`、`DiaryFormatAlignFileResultModel` |
| application  | `application/types/`         | `DaySheetNamingTypes`、`DiaryTypeFileHintReasonTypes`                                                                                                                      |
| domain       | `domain/dto/`                | `DiaryExcelFileDto`、`DiaryExcelDaySheetDto`、`DiaryFormatAlignFileResultDto`                                                                                              |
| domain       | `domain/types/`              | `DiaryFileNameTypes`、`DiarySheetPatternTypes`                                                                                                                             |
| domain       | `domain/logic/impl/`（内部） | `DiaryTypeFileSurveyOutcome`、`DiaryTypeAccumulator`、`DiaryTypeLatestFileCandidate`                                                                                       |
| repository   | `repository/excel/dto/`      | `DiaryFormatCellSnapshotDto`、`DiaryFormatCanonicalStylesDto`、`DiaryFormatAlignOutcomeDto`                                                                                |

日記一覧・分析で追加した型は次のとおりです。

| 層           | パッケージ                   | 型                                                                                                                                                                         |
| ------------ | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| presentation | `presentation/dto/`          | `DiaryRecordMetaResponse`、`DiaryRecordColumnDto`、`DiaryAnalysisTypeDto`、`DiaryRecordOptionDto`、`DiaryRecordSearchRequest`、`DiaryRecordChoiceFilterDto`、`DiaryRecordSearchResponse`、`DiaryRecordSearchRowDto`、`DiaryAnalysisRequest`、`DiaryAnalysisResponse`、`DiaryAnalysisSummaryItemDto`、`DiaryAnalysisRowDto`、`DiaryAnalysisSeriesDto`（エラーは `DiaryTypeErrorDto` を共用） |
| presentation | `presentation/model/`        | `DiaryRecordPropertiesModel`                                                                                                                                               |
| application  | `application/model/`         | `DiaryRecordModel`、`DiaryRecordFileModel`、`DiaryRecordLoadModel`、`DiaryRecordChoiceListModel`、`DiaryRecordRangeModel`、`DiaryRecordConditionModel`、`DiaryRecordChoiceFilterModel`、`DiaryRecordQueryModel`、`DiaryAnalysisSettingsModel`、`DiaryAnalysisResultModel`、`DiaryAnalysisSummaryItemModel`、`DiaryAnalysisRowModel`、`DiaryAnalysisSeriesModel` |
| application  | `application/types/`         | `DiaryRecordColumnTypes`、`DiaryColumnDataTypes`、`DiaryAnalysisTypes`、`DiaryChartTypes`、`DiaryChoiceSourceTypes`、`DiarySortOrderTypes`、`DiaryTrendGranularityTypes`、`DiaryAnalysisLabelTypes` |
| domain       | `domain/dto/`                | `DiaryRecordFileDto`、`DiaryRecordSheetDto`、`DiaryRecordRowDto`、`DiaryRecordCellDto`、`DiaryRecordChoiceListDto`                                                          |
| domain       | `domain/logic/impl/`（内部） | `DiaryAnalysisBucket`（集計表の 1 区分の件数と時間の合計）                                                                                                                 |

日記チェックで追加した型は次のとおりです。

| 層           | パッケージ                   | 型                                                                                                                                                                         |
| ------------ | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| presentation | `presentation/dto/`          | `DiaryCheckResponse`、`DiaryCheckIssueTypeDto`、`DiaryCheckIssueDto`、`DiaryCheckYearCountDto`、`DiaryCheckYearMonthCountDto`、`DiaryCheckIssueTypeCountDto`（エラーは `DiaryTypeErrorDto` を共用） |
| application  | `application/model/`         | `DiaryCheckFileModel`、`DiaryCheckLoadModel`、`DiaryCheckIssueModel`、`DiaryCheckFileSummaryModel`、`DiaryCheckResultModel`（日記の行は `DiaryRecordModel` を共用） |
| application  | `application/types/`         | `DiaryCheckIssueTypes`                                                                                                                                                     |

- `record` は使わず、`private final` のフィールドとゲッターを持つ通常のクラスにしています
- Jackson のアノテーションは、リクエストの `DiaryFormatAlignRequest`、`DiaryRecordSearchRequest`、`DiaryRecordChoiceFilterDto`、`DiaryAnalysisRequest`（`@JsonCreator`、`@JsonProperty`）だけが持ちます。レスポンスはゲッター名がそのまま JSON の項目名になります（`isDryRun` は `dryRun`、`isFromCache` は `fromCache`）
- パスは、ルートの `Path` と各ファイルの絶対パスを `Path` で持ちます。API とモデルでやり取りする相対パスは、区切りを `/` にした文字列です

### 判別のクラス図

```mermaid
classDiagram
  class DiaryTypesResponse {
    String rootDir
    int fileCount
    int typeCount
    int errorCount
    List~DiaryTypeItemDto~ types
    List~DiaryTypeErrorDto~ errors
    DiaryTypeBaselineDto baseline
    boolean fromCache
    withFromCache(boolean) DiaryTypesResponse
  }
  class DiaryTypeItemDto {
    String id
    String daySheetNaming
    List~String~ headers
    int fileCount
    Integer yearFrom
    Integer yearTo
    Map extensions
    List~String~ sampleFiles
    int sequenceFormulaMissingCount
    List~String~ sequenceFormulaMissingFiles
    List~DiaryTypeFileHintDto~ fileHints
  }
  class DiaryTypeFileHintDto {
    String path
    String reason
    String sheetName
    Integer row
    Integer column
    String columnLabel
  }
  class DiaryTypeErrorDto {
    String path
    String message
    List~String~ sheetNames
  }
  class DiaryTypeBaselineDto {
    String path
    Integer year
    String typeId
  }
  DiaryTypesResponse --> DiaryTypeItemDto
  DiaryTypesResponse --> DiaryTypeErrorDto
  DiaryTypesResponse --> DiaryTypeBaselineDto
  DiaryTypeItemDto --> DiaryTypeFileHintDto

  class DiaryTypeSurveyModel {
    String rootDir
    int fileCount
    List~DiaryTypeGroupModel~ types
    List~DiaryTypeErrorModel~ errors
    DiaryTypeBaselineModel baseline
  }
  class DiaryTypeGroupModel {
    String id
    DaySheetNamingTypes daySheetNaming
    List~String~ headers
    List~DiaryTypeFileHintModel~ fileHints
  }
  DiaryTypeSurveyModel --> DiaryTypeGroupModel
  DiaryTypeSurveyModel --> DiaryTypeErrorModel
  DiaryTypeSurveyModel --> DiaryTypeBaselineModel
  DiaryTypeGroupModel --> DiaryTypeFileHintModel
```

`DiaryTypeGroupModel` の他の項目（件数、年、拡張子、所属ファイル、連番の欠落）は `DiaryTypeItemDto` と同じです。`daySheetNaming` はモデルでは列挙型、DTO では列挙型の `key`（`Number` など）です。

### Excel 読み取りのクラス図

```mermaid
classDiagram
  class DiaryExcelFileDto {
    Path absolutePath
    String relativePath
    String extension
    List~String~ sheetNames
    List~String~ rawHeaders
    boolean sequenceFormulaMissing
    List~DiaryExcelDaySheetDto~ daySheets
    String sequenceFormulaMissingSheetName
    Integer sequenceFormulaMissingRow
    Integer sequenceFormulaMissingColumn
    toModel() DiaryExcelFileModel
  }
  class DiaryExcelDaySheetDto {
    String sheetName
    List~String~ rawHeaders
    List~Integer~ headerColumns
    toModel() DiaryExcelDaySheetModel
  }
  class DiaryTypeFileSurveyOutcome {
    String relativePath
    String fingerprint
    DaySheetNamingTypes naming
    Integer year
    String errorMessage
    isSuccess() boolean
  }
  class DiaryTypeFileSnapshotModel {
    String relativePath
    List~String~ sheetNames
    List~DiaryExcelDaySheetModel~ daySheets
    DaySheetNamingTypes naming
    boolean sequenceFormulaMissing
  }
  DiaryExcelFileDto --> DiaryExcelDaySheetDto
  DiaryExcelFileDto ..> DiaryExcelFileModel : toModel
  DiaryTypeFileSurveyOutcome ..> DiaryTypeFileSnapshotModel : 集計時に作る
```

- `rawHeaders` は先頭日シートの 1 行目の見出し（タイプの指紋に使う）、`daySheets` は全日シートの見出しと列番号（確認位置の算出に使う）です
- `DiaryTypeFileSurveyOutcome` は 1 ファイル分の判別結果（成功またはエラー）で、domain の内部だけで使います

### 揃えのクラス図

```mermaid
classDiagram
  class DiaryFormatAlignRequest {
    List~String~ paths
  }
  class DiaryFormatAlignResponse {
    boolean dryRun
    List~DiaryFormatAlignFileResultDto~ results
    int plannedCount
    int successCount
    int skippedCount
    int failedCount
  }
  class DiaryFormatBackupResponse {
    String backupPath
    String message
  }
  class DiaryFormatAlignResultModel {
    boolean dryRun
    String backupPath
    List~DiaryFormatAlignFileResultModel~ fileResults
    int plannedCount
    int successCount
    int skippedCount
    int failedCount
  }
  class DiaryFormatAlignFileResultModel {
    String path
    String status
    String message
  }
  DiaryFormatAlignResponse --> DiaryFormatAlignFileResultDto
  DiaryFormatAlignResultModel --> DiaryFormatAlignFileResultModel
```

- domain の `DiaryFormatAlignFileResultDto` と repository の `DiaryFormatAlignOutcomeDto` も、状態（`planned` / `success` / `skipped` / `failed`）とメッセージを持つ同じ形です
- `DiaryFormatAlignResultModel.backupPath` は現状使っておらず、常に `null` です（バックアップは別の API で行うため）
- 状態は現状、各実装クラスの文字列定数（`STATUS_PLANNED` など）です

### 日記一覧・分析のクラス図

列の定義は列挙型に置き、列の値（カテゴリ名など）はクラスに持ちません。`DiaryRecordModel` は列ごとのフィールドを持ち、`getNumericValue(列)`（日付は通算日、時刻・時間は分）と `getTextValue(列)` で列の値を返します。

```mermaid
classDiagram
  class DiaryRecordColumnTypes {
    <<enumeration>>
    String label
    DiaryColumnDataTypes dataType
    boolean fromHeader
    boolean keywordTarget
    boolean dataChoice
    boolean dataRowIndicator
  }
  class DiaryColumnDataTypes {
    <<enumeration>>
    List~DiaryAnalysisTypes~ analysisTypes
    supports(DiaryAnalysisTypes) boolean
  }
  class DiaryAnalysisTypes {
    <<enumeration>>
    DiaryChartTypes chartType
  }
  class DiaryRecordModel {
    LocalDate date
    String relativePath
    String sheetName
    int rowNumber
    Long number
    Long startMinutes
    Long endMinutes
    Long durationMinutes
    String ticketNumber
    String category
    Long sequence
    String content
    String ticketStatus
    getNumericValue(DiaryRecordColumnTypes) Long
    getTextValue(DiaryRecordColumnTypes) String
  }
  class DiaryRecordFileModel {
    String relativePath
    YearMonth yearMonth
    long lastModifiedMillis
    List~DiaryRecordModel~ records
    List~DiaryRecordChoiceListModel~ choiceLists
    String errorMessage
  }
  class DiaryRecordChoiceListModel {
    String header
    List~String~ values
  }
  class DiaryRecordQueryModel {
    List~YearMonth~ yearMonths
    DiaryRecordRangeModel range
    int fileCount
    List~DiaryRecordModel~ loadedRecords
    List~DiaryRecordModel~ matchedRecords
    List~DiaryRecordChoiceListModel~ choiceLists
    List~DiaryTypeErrorModel~ errors
  }
  class DiaryRecordConditionModel {
    LocalDate dateFrom
    LocalDate dateTo
    List~String~ keywords
    List~DiaryRecordChoiceFilterModel~ choiceFilters
    Long minDurationMinutes
    Long maxDurationMinutes
    DiaryRecordColumnTypes sortColumn
    DiarySortOrderTypes sortOrder
  }
  class DiaryAnalysisResultModel {
    DiaryChartTypes chartType
    List~DiaryAnalysisSummaryItemModel~ summary
    List~DiaryAnalysisRowModel~ rows
    List~DiaryAnalysisSeriesModel~ series
  }
  class DiaryAnalysisRowModel {
    String label
    long count
    long totalMinutes
    double ratio
    Boolean inList
  }
  DiaryRecordColumnTypes --> DiaryColumnDataTypes
  DiaryColumnDataTypes --> DiaryAnalysisTypes
  DiaryRecordFileModel --> DiaryRecordModel
  DiaryRecordFileModel --> DiaryRecordChoiceListModel
  DiaryRecordQueryModel --> DiaryRecordModel
  DiaryRecordQueryModel --> DiaryRecordChoiceListModel
  DiaryAnalysisResultModel --> DiaryAnalysisRowModel
```

repository が返す DTO は、列の意味を解釈しない「見出しとセルの値」です。

```mermaid
classDiagram
  class DiaryRecordFileDto {
    List~DiaryRecordSheetDto~ daySheets
    List~DiaryRecordChoiceListDto~ choiceLists
  }
  class DiaryRecordSheetDto {
    String sheetName
    List~String~ headers
    List~DiaryRecordRowDto~ rows
  }
  class DiaryRecordRowDto {
    int rowNumber
    List~DiaryRecordCellDto~ cells
  }
  class DiaryRecordCellDto {
    Double numericValue
    String textValue
    isBlank() boolean
  }
  class DiaryRecordChoiceListDto {
    String header
    List~String~ values
    toModel() DiaryRecordChoiceListModel
  }
  DiaryRecordFileDto --> DiaryRecordSheetDto
  DiaryRecordFileDto --> DiaryRecordChoiceListDto
  DiaryRecordSheetDto --> DiaryRecordRowDto
  DiaryRecordRowDto --> DiaryRecordCellDto
```

### 日記チェックのクラス図

`DiaryCheckFileModel` は日記の行に加え、そのファイルの「リスト」シートのカテゴリ、カテゴリ列の有無、日シートのうちいちばん大きい日を持ちます。`DiaryCheckIssueModel` の `reason` は不備の種類の `detail` です。

```mermaid
classDiagram
  class DiaryCheckIssueTypes {
    <<enumeration>>
    String key
    String displayName
    String detail
  }
  class DiaryCheckFileModel {
    String relativePath
    YearMonth yearMonth
    long lastModifiedMillis
    List~DiaryRecordModel~ records
    List~String~ categories
    boolean categoryColumnPresent
    int maxDay
    String errorMessage
    boolean fromCache
  }
  class DiaryCheckLoadModel {
    List~DiaryCheckFileModel~ files
    List~DiaryTypeErrorModel~ errors
    boolean fromCache
  }
  class DiaryCheckIssueModel {
    String relativePath
    String yearMonth
    String sheetName
    int rowNumber
    String columnKey
    String columnLabel
    String issueType
    String reason
    boolean inProgress
  }
  class DiaryCheckFileSummaryModel {
    String relativePath
    String yearMonth
    int recordCount
  }
  class DiaryCheckResultModel {
    int recordCount
    List~DiaryCheckFileSummaryModel~ files
    List~DiaryCheckIssueModel~ issues
    List~DiaryTypeErrorModel~ errors
  }
  class DiaryCheckResponse {
    int fileCount
    int recordCount
    int issueCount
    int matchedCount
    int page
    int pageSize
    int pageCount
    boolean fromCache
    List~DiaryCheckIssueTypeDto~ issueTypes
    List~DiaryCheckYearCountDto~ years
    List~DiaryCheckYearMonthCountDto~ yearMonths
    List~DiaryCheckIssueTypeCountDto~ issueTypeCounts
    List~DiaryCheckIssueDto~ issues
    List~DiaryTypeErrorDto~ errors
  }
  DiaryCheckFileModel --> DiaryRecordModel
  DiaryCheckLoadModel --> DiaryCheckFileModel
  DiaryCheckResultModel --> DiaryCheckFileSummaryModel
  DiaryCheckResultModel --> DiaryCheckIssueModel
  DiaryCheckResponse --> DiaryCheckIssueDto
```

## データの変換

境界では、呼ぶ側の層の型へ変換してから渡します。

```mermaid
flowchart RL
  poi["POI の Workbook"] -->|"DiaryExcelDaoImpl"| fileDto["DiaryExcelFileDto（domain）"]
  fileDto -->|"toModel"| fileModel["DiaryExcelFileModel（application）"]
  fileModel -->|"DiaryTypeSurveyLogicImpl で集計"| surveyModel["DiaryTypeSurveyModel（application）"]
  surveyModel -->|"DiaryTypeServiceImpl.toResponse"| response["DiaryTypesResponse（presentation）"]
```

```mermaid
flowchart RL
  outcome["DiaryFormatAlignOutcomeDto（repository）"] -->|"DiaryFormatExcelDaoImpl"| alignDto["DiaryFormatAlignFileResultDto（domain）"]
  alignDto -->|"DiaryFormatAlignFileTask"| alignModel["DiaryFormatAlignFileResultModel（application）"]
  alignModel -->|"DiaryFormatAlignLogicImpl で件数集計"| resultModel["DiaryFormatAlignResultModel（application）"]
  resultModel -->|"DiaryFormatServiceImpl.toResponse"| alignResponse["DiaryFormatAlignResponse（presentation）"]
```

```mermaid
flowchart RL
  poi2["POI の Workbook"] -->|"DiaryRecordExcelDaoImpl"| recordFileDto["DiaryRecordFileDto（domain）"]
  recordFileDto -->|"DiaryRecordRowMapLogic.toRecords（見出しで列に対応付け）"| recordModel["DiaryRecordModel（application）"]
  recordModel -->|"DiaryRecordFilterLogicImpl で絞り込み"| queryModel["DiaryRecordQueryModel（application）"]
  queryModel -->|"DiaryRecordServiceImpl（DiaryRecordFormatLogic で表示用の文字列）"| searchResponse["DiaryRecordSearchResponse（presentation）"]
  queryModel -->|"DiaryAnalysisLogicImpl で集計"| analysisModel["DiaryAnalysisResultModel（application）"]
  analysisModel -->|"DiaryAnalysisServiceImpl.toResponse"| analysisResponse["DiaryAnalysisResponse（presentation）"]
```

```mermaid
flowchart RL
  poi3["POI の Workbook"] -->|"DiaryRecordExcelDaoImpl"| checkFileDto["DiaryRecordFileDto（domain）"]
  checkFileDto -->|"DiaryRecordRowMapLogic.toRecords"| checkFileModel["DiaryCheckFileModel（application）"]
  checkFileModel -->|"DiaryCheckLoadLogicImpl で全期間を集める"| checkLoad["DiaryCheckLoadModel（application）"]
  checkLoad -->|"DiaryCheckLogicImpl で判定"| checkResult["DiaryCheckResultModel（application）"]
  checkResult -->|"DiaryCheckServiceImpl.toResponse"| checkResponse["DiaryCheckResponse（presentation）"]
```

| 変換                                   | 行う場所                                     |
| -------------------------------------- | -------------------------------------------- |
| POI のセル・シートから domain の DTO   | `DiaryExcelDaoImpl.readExcelFile`            |
| domain の DTO から application のモデル | `DiaryExcelFileDto.toModel`、`DiaryExcelDaySheetDto.toModel` |
| 揃えの 1 ファイル結果を application のモデルへ | `DiaryFormatAlignFileTask.call`      |
| application のモデルから API の DTO    | `DiaryTypeServiceImpl.toResponse`、`DiaryFormatServiceImpl.toResponse` |
| `DaySheetNamingTypes` から文字列       | `DaySheetNamingTypes.get()`（`key` を返す）  |
| POI のセルから一覧・分析の DTO         | `DiaryRecordExcelDaoImpl.readRecordFile`     |
| 見出しとセルから日記の行               | `DiaryRecordRowMapLogic.toRecords`           |
| 日記の行の値から表示用の文字列         | `DiaryRecordFormatLogic.formatValue`（日付 `yyyy-MM-dd`、時刻・時間 `H:mm`） |
| リクエストから検索条件                 | `DiaryRecordRequestLogic.toCondition`（列と順序のキーを列挙型へ。読めない値は未指定） |
| 列挙型から文字列                       | 各列挙型の `getKey()`（`Category`、`Frequency`、`Pie` など） |
| 読み込んだ日記の判定                   | `DiaryCheckLogicImpl.check`（データ行の認識、`24:00` の解釈、各列の判定） |
| 判定結果から API の DTO                | `DiaryCheckServiceImpl.toResponse`（`issueTypes` は今の年・年月にある種類。`NONE` は出さない） |
