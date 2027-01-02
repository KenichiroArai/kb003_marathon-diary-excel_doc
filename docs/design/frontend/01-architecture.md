# 01. 全体構成

[設計書の目次へ戻る](../frontend.md)

## ディレクトリ構成

`src/` は、バックエンドの「機能パッケージ + 層」に合わせて、機能（feature）単位に構成します。機能のフォルダ名は API パス `/api/diary/<画面>` の画面名と対応させます（`marathonDiaryExcel/diaryFormat` と `/api/diary/format/...`、`marathonDiaryExcel/diaryRecord` と `/api/diary/records/...`、`marathonDiaryExcel/diaryAnalysis` と `/api/diary/analysis`、`marathonDiaryExcel/diaryCheck` と `/api/diary/check`）。

```text
mk003_marathon-diary-excel_web-next/
  package.json
  next.config.ts               # 開発時は rewrites、本番は output: 'export'
  eslint.config.mjs            # 依存の向きを no-restricted-imports で検査
  tsconfig.json                # パスエイリアス @/* -> src/*
  vitest.config.ts             # Vitest の設定（tests/**/*.test.{ts,tsx}）
  out/                         # 静的エクスポートの出力（gr003 が jar に同梱する。Git 管理しない）
  src/
    app/                       # ルーティング専用（ロジックを置かない）
      layout.tsx               # html / body と metadata
      page.tsx                 # /
      diary/format/page.tsx    # /diary/format/
      diary/records/page.tsx   # /diary/records/（Suspense で DiaryRecordList を包む）
      diary/analysis/page.tsx  # /diary/analysis/（Suspense で DiaryAnalysisView を包む）
      diary/check/page.tsx     # /diary/check/
    marathonDiaryExcel/
      home/                    # トップの機能メニュー
        index.ts               # 公開窓口（HomeMenu）
        components/HomeMenu/
      diaryFormat/             # 判別とフォーマット揃え
        index.ts               # 公開窓口（DiaryFormatWorkflow）
        api/                   # API 呼び出し（fetchDiaryTypes、postDiaryFormatPlan など）
        model/                 # レスポンスとリクエストの型
        hooks/                 # useDiaryTypes
        lib/                   # 純粋関数（比較、文言、CSV、手順の定義など）
        components/            # DiaryFormatWorkflow、DiaryTypeSurvey、FileHintPopup
      diaryRecord/             # 日記一覧（検索）。条件フォームなどを diaryAnalysis にも公開する
        index.ts               # 公開窓口（DiaryRecordList、DiaryRecordLayout、DiaryRecordConditionForm、条件の URL クエリの関数など）
        api/                   # fetchDiaryRecordMeta、postDiaryRecordSearch
        model/                 # レスポンスとリクエストの型
        hooks/                 # useDiaryRecordMeta、useDiaryRecordSearch
        lib/                   # 純粋関数（条件と URL クエリ、条件のまとめ、選択肢、時間、表の見出し、ルート）
        components/            # DiaryRecordList、DiaryRecordLayout、DiaryRecordConditionForm、DiaryRecordTable、DiaryRecordPager、DiaryRecordErrorList
      diaryAnalysis/           # 日記分析
        index.ts               # 公開窓口（DiaryAnalysisView）
        api/                   # postDiaryAnalysis
        model/                 # レスポンスとリクエストの型
        hooks/                 # useDiaryAnalysis
        lib/                   # 純粋関数（列と分析タイプの選択、グラフのデータ）
        components/            # DiaryAnalysisView、DiaryAnalysisSelector、DiaryAnalysisSummary、DiaryAnalysisChart、DiaryAnalysisTable
      diaryCheck/              # 日記チェック
        index.ts               # 公開窓口（DiaryCheckView）
        api/                   # fetchDiaryCheck
        model/                 # レスポンスの型
        hooks/                 # useDiaryCheck
        lib/                   # 純粋関数（種類での絞り込み、場所の文言、エラーのまとめ、年月の選択肢、グラフの点、構成比）
        components/            # DiaryCheckView、DiaryCheckChart、DiaryCheckPieChart、DiaryCheckCountTable、DiaryCheckSection、DiaryCheckErrorList、DiaryCheckIssueList、DiaryCheckPager
    shared/
      lib/apiClient.ts         # apiGet、apiPost
    config/site.ts             # サイト名と説明
    styles/globals.css         # 全体に効くスタイル（色・角丸・影の CSS 変数を含む）
  tests/                       # Vitest のテスト（src/ をミラー）
    marathonDiaryExcel/diaryFormat/lib/
    marathonDiaryExcel/diaryRecord/lib/、components/
    marathonDiaryExcel/diaryAnalysis/lib/、components/
    marathonDiaryExcel/diaryCheck/lib/、components/
```

