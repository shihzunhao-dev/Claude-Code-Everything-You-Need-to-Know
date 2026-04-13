---
name: nextjs-turbopack
description: Next.js 16+ 和 Turbopack — 增量打包、檔案系統快取、開發速度，以及何時使用 Turbopack vs webpack。
origin: ECC
---

# Next.js 和 Turbopack

Next.js 16+ 在本地開發中預設使用 Turbopack：一個用 Rust 撰寫的增量打包工具，大幅加速開發啟動和熱更新。

## 使用時機

- **Turbopack（預設開發）**：用於日常開發。更快的冷啟動和 HMR，特別是在大型應用中。
- **Webpack（舊版開發）**：只有在遇到 Turbopack 錯誤或在開發中依賴只支援 webpack 的 plugin 時使用。以 `--webpack` 停用（或 `--no-turbopack`，取決於你的 Next.js 版本；查看你的版本文件）。
- **生產環境**：生產建置行為（`next build`）可能使用 Turbopack 或 webpack，取決於 Next.js 版本；查看官方 Next.js 文件確認你的版本。

使用時機：開發或除錯 Next.js 16+ 應用、診斷緩慢的開發啟動或 HMR，或最佳化生產套件。

## 如何運作

- **Turbopack**：Next.js 開發的增量打包工具。使用檔案系統快取，重啟速度更快（例如大型專案可達 5-14 倍）。
- **開發中預設**：從 Next.js 16 起，`next dev` 預設以 Turbopack 執行，除非停用。
- **檔案系統快取**：重啟重用之前的工作；快取通常在 `.next` 下；基本使用不需要額外設定。
- **Bundle Analyzer（Next.js 16.1+）**：實驗性 Bundle Analyzer 用於檢查輸出並找到大型依賴；透過 config 或實驗性 flag 啟用（查看你版本的 Next.js 文件）。

## 範例

### 命令

```bash
next dev
next build
next start
```

### 使用方式

執行 `next dev` 進行帶有 Turbopack 的本地開發。使用 Bundle Analyzer（查看 Next.js 文件）最佳化程式碼分割並修剪大型依賴。盡可能偏好 App Router 和 server component。

## 最佳實踐

- 保持在最新的 Next.js 16.x 以獲得穩定的 Turbopack 和快取行為。
- 若開發緩慢，確認你在使用 Turbopack（預設）且快取未被不必要地清除。
- 對於生產套件大小問題，使用你版本的官方 Next.js 套件分析工具。
