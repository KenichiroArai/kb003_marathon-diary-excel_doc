# 02. データ設計

[設計書の目次へ戻る](../frontend.md)

画面が扱うデータは、すべて REST API のレスポンスです。画面は Excel を直接読まず、ブラウザに保存もしません（状態はページを開いている間だけメモリに持ちます）。
各項目の意味と JSON の例は [日記 Excel の判別と揃えの仕様](../../diary-format-spec.md#api-の-json-形式)、[日記一覧・分析の仕様](../../diary-record-spec.md#api-の-json-形式)、[日記チェックの仕様](../../diary-check-spec.md#api-の-json-形式) を参照してください。
日記一覧と日記分析の検索条件、分析の選択は URL クエリに持ちます（ブラウザの保存領域は使いません）。

## API の呼び出し

API は [shared/lib/apiClient.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/shared/lib/apiClient.ts) を経由し、同一オリジンの相対パスで呼びます。

| 関数                   | 内容                                                                                                  |
| ---------------------- | ----------------------------------------------------------------------------------------------------- |
| `apiGet<T>(path)`      | `Accept: application/json` で GET し、JSON を `T` として返す                                          |
| `apiPost<T>(path, body)` | `body` を JSON にして POST し、JSON を `T` として返す                                               |

- HTTP の状態が成功（`response.ok`）でないときは、`API の呼び出しに失敗しました: <状態コード> <パス>` の `Error` を投げます
- レスポンスは `as T` で型を付けるだけで、形式の検証はしていません。`model/` の型は gr003 の presentation の DTO と形を揃え、API の形を変えるときは両方を同時に更新します

機能ごとの API 呼び出しは `marathonDiaryExcel/diaryFormat/api/` に 1 関数 1 ファイルで置きます。

| 関数                                                                                       | API                                | 入力                         | 戻り値                      |
| ------------------------------------------------------------------------------------------ | ---------------------------------- | ---------------------------- | --------------------------- |
| [fetchDiaryTypes](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/api/fetchDiaryTypes.ts)      | `GET /api/diary/types`             | `refresh`（`true` なら `?refresh=true` を付ける） | `DiaryTypesResponse`        |
| [postDiaryFormatPlan](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/api/postDiaryFormatPlan.ts) | `POST /api/diary/format/plan`    | `DiaryFormatAlignRequest`    | `DiaryFormatAlignResponse`  |
| [postDiaryFormatBackup](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/api/postDiaryFormatBackup.ts) | `POST /api/diary/format/backup` | なし（本文は `{}`）       | `DiaryFormatBackupResponse` |
| [postDiaryFormatApply](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/api/postDiaryFormatApply.ts) | `POST /api/diary/format/apply`   | `DiaryFormatAlignRequest`    | `DiaryFormatAlignResponse`  |

`fetchDiaryTypes` は、`fromCache` を持たない古いサーバのレスポンスに備えて、`fromCache` を `fromCache === true` の真偽値に補います。

日記一覧と日記分析の API 呼び出しは、それぞれ `marathonDiaryExcel/diaryRecord/api/` と `marathonDiaryExcel/diaryAnalysis/api/` に置きます。

| 関数                                                                                       | API                                | 入力                         | 戻り値                      |
| ------------------------------------------------------------------------------------------ | ---------------------------------- | ---------------------------- | --------------------------- |
| [fetchDiaryRecordMeta](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/api/fetchDiaryRecordMeta.ts) | `GET /api/diary/records/meta` | `fromYearMonth`、`toYearMonth`（空なら付けない） | `DiaryRecordMetaResponse` |
| [postDiaryRecordSearch](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/api/postDiaryRecordSearch.ts) | `POST /api/diary/records/search` | `DiaryRecordSearchRequest` | `DiaryRecordSearchResponse` |
| [postDiaryAnalysis](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryAnalysis/api/postDiaryAnalysis.ts) | `POST /api/diary/analysis` | `DiaryAnalysisRequest` | `DiaryAnalysisResponse` |

日記チェックの API 呼び出しは `marathonDiaryExcel/diaryCheck/api/` に置きます。

| 関数                                                                                       | API                                | 入力                         | 戻り値                      |
| ------------------------------------------------------------------------------------------ | ---------------------------------- | ---------------------------- | --------------------------- |
| [fetchDiaryCheck](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryCheck/api/fetchDiaryCheck.ts) | `GET /api/diary/check` | `refresh`、`year`、`yearMonth`、`issueType`、`keyword`、`page`。`pageSize` は 100 | `DiaryCheckResponse` |

## レスポンスとリクエストの型

型は `marathonDiaryExcel/diaryFormat/model/` に置きます。バックエンドの DTO（`DiaryTypesResponse` など）と同じ形です。

```mermaid
classDiagram
  class DiaryTypesResponse {
    rootDir: string
    fileCount: number
    typeCount: number
    errorCount: number
    types: DiaryTypeItem[]
    errors: DiaryTypeError[]
    baseline: DiaryTypeBaseline or null
    fromCache: boolean
  }
  class DiaryTypeItem {
    id: string
    daySheetNaming: string
    headers: string[]
    fileCount: number
    yearFrom: number or null
    yearTo: number or null
    extensions: Record
    sampleFiles: string[]
    sequenceFormulaMissingCount: number
    sequenceFormulaMissingFiles: string[]
    fileHints: DiaryTypeFileHint[]
  }
  class DiaryTypeFileHint {
    path: string
    reason: string
    sheetName: string or null
    row: number or null
    column: number or null
    columnLabel: string or null
  }
  class DiaryTypeError {
    path: string
    message: string
    sheetNames: string[]
  }
  class DiaryTypeBaseline {
    path: string
    year: number or null
    typeId: string
  }
  DiaryTypesResponse "1" --> "*" DiaryTypeItem
  DiaryTypesResponse "1" --> "*" DiaryTypeError
  DiaryTypesResponse "1" --> "0..1" DiaryTypeBaseline
  DiaryTypeItem "1" --> "*" DiaryTypeFileHint
```

[diaryTypes.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/model/diaryTypes.ts) では、`DiaryTypeItem.fileHints` と `DiaryTypeError.sheetNames` は省略可能（`?`）です。

```mermaid
classDiagram
  class DiaryFormatAlignRequest {
    paths: string[]
  }
  class DiaryFormatAlignResponse {
    dryRun: boolean
    results: DiaryFormatAlignFileResult[]
    plannedCount: number
    successCount: number
    skippedCount: number
    failedCount: number
  }
  class DiaryFormatAlignFileResult {
    path: string
    status: DiaryFormatAlignStatus
    message: string
  }
  class DiaryFormatBackupResponse {
    backupPath: string or null
    message: string or null
  }
  DiaryFormatAlignResponse "1" --> "*" DiaryFormatAlignFileResult
```

[diaryFormatAlign.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/model/diaryFormatAlign.ts) の `DiaryFormatAlignStatus` は `"planned" | "success" | "skipped" | "failed"` です。

### 日記一覧の型

[diaryRecord.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/model/diaryRecord.ts) に置きます。列の値（カテゴリ名など）は型や定数に持たず、`columns[].choices` で受け取ります。

```mermaid
classDiagram
  class DiaryRecordMetaResponse {
    yearMonths: string[]
    fromYearMonth: string
    toYearMonth: string
    defaultMonthCount: number
    maxMonthCount: number
    pageSize: number
    maxPageSize: number
    fileCount: number
    recordCount: number
    columns: DiaryRecordColumn[]
    granularities: DiaryRecordOption[]
    errors: DiaryRecordError[]
  }
  class DiaryRecordColumn {
    key: string
    label: string
    dataType: string
    keywordTarget: boolean
    choiceSource: string
    choices: string[]
    analysisTypes: DiaryAnalysisTypeOption[]
  }
  class DiaryAnalysisTypeOption {
    key: string
    label: string
    detail: string
    chartType: string
  }
  class DiaryRecordSearchRequest {
    fromYearMonth: string or null
    toYearMonth: string or null
    dateFrom: string or null
    dateTo: string or null
    keyword: string or null
    choiceFilters: DiaryRecordChoiceFilter[]
    minDurationMinutes: number or null
    maxDurationMinutes: number or null
    sortColumnKey: string or null
    sortOrderKey: string or null
    page: number or null
    pageSize: number or null
  }
  class DiaryRecordChoiceFilter {
    columnKey: string
    values: string[]
  }
  class DiaryRecordSearchResponse {
    fromYearMonth: string
    toYearMonth: string
    fileCount: number
    loadedCount: number
    matchedCount: number
    totalDurationMinutes: number
    page: number
    pageSize: number
    pageCount: number
    columnKeys: string[]
    rows: DiaryRecordSearchRow[]
    errors: DiaryRecordError[]
  }
  class DiaryRecordSearchRow {
    relativePath: string
    sheetName: string
    rowNumber: number
    values: string[]
  }
  DiaryRecordMetaResponse "1" --> "*" DiaryRecordColumn
  DiaryRecordColumn "1" --> "*" DiaryAnalysisTypeOption
  DiaryRecordSearchRequest "1" --> "*" DiaryRecordChoiceFilter
  DiaryRecordSearchResponse "1" --> "*" DiaryRecordSearchRow
```

### 日記分析の型

[diaryAnalysis.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryAnalysis/model/diaryAnalysis.ts) に置きます。リクエストの `condition` は日記一覧の `DiaryRecordSearchRequest` をそのまま使います。

```mermaid
classDiagram
  class DiaryAnalysisRequest {
    condition: DiaryRecordSearchRequest
    columnKey: string
    analysisTypeKey: string
    granularityKey: string or null
  }
  class DiaryAnalysisResponse {
    fromYearMonth: string
    toYearMonth: string
    fileCount: number
    matchedCount: number
    column: DiaryRecordOption
    dataType: string
    analysisType: DiaryRecordOption
    granularity: DiaryRecordOption
    chartType: string
    summary: DiaryAnalysisSummaryItem[]
    rows: DiaryAnalysisRow[]
    series: DiaryAnalysisSeries[]
    errors: DiaryRecordError[]
  }
  class DiaryAnalysisSummaryItem {
    label: string
    value: string
  }
  class DiaryAnalysisRow {
    label: string
    count: number
    totalMinutes: number
    ratio: number
    inList: boolean or null
  }
  class DiaryAnalysisSeries {
    name: string
    values: number[]
  }
  DiaryAnalysisResponse "1" --> "*" DiaryAnalysisSummaryItem
  DiaryAnalysisResponse "1" --> "*" DiaryAnalysisRow
  DiaryAnalysisResponse "1" --> "*" DiaryAnalysisSeries
```

### 日記チェックの型

[diaryCheck.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryCheck/model/diaryCheck.ts) に置きます。バックエンドの DTO と同じ形です。

```mermaid
classDiagram
  class DiaryCheckResponse {
    fileCount: number
    recordCount: number
    issueCount: number
    matchedCount: number
    page: number
    pageSize: number
    pageCount: number
    fromCache: boolean
    issueTypes: DiaryCheckIssueType[]
    years: DiaryCheckYearCount[]
    yearMonths: DiaryCheckYearMonthCount[]
    issueTypeCounts: DiaryCheckIssueTypeCount[]
    issues: DiaryCheckIssue[]
    errors: DiaryCheckError[]
  }
  class DiaryCheckIssueType {
    key: string
    displayName: string
  }
  class DiaryCheckYearCount {
    year: number
    count: number
  }
  class DiaryCheckYearMonthCount {
    yearMonth: string
    year: number
    count: number
  }
  class DiaryCheckIssueTypeCount {
    key: string
    displayName: string
    count: number
  }
  class DiaryCheckIssue {
    relativePath: string
    yearMonth: string
    sheetName: string
    rowNumber: number
    columnKey: string
    columnLabel: string
    issueType: string
    reason: string
    inProgress: boolean
  }
  class DiaryCheckError {
    path: string
    message: string
    sheetNames: string[]
  }
  DiaryCheckResponse "1" --> "*" DiaryCheckIssueType
  DiaryCheckResponse "1" --> "*" DiaryCheckYearCount
  DiaryCheckResponse "1" --> "*" DiaryCheckYearMonthCount
  DiaryCheckResponse "1" --> "*" DiaryCheckIssueTypeCount
  DiaryCheckResponse "1" --> "*" DiaryCheckIssue
  DiaryCheckResponse "1" --> "*" DiaryCheckError
```

## 画面で作るデータ

レスポンスから、表示や操作のためのデータを `lib/` の純粋関数で作ります。詳細は [04. モジュール設計](04-modules.md) を参照してください。

| データ                     | 作り方                                                                                            |
| -------------------------- | ------------------------------------------------------------------------------------------------- |
| 基準タイプ                 | `baseline.typeId` と同じ `id` の `DiaryTypeItem`                                                  |
| 差があるタイプ             | `isDiffType` が真のタイプ（基準と違うタイプ、または連番数式が欠けている基準タイプ）               |
| 差があるファイル           | `listDiffFiles`（基準タイプは `sequenceFormulaMissingFiles`、それ以外は `sampleFiles`）           |
| 基準との比較               | `compareToBaseline`（命名の一致、追加・削除が必要なヘッダ、並び順の違い、連番数式の欠落）         |
| 直しどころの文言           | `buildNamingGuidance`、`buildHeaderGuidance`                                                      |
| 確認位置の文言             | `findFileHint` で `fileHints` からパスに合うものを探し、`formatFileHint` で文言にする             |
| 差があるタイプ一覧の CSV   | `buildDiffTypesCsv`                                                                               |
| 検索条件                   | `parseConditionQuery` で URL クエリから作り、`buildConditionQuery` で URL クエリに戻す。`toSearchRequest` で API のリクエストにする |
| 指定している条件のまとめ   | `formatConditionSummary` で 1 行の文言にする。`isConditionChanged` で入力中の条件が確定済みの条件と違うかを調べる |
| 選択肢で絞り込む列         | `listChoiceColumns`（選択肢がある列と、URL で選択中の値がある列）と `listChoiceOptions`（選択中で選択肢に無い値を後ろに足す） |
| 分析の選択                 | `parseAnalysisSelection` で URL クエリから読み、`resolveAnalysisSelection` で列・分析タイプ・粒度の既定値を補う。`buildAnalysisRequest` で API のリクエストにする |
| グラフの点                 | `buildChartPoints`、`buildPiePoints`（値が 0 の区分を除く）、`buildSeriesPoints`（推移の系列）    |
| チェックのグラフの点       | `yearChartPoints`、`yearMonthChartPoints`、`issueTypeChartPoints`。年月は `yearMonthOptions`。年が空なら全期間、年があるときはその年の月 |
| チェックの構成比           | `countRatios`。件数の合計に対する割合                                                                |
| 表示する不備               | API が `year`、`yearMonth`、`issueType`、`keyword` で絞り、`page` の分だけ返す。画面は件数とページ送りを出す。ファイル数・データ行・不備は先頭の絞り込みに合わせ、表示中は検索後。種類の選択肢は `issueTypes` で、今の年・年月にあるものだけ。年または年月を変えたときは種類を空にする |
| 不備の場所                 | `formatIssueLocation`（ファイル全体ならパスだけ。それ以外は `相対パス / シート名 / N 行目`）     |

## エラーの表示

| 発生箇所                         | 表示                                                                                   |
| -------------------------------- | -------------------------------------------------------------------------------------- |
| 判別（`useDiaryTypes`）          | 投げられた `Error` の文言を `error` に入れ、判別の手順の中に表示する。`data` は `null` に戻す |
| 予定確認・適用（チャンク実行）   | 文言を `actionError` に入れ、手順表示の下に表示する。それまでに集めた結果は残す        |
| バックアップ                     | 例外、または `backupPath` が `null` のときの `message` を `actionError` に表示する     |
| 1 ファイルの失敗（揃え）         | API は成功で返り、結果一覧の `[failed]` の行とメッセージで表示する                      |
| 走査中に読めなかったファイル     | 判別結果の `errors` を「エラー一覧」に表示する                                         |
| 日記一覧・分析の API の失敗      | フック（`useDiaryRecordMeta`、`useDiaryRecordSearch`、`useDiaryAnalysis`）の `error` を画面に表示する。読み込み中は前の結果を残す |
| 日記一覧・分析で読めなかったファイル | レスポンスの `errors` を `DiaryRecordErrorList` で表示する（ルートが未設定のときのメッセージも同じ）  |
| 時間の入力が読めない             | 条件フォームに「時間は H:mm（例: 1:30）か分（例: 90）で入力してください。」を出し、送信しない。条件フォームを閉じているときは開く |
| 日記チェックの API の失敗        | フック（`useDiaryCheck`）の `error` を画面に表示する。`data` は `null` に戻す                   |
| 日記チェックで読めなかったファイル | レスポンスの `errors` をメッセージごとにまとめ、件数を出す。ファイルの一覧は折りたたむ（ルートが未設定のときのメッセージも同じ。パスが空ならメッセージだけ） |
