# 04. モジュール設計

[設計書の目次へ戻る](../frontend.md)

## 公開窓口

機能の外（`app/`）からは、各機能の `index.ts` だけを import します。

| ファイル                                                                        | 公開するもの            |
| ------------------------------------------------------------------------------- | ----------------------- |
| [marathonDiaryExcel/home/index.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/home/index.ts)          | `HomeMenu`              |
| [marathonDiaryExcel/diaryFormat/index.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/index.ts) | `DiaryFormatWorkflow` |
| [marathonDiaryExcel/diaryRecord/index.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/index.ts) | `DiaryRecordList`。日記分析と共用する `DiaryRecordLayout`、`DiaryRecordConditionForm`、`DiaryRecordErrorList`、`useDiaryRecordMeta`、`formatMinutes`、`buildConditionQuery`、`parseConditionQuery`、`toSearchRequest`、`withQuery`、`DIARY_RECORD_PATH`、`DIARY_ANALYSIS_PATH` と型 |
| [marathonDiaryExcel/diaryAnalysis/index.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryAnalysis/index.ts) | `DiaryAnalysisView` |
| [marathonDiaryExcel/diaryCheck/index.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryCheck/index.ts) | `DiaryCheckView` |

## コンポーネント

| コンポーネント        | 場所                                                     | 役割                                                                                 | `"use client"` |
| --------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------ | -------------- |
| `HomeMenu`            | `marathonDiaryExcel/home/components/HomeMenu/`                     | 機能メニュー（`next/link` のリンクと説明）                                           | なし           |
| `DiaryFormatWorkflow` | `marathonDiaryExcel/diaryFormat/components/DiaryFormatWorkflow/`  | 手順の表示、手順ごとの操作、API の呼び出し、手順をまたぐ状態の管理                   | あり           |
| `DiaryTypeSurvey`     | `marathonDiaryExcel/diaryFormat/components/DiaryTypeSurvey/`      | 判別結果の表示（概要、基準タイプ、差があるタイプ一覧、CSV ダウンロード、エラー一覧） | あり           |
| `FileHintPopup`       | `marathonDiaryExcel/diaryFormat/components/FileHintPopup/`        | パスに確認位置の吹き出しを付ける                                                     | あり           |

`DiaryTypeSurvey` は `data`（`DiaryTypesResponse`）だけを受け取り、状態を持ちません。`FileHintPopup` は `path` と `hintText`（`null` なら吹き出しなし）を受け取ります。

### 日記一覧と日記分析のコンポーネント

