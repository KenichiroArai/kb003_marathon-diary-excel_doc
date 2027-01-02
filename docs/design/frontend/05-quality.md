# 05. 品質・運用

[設計書の目次へ戻る](../frontend.md)

## 静的解析

[eslint.config.mjs](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/eslint.config.mjs) で次を設定します。`npm run lint`（`eslint .`）で実行します。

| 設定                                   | 内容                                                                                         |
| -------------------------------------- | -------------------------------------------------------------------------------------------- |
| `eslint-config-next/core-web-vitals`   | Next.js と React の推奨ルール                                                                |
| `eslint-config-next/typescript`        | TypeScript の推奨ルール                                                                      |
| `prefer-const: off`                    | 戻り値の `result` を先頭で `let` 宣言するコーディングルールと衝突するため無効にする          |
| `no-restricted-imports`                | 依存の向き（[01. 全体構成](01-architecture.md#依存の向き)）                                  |
| 対象外                                 | `.next/`、`out/`、`coverage/`、`next-env.d.ts`                                               |

TypeScript は `strict: true` と `noUncheckedIndexedAccess: true` です（[tsconfig.json](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/tsconfig.json)）。`npm run typecheck`（`tsc --noEmit`）で型を検査します。

整形は Prettier（[.prettierrc](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/.prettierrc)。シングルクォート、1 行 120 文字、末尾のカンマあり）で揃え、`npm run format:check` で確認します。

## テスト

Vitest と Testing Library を使います（[vitest.config.ts](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/vitest.config.ts)。環境は jsdom、`globals: true`）。

- テストは `tests/` に `src/` と同じ相対パスで `*.test.ts(x)` として置きます
- `lib/` の純粋関数（`chunkPaths`、`compareToBaseline`、`formatFileHint`、`formatExtensions`、`formatYearRange`、`workflowSteps`）のテストがあります
- 日記一覧と日記分析は、`lib/` の純粋関数（`recordCondition`、`conditionSummary`、`choiceOptions`、`duration`、`recordTable`、`analysisSelection`、`chartData`）と、Testing Library によるコンポーネント（条件フォームの入力と送信と開閉、画面の枠の配置、一覧表の見出しでの並び替え、スクロール位置のリセット、ページ送り、エラー一覧、集計表、要約、分析の選択、グラフの種類の切り替え）のテストがあります
- 日記チェックは、`lib/` の純粋関数（`filterIssues`、`groupCheckErrors`、`yearMonthOptions`、`chartPoints`、`countRatios`）と、Testing Library によるコンポーネント（不備一覧、先頭の絞り込み、棒と円のグラフ、まとまり一覧、展開、エラーのまとめ、検索、ページ送り）のテストがあります
- Recharts のグラフは jsdom に無い `ResizeObserver` を使うため、グラフのテストでは `vi.stubGlobal` で代わりのクラスを入れます
- フィクスチャは `tests/marathonDiaryExcel/<機能名>/fixtures.ts` に置きます（`makeType` でテスト用のタイプ、`makeColumn`・`makeMeta` でテスト用の列とメタ情報を作ります）。値はすべて架空にし、実データの値を書きません
- `tests/` からは `@/` で機能の内部のモジュールを直接 import してよいです（ESLint の依存の向きの検査は `src/` だけが対象です）

## コーディングルール

TypeScript のコーディングルールの正は [mk003 の AGENTS.md](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/AGENTS.md) です。要点は [コーディングルールの要約](../../coding-rules.md) にまとめています。

- 関数の戻り値は `result` に入れ、`return result;` で返します（JSX を返すコンポーネントの `return (...)` は対象外です）
- 分岐の前に `/* 何を判定するか */`、分岐の中に `// 〜の場合` と `// 〜する` を書きます
- コンポーネントの `return` には描画に必要なものだけを書き、`lib/` の関数の呼び出しや書式化は `return` の前で変数にします

### AGENTS.md の目標との差

| 項目                         | 目標                                                     | 現状                                                                 |
| ---------------------------- | -------------------------------------------------------- | -------------------------------------------------------------------- |
| テスト                       | `lib/` の純粋関数に加え、コンポーネントとフックもテストする | `lib/` の純粋関数と、日記一覧・日記分析・日記チェックのコンポーネント。フックと日記フォーマット揃えのコンポーネントのテストは無い |
| `constants/`                 | ラベルや色などの定数を置く                               | 無い（手順の定義は `lib/workflowSteps.ts`、CSV の列見出しは `lib/buildDiffTypesCsv.ts`、グラフの色は `lib/chartData.ts` の中） |
| コンポーネントの `return`    | 描画だけを書く                                           | `DiaryTypeSurvey` は表の行ごとの `.map(...)` の中で比較や書式化の関数を呼んでいる（一覧の描画のための `.map` の中なので許容の範囲） |

## npm スクリプトとビルド

[package.json](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/package.json) の npm スクリプトは次のとおりです。

| スクリプト             | 内容                                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------ |
| `npm run dev`          | 開発サーバー（`http://localhost:3000/`）。`/api/**` は `BACKEND_URL`（既定 `http://localhost:8080`）へ転送 |
| `npm run build`        | 静的エクスポート（`out/`）                                                                 |
| `npm run lint`         | ESLint                                                                                     |
| `npm run typecheck`    | TypeScript の型チェック                                                                    |
| `npm test`             | Vitest（`npm run test:watch` で監視モード）                                                |
| `npm run format`       | Prettier で整形（`format:check` は確認だけ）                                               |

gr003 の Maven（[pom.xml](https://github.com/KenichiroArai/gr003_marathon-diary-excel/blob/main/pom.xml)）は、兄弟ディレクトリの mk003 を次の順でビルドして jar に同梱します。

```mermaid
flowchart LR
  installNode["install-node-and-npm（gr003 の target/frontend-tools に Node v26.2.0）"] --> npmCi["npm ci（mk003）"]
  npmCi --> npmBuild["npm run build（mk003 の out）"]
  npmBuild --> copy["copy-frontend（out を gr003 の classes/static へコピー）"]
  copy --> jar["jar に同梱"]
```

- 前の 3 つは `generate-resources`、コピーは `process-resources` のフェーズで動きます
- `mvn test -Dskip.frontend=true` で、mk003 のビルドとコピーを省略できます
- `npm ci` を使うため、依存を変えたら `package-lock.json` もコミットします

## 開発の進め方

1. gr003 を起動します（8080）
2. mk003 で `npm install` と `npm run dev` を実行します
3. `http://localhost:3000/` を開きます。API は Next.js が gr003 へ転送します（日記一覧は `http://localhost:3000/diary/records/`、日記分析は `http://localhost:3000/diary/analysis/`、日記チェックは `http://localhost:3000/diary/check/`）

`next.config.ts` を変えたときは `npm run dev` を再起動します。

## 機能の追加手順

1. gr003 に `/api/<機能名>/...` の API を追加します（[バックエンドの機能の追加手順](../backend/05-quality.md)）
2. `src/marathonDiaryExcel/<機能名>/` を作り、`api/`、`model/`、`lib/`、`hooks/`、`components/`、`index.ts` を置きます。機能名は API パスの画面名と対応させます
3. `src/app/<ルート>/page.tsx` を作り、`@/marathonDiaryExcel/<機能名>` の公開窓口を呼びます
4. `marathonDiaryExcel/home/components/HomeMenu/HomeMenu.tsx` にリンクを足します
5. `lib/` の純粋関数と、操作のあるコンポーネントのテストを `tests/` に足します
6. 別の機能の部品を使うときは、その機能の `index.ts` に公開するものを足します（例: 日記分析が日記一覧の条件フォームを使う）
7. `npm run lint`、`npm run typecheck`、`npm test`、`npm run build` が通ることと、画面の表示を確認します
8. この設計書（画面一覧、モジュール）と mk003 の AGENTS.md、README への影響を確認します

## 変更時のチェックリスト

変更時のチェックリストの正は [mk003 の AGENTS.md](https://github.com/KenichiroArai/mk003_marathon-diary-excel_web-next/blob/main/AGENTS.md) の「変更時のチェックリスト」です。
