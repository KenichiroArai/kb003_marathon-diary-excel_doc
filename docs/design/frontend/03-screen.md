# 03. 画面設計

[設計書の目次へ戻る](../frontend.md)

## 画面一覧

| ルート            | ページ                                                                      | 機能の部品                                                                                                         | 内容                                       |
| ----------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------ |
| `/`               | [app/page.tsx](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/app/page.tsx)                          | [HomeMenu](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/home/components/HomeMenu/HomeMenu.tsx)                                   | 機能メニュー（「日記フォーマット揃え」「日記一覧」「日記分析」「日記チェック」へのリンクと説明） |
| `/diary/format/`  | [app/diary/format/page.tsx](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/app/diary/format/page.tsx) | [DiaryFormatWorkflow](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/components/DiaryFormatWorkflow/DiaryFormatWorkflow.tsx) | 判別からフォーマット揃えまでの手順の画面 |
| `/diary/records/` | [app/diary/records/page.tsx](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/app/diary/records/page.tsx) | [DiaryRecordList](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/components/DiaryRecordList/DiaryRecordList.tsx) | 日記の行を条件で検索し、一覧で表示する画面 |
| `/diary/analysis/` | [app/diary/analysis/page.tsx](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/app/diary/analysis/page.tsx) | [DiaryAnalysisView](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryAnalysis/components/DiaryAnalysisView/DiaryAnalysisView.tsx) | 一覧と同じ条件の行を、列と分析タイプでグラフと集計表にする画面 |
| `/diary/check/`   | [app/diary/check/page.tsx](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/app/diary/check/page.tsx) | [DiaryCheckView](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryCheck/components/DiaryCheckView/DiaryCheckView.tsx) | 全期間の日記 Excel の不足と不整合を、年・年月・種類のグラフと一覧で確認する画面 |

共通レイアウト（[app/layout.tsx](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/app/layout.tsx)）は `<html lang="ja">` とタイトル「マラソン日記 Excel」（[config/site.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/config/site.ts) の `SITE_CONFIG`）を設定します。ヘッダやフッタはありません。各機能の画面には「← トップへ」のリンクを置きます。

ページの背景は青灰色にし、部品の色・角丸・影は [styles/globals.css](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/styles/globals.css) の CSS 変数で揃えます。トップの機能メニューは、リンクと説明をカードで出します。

## 日記フォーマット揃えの手順

画面の上部に 6 つの手順を番号付きで表示し、今の手順を強調、済んだ手順を「✓」にします。手順は [workflowSteps.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/lib/workflowSteps.ts) の `WORKFLOW_STEPS` で定義します。

| 番号 | ID          | 名前         | 内容                                                       | 呼ぶ API                               |
| ---- | ----------- | ------------ | ---------------------------------------------------------- | -------------------------------------- |
| 1    | `survey`    | 判別         | フォーマットタイプを判別し、基準との差を確認する           | `GET /api/diary/types`                 |
| 2    | `select`    | 対象選択     | 揃えるファイルを選ぶ                                       | なし                                   |
| 3    | `dryRun`    | 予定確認     | 原本を書き換えずに変更予定を確認する                       | `POST /api/diary/format/plan`          |
| 4    | `backup`    | バックアップ | ルート一式をコピーする                                     | `POST /api/diary/format/backup`        |
| 5    | `apply`     | 適用         | 原本を揃える（破壊的操作）                                 | `POST /api/diary/format/apply`         |
| 6    | `resSurvey` | 再判別       | キャッシュを使わずに判別し直し、揃ったかを確認する         | `GET /api/diary/types?refresh=true`    |

「← トップへ」、見出し、手順の表示、今の手順の操作ボタンは画面の上部にまとめ、スクロールしても上端に固定します（`position: sticky`）。幅が 768px 以下、または高さが 600px 以下のときは固定しません。

### 状態遷移

