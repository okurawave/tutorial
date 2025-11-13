# 03 レイアウト（Flex と Grid）

ページの大枠の配置には、`display: flex;` と `display: grid;` が強力です。まずは Flex で横並び、次に Grid で二段組を作ってみましょう。

## Flexbox の基本

```css
.row {
  display: flex;
  gap: 16px;
}
.row > .item {
  flex: 1; /* 余白を均等に分配 */
  background: #f6f8fa;
  padding: 12px;
}
```

```html
<div class="row">
  <div class="item">A</div>
  <div class="item">B</div>
  <div class="item">C</div>
  </div>
```

`justify-content` や `align-items` で並べ方を調整できます。

## CSS Grid の基本

```css
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr; /* 2 列 */
  gap: 16px;
}
```

```html
<div class="grid">
  <div class="card">左コンテンツ</div>
  <div class="card">右コンテンツ</div>
  </div>
```

メディアクエリでレスポンシブにできます。

```css
@media (max-width: 600px) {
  .grid { grid-template-columns: 1fr; }
}
```

## ミニ課題

- ヘッダー、メイン、サイドバー、フッターの 2 カラムレイアウトを作ろう。幅が狭い時は 1 カラムに崩す。

