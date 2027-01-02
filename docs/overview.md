# 全体構成

[設計書の入口へ戻る](design.md)

マラソン日記 Excel（003 シリーズ）の全体像です。
マラソン日記（1 日 1 シートの Excel を年フォルダごとに保存したもの）は、年代によってシート名やヘッダ列の形式が異なります。本システムは、その形式（フォーマットタイプ）を洗い出し、最新の形式へ揃えることを目的とします。
v0.2.0 からは、日記の行を一覧で検索し（日記一覧）、列とデータ型ごとにグラフと集計表で分析する（日記分析）機能も持ちます。v0.3.0 からは、日記 Excel の不足と不整合を全期間で確認する日記チェックも持ちます。

## リポジトリの役割

KMG シリーズの第 3 弾として、次の 3 つのリポジトリで構成します。

| リポジトリ | 種類 | 役割 |
| --- | --- | --- |
| [gr003_marathon-diary-excel](https://github.com/KenichiroArai/gr003_marathon-diary-excel) | バックエンド | Spring Boot の REST API（`/api/**`）。Excel の走査・分類・揃え・バックアップと、一覧の検索・分析・チェックを行う。mk003 の静的エクスポートを jar に同梱して配信する |
| [mk003_marathon-diary-excel_web-next](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next) | フロントエンド | Next.js の画面。静的エクスポートし、gr003 の jar に同梱する |
| kb003_marathon-diary-excel_doc（本リポジトリ） | ドキュメント | 設計書、横断的なドキュメント（本書、判別と揃えの仕様、一覧・分析の仕様、日記チェックの仕様、共通ルール、GitHub プロジェクトと作業のルール）、VBA マクロ |

## 構成要素

| 構成要素                 | 場所                    | 役割                                                                                  |
| ------------------------ | ----------------------- | ------------------------------------------------------------------------------------- |
| バックエンド             | gr003 の `src/main/java` | Spring Boot の REST API（`/api/**`）。Excel の走査・分類・揃え・バックアップと、一覧の検索・分析・チェックを行う |
| フロントエンド           | mk003 の `src/`         | Next.js の画面。静的エクスポートして gr003 の jar に同梱する                          |
| VBA マクロ               | kb003 の `vba/`         | 手元の Excel 上でフォルダ単位に整理・変換するマクロ。ビルド・配信の対象外            |
| マラソン日記のルート     | gr003 の `.env` で指定  | 年フォルダ（`2006年` など）の親ディレクトリ。読み取りと揃えの対象（原本）           |
| バックアップ             | ルートの兄弟フォルダ    | 揃えの前に作るルート一式のコピー（`<ルート名>_backup_yyyyMMdd_HHmmss`）             |

## 配信構成

本番は Spring Boot 1 プロセスで、画面（静的ファイル）と REST API の両方を配信します。開発時は Next.js の開発サーバーから `/api/**` を Spring Boot へ転送します。どちらも画面から見た API は同一オリジンの相対パス（`/api/...`）なので、CORS の設定は不要です。

```mermaid
flowchart LR
  subgraph prod [本番]
    browserProd["ブラウザ"] --> boot["Spring Boot :8080"]
    boot --> staticDir["static/（Next.js の静的エクスポート）"]
    boot --> api["/api/**（REST API）"]
  end
```

```mermaid
flowchart LR
  subgraph dev [開発]
    browserDev["ブラウザ"] --> nextDev["Next.js dev :3000"]
    nextDev -->|"/api/** を転送（rewrites）"| bootDev["Spring Boot :8080"]
  end
```

- 本番: gr003 の `mvn package` が兄弟ディレクトリの mk003 をビルドし、mk003 の `out/` を gr003 の `target/classes/static` へコピーして jar に同梱します（[05. 品質・運用（フロントエンド）](design/frontend/05-quality.md)）
- 開発: gr003 を Eclipse からデバッグ起動し、mk003 で `npm run dev` を実行します。転送先は環境変数 `BACKEND_URL`（既定値 `http://localhost:8080`）です

## データの流れ

```mermaid
flowchart LR
  envFile[".env の MARATHON_DIARY_ROOT_DIR"] --> boot["Spring Boot"]
  diaryRoot["マラソン日記のルート（年フォルダ / Excel）"] -->|"読み取り（判別）"| boot
  boot -->|"書き込み（適用）"| diaryRoot
  boot -->|"コピー（バックアップ）"| backupDir["ルート名_backup_日時"]
  boot -->|"JSON"| screen["画面（/diary/format/）"]
  screen -->|"対象ファイルの相対パス"| boot
  boot -->|"JSON"| recordScreen["画面（/diary/records/・/diary/analysis/）"]
  recordScreen -->|"年月範囲と検索条件、分析の列と種類"| boot
  boot -->|"JSON"| checkScreen["画面（/diary/check/）"]
  checkScreen -->|"再読込の指定"| boot
```

日記フォーマット揃え（`/diary/format/`）:

- 判別（`GET /api/diary/types`）: ルート配下の対象 Excel を読み、タイプ別に集計した JSON を返します。結果は再起動まで Spring Boot のメモリにキャッシュします
- 予定確認（`POST /api/diary/format/plan`）: 選んだファイルを揃えた場合の変更内容を返します。原本は書き換えません
- バックアップ（`POST /api/diary/format/backup`）: ルート一式を兄弟フォルダへコピーします
- 適用（`POST /api/diary/format/apply`）: 選んだファイルを最新タイプへ揃え、原本へ保存します。適用後は判別のキャッシュを捨てます

日記一覧（`/diary/records/`）と日記分析（`/diary/analysis/`）:

- 情報（`GET /api/diary/records/meta`）: 年月範囲（既定は最新の 1 か月）のファイルを読み、年月、列、選択肢（「リスト」シートとデータの値）、使える分析タイプを返します
- 検索（`POST /api/diary/records/search`）: 条件で絞り込み、並び替えた行を 1 ページ分返します
- 分析（`POST /api/diary/analysis`）: 検索と同じ条件で絞り込んだ行を、列と分析タイプで集計し、要約、集計表、グラフの種類を返します
- 読んだ結果はファイルのパスごとに Spring Boot のメモリにだけキャッシュし、更新日時が変わったファイルだけ読み直します。原本は書き換えません

日記チェック（`/diary/check/`）:

- チェック（`GET /api/diary/check`）: ファイル名に年月がある日記 Excel をすべて読み、不足と不整合を返します。`refresh=true` のときはキャッシュを捨てて読み直します。年・年月・種類の件数を返し、`year`、`yearMonth`、`issueType` で絞ります。ファイル数、データ行、不備もこの絞り込みに合わせます。種類の選択肢も今の年・年月にあるものだけです。一覧は `keyword` で検索し、`page` と `pageSize` でページ単位に返します
- 読んだ結果はファイルのパスごとに Spring Boot のメモリにだけキャッシュします。ファイルがすべてキャッシュで、直前の判定結果があるときは、判定をやり直さずに集計、絞り込み、ページだけを返します。原本は書き換えません

判別と揃えのルールは [日記 Excel の判別と揃えの仕様](diary-format-spec.md)、一覧と分析のルールは [日記一覧・分析の仕様](diary-record-spec.md)、日記チェックのルールは [日記チェックの仕様](diary-check-spec.md) を参照してください。

## ローカルの配置

3 つのリポジトリを同じフォルダの下に兄弟ディレクトリとして置きます。gr003 の `pom.xml` は `../mk003_marathon-diary-excel_web-next` を相対パスで参照します。

```text
<作業フォルダ>/
  gr003_marathon-diary-excel/
    pom.xml
    .env                     # Git 管理しない（.env.example をコピーして作る）
    src/main/java/           # バックエンド
    src/main/resources/      # application.yml、メッセージ、ログ設定
    launch/                  # Eclipse の実行の構成
  mk003_marathon-diary-excel_web-next/
    package.json
    src/                     # フロントエンド（Next.js）
    out/                     # 静的エクスポート（gr003 が jar に同梱する）
  kb003_marathon-diary-excel_doc/
    docs/                    # 設計書（本ディレクトリ）
    vba/                     # ローカル Excel 用マクロ

D:\path\to\マラソン日記\     # MARATHON_DIARY_ROOT_DIR（例）
  2006年\マラソン日記_xxx.xlsx
  ...
  管理.xlsx                  # 対象外
D:\path\to\マラソン日記_backup_20261219_194500\   # バックアップ（兄弟フォルダ）
```

### `.env`

`.env` は gr003 の直下に置きます。起動クラスは Spring Boot を起動する前に、カレントディレクトリから親へ最大 6 階層まで `.env` を探します（[EnvFileLoader](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/src/main/java/kmg/gr/gr003/marathondiaryexcel/infrastructure/env/EnvFileLoader.java)）。見つかった `.env` のキーのうち、system property にも環境変数にもないものだけを system property に載せます。

| キー                      | 用途                                                                 |
| ------------------------- | -------------------------------------------------------------------- |
| `MARATHON_DIARY_ROOT_DIR` | マラソン日記のルート。`application.yml` の `gr003.diary.root-dir` に入る |

未設定のときは、各 API が「`MARATHON_DIARY_ROOT_DIR` が未設定です」というエラーを JSON で返します。

## VBA との役割分担

| 手段                   | 向き                                     | 入口                         |
| ---------------------- | ---------------------------------------- | ---------------------------- |
| Java のフォーマット揃え | 一括で再現性のある揃え。バックアップ付き | 画面の `/diary/format/`      |
| VBA マクロ             | 手元の Excel 上でのフォルダ単位の処理    | VBE へインポートして実行     |

ヘッダの正規化や時間・連番の数式などは双方で近い動きを目指しますが、実装は別々です。大規模な揃えは Java 側を優先します。VBA が書く `IFERROR(SUM(...),...)` の数式ヘッダは、判別時に Java 側の `SUM(D:D)` と同じものとして扱います（[日記 Excel の判別と揃えの仕様](diary-format-spec.md)）。詳細は [vba/README.md](../vba/README.md) を参照してください。