「次へ」と「戻る」で隣の手順へ移ります。次へ進む条件を満たさないとき、「次へ」のボタンは押せません。

```mermaid
stateDiagram-v2
  [*] --> survey
  survey --> select: 次へ（判別結果あり）
  select --> survey: 戻る
  select --> dryRun: 次へ（1 件以上選択）
  dryRun --> select: 戻る
  dryRun --> backup: 次へ（予定確認の結果あり）
  backup --> dryRun: 戻る
  backup --> apply: 次へ（バックアップ済み）
  apply --> backup: 戻る
  apply --> resSurvey: 次へ（適用結果あり）
  resSurvey --> apply: 戻る
  resSurvey --> survey: 手順1へ戻る（選択と結果を消す）
```

- 手順を移るときは進捗表示（件数と処理中のパス）を消します
- 適用の手順へ進むときは、前回の適用結果を消します
- 「手順1へ戻る」は、選択、予定確認と適用の結果、バックアップ先、進捗、エラーをすべて消してから手順 1 に戻ります
- 判別結果（`data`）は手順を移っても残ります

## 各手順の表示と操作

### 1. 判別

| 部品                     | 内容                                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------------ |
| 「キャッシュを使う」     | 初期値はオン。オフにすると `refresh=true` で判別する                                        |
| 「判別する」             | 判別を実行する。実行中は「読み込み中...（Excel が多い場合は初回に1分程度かかることがあります）」を表示する |
| 「次へ（対象選択）」     | 判別結果があるときだけ押せる                                                               |
| キャッシュの表示         | `fromCache` が真なら「キャッシュ返却」、偽なら「再走査済み」                               |
| 判別結果                 | [DiaryTypeSurvey](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/components/DiaryTypeSurvey/DiaryTypeSurvey.tsx)（下記） |

#### 判別結果（DiaryTypeSurvey）

「ゴール: すべてのファイルを最新タイプのフォーマットへ揃える」を先頭に表示し、続けて次のブロックを表示します。

| ブロック                 | 内容                                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------------------ |
| 洗い出し概要             | ルート、最新ファイル（基準）のパスと、件数のカード（下表）                                             |
| 最新タイプ（基準）       | 基準タイプ 1 行の表。状態（「最新（現状維持）」、連番数式が欠けていれば「差あり」）、ID、日シート名、ヘッダ、件数、年、拡張子 |
| 差があるタイプ一覧       | 差があるタイプの表。状態、ID、日シート名と直しどころ、ヘッダ、直しどころ、件数、年、拡張子、ファイル。「CSVダウンロード」ボタン付き |
| エラー一覧               | 読めなかったファイルのパスとメッセージ（エラーがあるときだけ）                                         |

| カード         | 値                                                                              |
| -------------- | ------------------------------------------------------------------------------- |
| ファイル数     | `fileCount`                                                                     |
| タイプ数       | `typeCount`                                                                     |
| エラー数       | `errorCount`                                                                    |
| 最新の年       | `baseline.year`（無ければ `-`）                                                 |
| 最新タイプ     | `baseline.typeId`（無ければ「(なし)」）                                         |
| 一致タイプ     | 基準タイプに連番数式の欠落がなければ 1、あれば 0                                |
| 差分タイプ     | 差があるタイプの数（強調表示）                                                  |
| 一致ファイル   | 基準タイプのファイル数から連番数式が欠けたファイル数を引いた数                  |
| 差分ファイル   | 差があるファイルの数（強調表示）                                                |

差があるタイプ一覧の表示ルールは次のとおりです。

