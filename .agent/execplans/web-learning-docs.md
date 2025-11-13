# Web学習サイト（Markdownドキュメント版）ExecPlan

本計画は、初心者がこのリポジトリ内の `docs/` フォルダにある Markdown ページを順番に読み進めるだけで、ウェブサイト制作の基礎から段階的に学べるようにするための「実行可能な仕様（ExecPlan）」です。成果物は、即時に GitHub 上で閲覧でき、ローカルでもファイルを開くだけで学習を開始できます。

## 目的（ユーザー視点）

非エンジニア/初学者でも、ブラウザとテキストエディタだけで学習を開始できる。最初は純粋な HTML + CSS から始め、JavaScript、開発ツール（npm/Vite）へ進み、React と Vue の入門まで到達できる。各ページには短い実践課題を含め、学んだ知識をすぐ手を動かして確認できる。

## 成果（受け入れ基準）

1. `docs/` 配下に学習ページ一式が存在すること。
2. 章立て（インデックス）を `docs/README.md` に用意し、順路が明確であること。
3. 各章に最低 1 つの「手を動かす課題」があること。
4. React/Vue の最小入門ページがあること（Vite を想定）。
5. 追加用テンプレート（レッスン/課題）が `docs/templates/` にあること。

## 前提と用語

- 初心者を対象。OS は問わない。必要なのは「ブラウザ」と「テキストエディタ（例: VS Code）」のみ。
- Node.js/npm はツール導入章で説明する（React/Vue 章の前提）。
- 「Vite」はフロントエンド開発の最小ツール。`npm create vite@latest` による初期化を解説する。

## 実装範囲

- `docs/` に以下の Markdown ファイルを作成する。
  - `README.md`（概要と学習順路）
  - `00_intro.md`（学習の進め方・環境準備・最初の HTML）
  - `01_html_basics.md`（HTML 基礎）
  - `02_css_basics.md`（CSS 基礎）
  - `03_layout_flex_grid.md`（レイアウト：Flex/Grid）
  - `04_js_basics.md`（JavaScript 基礎）
  - `05_dom_events.md`（DOM とイベント）
  - `06_tooling_npm_vite.md`（npm と Vite）
  - `07_react_intro.md`（React 入門）
  - `08_vue_intro.md`（Vue 入門）
  - `09_next_steps.md`（次の学習ステップと公開の道）
  - `curriculum.md`（全体像のカリキュラムを一覧化）
- `docs/templates/lesson_template.md`, `docs/templates/exercise_template.md` を用意。

## 手順（実行方法）

1. `docs/` と `docs/templates/` を作成し、上述のファイルを埋める。
2. 章ごとに短い課題を入れる（即時のフィードバックが可能な題材）。
3. `README.md` に章リンクと学習のコツ、ローカル閲覧方法を記載。
4. React/Vue 章では Vite を使う前提を説明し、最小のカウンター・ToDo などを提示。

## 確認方法（受け入れテスト）

- GitHub で `docs/README.md` を開き、すべてのリンクが 404 なく辿れること。
- 各章の課題がローカルで実行可能であること（HTML ファイルを直接開く、または Vite の開発サーバで動作確認）。
- React/Vue 章のサンプルコードがコンパクトで、初学者が変更しても動くこと。

## 進捗（チェックリスト）

- [x] `docs/` 構造の作成
- [x] インデックスとカリキュラムの作成
- [x] HTML/CSS/JS 基礎章の作成
- [x] DOM/イベント章の作成
- [x] npm/Vite 章の作成
- [x] React 入門章の作成
- [x] Vue 入門章の作成
- [x] 次のステップの作成
- [x] テンプレートの作成

## ロールアウトと今後

- 最初は Markdown のみで公開（GitHub で閲覧）。
- 将来的に静的サイトジェネレーター（例：VitePress, Docusaurus, Astro など）でサイト化可能。現計画の範囲外。

## 変更履歴

- v1: 初期作成。docs 構造と各章の最小原稿を定義。
