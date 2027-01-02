# 03. 処理設計

[設計書の目次へ戻る](../backend.md)

## REST API

コントローラは画面ごとに 1 つとし、画面のユースケースごとにサービスを分けています。フォーマット揃えの API は [DiaryFormatController](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/presentation/controller/DiaryFormatController.java)（`@RequestMapping("/api/diary")`）が受け付け、タイプ洗い出しとフォーマット揃えでサービスを分けます。

| メソッド | パス                       | コントローラのメソッド | サービス                      | 内容                                                      |
| -------- | -------------------------- | ---------------------- | ----------------------------- | --------------------------------------------------------- |
| GET      | `/api/diary/types`         | `getTypes(refresh)`    | `DiaryTypeService.getTypes`   | タイプ洗い出し。`?refresh=true` でキャッシュを捨てて再走査 |
| POST     | `/api/diary/format/plan`   | `plan(request)`        | `DiaryFormatService.plan`     | 揃えの予定（dry-run）。原本は書き換えない                 |
| POST     | `/api/diary/format/backup` | `backup()`             | `DiaryFormatService.backup`   | ルート一式のバックアップ                                  |
| POST     | `/api/diary/format/apply`  | `apply(request)`       | `DiaryFormatService.apply`    | 揃えを原本へ適用                                          |