- 並び順は、基準タイプ（差があるとき）を先頭に、その他を `yearTo` の昇順（年が無いものは後ろ、どちらも無ければ ID 順）にします
- 日シート名の下に、基準と同じなら「現状維持」、違えば「`現在` → `基準`（変更が必要）」を表示します
- ヘッダは、基準に無い項目を余剰として別の見た目にし、基準にあって無い項目を「（追加が必要）」として下に並べます
- 直しどころには「追加が必要」「削除が必要」「並び替えが必要」「連番の数式が無い」を必要なものだけ表示します
- ファイルは、基準タイプなら連番数式が欠けたファイルだけ、それ以外は所属するファイルをすべて表示します
- 差があるタイプが無いときは「差があるタイプはありません。すべて最新タイプと一致しています。」を表示します
- 基準タイプと差があるタイプの表は、偶数行と奇数行で背景を変えます。基準タイプの行は、交互色より優先して薄い緑で出します

「CSVダウンロード」は、差があるタイプ一覧を `差があるタイプ一覧.csv`（UTF-8、BOM 付き、改行 CRLF）として保存します。差があるタイプが無いときは押せません。

#### 確認位置のポップ（FileHintPopup）

ファイルのパスにカーソルを置くか、フォーカスを当てると、確認するシート・行・列と理由を吹き出しで表示します（[FileHintPopup](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/components/FileHintPopup/FileHintPopup.tsx)）。

- 文言は `シート「<名前>」 行<番号> 列<記号>（<見出し>）: <理由>` の形です。列番号は Excel の列記号（A、B、…、AA）にします
- `fileHints` にそのパスが無いときは、パスだけを表示します
- エラー一覧では、エラーのメッセージと、読めたシート名（`（シート: 1、2、…）`）を表示します

### 2. 対象選択

| 部品                       | 内容                                                                     |
| -------------------------- | ------------------------------------------------------------------------ |
| 選択件数                   | 「選択中: N 件」                                                         |
| 「差分を全選択」           | 差があるすべてのファイルを選択する（それまでの選択を置き換える）         |
| 「選択解除」               | 選択を空にする                                                           |
| タイプのチェックボックス   | そのタイプの差があるファイルをまとめて選択または解除する。すべて選択済みのときにチェックが付く |
| ファイルのチェックボックス | 1 ファイルずつ選択または解除する。パスには確認位置のポップを付ける       |
| 「次へ（予定確認）」       | 1 件以上選択したときだけ押せる                                           |

### 3. 予定確認

| 部品                       | 内容                                                                                       |
| -------------------------- | ------------------------------------------------------------------------------------------ |
| 「予定を確認（dry-run）」  | 選択したファイルを 1 件ずつ `POST /api/diary/format/plan` に送る                           |
| 進捗                       | 実行中だけ「予定確認の進行: 済み / 全体（処理中のパス）」と進捗バーを表示する              |
| 結果一覧                   | `[状態] パス: メッセージ` を 1 行ずつ表示する。1 件返るたびに追記する                      |
| 「中断」                   | 中断の印を立て、次のファイルを送る前に打ち切る                                             |
| 「次へ（バックアップ）」   | 予定確認の結果が 1 件以上あり、実行中でないときだけ押せる                                  |

### 4. バックアップ

| 部品                       | 内容                                                                                       |
| -------------------------- | ------------------------------------------------------------------------------------------ |
| 説明                       | 「適用前にルート一式のバックアップが必須です。サーバ側でコピーを作成します。」             |
| 「バックアップを実行」     | `POST /api/diary/format/backup` を呼ぶ。`backupPath` が返ればバックアップ先を表示し、済みにする |
| 「次へ（適用）」           | バックアップ済みのときだけ押せる                                                           |

### 5. 適用

| 部品                     | 内容                                                                                         |
| ------------------------ | -------------------------------------------------------------------------------------------- |
| 説明                     | 「選択 N 件を原本へ適用します。破壊的操作です。」                                            |
| 「適用する」             | バックアップ済みで、1 件以上選択しているときだけ押せる。1 件ずつ `POST /api/diary/format/apply` に送る |
| 進捗                     | 実行中と、実行後に結果があるときに「適用の進行」と進捗バーを表示する                         |
| 結果一覧、「中断」       | 予定確認と同じ                                                                               |
| 「次へ（再判別）」       | 適用結果が 1 件以上あり、実行中でないときだけ押せる                                          |

