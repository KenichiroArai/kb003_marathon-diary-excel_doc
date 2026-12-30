# 日記一覧・分析の仕様

[設計書の入口へ戻る](design.md)

v0.2.0 で追加した日記一覧（検索）と日記分析が、マラソン日記の Excel をどう読み、どう絞り込み、どう集計するかの規則と、REST API の JSON の形式です。
実装は gr003 の [DiaryRecordColumnTypes](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/application/types/DiaryRecordColumnTypes.java)、[DiaryRecordExcelDaoImpl](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/repository/excel/dao/DiaryRecordExcelDaoImpl.java)、[DiaryRecordRowMapLogic](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/domain/logic/DiaryRecordRowMapLogic.java)、[DiaryRecordFilterLogicImpl](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/domain/logic/impl/DiaryRecordFilterLogicImpl.java)、[DiaryAnalysisLogicImpl](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/domain/logic/impl/DiaryAnalysisLogicImpl.java) です。

> 日記の中身（内容の文章、チケット番号、カテゴリ名など）は秘匿します。本書の例の値（`カテゴリA`、`作業X　テスト内容`、`#0001` など）はすべて架空です。実データの値をコード、テスト、ドキュメント、Git に載せないでください。

## 画面と API

| 画面                     | ルート              | 呼ぶ API                                                            |
| ------------------------ | ------------------- | ------------------------------------------------------------------- |
| 日記一覧（検索）         | `/diary/records/`   | `GET /api/diary/records/meta`、`POST /api/diary/records/search`     |
| 日記分析                 | `/diary/analysis/`  | `GET /api/diary/records/meta`、`POST /api/diary/analysis`           |