| フォルダ          | 役割                                                                            |
| ----------------- | ------------------------------------------------------------------------------- |
| `app/`            | ルートごとの `page.tsx` と共通レイアウト。機能の公開窓口を呼ぶだけ              |
| `marathonDiaryExcel/<機能>/` | 機能の画面部品、状態、API 呼び出し、型、純粋関数                          |
| `shared/`         | 機能をまたいで使うもの（API クライアントなど）                                  |
| `config/`、`styles/` | サイト名などの設定と、全体に効くスタイル                                     |

コンポーネントは 1 フォルダに `Xxx.tsx`、`Xxx.module.css`、`index.ts` をまとめます。

## 依存の向き

依存（import）は `app` から `marathonDiaryExcel`、`marathonDiaryExcel` から `shared` の一方向だけです。

```mermaid
flowchart LR
  appDir["app/"] -->|"@/marathonDiaryExcel/機能名（index.ts）"| features["marathonDiaryExcel/"]
  features -->|"@/shared/..."| shared["shared/"]
```

- 機能の内部（`@/marathonDiaryExcel/<機能名>/xxx`）を機能の外から import しません。`@/marathonDiaryExcel/<機能名>` の `index.ts` を経由します
- 機能から別の機能を使うときも `index.ts` を経由します。日記分析（`diaryAnalysis`）は、日記一覧（`diaryRecord`）の公開窓口から画面の枠、条件フォーム、条件の URL クエリの関数、`useDiaryRecordMeta`、型を使います。逆向き（`diaryRecord` から `diaryAnalysis`）の import はしません
- 同じ機能の中は相対パスで import します。機能の外のファイルは `@/`（`src/`）のエイリアスを使います
- `shared/`・`config/` から `marathonDiaryExcel/` と `app/` は import しません

これらは [eslint.config.mjs](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/eslint.config.mjs) の `no-restricted-imports` で検査します。

| 対象ファイル                         | 禁止する import                                     |
| ------------------------------------ | --------------------------------------------------- |
| `src/app/**`                         | `@/marathonDiaryExcel/*/*`（機能の内部）                 |
| `src/marathonDiaryExcel/**`               | `@/app`、`@/marathonDiaryExcel/*/*`                      |
| `src/shared/**`、`src/config/**`     | `@/app`、`@/marathonDiaryExcel`                          |

### コンポーネント

```mermaid
flowchart TB
  subgraph appLayer [app]
    rootLayout["RootLayout"]
    homePage["HomePage（/）"]
    formatPage["DiaryFormatPage（/diary/format/）"]
  end
  subgraph homeFeature [marathonDiaryExcel/home]
    homeMenu["HomeMenu"]
  end
  subgraph formatFeature [marathonDiaryExcel/diaryFormat]
    workflow["DiaryFormatWorkflow"]
    survey["DiaryTypeSurvey"]
    popup["FileHintPopup"]
    hook["useDiaryTypes"]
    apiFns["api/*"]
    libFns["lib/*"]
  end
  subgraph sharedLayer [shared]
    apiClient["apiClient"]
  end

  rootLayout --> homePage
  rootLayout --> formatPage
  homePage --> homeMenu
  formatPage --> workflow
  workflow --> survey
  workflow --> popup
  survey --> popup
  workflow --> hook
  workflow --> apiFns
  hook --> apiFns
  workflow --> libFns
  survey --> libFns
  apiFns --> apiClient
```

日記一覧と日記分析のコンポーネントは次のとおりです。分析の画面は、一覧の機能の公開窓口から画面の枠、条件フォーム、メタ情報のフックを使います。

