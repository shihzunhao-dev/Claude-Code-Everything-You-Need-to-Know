---
name: bun-runtime
description: Bun 作為 runtime、套件管理器、bundler 和測試執行器。何時選擇 Bun vs Node、遷移說明和 Vercel 支援。
origin: ECC
---

# Bun Runtime

Bun 是一個快速的全方位 JavaScript runtime 和工具包：runtime、套件管理器、bundler 和測試執行器。

## 何時使用

- **優先選擇 Bun**：新的 JS/TS 專案、安裝/執行速度重要的腳本、帶 Bun runtime 的 Vercel 部署，以及想要單一工具鏈（執行 + 安裝 + 測試 + 建置）時。
- **優先選擇 Node**：最大生態系統相容性、假設 Node 的舊版工具，或依賴有已知 Bun 問題時。

使用場景：採用 Bun、從 Node 遷移、編寫或除錯 Bun 腳本/測試，或在 Vercel 或其他平台上設定 Bun。

## 運作方式

- **Runtime**：插件式 Node 相容 runtime（基於 JavaScriptCore，用 Zig 實作）。
- **套件管理器**：`bun install` 比 npm/yarn 快很多。lockfile 在當前 Bun 中預設為 `bun.lock`（文字格式）；舊版使用 `bun.lockb`（二進位格式）。
- **Bundler**：適用於應用和程式庫的內建 bundler 和 transpiler。
- **測試執行器**：內建 `bun test`，具有類似 Jest 的 API。

**從 Node 遷移**：將 `node script.js` 替換為 `bun run script.js` 或 `bun script.js`。用 `bun install` 取代 `npm install`；大多數套件都能工作。使用 `bun run` 執行 npm scripts；`bun x` 用於類似 npx 的一次性執行。Node 內建模組已支援；在存在時優先使用 Bun API 以獲得更好的效能。

**Vercel**：在專案設定中將 runtime 設定為 Bun。建置：`bun run build` 或 `bun build ./src/index.ts --outdir=dist`。安裝：`bun install --frozen-lockfile` 用於可重現的部署。

## 範例

### 執行和安裝

```bash
# 安裝依賴（建立/更新 bun.lock 或 bun.lockb）
bun install

# 執行腳本或檔案
bun run dev
bun run src/index.ts
bun src/index.ts
```

### 腳本和環境變數

```bash
bun run --env-file=.env dev
FOO=bar bun run script.ts
```

### 測試

```bash
bun test
bun test --watch
```

```typescript
// test/example.test.ts
import { expect, test } from "bun:test";

test("add", () => {
  expect(1 + 2).toBe(3);
});
```

### Runtime API

```typescript
const file = Bun.file("package.json");
const json = await file.json();

Bun.serve({
  port: 3000,
  fetch(req) {
    return new Response("Hello");
  },
});
```

## 最佳實踐

- 提交 lockfile（`bun.lock` 或 `bun.lockb`）以確保可重現的安裝。
- 優先使用 `bun run` 執行腳本。對於 TypeScript，Bun 原生執行 `.ts`。
- 保持依賴更新；Bun 和生態系統發展很快。
