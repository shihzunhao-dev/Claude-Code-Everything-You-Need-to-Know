---
name: nuxt4-patterns
description: Nuxt 4 應用程式的 hydration 安全、效能、route rule、lazy loading 和使用 useFetch 與 useAsyncData 的 SSR 安全資料取得模式。
origin: ECC
---

# Nuxt 4 模式

在建立或除錯具有 SSR、混合渲染、route rule 或頁面級資料取得的 Nuxt 4 應用時使用。

## 啟用時機

- 伺服器 HTML 和客戶端狀態之間的 hydration 不匹配
- Route 級渲染決策，例如 prerender、SWR、ISR 或僅客戶端區段
- 圍繞 lazy loading、lazy hydration 或 payload 大小的效能工作
- 使用 `useFetch`、`useAsyncData` 或 `$fetch` 的頁面或元件資料取得
- 與 route 參數、middleware 或 SSR/客戶端差異相關的 Nuxt 路由問題

## Hydration 安全

- 保持第一次渲染確定性。不要將 `Date.now()`、`Math.random()`、僅瀏覽器 API 或 storage 讀取直接放入 SSR 渲染的模板狀態。
- 當伺服器無法產生相同的標記時，將僅瀏覽器的邏輯移到 `onMounted()`、`import.meta.client`、`ClientOnly` 或 `.client.vue` 元件後面。
- 使用 Nuxt 的 `useRoute()` composable，而非來自 `vue-router` 的。
- 不要使用 `route.fullPath` 驅動 SSR 渲染的標記。URL fragment 是僅客戶端的，可能造成 hydration 不匹配。
- 將 `ssr: false` 視為真正僅瀏覽器區域的逃生出口，而非不匹配的預設修復。

## 資料取得

- 偏好在頁面和元件中使用 `await useFetch()` 進行 SSR 安全的 API 讀取。它將伺服器取得的資料轉發到 Nuxt payload，避免 hydration 時的第二次取得。
- 當取得者不是簡單的 `$fetch()` 呼叫、需要自訂 key 或正在組合多個非同步來源時，使用 `useAsyncData()`。
- 給 `useAsyncData()` 一個穩定的 key 以重用快取和可預測的重新整理行為。
- 保持 `useAsyncData()` 處理器無副作用。它們可能在 SSR 和 hydration 期間執行。
- 使用 `$fetch()` 進行使用者觸發的寫入或僅客戶端的操作，而非應從 SSR hydration 的頂層頁面資料。
- 對不應阻擋導覽的非關鍵資料使用 `lazy: true`、`useLazyFetch()` 或 `useLazyAsyncData()`。在 UI 中處理 `status === 'pending'`。
- 只對 SEO 或首次繪製不需要的資料使用 `server: false`。
- 使用 `pick` 修剪 payload 大小，當深層反應性不必要時偏好更淺的 payload。

```ts
const route = useRoute()

const { data: article, status, error, refresh } = await useAsyncData(
  () => `article:${route.params.slug}`,
  () => $fetch(`/api/articles/${route.params.slug}`),
)

const { data: comments } = await useFetch(`/api/articles/${route.params.slug}/comments`, {
  lazy: true,
  server: false,
})
```

## Route Rule

偏好在 `nuxt.config.ts` 中使用 `routeRules` 設定渲染和快取策略：

```ts
export default defineNuxtConfig({
  routeRules: {
    '/': { prerender: true },
    '/products/**': { swr: 3600 },
    '/blog/**': { isr: true },
    '/admin/**': { ssr: false },
    '/api/**': { cache: { maxAge: 60 * 60 } },
  },
})
```

- `prerender`：建置時的靜態 HTML
- `swr`：提供快取內容並在背景重新驗證
- `isr`：在支援的平台上增量靜態再生
- `ssr: false`：客戶端渲染的 route
- `cache` 或 `redirect`：Nitro 層級的回應行為

按 route 群組選擇 route rule，而非全域設定。行銷頁面、目錄、儀表板和 API 通常需要不同的策略。

## Lazy Loading 和效能

- Nuxt 已按 route 拆分程式碼。在微最佳化元件分割之前，保持 route 邊界有意義。
- 使用 `Lazy` 前綴動態匯入非關鍵元件。
- 使用 `v-if` 條件渲染 lazy 元件，這樣 chunk 在 UI 實際需要之前不會載入。
- 對摺疊以下或非關鍵的互動式 UI 使用 lazy hydration。

```vue
<template>
  <LazyRecommendations v-if="showRecommendations" />
  <LazyProductGallery hydrate-on-visible />
</template>
```

- 對於自訂策略，使用帶有可見性或空閒策略的 `defineLazyHydrationComponent()`。
- Nuxt lazy hydration 適用於單檔案元件。將新 props 傳遞給 lazily hydrated 元件將立即觸發 hydration。
- 使用 `NuxtLink` 進行內部導覽，這樣 Nuxt 可以預取 route 元件和產生的 payload。

## 審查清單

- 第一次 SSR 渲染和 hydrated 客戶端渲染產生相同的標記
- 頁面資料使用 `useFetch` 或 `useAsyncData`，而非頂層 `$fetch`
- 非關鍵資料是 lazy 的，並有明確的載入 UI
- Route rule 符合頁面的 SEO 和資料新鮮度需求
- 重型互動式 island 是 lazy loaded 或 lazily hydrated