一覧と分析は別の画面にし、検索条件は URL クエリで共有します（[検索条件と URL クエリ](#検索条件と-url-クエリ)）。一覧で絞り込んだ条件のまま「この条件で分析する →」で分析の画面へ移れ、分析の画面からも「← この条件の一覧を見る」で戻れます。

## 用語

| 用語             | 意味                                                                                            |
| ---------------- | ----------------------------------------------------------------------------------------------- |
| 日記の行         | 日シートの 2 行目以降の 1 行。1 件の作業の記録                                                  |
| 列               | 一覧と分析で扱う項目。[DiaryRecordColumnTypes](#読み込む列とデータ型) で定義する               |
| データ型         | 列の値の種類（日付、整数、時刻、時間、区分、文章）。使える分析タイプを決める                   |
| 年月範囲         | 読み込むファイルの範囲。ファイル名の年月で決める                                                |
| 「リスト」シート | 日記 Excel の中で、カテゴリなどの選択肢を列ごとに並べたシート                                   |
| 選択肢           | 区分の列で絞り込みに使う値の一覧。「リスト」シート、またはデータの値から作る                   |

## 読み込む列とデータ型

列の定義（見出し名、データ型、検索での扱い）は列挙型 `DiaryRecordColumnTypes` に置き、ロジックと分けます。カテゴリ名などの列の値は定義に持たず、Excel から読みます。並びは一覧の列の並びです。

| キー           | 見出し名     | データ型   | 読み方                                         | キーワード検索 | 「リスト」シートが無いときデータの値を選択肢にする | データ行の判定 |
| -------------- | ------------ | ---------- | ---------------------------------------------- | -------------- | -------------------------------------------------- | -------------- |
| `Date`         | 日付         | `Date`     | ファイル名の年月と日シート名の日から作る       |                |                                                    |                |
| `Number`       | 番号         | `Integer`  | 日シートの見出しから読む                       |                |                                                    | ○              |
| `Start`        | 開始         | `Time`     | 同上                                           |                |                                                    | ○              |
| `End`          | 終了         | `Time`     | 同上                                           |                |                                                    | ○              |
| `Duration`     | 時間         | `Duration` | 同上                                           |                |                                                    |                |
| `TicketNumber` | チケット番号 | `Category` | 同上                                           | ○              |                                                    |                |
| `Category`     | カテゴリ     | `Category` | 同上                                           | ○              | ○                                                  |                |
| `Sequence`     | 連番         | `Integer`  | 同上                                           |                |                                                    |                |
| `Content`      | 内容         | `Text`     | 同上                                           | ○              |                                                    | ○              |
| `TicketStatus` | チケット状態 | `Category` | 同上                                           | ○              | ○                                                  |                |

### データ型

データ型は列挙型 `DiaryColumnDataTypes` に置きます。使える分析タイプは先頭が既定です。

| キー       | 名前 | 値の持ち方                                     | 使える分析タイプ（先頭が既定）       |
| ---------- | ---- | ---------------------------------------------- | ------------------------------------ |
| `Date`     | 日付 | 年月日                                         | 推移、曜日別                         |
| `Integer`  | 整数 | 整数（数値は四捨五入、文字列は整数として読む） | 基本統計、分布                       |
| `Time`     | 時刻 | 分（0:00 からの分。24 時を超えてもよい）       | 時間帯別、基本統計                   |
| `Duration` | 時間 | 分                                             | 基本統計、分布、推移                 |
| `Category` | 区分 | 文字列（決まった値から選ぶもの）               | 値ごとの集計、推移                   |
| `Text`     | 文章 | 文字列（自由に書くもの）                       | 作業名ごとの集計、値ごとの集計       |

## 対象ファイルと年月範囲

対象ファイルの条件（ファイル名が `マラソン日記_` で始まる `.xlsx` / `.xlsm`、`管理.xlsx` を除く）は判別と同じです（[日記 Excel の判別と揃えの仕様](diary-format-spec.md#対象ファイル)）。そのうち、ファイル名に年月（例: `マラソン日記_2026年01月.xlsx` の `2026年01月`）があるものだけを読みます。

年月範囲は次の順で決めます（[DiaryRecordRequestLogic](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/application/logic/DiaryRecordRequestLogic.java) の `resolveRange`）。

1. 終了の指定（`yyyy-MM`）が無いか読めないときは、ファイルがある最新の年月にします
2. 開始の指定が無いか読めないときは、終了から `default-month-count`（既定 1）か月分にします。既定では最新の 1 か月だけを読みます
3. 開始が終了より後なら入れ替えます
4. `max-month-count`（既定 120）か月を超えるときは、開始を終了に寄せます
5. 対象ファイルが 1 つも無いときは範囲なし（開始と終了が空）とし、空の結果を返します

## キャッシュ

読み込んだ結果はファイルのパスごとに **Spring Boot のメモリにだけ** 持ちます（[DiaryRecordLoadLogicImpl](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/domain/logic/impl/DiaryRecordLoadLogicImpl.java)）。ファイルやブラウザには書き出しません。

- 次に読むとき、更新日時が同じファイルはキャッシュを使い、変わったファイルだけ読み直します。フォーマット揃えで原本を書き換えた後も、更新日時が変わるため読み直されます
- 読めなかったファイルもエラーとしてキャッシュし、更新日時が変わるまで読み直しません
- ファイルは並列に読みます。結果は年月、相対パスの順に並べ、行は日付の昇順にします
- 再起動するとキャッシュは消えます

## 日シートの読み方

日シートの判定（シート名が `1`、`1日`、`第1日` の形）は判別と同じです（[シートの分類](diary-format-spec.md#シートの分類)）。原本は書き換えません。

| 項目         | 読み方                                                                                                                                                   |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 見出し       | 1 行目のセルの文字列（前後の空白を除く）。数式のセル（合計の数式など）は見出しにしない。末尾の空の見出しは除く                                           |
| 列の対応付け | 見出し名を、揃えと同じ読み替え（`初め`・`始め` → `開始`、`終わり` → `終了`、`チケット` → `チケット状態` など）をしてから、列の見出し名と突き合わせる。同じ見出しが複数あるときは左の列を使う |
| 行           | 2 行目以降。すべてのセルが空の行は読まない                                                                                                               |
| データ行     | 番号・開始・終了・内容のいずれかが空でない行だけを日記の行にする（合計行や空の行を除くため）                                                            |
| セルの値     | 数式のセルは計算結果（キャッシュ値）を使う。空白だけの文字列は空とする                                                                                   |

### 日付の作り方

日付の列は Excel の中に無く、次の 2 つから作る派生列です。

1. ファイル名の年月（例: `マラソン日記_2026年01月.xlsx` → 2026 年 1 月）
2. 日シート名の日（全角数字を半角にし、数字以外を除いた 1〜2 桁。例: `15`、`15日`、`第15日` → 15 日）

その月に無い日（例: 2 月 30 日）や、日として読めないシートの行は読みません。

### 値の変換

| データ型   | セルが数値のとき                                     | セルが文字列のとき                                         | 表示                 |
| ---------- | ---------------------------------------------------- | ---------------------------------------------------------- | -------------------- |
| `Integer`  | 四捨五入して整数                                     | 整数として読めれば整数、読めなければ空                     | `12`                 |
| `Time`     | Excel のシリアル値（1 日 = 1.0）× 1440 を四捨五入した分 | `H:mm` または `H:mm:ss` を分にする。それ以外は空           | `9:05`               |
| `Duration` | 同上                                                 | 同上                                                       | `1:30`               |
| `Category`、`Text` | 末尾の 0 を除いた数値の文字列（`1.0` → `1`）  | 前後の空白を除いた文字列                                   | そのまま             |
| `Date`     | （派生列）                                           | （派生列）                                                 | `2026-01-15`         |

## 「リスト」シートの読み方

「リスト」シートは、カテゴリなどの選択肢を Excel 側で管理するためのシートです。列の値はコードにも設定にも書かず、**データとして直接読みます**。「リスト」シートに列を足せば、同じ見出しの日シートの列の選択肢になります。

```text
「リスト」シート（例。値は架空）

| カテゴリ   | チケット状態 |
| ---------- | ------------ |
| カテゴリA  | 未着手       |
| カテゴリB  | 対応中       |
| カテゴリC  | 完了         |
```

- シート名を正規化（前後の空白を除き、全角数字を半角）して `リスト` と一致するシートを読みます
- 1 行目の見出しを読み、見出しごとに 2 行目以降の値を 1 つの選択肢の一覧にします。見出しの無い列は読みません
- 空のセルは除き、重複を除いて出現順に並べます。数値のセルは末尾の 0 を除いた文字列にします
- **1 行目の見出し名が、日シートの同じ見出し名の列に対応します**（上の例では `カテゴリ` 列と `チケット状態` 列）。対応する列が無い見出しは使いません
- 年月範囲に複数のファイルがあるときは、見出しごとに値を合わせます。**新しいファイルの「リスト」シートの並びを先に**置き、古いファイルにだけある値を後ろに足します

### 選択肢の作り方

絞り込みの選択肢は、列ごとに次の順で決めます（[DiaryRecordServiceImpl](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/application/service/impl/DiaryRecordServiceImpl.java)）。出どころは `choiceSource` で返します（列挙型 `DiaryChoiceSourceTypes`）。

| 条件                                                        | `choiceSource` | 選択肢                                                                 |
| ----------------------------------------------------------- | -------------- | ---------------------------------------------------------------------- |
| 「リスト」シートに同じ見出しがある                          | `List`         | 「リスト」シートの値の後ろに、データにだけある値（昇順）を足したもの   |
| 無く、データの値を選択肢にする列（カテゴリ、チケット状態） | `Data`         | 年月範囲の日記の行にある値（重複なし、昇順）                           |
| それ以外                                                    | `None`         | なし                                                                   |

画面は選択肢がある列だけを、折りたたみのチェックボックスで表示します（URL で選択中の値がある列は、選択を外せるように選択肢が無くても表示します）。

## 検索条件

検索条件は一覧と分析で共通です（`DiaryRecordSearchRequest`）。値の無い条件は使いません。

| 条件               | 内容                                                                                                                                                   |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 年月範囲           | 読み込むファイルの範囲（[対象ファイルと年月範囲](#対象ファイルと年月範囲)）                                                                           |
| 日付（から・まで） | 日付の列の下限と上限（どちらも含む）。`yyyy-MM-dd`。読めない値は未指定とする                                                                          |
| キーワード         | 半角・全角の空白で分け、**すべてのキーワード** が、キーワード検索の対象の列（チケット番号、カテゴリ、内容、チケット状態）のいずれかに含まれる行を残す。大文字・小文字は区別しない |
| 選択肢             | 列ごとに選んだ値のいずれかに一致する行を残す。複数の列を選んだときはすべての列で一致する行を残す                                                       |
| 時間（以上・以下） | 時間の列の下限と上限（分。どちらも含む）。どちらかを指定したときは、時間が空の行は残さない。画面は `H:mm` または分で入力する                           |
| 並び替え           | 列と順序（`Asc` / `Desc`）。空の値は順序によらず後ろに置く。同じ値は読み込み順（日付順）のまま。列の指定が無いときは日付順                             |
| ページ             | 一覧だけ。1 ページの件数は `page-size`（既定 100）、上限 `max-page-size`（既定 1000）。ページはページ数に収める                                          |

### 検索条件と URL クエリ

画面は条件を URL クエリで持ちます。一覧と分析は同じキーを使うため、URL のクエリをそのまま渡して画面を移れます。値の無い条件はクエリに載せません。

| クエリのキー                  | 条件                                         | 例                       |
| ----------------------------- | -------------------------------------------- | ------------------------ |
| `from`、`to`                  | 年月範囲（`yyyy-MM`）                        | `from=2026-01&to=2026-03` |
| `dateFrom`、`dateTo`          | 日付（`yyyy-MM-dd`）                         | `dateFrom=2026-01-10`    |
| `keyword`                     | キーワード                                   | `keyword=作業X`          |
| `minDuration`、`maxDuration`  | 時間（分）                                   | `minDuration=30`         |
| `sort`、`order`               | 並び替えの列のキーと順序                     | `sort=Duration&order=Desc` |
| `f.<列のキー>`                | 選択肢（複数あるときはキーを繰り返す）       | `f.Category=カテゴリA&f.Category=カテゴリB` |
| `page`                        | ページ（一覧だけ）                           | `page=2`                 |
| `column`、`type`、`granularity`、`metric` | 分析の列、分析タイプ、推移の粒度、グラフで見る値（分析だけ） | `column=Category&type=Trend&granularity=Month&metric=minutes` |

## 分析

分析は、検索条件で絞り込んだ行を、選んだ列と分析タイプで集計します。分析タイプは列挙型 `DiaryAnalysisTypes`、グラフの種類は `DiaryChartTypes` に置きます。列のデータ型が対応していない分析タイプを指定したときは、エラー（`列「…」では「…」の分析を使えません`）を返し、グラフと集計表は空にします。

### 分析タイプとグラフの対応

| キー         | 名前             | 使えるデータ型                        | 集計表の行                                                     | グラフ                                                                   |
| ------------ | ---------------- | ------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `Statistics` | 基本統計         | `Integer`、`Time`、`Duration`         | なし（要約だけ）                                               | `Table`（グラフなし）                                                    |
| `Frequency`  | 値ごとの集計     | `Category`、`Text`                    | 値ごと（件数の多い順）                                         | 件数のある値が `pie-max-slices`（既定 8）以下なら `Pie`、超えると `HorizontalBar` |
| `Histogram`  | 分布             | `Integer`、`Duration`                 | 最小から最大までを `histogram-bin-count`（既定 10）の等幅の階級 | `Bar`                                                                    |
| `Trend`      | 推移             | `Date`、`Duration`、`Category`        | 期間ごと（最初の期間から最後の期間まで切れ目なく）             | `Line`。区分の列は値ごとの系列の折れ線                                   |
| `Weekday`    | 曜日別           | `Date`                                | 月〜日                                                         | `Bar`                                                                    |
| `HourOfDay`  | 時間帯別         | `Time`                                | 0 時〜23 時（24 時を超える時刻は翌日の時台に数える）           | `Bar`                                                                    |
| `Topic`      | 作業名ごとの集計 | `Text`                                | 内容の `topic-delimiter`（既定は全角スペース）より前を作業名とした値ごと | `HorizontalBar`                                                  |

- 集計表の行は、どの分析でも「件数」「時間の合計（分）」「構成比（件数の割合）」を持ちます。画面はグラフで見る値を件数と合計時間（時間）から選べます
- 要約は、どの分析でも「件数」「合計時間」を先頭に置き、分析ごとに「空欄数」「最小」「最大」「平均（四捨五入）」「中央値（偶数件のときは小さい方）」「種類数」「リスト外の値の数」「期間数」を足します（列挙型 `DiaryAnalysisLabelTypes`）
- 値が空の行は `(空欄)` の区分にまとめます
- 推移の粒度は `Day`（日）、`Month`（月。既定）、`Year`（年）です。区分の列の推移は、時間の合計が多い値を `pie-max-slices` 個まで系列に分け、残りを `その他` の系列にまとめます

### 「リスト」シートとの突き合わせ

区分の列の「値ごとの集計」で、同じ見出しの「リスト」シートがあるときは次のようにします。

- 「リスト」シートの値は、**件数が 0 でも** すべて集計表に出します（上位件数で切らず、`その他` にまとめません）
- 「リスト」シートに無い値は `inList: false` とし、画面の集計表で強調します。要約に「リスト外の値の数」を足します
- 「リスト」シートの値は `inList: true`、突き合わせないときと `(空欄)` は `inList: null` です

「リスト」シートが無いときや文章の列では、件数の多い上位 `frequency-top-n`（既定 20）件を出し、残りを `その他` にまとめます。

```text
値ごとの集計の例（カテゴリ列、値は架空）

| カテゴリ  | 件数 | 合計時間 | 構成比 | リスト   |
| --------- | ---- | -------- | ------ | -------- |
| カテゴリA | 3    | 1:30     | 60.0%  | リスト   |
| カテゴリX | 2    | 0:40     | 40.0%  | リスト外 |
| カテゴリB | 0    | 0:00     | 0.0%   | リスト   |
```

画面の集計表の「リスト」列は、どの行も `inList` が `null` のとき（突き合わせない分析）は出しません。

## 設定

`application.yml` の `gr003.diary.record` に置きます（[DiaryRecordPropertiesModel](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/diary/presentation/model/DiaryRecordPropertiesModel.java)）。列の値（カテゴリ名など）は置きません。

| キー                  | 既定値   | 内容                                                                     |
| --------------------- | -------- | ------------------------------------------------------------------------ |
| `default-month-count` | `1`      | 年月の指定が無いときに読む月数（最新の年月から遡る）                     |
| `max-month-count`     | `120`    | 1 回に読める最大の月数                                                   |
| `page-size`           | `100`    | 一覧の 1 ページの既定件数                                                |
| `max-page-size`       | `1000`   | 一覧の 1 ページの件数の上限                                              |
| `frequency-top-n`     | `20`     | 値ごと・作業名ごとの集計で出す上位件数（「リスト」シートがある列は全件） |
| `pie-max-slices`      | `8`      | 円グラフにする最大の項目数。推移の系列数の上限にも使う                   |
| `histogram-bin-count` | `10`     | 分布の階級数                                                             |
| `topic-delimiter`     | `"　"`   | 作業名ごとの集計で、内容から作業名を切り出す区切り文字（全角スペース）   |

## ログ

ログには件数、相対パス、経過時間だけを出し、行の値（内容、カテゴリ名など）は出しません。

| 処理 | ログの例                                                                   |
| ---- | -------------------------------------------------------------------------- |
| 情報 | `日記一覧の情報: files=1 records=120 errors=0 elapsedMs=850`               |
| 検索 | `日記一覧の検索: files=1 loaded=120 matched=15 errors=0 elapsedMs=12`       |
| 分析 | `日記分析: column=Category type=Frequency matched=120 errors=0 elapsedMs=9` |

## API の JSON 形式

値はすべて架空です。読めなかったファイルは、各レスポンスの `errors`（`path`、`message`、`sheetNames`）に載せます。`MARATHON_DIARY_ROOT_DIR` が未設定のときは、`errors` に「`MARATHON_DIARY_ROOT_DIR が未設定です`」を載せた空の結果を返します。

### `GET /api/diary/records/meta`

クエリ `fromYearMonth`、`toYearMonth`（`yyyy-MM`。省略可）で年月範囲を指定し、画面で使う情報（年月、列、選択肢、使える分析タイプ、既定値）を返します。

```json
{
  "yearMonths": ["2025-12", "2026-01"],
  "fromYearMonth": "2026-01",
  "toYearMonth": "2026-01",
  "defaultMonthCount": 1,
  "maxMonthCount": 120,
  "pageSize": 100,
  "maxPageSize": 1000,
  "fileCount": 1,
  "recordCount": 120,
  "columns": [
    {
      "key": "Category",
      "label": "カテゴリ",
      "dataType": "Category",
      "keywordTarget": true,
      "choiceSource": "List",
      "choices": ["カテゴリA", "カテゴリB", "カテゴリX"],
      "analysisTypes": [
        { "key": "Frequency", "label": "値ごとの集計", "detail": "値ごとの件数・合計時間・構成比。…", "chartType": "Pie" },
        { "key": "Trend", "label": "推移", "detail": "日・月・年ごとの件数と合計時間の推移", "chartType": "Line" }
      ]
    }
  ],
  "granularities": [
    { "key": "Day", "label": "日" },
    { "key": "Month", "label": "月" },
    { "key": "Year", "label": "年" }
  ],
  "errors": []
}
```

### `POST /api/diary/records/search`

```json
{
  "fromYearMonth": "2026-01",
  "toYearMonth": "2026-01",
  "dateFrom": null,
  "dateTo": null,
  "keyword": "作業X",
  "choiceFilters": [{ "columnKey": "Category", "values": ["カテゴリA"] }],
  "minDurationMinutes": 30,
  "maxDurationMinutes": null,
  "sortColumnKey": "Duration",
  "sortOrderKey": "Desc",
  "page": 1,
  "pageSize": null
}
```

`rows[].values` は `columnKeys` と同じ並びの表示用の文字列です。

```json
{
  "fromYearMonth": "2026-01",
  "toYearMonth": "2026-01",
  "fileCount": 1,
  "loadedCount": 120,
  "matchedCount": 1,
  "totalDurationMinutes": 90,
  "page": 1,
  "pageSize": 100,
  "pageCount": 1,
  "columnKeys": ["Date", "Number", "Start", "End", "Duration", "TicketNumber", "Category", "Sequence", "Content", "TicketStatus"],
  "rows": [
    {
      "relativePath": "2026年/マラソン日記_2026年01月.xlsx",
      "sheetName": "15",
      "rowNumber": 3,
      "values": ["2026-01-15", "1", "9:00", "10:30", "1:30", "#0001", "カテゴリA", "1", "作業X　テスト内容", "完了"]
    }
  ],
  "errors": []
}
```

### `POST /api/diary/analysis`

`condition` は検索と同じ形です（`page` と `pageSize` は使いません）。`granularityKey` は推移のときだけ使い、省略すると月にします。

```json
{
  "condition": { "fromYearMonth": "2026-01", "toYearMonth": "2026-01", "choiceFilters": [] },
  "columnKey": "Category",
  "analysisTypeKey": "Frequency",
  "granularityKey": null
}
```

```json
{
  "fromYearMonth": "2026-01",
  "toYearMonth": "2026-01",
  "fileCount": 1,
  "matchedCount": 5,
  "column": { "key": "Category", "label": "カテゴリ" },
  "dataType": "Category",
  "analysisType": { "key": "Frequency", "label": "値ごとの集計" },
  "granularity": { "key": "Month", "label": "月" },
  "chartType": "Pie",
  "summary": [
    { "label": "件数", "value": "5" },
    { "label": "合計時間", "value": "2:10" },
    { "label": "種類数", "value": "2" },
    { "label": "リスト外の値の数", "value": "1" }
  ],
  "rows": [
    { "label": "カテゴリA", "count": 3, "totalMinutes": 90, "ratio": 0.6, "inList": true },
    { "label": "カテゴリX", "count": 2, "totalMinutes": 40, "ratio": 0.4, "inList": false },
    { "label": "カテゴリB", "count": 0, "totalMinutes": 0, "ratio": 0.0, "inList": true }
  ],
  "series": [],
  "errors": []
}
```

推移で区分の列を選んだときは、`series` に値ごとの系列（`name` と、`rows` と同じ並びの期間ごとの時間の合計（分）の `values`）が入ります。

## 関連ドキュメント

- [全体構成](overview.md): 配信構成、データの流れ
- [日記 Excel の判別と揃えの仕様](diary-format-spec.md): 対象ファイル、シートの分類、ヘッダの読み替え
- [フロントエンド設計書](design/frontend.md): 日記一覧と日記分析の画面
- [バックエンド設計書](design/backend.md): 日記一覧・分析の API とクラス
