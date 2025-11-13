# 05 DOM とイベント

DOM（Document Object Model）は、ブラウザが HTML を「木構造のオブジェクト」として扱う仕組みです。JavaScript から DOM を操作すると、ページの内容やスタイルを動的に変えられます。

## 要素の取得

```html
<input id="name" placeholder="お名前" />
<button id="hello">あいさつ</button>
<p id="out"></p>
```

```js
const input = document.querySelector('#name');
const hello = document.querySelector('#hello');
const out = document.querySelector('#out');
```

## イベントの登録

```js
hello.addEventListener('click', () => {
  const who = input.value || 'ゲスト';
  out.textContent = `こんにちは、${who}さん！`;
});
```

## イベント委譲（多数の要素に効率よく）

```html
<ul id="todo">
  <li data-id="1">牛乳を買う</li>
  <li data-id="2">メールを送る</li>
  <li data-id="3">散歩する</li>
</ul>
```

```js
const todo = document.querySelector('#todo');
todo.addEventListener('click', (e) => {
  const li = e.target.closest('li');
  if (!li) return;
  li.classList.toggle('done');
});
```

## フォーム送信の制御

```html
<form id="frm">
  <input name="email" type="email" required />
  <button>送信</button>
</form>
```

```js
document.querySelector('#frm').addEventListener('submit', (e) => {
  e.preventDefault(); // ページ遷移を防ぐ
  const data = new FormData(e.currentTarget);
  console.log(Object.fromEntries(data));
});
```

## ミニ課題

- 入力欄とリストを用意し、テキストを追加/削除できる簡単な ToDo を作ってみよう。