### 6. 再判別

| 部品               | 内容                                                                                         |
| ------------------ | -------------------------------------------------------------------------------------------- |
| 「再判別する」     | キャッシュを使わずに判別する。差が変わるため、終わったら選択を消す                           |
| 「手順1へ戻る」    | 選択や結果を消して手順 1 に戻る                                                              |
| 判別結果           | 手順 1 と同じ表示（キャッシュの表示、読み込み中は「再判別中...」、エラー、DiaryTypeSurvey） |

## 1 件ずつ送る理由

予定確認と適用は、選択したパスを `CHUNK_SIZE`（1）件ずつに分けて順に API を呼びます（[chunkPaths.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryFormat/lib/chunkPaths.ts)）。

- 1 件ごとに結果と進捗を表示できます
- 1 回の API 呼び出しが短くなり、開発時の転送の切断時間（5 分）に収まります
- 途中で中断でき、それまでの結果は画面に残ります

```mermaid
sequenceDiagram
  participant user as 利用者
  participant workflow as DiaryFormatWorkflow
  participant api as REST API

  user->>workflow: 予定を確認（dry-run）
  loop 選択したパスを 1 件ずつ
    workflow->>workflow: 中断の印を確認
    workflow->>api: POST /api/diary/format/plan（paths は 1 件）
    api-->>workflow: DiaryFormatAlignResponse
    workflow->>workflow: 結果を追記し、進捗を更新
  end
  workflow-->>user: 結果一覧
```

## 日記一覧と日記分析