```mermaid
flowchart TB
  subgraph appPages [app]
    recordPage["DiaryRecordPage（/diary/records/）"]
    analysisPage["DiaryAnalysisPage（/diary/analysis/）"]
  end
  subgraph recordFeature [marathonDiaryExcel/diaryRecord]
    recordList["DiaryRecordList"]
    recordLayout["DiaryRecordLayout"]
    conditionForm["DiaryRecordConditionForm"]
    recordTable["DiaryRecordTable"]
    pager["DiaryRecordPager"]
    errorList["DiaryRecordErrorList"]
    metaHook["useDiaryRecordMeta"]
    searchHook["useDiaryRecordSearch"]
    recordLib["lib/*"]
    recordApi["api/*"]
  end
  subgraph analysisFeature [marathonDiaryExcel/diaryAnalysis]
    analysisView["DiaryAnalysisView"]
    selector["DiaryAnalysisSelector"]
    summary["DiaryAnalysisSummary"]
    chart["DiaryAnalysisChart（Recharts）"]
    analysisTable["DiaryAnalysisTable"]
    analysisHook["useDiaryAnalysis"]
    analysisLib["lib/*"]
    analysisApi["api/*"]
  end
  subgraph sharedApi [shared]
    apiClient2["apiClient"]
  end

  recordPage --> recordList
  analysisPage --> analysisView
  recordList --> recordLayout
  recordList --> conditionForm
  recordList --> recordTable
  recordList --> pager
  recordList --> errorList
  recordList --> metaHook
  recordList --> searchHook
  recordList --> recordLib
  metaHook --> recordApi
  searchHook --> recordApi
  analysisView -->|"index.ts 経由"| recordLayout
  analysisView -->|"index.ts 経由"| conditionForm
  analysisView -->|"index.ts 経由"| errorList
  analysisView -->|"index.ts 経由"| metaHook
  analysisView --> selector
  analysisView --> summary
  analysisView --> chart
  analysisView --> analysisTable
  analysisView --> analysisHook
  analysisView --> analysisLib
  analysisHook --> analysisApi
  recordApi --> apiClient2
  analysisApi --> apiClient2
```

日記チェックのコンポーネントは次のとおりです。

```mermaid
flowchart TB
  subgraph checkApp [app]
    checkPage["DiaryCheckPage（/diary/check/）"]
  end
  subgraph checkFeature [marathonDiaryExcel/diaryCheck]
    checkView["DiaryCheckView"]
    checkChart["DiaryCheckChart"]
    pieChart["DiaryCheckPieChart"]
    countTable["DiaryCheckCountTable"]
    section["DiaryCheckSection"]
    errorList["DiaryCheckErrorList"]
    issueList["DiaryCheckIssueList"]
    pager["DiaryCheckPager"]
    checkHook["useDiaryCheck"]
    checkLib["lib/*"]
    checkApi["api/*"]
  end
  subgraph checkShared [shared]
    apiClient3["apiClient"]
  end

  checkPage --> checkView
  checkView --> checkChart
  checkView --> pieChart
  checkView --> countTable
  checkView --> section
  checkView --> errorList
  checkView --> issueList
  checkView --> pager
  checkView --> checkHook
  checkView --> checkLib
  checkHook --> checkApi
  issueList --> checkLib
  errorList --> checkLib
  checkApi --> apiClient3
```

## 静的エクスポートと開発時の転送

[next.config.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/next.config.ts) は、`rewrites` と `output: 'export'` を同時に使えないため、`NODE_ENV` で設定を切り替えます。

| 環境                         | 設定                                                                                          |
| ---------------------------- | --------------------------------------------------------------------------------------------- |
| 開発（`npm run dev`）        | `/api/:path*` を `${BACKEND_URL}/api/:path*`（既定 `http://localhost:8080`）へ転送する。`experimental.proxyTimeout` を 300,000 ミリ秒にする |
| 本番（`npm run build`）      | `output: 'export'`、`trailingSlash: true`、`images.unoptimized: true`                       |

- どちらの環境も `agentRules: false` にし、エージェント向けのルールは AGENTS.md にまとめます
- Excel の全件走査は 30 秒を超えることがあるため、開発時の転送の切断時間を 5 分に延ばしています。`next.config.ts` を変えたら `npm run dev` を再起動します
- `trailingSlash: true` により、`/diary/format/` は `out/diary/format/index.html` に出力されます（`/diary/records/`、`/diary/analysis/`、`/diary/check/` も同じ）。gr003（Spring Boot）の静的リソース配信でそのまま返せる形です
- 日記一覧と日記分析は `useSearchParams` で URL クエリを読むため、静的エクスポートでは `page.tsx` で `<Suspense>` に包みます
- 静的エクスポートのため、API Routes、Server Actions、`cookies()` などの動的機能、画像最適化は使いません。画面はすべてクライアントで API を呼びます（API を呼ぶコンポーネントとフックは `"use client"`）
- API は同一オリジンの相対パス（`/api/...`）で呼び、gr003 の URL を画面に書きません
