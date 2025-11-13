# 02 CSS の基礎

CSS（Cascading Style Sheets）は、HTML の見た目（色、余白、配置、フォント）を指定する言語です。まずは HTML にスタイルを「リンク」しましょう。

## CSS を読み込む

`index.html` の `<head>` に CSS ファイルを読み込む記述を追加します。

```html
<link rel="stylesheet" href="styles.css" />
```

同じフォルダに `styles.css` を作成し、次の例を試します。

```css
/* 要素セレクタ */
body { font-family: system-ui, sans-serif; line-height: 1.6; }
h1 { color: #0a66c2; }
p { color: #333; }

/* クラスセレクタ */
.note { background: #fff8c5; padding: 8px; border-left: 4px solid #e3b341; }

/* ボックスモデルの基本 */
.card {
  border: 1px solid #ddd;
  padding: 16px; /* 内側の余白 */
  margin: 12px 0; /* 外側の余白 */
  border-radius: 8px;
}
```

## セレクタ入門

- 要素名（`p`、`h1`）、クラス（`.note`）、id（`#hero`）で対象を選ぶ。
- 基本は「クラス」を使うと再利用しやすいです。

## ミニ課題

- 01章で作った自己紹介ページに `styles.css` を適用し、色・フォント・余白を整えて「カード風」プロフィールを作ってみよう。

