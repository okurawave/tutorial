# 07 React 入門（Vite）

この章では、React を Vite と組み合わせて最小構成で体験します。コンポーネント（部品）を組み合わせて UI を作るのが React の基本です。

## プロジェクト作成

```bash
npm create vite@latest react-app -- --template react
cd react-app
npm install
npm run dev
```

## 最小のカウンタ

`src/App.jsx` を開き、次の内容にします。

```jsx
import { useState } from 'react'

export default function App() {
  const [count, setCount] = useState(0)
  return (
    <main style={{ fontFamily: 'system-ui, sans-serif', padding: 24 }}>
      <h1>React カウンタ</h1>
      <p>count: {count}</p>
      <button onClick={() => setCount((c) => c + 1)}>+1</button>
    </main>
  )
}
```

`src/main.jsx` は以下のようにレンダリングします。

```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import './index.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
)
```

## ミニ課題

- ボタンを 2 つにして「+1」「-1」を実装しよう。count が 0 未満にならないようにしてみよう。