JSON の形式は [日記 Excel の判別と揃えの仕様](../../diary-format-spec.md#api-の-json-形式) を参照してください。

日記一覧の API は [DiaryRecordController](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/presentation/controller/DiaryRecordController.java)（`@RequestMapping("/api/diary/records")`）、日記分析の API は [DiaryAnalysisController](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/presentation/controller/DiaryAnalysisController.java)（`@RequestMapping("/api/diary/analysis")`）が受け付けます。

| メソッド | パス                          | コントローラのメソッド                  | サービス                       | 内容                                                                       |
| -------- | ----------------------------- | --------------------------------------- | ------------------------------ | -------------------------------------------------------------------------- |
| GET      | `/api/diary/records/meta`     | `getMeta(fromYearMonth, toYearMonth)`   | `DiaryRecordService.getMeta`   | 年月、列、選択肢、使える分析タイプ、既定値。年月は省略可（既定は最新の 1 か月） |
| POST     | `/api/diary/records/search`   | `search(request)`                       | `DiaryRecordService.search`    | 条件で絞り込み、並び替えた行を 1 ページ分返す                              |
| POST     | `/api/diary/analysis`         | `analyze(request)`                      | `DiaryAnalysisService.analyze` | 検索と同じ条件で絞り込んだ行を、列と分析タイプで集計する                   |

JSON の形式は [日記一覧・分析の仕様](../../diary-record-spec.md#api-の-json-形式) を参照してください。

日記チェックの API は [DiaryCheckController](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/presentation/controller/DiaryCheckController.java)（`@RequestMapping("/api/diary/check")`）が受け付けます。

| メソッド | パス                 | コントローラのメソッド | サービス                    | 内容                                                                      |
| -------- | -------------------- | ---------------------- | --------------------------- | ------------------------------------------------------------------------- |
| GET      | `/api/diary/check`   | `check(refresh, year, yearMonth, issueType, keyword, page, pageSize)` | `DiaryCheckService.check` | 年月がある全ファイルの不足と不整合。`refresh=true` で再読込。年・年月・種類の件数を返し、`year`・`yearMonth`・`issueType` で絞り込み、`keyword` で一覧を検索し、`page` と `pageSize` でページ単位 |

JSON の形式は [日記チェックの仕様](../../diary-check-spec.md#api-の-json-形式) を参照してください。

### エラーの返し方

業務上のエラーは HTTP 200 の JSON で返し、画面はその内容を表示します。

| 状況                             | 返し方                                                                       |
| -------------------------------- | ---------------------------------------------------------------------------- |
| ルートが未設定                   | 判別は `errors` に 1 件、揃えは `failed` の 1 件、バックアップは `message`   |
| ルートの走査に失敗               | 判別の `errors` に 1 件（`path` はルート）                                   |
| 1 ファイルの読み取り・揃えに失敗 | そのファイルだけ `errors` または `failed` にし、他のファイルの処理は続ける   |
| バックアップのコピーに失敗       | `backupPath` を `null`、`message` に例外のメッセージ                         |
| 一覧・分析でルートが未設定、走査に失敗 | `errors` に 1 件を載せた空の結果                                       |
| 一覧・分析で 1 ファイルの読み取りに失敗 | そのファイルだけ `errors` にし、他のファイルの行で結果を返す         |
| 分析で列が分析タイプに対応していない | `errors` に 1 件を載せ、`chartType` を `None`、集計表を空にする          |
| 日記チェックでルートが未設定、走査に失敗 | `errors` に 1 件を載せた空の結果                                   |
| 日記チェックで 1 ファイルの読み取りに失敗、または「リスト」にカテゴリ列が無い | そのファイルだけ `errors` にし、他のファイルの行で判定する |

想定外の例外は Spring Boot の既定のエラー応答になります。画面の API クライアントは HTTP エラーを例外にして表示します。

## タイプ洗い出し

```mermaid
sequenceDiagram
  participant screen as 画面
  participant controller as DiaryFormatController
  participant service as DiaryTypeServiceImpl
  participant logic as DiaryTypeSurveyLogicImpl
  participant task as DiaryTypeFileSurveyTask
  participant dao as DiaryExcelDaoImpl

  screen->>controller: GET /api/diary/types?refresh
  controller->>service: getTypes(refresh)
  alt ルートが未設定
    service-->>controller: errors に 1 件
  else キャッシュあり（refresh=false）
    service-->>controller: キャッシュ（fromCache=true）
  else キャッシュなし
    service->>logic: survey(rootDir, parallelism)
    logic->>dao: listExcelFiles(rootDir)
    loop ファイルごと（固定スレッドプールで並列）
      logic->>task: submit
      task->>dao: readExcelFile(rootDir, file)
      dao-->>task: DiaryExcelFileDto
      task-->>logic: DiaryTypeFileSurveyOutcome
    end
    logic->>logic: 指紋ごとに集計、基準、確認位置
    logic-->>service: DiaryTypeSurveyModel
    service->>service: toResponse、キャッシュに保存
    service-->>controller: DiaryTypesResponse（fromCache=false）
  end
  controller-->>screen: JSON
```

[DiaryTypeSurveyLogicImpl.survey](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/domain/logic/impl/DiaryTypeSurveyLogicImpl.java) の手順は次のとおりです。

1. `DiaryExcelDao.listExcelFiles` で対象ファイルを列挙する。失敗したらエラーだけの結果を返す
2. ファイルごとに `DiaryTypeFileSurveyTask` を作り、並列に実行する。タスクは Excel を読み、日シート名パターン、ヘッダ、指紋、年を求める。日シートが無いファイルや読めないファイルはエラーの結果にする
3. 結果を入力順（パスの昇順）に受け取り、指紋ごとに `DiaryTypeAccumulator` で件数・年・拡張子・所属ファイル・連番の欠落を集計する。同時に `DiaryTypeLatestFileCandidate` で最新ファイルを更新する
4. 集計の初出順に `T1`、`T2`… の ID を振り、`DiaryTypeGroupModel` にする
5. 最新ファイルから基準（`DiaryTypeBaselineModel`）を作る
6. 基準タイプと比べて、タイプごとに確認位置（`DiaryTypeFileHintModel`）を付ける

判別・基準・確認位置のルールは [日記 Excel の判別と揃えの仕様](../../diary-format-spec.md) を参照してください。

### キャッシュ

- `DiaryTypeServiceImpl` は最後の判別結果を 1 つだけ保持します。ルートは起動時に固定なので、ルートごとのキーは持ちません
- `refresh=true` のとき、または揃えを適用したとき（`DiaryFormatService.apply`）にキャッシュを捨てます
- キャッシュから返すときは `withFromCache(true)` で `fromCache` だけを変えた複製を返します
- 揃えの予定確認・適用は、目標を決めるためにキャッシュ（無ければ判別を実行）を使います

## 揃え（予定確認と適用）

`plan` と `apply` は、`dryRun` だけが違う同じ処理（`DiaryFormatServiceImpl.align`）です。

```mermaid
sequenceDiagram
  participant screen as 画面
  participant controller as DiaryFormatController
  participant service as DiaryFormatServiceImpl
  participant typeService as DiaryTypeServiceImpl
  participant logic as DiaryFormatAlignLogicImpl
  participant task as DiaryFormatAlignFileTask
  participant dao as DiaryFormatExcelDaoImpl

  screen->>controller: POST plan または apply（paths）
  controller->>service: plan(request) または apply(request)
  service->>typeService: getTypes()
  typeService-->>service: 基準タイプのヘッダ
  service->>logic: readDaySheetColumnWidths(基準ファイル, 列数)
  logic->>dao: readDaySheetColumnWidths
  dao-->>service: 基準の列幅
  service->>logic: align(rootDir, paths, headers, widths, dryRun, parallelism)
  loop ファイルごと（固定スレッドプールで並列）
    logic->>task: submit
    task->>dao: alignFile(absolutePath, relativePath, headers, widths, dryRun)
    dao-->>task: DiaryFormatAlignFileResultDto
    task-->>logic: DiaryFormatAlignFileResultModel
  end
  logic-->>service: DiaryFormatAlignResultModel（状態ごとの件数）
  opt 適用（dryRun=false）
    service->>typeService: clearCache()
  end
  service-->>controller: DiaryFormatAlignResponse
  controller-->>screen: JSON
```

- 対象パスは、リクエストの順序を保ったまま重複を除きます
- 目標ヘッダは、判別結果の基準タイプの `headers` です。基準が無いときは空で、各ファイルは `基準タイプのヘッダが解決できません` の `failed` になります
- 目標の列幅は、基準ファイルの最初の日シートの列幅（目標ヘッダの列数分）です。読めないときは空で、列幅は変えません
- 画面は 1 ファイルずつ API を呼んで進捗を表示します（[フロントエンド設計書](../frontend.md)）。API 自体は複数のパスを受け付けます

### 1 ファイルの処理

[DiaryFormatExcelDaoImpl.alignFile](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/repository/excel/dao/DiaryFormatExcelDaoImpl.java) は次の順に処理します。

```mermaid
flowchart TB
  start["alignFile"] --> exists{"ファイルがあるか"}
  exists -->|"無い"| failedNoFile["failed: ファイルがありません"]
  exists --> headersCheck{"目標ヘッダがあるか"}
  headersCheck -->|"無い"| failedNoHeader["failed: 基準タイプのヘッダが解決できません"]
  headersCheck --> read["Workbook を読む、正規スタイルを作る"]
  read --> sheets["日シートごとに: シート名の変更、列の再構成、数式の補完、書式、列幅"]
  sheets --> dryRunCheck{"dryRun か"}
  dryRunCheck -->|"はい"| planned["変更あり: planned / 無し: skipped"]
  dryRunCheck -->|"いいえ"| changed{"変更があるか"}
  changed -->|"無い"| skipped["skipped: 変更なし（保存しない）"]
  changed -->|"ある"| save["上書き保存して success"]
  read -->|"例外"| failedEx["failed: 例外のメッセージ"]
```

- 予定確認も同じ変更をメモリ上の Workbook に行い、変更の有無と内容（`changeNotes`）だけを返します
- 列の再構成では、行ごとに書き込み前のセルをスナップショット（`DiaryFormatCellSnapshotDto`）してから、目標の列へ書き戻します。列の入れ替えで値を上書きしないためです
- 揃えの内容（シート名、ヘッダの読み替え、数式、書式）は [日記 Excel の判別と揃えの仕様](../../diary-format-spec.md#揃え) を参照してください

## バックアップ

```mermaid
sequenceDiagram
  participant screen as 画面
  participant service as DiaryFormatServiceImpl
  participant logic as DiaryFormatAlignLogicImpl
  participant dao as DiaryFormatExcelDaoImpl

  screen->>service: POST /api/diary/format/backup
  alt ルートが未設定
    service-->>screen: backupPath=null、message
  else
    service->>logic: backupRoot(rootDir)
    logic->>dao: backupRoot(rootDir)
    dao->>dao: 親に ルート名_backup_日時 を作り、Files.walk で全件コピー
    dao-->>service: バックアップ先の Path
    service-->>screen: backupPath
  end
```

コピー中の `IOException` はサービスで受け、`message` に入れて返します。

## 日記一覧と日記分析

一覧の情報・検索と分析は、どれも `DiaryRecordQueryLogic.query` で「年月範囲を決めて読み込み、条件で絞り込む」までを共通に行い、その後の組み立てだけが違います。

```mermaid
sequenceDiagram
  participant screen as 画面
  participant controller as DiaryRecordController / DiaryAnalysisController
  participant service as DiaryRecordServiceImpl / DiaryAnalysisServiceImpl
  participant query as DiaryRecordQueryLogic
  participant request as DiaryRecordRequestLogic
  participant load as DiaryRecordLoadLogicImpl
  participant dao as DiaryRecordExcelDaoImpl
  participant filter as DiaryRecordFilterLogicImpl

  screen->>controller: GET meta / POST search / POST analysis
  controller->>service: getMeta / search / analyze
  service->>query: query(条件)
  alt ルートが未設定
    query-->>service: errors に 1 件
  else
    query->>load: listYearMonths(rootDir)
    query->>request: resolveRange(年月, 開始, 終了)
    query->>load: load(rootDir, from, to)
    loop 範囲内のファイルごと（並列ストリーム）
      alt 更新日時が同じキャッシュあり
        load->>load: キャッシュを使う
      else
        load->>dao: readRecordFile(file)
        dao-->>load: DiaryRecordFileDto（日シートの見出しと行、「リスト」シート）
        load->>load: DiaryRecordRowMapLogic で日記の行にし、キャッシュに保存
      end
    end
    load-->>query: 日記の行（日付順）、「リスト」シートの値（新しいファイル優先で合わせる）、エラー
    query->>request: toCondition(条件)
    query->>filter: filter(行, 条件)
    filter-->>query: 該当した行（並び替え済み）
    query-->>service: DiaryRecordQueryModel
  end
  service->>service: meta は列と選択肢、search はページ分の行、analysis は DiaryAnalysisLogic で集計
  service-->>controller: レスポンス
  controller-->>screen: JSON
```

| API                | サービスでの組み立て                                                                                                         |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| 情報（meta）       | 列ごとに、データ型、キーワード検索の対象か、選択肢と出どころ（「リスト」シート / データ / なし）、使える分析タイプを返す       |
| 検索（search）     | 件数を決め、ページ数に収めたページの行を `DiaryRecordFormatLogic` で表示用の文字列にする。該当した行の時間の合計も返す         |
| 分析（analysis）   | 列のデータ型が分析タイプに対応しているか確かめ、`DiaryAnalysisLogic.analyze` に該当した行、列、分析タイプ、粒度、「リスト」シートの値、分析の設定を渡す |

- 読み込み、絞り込み、集計のルールは [日記一覧・分析の仕様](../../diary-record-spec.md) を参照してください
- ログには件数、エラー数、経過時間だけを出し、行の値は出しません

### キャッシュ（日記一覧・分析）

- `DiaryRecordLoadLogicImpl` は、ファイルの絶対パスをキーに読み込み結果（日記の行、「リスト」シートの値、更新日時、エラー）を `ConcurrentHashMap` で持ちます
- 読むたびに更新日時を確かめ、変わったファイルだけ読み直します。揃えの適用で原本が変わったときも、更新日時で読み直されます
- 読めなかったファイルもエラーとしてキャッシュし、更新日時が変わるまで読み直しません
- キャッシュはメモリだけに持ち、ファイルには書き出しません。再起動で消えます

## 日記チェック

```mermaid
sequenceDiagram
  participant screen as 画面
  participant controller as DiaryCheckController
  participant service as DiaryCheckServiceImpl
  participant load as DiaryCheckLoadLogicImpl
  participant check as DiaryCheckLogicImpl
  participant dao as DiaryRecordExcelDaoImpl

  screen->>controller: GET /api/diary/check?refresh&year&yearMonth&issueType&keyword&page&pageSize
  controller->>service: check(refresh, year, yearMonth, issueType, keyword, page, pageSize)
  alt ルートが未設定
    service-->>controller: errors に 1 件
  else
    opt refresh=true
      service->>load: clearCache()
    end
    service->>load: load(rootDir)
    loop 年月があるファイルごと（並列ストリーム）
      alt 更新日時が同じキャッシュあり
        load->>load: キャッシュを使う
      else
        load->>dao: readRecordFile(file)
        dao-->>load: DiaryRecordFileDto
        load->>load: 日記の行、カテゴリ、最大日を持ち、キャッシュに保存
      end
    end
    load-->>service: DiaryCheckLoadModel
    alt ファイルがすべてキャッシュで、判定結果もある
      service->>service: 前回の判定結果を使う
    else
      service->>check: check(load)
      check->>check: データ行の認識、時系列、各列の判定
      check-->>service: DiaryCheckResultModel
    end
    service->>service: 年・年月・種類で集計し、絞り、keyword で検索してページ分だけ切り出す
    service-->>controller: DiaryCheckResponse
  end
  controller-->>screen: JSON
```

- 読み込み、データ行、作業中、各列の判定、`24:00` の解釈は [日記チェックの仕様](../../diary-check-spec.md) を参照してください
- 年と年月の件数は種類で絞る前の不備から作ります。年の件数は全体、年月の件数は年が「すべて」なら全期間、年または年月が指定されているときはその年の月です。`issueTypes` と種類の件数は、今の年・年月の範囲にある種類だけです。種類の指定と検索では変えません
- `fileCount`、`recordCount`、`issueCount` は先頭の年・年月・種類に合わせます。種類を指定したときのファイル数とデータ行は、その種類の不備があるファイルと行です
- `keyword` は先頭の絞り込みのあと、一覧の不備だけを探します。件数のカード、件数のグラフ、エラーは検索の前のままです
- 年月のクエリが `yyyy-MM` でない、または月が 1 から 12 でないときは、年月の指定が無いものとして扱います。年または年月で絞ったときのエラーは、その範囲のファイルだけです
- ログには件数、エラー数、経過時間だけを出し、行の値は出しません

### キャッシュ（日記チェック）

- `DiaryCheckLoadLogicImpl` は、ファイルの絶対パスをキーに読み込み結果（日記の行、カテゴリ、カテゴリ列の有無、最大日、更新日時、エラー）を `ConcurrentHashMap` で持ちます
- 読むたびに更新日時を確かめ、変わったファイルだけ読み直します
- 読めなかったファイルもエラーとしてキャッシュし、更新日時が変わるまで読み直しません
- `refresh=true` のときはサービスが `clearCache` してから読み、判定結果の控えも捨てます
- ファイルがすべてキャッシュで、直前の判定結果があるときは、判定をやり直さずに集計、絞り込み、ページだけを返します
- 一覧・分析のキャッシュとは別です。キャッシュはメモリだけに持ち、ファイルには書き出しません

## 並列処理

判別と揃えは、どちらもファイル単位に並列で処理します。

| 項目           | 判別                                         | 揃え                                       |
| -------------- | -------------------------------------------- | ------------------------------------------ |
| ロジック       | `DiaryTypeSurveyLogicImpl`                   | `DiaryFormatAlignLogicImpl`                |
| タスク         | `DiaryTypeFileSurveyTask`（`Callable`）       | `DiaryFormatAlignFileTask`（`Callable`）    |
| スレッドプール | `Executors.newFixedThreadPool(parallelism)`  | 同左                                       |
| 結果の順序     | 入力（ファイル一覧）の順                     | 入力（パス一覧）の順                       |
| タスクの失敗   | そのファイルをエラーにする                   | そのファイルを `failed` にする             |
| 割り込み       | 割り込み状態を戻し、残りのタスクをキャンセル | 同左                                       |

- 並列度は `gr003.diary.parallelism` です。0 以下なら CPU 数を使います
- スレッドプールは try-with-resources で閉じ、呼び出しのたびに作ります
- タスクは共有の状態を持たず、POI の `DataFormatter` も呼び出しごとに作ります
- 日記一覧・分析の読み込みと、日記チェックの読み込みは、対象ファイルを `parallelStream` で並列に読みます（共通の ForkJoinPool。`gr003.diary.parallelism` は使いません）。キャッシュは `ConcurrentHashMap` なので並列に書き込めます
