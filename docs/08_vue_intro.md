# 08 Vue 入門（Vite）

この章では、Vue を Vite と組み合わせて最小構成で体験します。宣言的にデータと UI を結びつけるのが Vue の基本です。

## プロジェクト作成

```bash
npm create vite@latest vue-app -- --template vue
cd vue-app
npm install
npm run dev
```

## 最小のカウンタ

`src/App.vue` を開き、次の内容にします。

```vue
<script setup>
import { ref } from 'vue'
const count = ref(0)
</script>

<template>
  <main style="font-family: system-ui, sans-serif; padding: 24px;">
    <h1>Vue カウンタ</h1>
    <p>count: {{ count }}</p>
    <button @click="count++">+1</button>
  </main>
  </template>

<style>
button { padding: 8px 12px; }
</style>
```

## ミニ課題

- 「+1」「-1」ボタンにして、0 未満にならないようにしてみよう。