| コンポーネント             | 場所                                                         | 役割                                                                                              | `"use client"` |
| -------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- | -------------- |
| `DiaryRecordList`          | `marathonDiaryExcel/diaryRecord/components/DiaryRecordList/` | 一覧の画面。URL クエリから条件とページを作り、検索結果、件数のカード、ページ送り、一覧表を出す    | あり           |
| `DiaryRecordLayout` | `marathonDiaryExcel/diaryRecord/components/DiaryRecordLayout/` | 一覧と分析で共通の画面の枠。見出しと `fixedContent` を上部に固定し、`children` を本文としてスクロールさせる。`resultTone` が `list` なら本文を青緑、`analysis` なら紫にする（[03. 画面設計](03-screen.md#画面の枠と上部の固定diaryrecordlayout)） | あり |
| `DiaryRecordConditionForm` | `marathonDiaryExcel/diaryRecord/components/DiaryRecordConditionForm/` | 一覧と分析で共通の条件フォーム。入力中の値（`draft`）を持ち、送信したときだけ `onSubmit` で渡す。開閉は `expanded` と `onExpandedChange` で親が持つ | あり           |
| `DiaryRecordTable`         | `marathonDiaryExcel/diaryRecord/components/DiaryRecordTable/` | 一覧表。見出しのボタンで `onSort(列のキー)` を呼ぶ。最後の列に Excel 上の場所を出す。行が入れ替わったら縦のスクロールを先頭に戻す | あり |
| `DiaryRecordPager`         | `marathonDiaryExcel/diaryRecord/components/DiaryRecordPager/` | ページ送り（最初、前へ、次へ、最後）                                                              | なし           |
| `DiaryRecordErrorList`     | `marathonDiaryExcel/diaryRecord/components/DiaryRecordErrorList/` | 読めなかったファイルのエラー一覧（エラーが無いときは出さない）                                   | なし           |
| `DiaryAnalysisView`        | `marathonDiaryExcel/diaryAnalysis/components/DiaryAnalysisView/` | 分析の画面。URL クエリから条件と選択を作り、選択、条件フォーム、要約、グラフ、集計表を出す       | あり           |
| `DiaryAnalysisSelector`    | `marathonDiaryExcel/diaryAnalysis/components/DiaryAnalysisSelector/` | 列、分析の種類、まとめる単位、グラフで見る値の選択。選ぶと `onChange` を呼ぶ                    | なし           |
| `DiaryAnalysisSummary`     | `marathonDiaryExcel/diaryAnalysis/components/DiaryAnalysisSummary/` | 要約のカード                                                                                      | なし           |
| `DiaryAnalysisChart`       | `marathonDiaryExcel/diaryAnalysis/components/DiaryAnalysisChart/` | `chartType` で Recharts のグラフを切り替える。グラフが無いときは何も出さない                     | あり           |
| `DiaryAnalysisTable`       | `marathonDiaryExcel/diaryAnalysis/components/DiaryAnalysisTable/` | 集計表。「リスト」シートと突き合わせた行があるときだけ「リスト」列を出す                          | なし           |

`DiaryRecordList` と `DiaryAnalysisView` は条件を状態に持たず、`useSearchParams` から毎回作ります。条件を変えるときは `router.push` で URL を更新します。状態に持つのは条件フォームの開閉（`conditionExpanded`。初期値 `false`）だけです。

### 日記チェックのコンポーネント

| コンポーネント        | 場所                                                         | 役割                                                                                              | `"use client"` |
| --------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- | -------------- |
| `DiaryCheckView`      | `marathonDiaryExcel/diaryCheck/components/DiaryCheckView/`   | チェック画面。先頭の絞り込み、件数、年・年月・種類の棒と円、まとまり一覧、エラー、検索、ページ送り、不備一覧を出す。年、年月、種類、検索語、ページを持つ | あり           |
| `DiaryCheckSection`   | `marathonDiaryExcel/diaryCheck/components/DiaryCheckSection/` | 見出しを押して中身を展開する                                                         | なし           |
| `DiaryCheckChart`     | `marathonDiaryExcel/diaryCheck/components/DiaryCheckChart/`  | 件数の棒グラフ。棒を押すと `onSelect` を呼ぶ                                                     | あり           |
| `DiaryCheckPieChart`  | `marathonDiaryExcel/diaryCheck/components/DiaryCheckPieChart/` | 件数の円グラフ。区分を押すと `onSelect` を呼ぶ                                                 | あり           |
| `DiaryCheckCountTable` | `marathonDiaryExcel/diaryCheck/components/DiaryCheckCountTable/` | まとまりごとの件数と構成比。ヘッダー固定で中をスクロールする。行を押すと `onSelect` を呼ぶ | なし           |
| `DiaryCheckErrorList` | `marathonDiaryExcel/diaryCheck/components/DiaryCheckErrorList/` | エラーをメッセージごとにまとめ、ファイル一覧を折りたたむ                                         | なし           |
| `DiaryCheckPager`     | `marathonDiaryExcel/diaryCheck/components/DiaryCheckPager/`  | ページ送り（最初、前へ、次へ、最後）                                                              | なし           |
| `DiaryCheckIssueList` | `marathonDiaryExcel/diaryCheck/components/DiaryCheckIssueList/` | 不備の表。ヘッダー固定で中をスクロールする。無いときは「不備はありません。」                     | なし           |

## フック

[useDiaryTypes](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/hooks/useDiaryTypes.ts) は判別結果の読み込みを担います。

| 返す値                 | 内容                                                                      |
| ---------------------- | ------------------------------------------------------------------------- |
| `data`                 | 最後に取得した `DiaryTypesResponse`。失敗したら `null`                    |
| `error`                | 失敗したときの文言。実行のたびに `null` に戻す                            |
| `loading`              | 取得中か                                                                  |
| `runSurvey(refresh)`   | `fetchDiaryTypes(refresh)` を呼んで上の 3 つを更新する（`useCallback`）   |

日記一覧と日記分析のフックは、引数（年月範囲やリクエスト）が変わるたびに API を呼び、`data`、`error`、`loading` を返します。読み込んだ結果を引数のキーと一緒に持ち、`loading` は「今の引数のキーの結果がまだ無いか」から求めます（effect の中で同期的に `setState` しないため）。読み込み中も前の `data` を残し、古いリクエストの結果は捨てます。

| フック                                                                                             | 引数                                   | API                                 |
| -------------------------------------------------------------------------------------------------- | -------------------------------------- | ----------------------------------- |
| [useDiaryRecordMeta](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/hooks/useDiaryRecordMeta.ts) | `fromYearMonth`、`toYearMonth`         | `GET /api/diary/records/meta`       |
| [useDiaryRecordSearch](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/hooks/useDiaryRecordSearch.ts) | `DiaryRecordSearchRequest`             | `POST /api/diary/records/search`    |
| [useDiaryAnalysis](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryAnalysis/hooks/useDiaryAnalysis.ts) | `DiaryAnalysisRequest`（`null` の間は呼ばない） | `POST /api/diary/analysis`  |

[useDiaryCheck](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryCheck/hooks/useDiaryCheck.ts) はチェック結果の読み込みを担います。画面を開いたとき、年・年月・種類・検索語やページを変えたときは `runCheck(false, year, yearMonth, issueType, keyword, page)` を呼びます。

| 返す値                 | 内容                                                                      |
| ---------------------- | ------------------------------------------------------------------------- |
| `data`                 | 最後に取得した `DiaryCheckResponse`。失敗したら `null`                    |
| `error`                | 失敗したときの文言。実行のたびに `null` に戻す                            |
| `loading`              | 取得中か                                                                  |
| `runCheck(refresh, year, yearMonth, issueType, keyword, page)` | `fetchDiaryCheck(refresh, year, yearMonth, issueType, keyword, page)` を呼んで上の 3 つを更新する（`useCallback`） |

## DiaryFormatWorkflow の状態

| 状態                                | 型                               | 内容                                                       |
| ----------------------------------- | -------------------------------- | ---------------------------------------------------------- |
| `stepId`                            | `WorkflowStepId`                 | 今の手順。初期値 `"survey"`                                |
| `useCache`                          | `boolean`                        | 判別でキャッシュを使うか。初期値 `true`                    |
| `selectedPaths`                     | `string[]`                       | 選択したファイルのパス                                     |
| `dryRunResults`、`applyResults`     | `DiaryFormatAlignFileResult[]`   | 予定確認と適用の結果                                       |
| `backupPath`、`backupDone`          | `string \| null`、`boolean`      | バックアップ先と、バックアップ済みか                       |
| `busy`                              | `boolean`                        | 予定確認、バックアップ、適用の実行中か                     |
| `progressDone`、`progressTotal`、`currentPath` | `number`、`number`、`string` | 進捗の件数と処理中のパス                            |
| `actionError`                       | `string \| null`                 | 予定確認、バックアップ、適用のエラー                       |
| `abortRef`                          | `useRef<boolean>`                | 中断の印。チャンクを送る前に確認する                       |

`useMemo` で、差があるタイプ（`diffTypes`）と選択の集合（`selectedSet`）を作ります。

| 関数                     | 内容                                                                               |
| ------------------------ | ---------------------------------------------------------------------------------- |
| `handleSurvey(refresh)`  | 判別する。再判別の手順なら選択を消す                                               |
| `toggleTypeFiles`、`toggleFile` | タイプ単位、ファイル単位で選択を切り替える                                  |
| `selectAllDiffFiles`、`clearSelection` | 差があるファイルをすべて選択する、選択を消す                         |
| `runAlignChunks(dryRun)` | 選択したパスを 1 件ずつ予定確認または適用の API に送り、結果と進捗を更新する       |
| `goBack`、`goNext`       | 隣の手順へ移る。進捗を消し、適用の手順へ進むときは前回の適用結果を消す             |
| `returnToSurvey`         | 手順をまたぐ状態をすべて消して手順 1 に戻る                                        |

## lib の純粋関数

計算と文言づくりは `marathonDiaryExcel/diaryFormat/lib/` の純粋関数にし、コンポーネントから切り離します（`downloadTextFile` だけはブラウザの API を使います）。

```mermaid
flowchart LR
  survey["DiaryTypeSurvey"] --> compare["compareToBaseline"]
  survey --> guidance["buildDiffGuidance"]
  survey --> csv["buildDiffTypesCsv"]
  survey --> hint["formatFileHint"]
  survey --> year["formatYearRange"]
  survey --> ext["formatExtensions"]
  survey --> download["downloadTextFile"]
  workflow["DiaryFormatWorkflow"] --> compare
  workflow --> hint
  workflow --> steps["workflowSteps"]
  workflow --> chunk["chunkPaths"]
  csv --> compare
  csv --> guidance
  csv --> hint
  csv --> year
  csv --> ext
  guidance --> compare
```

| ファイル                                                                                     | 関数                                     | 内容                                                                                       |
| -------------------------------------------------------------------------------------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------ |
| [compareToBaseline.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/lib/compareToBaseline.ts) | `compareToBaseline`                      | 基準タイプと比べ、`BaselineComparison`（基準か、命名が同じか、不足・余剰のヘッダ、並び順の違い、ヘッダが同じか、連番数式の欠落）を返す。基準が無ければ差なしとして返す |
|                                                                                              | `isDiffType`                             | 差があるタイプか。基準が無ければすべて、基準と違うタイプは常に、基準タイプは連番数式の欠落があるときだけ真 |
|                                                                                              | `listDiffFiles`                          | 差があるファイル。基準タイプは `sequenceFormulaMissingFiles`、それ以外は `sampleFiles`     |
|                                                                                              | `sortTypesForDisplay`                    | 基準タイプを先頭に、その他を `yearTo` の昇順（年が無いものは後ろ、どちらも無ければ ID 順）に並べる |
|                                                                                              | `isExtraHeader`                          | 基準のヘッダに無い項目か                                                                   |
| [buildDiffGuidance.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/lib/buildDiffGuidance.ts) | `buildNamingGuidance`                    | 日シート名の直しどころ（「現状維持」または「`現在` → `基準`（変更が必要）」）              |
|                                                                                              | `buildHeaderGuidance`                    | ヘッダの直しどころの一覧（「追加が必要」「削除が必要」「並び替えが必要」「連番の数式が無い」など） |
| [buildDiffTypesCsv.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/lib/buildDiffTypesCsv.ts) | `buildDiffTypesCsv`                      | 差があるタイプ一覧の CSV。11 列、複数値は ` \| ` で連結、BOM 付き、改行 CRLF。`,`、`"`、改行を含むセルは二重引用符で囲む |
| [formatFileHint.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/lib/formatFileHint.ts)       | `excelColumnLetter`                      | 1 始まりの列番号を Excel の列記号にする（1 → A、27 → AA）                                   |
|                                                                                              | `formatFileHintLocation`                 | `シート「<名前>」 行<番号> 列<記号>（<見出し>）` の位置の文言                              |
|                                                                                              | `formatFileHint`                         | 位置と理由をつないだ吹き出しの文言                                                         |
|                                                                                              | `findFileHint`                           | `fileHints` からパスが同じ最初の 1 件を探す                                                |
|                                                                                              | `formatErrorHint`                        | エラーのメッセージに、読めたシート名を添える                                               |
|                                                                                              | `formatFilePathWithHint`                 | CSV のファイル列向けに、パスの後ろに位置を括弧で付ける                                     |
| [formatYearRange.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/lib/formatYearRange.ts)     | `formatYearRange`                        | `2015-2020`、片方だけなら 1 つの年、無ければ `-`                                           |
| [formatExtensions.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/lib/formatExtensions.ts)   | `formatExtensions`                       | `xlsx:3, xlsm:1` の形。空なら `-`                                                          |
| [workflowSteps.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/lib/workflowSteps.ts)         | `WORKFLOW_STEPS`、`findWorkflowStep`、`adjacentWorkflowStep` | 手順の定義と、手順 ID から定義・前後の手順を返す（端なら `null`）      |
| [chunkPaths.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/lib/chunkPaths.ts)               | `chunkPaths`                             | パスの一覧を指定件数ずつに分ける（件数が 0 以下なら空）                                    |
| [downloadTextFile.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/lib/downloadTextFile.ts)   | `downloadTextFile`                       | 文字列を Blob にし、一時 URL と `<a download>` でダウンロードさせる                         |

### 日記一覧と日記分析の lib

`marathonDiaryExcel/diaryRecord/lib/` と `marathonDiaryExcel/diaryAnalysis/lib/` の純粋関数です。列の値（カテゴリ名など）は持たず、API のレスポンスから作ります。

```mermaid
flowchart LR
  recordList["DiaryRecordList"] --> condition["recordCondition"]
  recordList --> table["recordTable"]
  recordList --> routes["recordRoutes"]
  form["DiaryRecordConditionForm"] --> condition
  form --> summary["conditionSummary"]
  summary --> condition
  form --> choice["choiceOptions"]
  form --> duration["duration"]
  analysisView["DiaryAnalysisView"] --> condition
  analysisView --> selection["analysisSelection"]
  analysisView --> chartData["chartData"]
  chart["DiaryAnalysisChart"] --> chartData
  selection --> condition
```

| ファイル                                                                                     | 関数                                     | 内容                                                                                       |
| -------------------------------------------------------------------------------------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------ |
| [recordCondition.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/lib/recordCondition.ts) | `CONDITION_QUERY_KEYS`、`CHOICE_QUERY_PREFIX`、`EMPTY_CONDITION` | 条件の URL クエリのキー、選択肢のキーの接頭辞（`f.`）、未指定の条件 |
|                                                                                              | `parseConditionQuery`、`parsePageQuery`  | URL クエリから条件とページを作る。読めない値は未指定とする                                 |
|                                                                                              | `buildConditionQuery`                    | 条件を URL クエリにする。値の無い条件は載せず、選択肢の列はキーの順に並べる                |
|                                                                                              | `toSearchRequest`                        | 条件、ページ、件数を API のリクエストにする（空の文字列は `null`）                         |
|                                                                                              | `toggleChoice`、`withQuery`              | 選択肢の値の選択を切り替える。パスにクエリを付ける                                         |
| [conditionSummary.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/lib/conditionSummary.ts) | `formatConditionSummary`、`isConditionChanged` | 指定している条件を 1 行の文言にまとめる。入力中の条件が確定済みの条件と違うかを URL クエリの形で比べる |
| [choiceOptions.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/lib/choiceOptions.ts) | `listChoiceColumns`、`listChoiceOptions`、`formatChoiceSource` | 選択肢で絞り込める列、列の選択肢、選択肢の出どころの表示名 |
| [duration.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/lib/duration.ts) | `parseDurationText`、`formatMinutes`     | `H:mm` または分の入力を分にする（読めなければ `null`）。分を `H:mm` にする                 |
| [recordTable.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/lib/recordTable.ts) | `buildTableHeaders`                      | 列のキーから見出しを作る（文章の列は幅を広く取る）                                         |
|                                                                                              | `sortIndicator`、`nextSort`              | 見出しの並び替えの印（▲ / ▼）。見出しを押したときの並び替え（同じ列は反転、違う列は昇順） |
|                                                                                              | `formatRowRange`                         | 表示中の行の範囲（`51〜100 件目 / 230 件`）                                                |
| [recordRoutes.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/lib/recordRoutes.ts) | `DIARY_RECORD_PATH`、`DIARY_ANALYSIS_PATH` | 一覧と分析のルート                                                                       |
| [analysisSelection.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryAnalysis/lib/analysisSelection.ts) | `ANALYSIS_QUERY_KEYS`、`TREND_ANALYSIS_TYPE_KEY` | 分析の選択の URL クエリのキー（`column`、`type`、`granularity`、`metric`）と、推移の分析タイプのキー |
|                                                                                              | `parseAnalysisSelection`、`appendAnalysisSelection` | URL クエリから分析の選択を読む。条件のクエリに分析の選択を足す                     |
|                                                                                              | `resolveAnalysisSelection`               | 列（既定はカテゴリ、無ければ分析タイプがある最初の列）、分析タイプ（既定は列の先頭）、粒度（既定は月）を補う。分析できる列が無ければ `null` |
|                                                                                              | `buildAnalysisRequest`、`toAnalysisSelection` | API のリクエストにする（粒度は推移のときだけ送る）。補った選択を URL クエリ用に戻す   |
| [chartData.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryAnalysis/lib/chartData.ts) | `buildChartPoints`、`buildPiePoints`、`buildSeriesPoints` | 集計表の行と系列をグラフの点にする（合計時間は時間に直す）                 |
|                                                                                              | `CHART_COLORS`、`metricLabel`、`minutesToHours`、`horizontalChartHeight` | グラフの色、見る値の表示名、分から時間、横棒グラフの高さ    |
|                                                                                              | `formatRatio`、`rowLabelHeading`、`formatInList` | 構成比の百分率、集計表の区分の見出し、「リスト」/「リスト外」の表示                  |

### 日記チェックの lib

`marathonDiaryExcel/diaryCheck/lib/` の純粋関数です。

| 関数                    | 内容                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------ |
| `filterIssues`          | 不備の種類で絞り込む。キーが空ならすべて返す                                               |
| `formatIssueLocation`   | 不備の場所を表示用の文言にする。ファイル全体ならパスだけ                                   |
| `groupCheckErrors`      | エラーをメッセージごとにまとめ、件数とパスの一覧にする。パスが空ならファイル一覧に入れない |
| `yearMonthOptions`      | 選んだ年の年月だけを返す。年が空なら全期間の年月を返す                                     |
| `yearChartPoints`、`yearMonthChartPoints`、`issueTypeChartPoints` | 年・年月・種類の件数を棒グラフの点（`key`、`label`、`count`）にする |
| `countRatios`           | 件数の合計に対する構成比（0 から 1）を返す                                                 |

## shared と config

| ファイル                                                                  | 内容                                                         |
| ------------------------------------------------------------------------- | ------------------------------------------------------------ |
| [shared/lib/apiClient.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/shared/lib/apiClient.ts)  | `apiGet`、`apiPost`（[02. データ設計](02-data.md#api-の呼び出し)） |
| [config/site.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/config/site.ts) | `SITE_CONFIG`（サイト名と説明。`layout.tsx` とトップ画面の見出しで使う） |

## スタイル

- 各コンポーネントの `Xxx.module.css` に CSS Modules で書きます
- [styles/globals.css](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/styles/globals.css) には、色・角丸・影の CSS 変数、`body` のフォントと色、`main` の余白と最大幅（1600px）、h1 の大きさ、フォーカス枠を置きます。各部品の色は、原則としてこの変数を参照します
- 日記一覧と日記分析で上部を固定する条件（`@media (width > 768px) and (height > 600px)`）は、`DiaryRecordLayout`、`DiaryRecordConditionForm`、`DiaryAnalysisSelector`、`DiaryAnalysisTable` の CSS に同じ値で書きます。`DiaryRecordTable` の高さは、`DiaryRecordLayout` が CSS 変数（`--diary-record-table-*`）で切り替えます
- 一覧表、分析の集計表、フォーマット揃えの表、日記チェックの不備一覧は、偶数行と奇数行で背景を変えます。分析表のリスト外の行と、フォーマット揃えの基準行は、交互色より優先して強調します
