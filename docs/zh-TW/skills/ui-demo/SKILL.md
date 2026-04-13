---
name: ui-demo
description: 使用 Playwright 錄製精緻的 UI demo 影片。當使用者要求建立 demo、演示、螢幕錄製或 web 應用程式的教學影片時使用。產出含可見游標、自然節奏和專業感的 WebM 影片。
origin: ECC
---

# UI Demo 影片錄製器

使用 Playwright 的影片錄製、注入的游標覆層、自然節奏和故事流程，錄製精緻的 web 應用程式 demo 影片。

## 使用時機

- 使用者要求「demo video」、「screen recording」、「walkthrough」或「tutorial」
- 使用者想要以視覺方式展示功能或工作流程
- 使用者需要影片用於文件、上線或利益相關者簡報

## 三階段流程

每個 demo 都要經歷三個階段：**探索 → 演練 → 錄製**。永不跳過直接錄製。

---

## 階段 1：探索

在撰寫任何 script 之前，探索目標頁面以了解實際存在的內容。

### 為何

沒有看過就無法撰寫 script。欄位可能是 `<input>` 而非 `<textarea>`，下拉選單可能是自訂元件而非 `<select>`，評論框可能支援 `@mentions` 或 `#tags`。假設會導致錄製靜默失敗。

### 如何

為流程中的每個頁面轉儲其互動元素：

```javascript
const fields = await page.evaluate(() => {
  const els = [];
  document.querySelectorAll('input, select, textarea, button, [contenteditable]').forEach(el => {
    if (el.offsetParent !== null) {
      els.push({
        tag: el.tagName,
        type: el.type || '',
        name: el.name || '',
        placeholder: el.placeholder || '',
        text: el.textContent?.trim().substring(0, 40) || '',
        contentEditable: el.contentEditable === 'true',
        role: el.getAttribute('role') || '',
      });
    }
  });
  return els;
});
console.log(JSON.stringify(fields, null, 2));
```

---

## 階段 2：演練

在不錄製的情況下執行所有步驟。驗證每個 selector 都能解析。

使用 `ensureVisible` 包裝器，它會大聲記錄並失敗：

```javascript
async function ensureVisible(page, locator, label) {
  const el = typeof locator === 'string' ? page.locator(locator).first() : locator;
  const visible = await el.isVisible().catch(() => false);
  if (!visible) {
    console.error(`REHEARSAL FAIL: "${label}" not found`);
    return false;
  }
  console.log(`REHEARSAL OK: "${label}"`);
  return true;
}
```

只有在每個 selector 都通過後才繼續。

---

## 階段 3：錄製

只有在探索和演練通過後才建立錄製。

### 錄製原則

#### 1. 故事流程

- **進場**：登入或導覽至起點
- **背景**：平移周圍環境讓觀眾定向
- **行動**：執行主要工作流程步驟
- **變化**：展示次要功能
- **結果**：展示結果、確認或新狀態

#### 2. 節奏

- 登入後：`4s`
- 導覽後：`3s`
- 點擊按鈕後：`2s`
- 主要步驟之間：`1.5-2s`
- 最終操作後：`3s`
- 打字延遲：每字元 `25-40ms`

#### 3. 游標覆層

注入 SVG 箭頭游標，跟隨滑鼠移動：

```javascript
async function injectCursor(page) {
  await page.evaluate(() => {
    if (document.getElementById('demo-cursor')) return;
    const cursor = document.createElement('div');
    cursor.id = 'demo-cursor';
    cursor.innerHTML = `<svg width="24" height="24" viewBox="0 0 24 24" fill="none">
      <path d="M5 3L19 12L12 13L9 20L5 3Z" fill="white" stroke="black" stroke-width="1.5"/>
    </svg>`;
    cursor.style.cssText = `position:fixed;z-index:999999;pointer-events:none;width:24px;height:24px;transition:left 0.1s,top 0.1s;`;
    document.body.appendChild(cursor);
    document.addEventListener('mousemove', (e) => {
      cursor.style.left = e.clientX + 'px';
      cursor.style.top = e.clientY + 'px';
    });
  });
}
```

每次頁面導覽後呼叫 `injectCursor(page)`。

#### 4. 字幕

在 viewport 底部注入字幕列：

```javascript
async function showSubtitle(page, text) {
  await page.evaluate((t) => {
    const bar = document.getElementById('demo-subtitle');
    if (!bar) return;
    if (t) { bar.textContent = t; bar.style.opacity = '1'; }
    else { bar.style.opacity = '0'; }
  }, text);
  if (text) await page.waitForTimeout(800);
}
```

## Script 模板

```javascript
'use strict';
const { chromium } = require('playwright');

const BASE_URL = process.env.QA_BASE_URL || 'http://localhost:3000';

(async () => {
  const browser = await chromium.launch({ headless: true });
  const context = await browser.newContext({
    recordVideo: { dir: 'screenshots/', size: { width: 1280, height: 720 } },
    viewport: { width: 1280, height: 720 }
  });
  const page = await context.newPage();

  try {
    await injectCursor(page);
    await injectSubtitleBar(page);

    await showSubtitle(page, 'Step 1 - Logging in');
    // 登入操作

    await page.goto(`${BASE_URL}/dashboard`);
    await injectCursor(page);
    await injectSubtitleBar(page);
    await showSubtitle(page, 'Step 2 - Dashboard overview');
    // 平移 dashboard

    await showSubtitle(page, '');
  } finally {
    await context.close();
    await browser.close();
  }
})();
```

## 常見陷阱

1. 導覽後游標消失——重新注入它
2. 影片太快——增加暫停
3. 游標是點而非箭頭——使用 SVG 覆層
4. 游標瞬間移動——點擊前先移動
5. Selector 失敗被吞掉——永不使用靜默的 catch 區塊
6. 欄位類型被假設——先探索
7. 佔位符 select 值看起來真實——注意 `"0"` 和 `"Select..."`
