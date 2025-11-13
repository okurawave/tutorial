# 04 JavaScript の基礎

JavaScript は、ページに動きを与える言語です。まずはスクリプトを読み込み、変数・関数・イベントを体験しましょう。

## 読み込み方

```html
<script src="main.js" defer></script>
```

同じフォルダに `main.js` を作って次を試します。

```js
console.log("こんにちは、JavaScript！");

let count = 0;
function increment() {
  count += 1;
  console.log(`count: ${count}`);
}
```

## HTML と連携（イベント）

```html
<button id="btn">数える</button>
<p id="out">count: 0</p>
```

```js
const btn = document.querySelector('#btn');
const out = document.querySelector('#out');

let count = 0;
btn.addEventListener('click', () => {
  count += 1;
  out.textContent = `count: ${count}`;
});
```

## ミニ課題

- 「押すとメッセージが切り替わる」ボタンを作ってみよう。例: 表示/非表示のトグル。