一覧（検索）と分析は別の画面にし、検索条件を URL クエリで共有します。条件は画面の状態ではなく URL に持つため、ブラウザの戻る・進む、再読み込み、URL の共有でも同じ条件を再現できます。クエリのキーは [日記一覧・分析の仕様](../../diary-record-spec.md#検索条件と-url-クエリ) を参照してください。

```mermaid
stateDiagram-v2
  [*] --> records: トップの「日記一覧」
  [*] --> analysis: トップの「日記分析」
  records --> records: 検索、見出しで並び替え、ページ送り（URL クエリを更新）
  records --> analysis: この条件で分析する →（条件のクエリを渡す）
  analysis --> analysis: 分析、列・種類・単位・見る値の選択（URL クエリを更新）
  analysis --> records: ← この条件の一覧を見る（条件のクエリを渡す）
```

- 「検索」「分析」を押したときと、選択を変えたときは `router.push` で URL を更新します。画面は URL クエリから条件を作り直し、API を呼びます
- 条件フォームは URL クエリが変わるたびに作り直し（`key` に条件のクエリを渡す）、入力中の値はフォームの中だけで持ちます
- 一覧の条件を変えたときはページを 1 に戻します。分析の画面へ渡すクエリにページは含めません

### 画面の枠と上部の固定（DiaryRecordLayout）

一覧と分析は共通の枠（[DiaryRecordLayout](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/components/DiaryRecordLayout/DiaryRecordLayout.tsx)）を使い、画面を上部と本文に分けます。見出しの行には「← トップへ」、画面名、一覧と分析を行き来するリンクを並べます。

| 画面     | 上部（固定する）                                                                               | 本文（スクロールする）       |
| -------- | ---------------------------------------------------------------------------------------------- | ---------------------------- |
| 日記一覧 | 見出し、条件フォーム、検索中とエラーの表示、件数のカード、ページ送り                           | エラー一覧、「一覧」の見出し、一覧表、該当なし |
| 日記分析 | 見出し、分析する列と種類、条件フォーム、分析中とエラーの表示、結果の見出し、要約               | エラー一覧、グラフ、集計表   |

区画は背景色と左のアクセントで見分けます。

| 区画 | 画面 | 背景 |
| ---- | ---- | ---- |
| 検索条件 | 一覧、分析 | 薄い琥珀 |
| 分析する列と種類 | 分析 | 薄い青 |
| 一覧の結果（件数、ページ送り、一覧表） | 一覧 | 薄い青緑 |
| 分析の結果（結果の見出し、要約、グラフ、集計表） | 分析 | 薄い紫 |

- ウィンドウの幅が 768px より大きく、高さが 600px より大きいときは、画面全体をウィンドウの高さに収め、上部を固定して本文だけをスクロールさせます
- 一覧は一覧表を残りの高さに収め、表の中をスクロールします（見出しの行は表の上端に残ります）。エラー一覧は本文の高さの 35% までとし、超える分はその中でスクロールします。分析は本文全体をスクロールし、集計表の見出しは本文の上端に残ります
- 本文には 10rem 以上の高さを残します。条件フォームを展開して上部が収まらないときは、条件の入力欄の中をスクロールします
- 一覧の行や分析の結果が入れ替わったときは、縦のスクロールを先頭に戻します（一覧表の横の位置と、分析で「グラフで見る値」だけを変えたときの位置は保ちます）
- 幅が 768px 以下、または高さが 600px 以下のときは固定せず、画面全体をスクロールします。基準は日記フォーマット揃えと同じです

### 検索条件フォーム（DiaryRecordConditionForm）

一覧と分析で共通の部品です（[DiaryRecordConditionForm](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/components/DiaryRecordConditionForm/DiaryRecordConditionForm.tsx)）。先頭に操作の行を置き、その下の入力欄を開閉できます。

| ブロック               | 部品                                                                                                                                        |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| 操作                   | 「検索条件」（入力欄の開閉）、「検索」または「分析」（送信中は押せない）、「条件クリア」（入力を未指定に戻す。送信はしない）。閉じている間も使える |
| 読み込む範囲（年月）   | 「開始」（未選択は「（既定）」）と「終了」（未選択は「（最新）」）。選べる年月は `yearMonths`。既定の月数、最大の月数、読み込み中の範囲を説明に出す |
| 並び替え               | 「列」（未選択は「（日付順）」）と「順序」（昇順 / 降順。列が未選択のときは押せない）。上部を固定する画面では「読み込む範囲（年月）」の右に並べる |
| 絞り込み               | 「日付（から）」「日付（まで）」、「キーワード（空白区切りで全てを含む）」、「時間（以上）」「時間（以下）」（`H:mm` または分）                   |
| 選択肢                 | 選択肢がある列（と、URL で選択中の値がある列）ごとに折りたたみ（`<details>`）のチェックボックス。見出しに列名、選択件数、出どころ（「「リスト」シート」/「データの値」）を出す |

- フォーム全体は薄い琥珀の背景にし、一覧の結果や分析の選択と見分けます
- 入力欄は、画面を開いたときは閉じています。開閉の状態は画面（`DiaryRecordList`、`DiaryAnalysisView`）が持つため、検索やページ送りでフォームを作り直しても保ちます。URL には載せず、別の画面へ移ると閉じた状態に戻ります
- 閉じている間は、指定している条件を 1 行にまとめて操作の行に出します（例: `年月: 2026-01 〜 2026-03 / キーワード: 作業X`。指定が無いときは「指定なし」）。上部を固定する画面では収まらない分を省略し、カーソルを置くと全文を出します
- 閉じても入力中の値は残ります。入力中の値が確定済みの条件と違うときは「未反映」を出します

時間の入力が `H:mm` にも分にも読めないときは、警告を出して送信しません。閉じているときに送信した場合は、入力欄を開いて警告を見せます。

### 日記一覧（DiaryRecordList）

| 部品                     | 内容                                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------------------ |
| 見出し                   | 「日記一覧」と「この条件で分析する →」のリンク                                                         |
| 条件フォーム             | 上記。送信の文言は「検索」                                                                             |
| 件数のカード             | 範囲（`yyyy-MM 〜 yyyy-MM`）、ファイル数、読み込んだ行、該当した行、合計時間（`H:mm`）                  |
| ページ送り               | 「51〜100 件目 / 230 件」の表示と、「« 最初」「‹ 前へ」「N / M ページ」「次へ ›」「最後 »」            |
| エラー一覧               | 読めなかったファイルのパスとメッセージ（[DiaryRecordErrorList](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryRecord/components/DiaryRecordErrorList/DiaryRecordErrorList.tsx)） |
| 「一覧」の見出し         | 一覧表の直前に出す。件数のカードとページ送りと同じく、青緑の結果区画に含める |
| 一覧表                   | 列の見出しはボタンで、押すと並び替える（同じ列なら順序を反転、違う列なら昇順）。並び替え中の列に ▲（昇順）/ ▼（降順）を付ける。文章の列は幅を広く取る。最後の列「場所」に `相対パス / シート名 / N 行目` を出す。行は偶数と奇数で背景を変え、カーソルを置いた行を強調する |
| 該当なし                 | 「条件に合う行はありません。」                                                                         |

### 日記分析（DiaryAnalysisView）

| 部品                     | 内容                                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------------------ |
| 見出し                   | 「日記分析」と「← この条件の一覧を見る」のリンク                                                       |
| 分析する列と種類         | [DiaryAnalysisSelector](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryAnalysis/components/DiaryAnalysisSelector/DiaryAnalysisSelector.tsx)。「列」（分析タイプがある列だけ）、「分析の種類」（列のデータ型で使えるもの）、「まとめる単位」（推移のときだけ。日 / 月 / 年）、「グラフで見る値」（件数 / 合計時間）。選ぶとすぐに分析し直す。分析タイプの説明を出す（上部を固定する画面では選択欄の横、それ以外では下） |
| 条件フォーム             | 一覧と同じ。送信の文言は「分析」                                                                       |
| 結果の見出し             | `<列>・<分析の種類>` と、範囲、ファイル数、行数                                                        |
| 要約                     | [DiaryAnalysisSummary](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryAnalysis/components/DiaryAnalysisSummary/DiaryAnalysisSummary.tsx)。件数、合計時間と、分析ごとの項目をカードで出す |
| エラー一覧               | 一覧と同じ                                                                                             |
| グラフ                   | [DiaryAnalysisChart](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryAnalysis/components/DiaryAnalysisChart/DiaryAnalysisChart.tsx)（下表）。図の下に見る値（「件数」「合計時間（時間）」）を出す |
| 集計表                   | [DiaryAnalysisTable](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryAnalysis/components/DiaryAnalysisTable/DiaryAnalysisTable.tsx)。区分（見出しは分析ごとに「階級」「期間」「曜日」「時間帯」「作業名」、それ以外は列名）、件数、合計時間、構成比。「リスト」シートと突き合わせたときだけ「リスト」列を出し、リスト外の値の行を強調する。それ以外の行は偶数と奇数で背景を変え、カーソルを置いた行を強調する |
| 分析できないとき         | 分析タイプがある列が無いときは「分析できる列がありません。」                                           |

列・分析の種類・単位の指定が URL に無いか、使えない値のときは、カテゴリの列（無ければ分析タイプがある最初の列）、その列の先頭の分析タイプ、月を既定にします。

グラフの種類はサーバが返す `chartType` で決めます（[分析タイプとグラフの対応](../../diary-record-spec.md#分析タイプとグラフの対応)）。

| `chartType`     | 表示                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------ |
| `Bar`           | 縦棒グラフ（分布、曜日別、時間帯別）                                                       |
| `HorizontalBar` | 横棒グラフ。高さは行数に合わせる（値の種類が多い値ごとの集計、作業名ごとの集計）           |
| `Pie`           | 円グラフ。値が 0 の区分は除く（値の種類が少ない値ごとの集計）                              |
| `Line`          | 折れ線グラフ（推移）。`series` があるときは値ごとの合計時間（時間）の折れ線を重ねる         |
| `Table`、`None` | グラフを出さない（基本統計、エラー）。行が無いときも出さない                                |

## 日記チェック（DiaryCheckView）

画面を開くとキャッシュを使ってチェックします。「再チェック」はキャッシュを捨てて読み直します。原本は書き換えません。先頭に年・年月・不備の種類を置き、これを基準にします。グラフとまとまりごとの一覧はそのあと、不備の一覧はいちばん下に 1 ページ 100 件ずつ出します。判定の規則は [日記チェックの仕様](../../diary-check-spec.md) を参照してください。

| 部品                     | 内容                                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------------------ |
| 「← トップへ」           | トップへ戻る                                                                                           |
| 見出し                   | 「日記チェック」と「再チェック」（読み込み中は押せない）                                               |
| 説明                     | 「全期間の日記 Excel の不足と不整合を確認します。原本は書き換えません。」                             |
| 読み込み中               | 「読み込み中...（Excel が多い場合は初回に1分程度かかることがあります）」                               |
| エラー                   | API の失敗の文言                                                                                       |
| 「年」「年月」「不備の種類」 | 先頭に置く。 「すべて」と、選べる年・年月・種類。変えるとページを 1 に戻して取り直す。年を変えると年月を空にする。年または年月を変えると種類を「すべて」に戻す。年月は年が「すべて」でも選べ、年を選んだときはその年の月を出す。種類は今の年・年月にあるものだけを出す |
| キャッシュの表示         | `fromCache` が真なら「キャッシュ返却」、偽なら「再読込済み」                                           |
| 件数                     | ファイル数、データ行、不備（年・年月・種類のあと、検索前）、表示中（検索後）。先頭の絞り込みに合わせる |
| 年のグラフ               | 年が「すべて」のとき。`years` の棒グラフと円グラフ。押すとその年で絞る                                 |
| 年月のグラフ             | 年月が「すべて」のとき。`yearMonths` の棒グラフと円グラフ。年が「すべて」なら全期間、年を選んだときはその年の月。押すとその年月で絞る |
| 種類のグラフ             | 種類が「すべて」のとき。`issueTypeCounts` の棒グラフと円グラフ。押すとその種類で絞る                   |
| まとまり一覧             | 年・年月・種類ごとの件数と構成比。行を押すとそのまとまりで絞る                                         |
| グラフと一覧の出し方     | ファイル一覧と同じく、見出しを押して展開する。一覧はヘッダーを固定し、中でスクロールする               |
| エラー一覧               | メッセージごとにまとめ、件数を出す。ファイルの一覧は折りたたむ。パスが空ならメッセージだけ             |
| 不備の検索               | 先頭の絞り込みとは別。場所、年月、列、理由、種類を `keyword` で探す。検索するとページを 1 に戻す       |
| ページ送り               | [DiaryCheckPager](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryCheck/components/DiaryCheckPager/DiaryCheckPager.tsx)。「最初」「前へ」「N / M ページ」「次へ」「最後」 |
| 不備一覧                 | [DiaryCheckIssueList](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/src/marathonDiaryExcel/diaryCheck/components/DiaryCheckIssueList/DiaryCheckIssueList.tsx)。場所、列、理由、作業中（作業中の行は「はい」）。無いときは「不備はありません。」。いちばん下に置く |

## 現状の課題（日記フォーマット揃え）

- 「中断」ボタンは `disabled={busy}` のため、実行中は押せません。中断の仕組み（`abortRef`）はありますが、画面からは使えない状態です
- 予定確認の結果は、適用の可否の判定に使っていません。「次へ」は結果が 1 件以上あれば押せます（`failed` が含まれていても進めます）
- 対象選択を変えても、予定確認の結果とバックアップ済みの状態は残ります
