# 06 ツール導入（Node.js, npm, Vite）

この章では、近代的なフロントエンド開発でよく使われるツールを導入します。目的は「開発用サーバ」「モジュール化」「TypeScript 対応」を簡単に得ることです。ここでは Vite を使います。

## Node.js と npm

- Node.js を公式サイトからインストールします（LTS を推奨）。
- `node -v` と `npm -v` が表示されれば準備完了です。

```bash
node -v
npm -v
```

## Vite でプロジェクトを作る

作業フォルダで次を実行します。

```bash
npm create vite@latest my-app
cd my-app
npm install
npm run dev
```

ブラウザで表示されたローカル URL（例: `http://localhost:5173`）にアクセスすると、Vite の初期画面が見られます。

## ファイル構成の例

```
my-app/
  index.html
  src/
    main.js
    style.css
```

`index.html` がエントリで、`src/main.js` からアプリが始まります。画像や CSS もモジュールとして読み込めます。

## ミニ課題

- Vite プロジェクトを作成し、`src/main.js` に「カウンタ」機能を実装してみよう（クリックで数字が増える）。

