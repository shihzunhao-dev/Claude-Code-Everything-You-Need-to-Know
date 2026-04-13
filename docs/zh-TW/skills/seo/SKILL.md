---
name: seo
description: 稽核、規劃和實作 SEO 改進，涵蓋技術 SEO、頁面最佳化、結構化資料、Core Web Vitals 和內容策略。當使用者希望改善搜尋能見度、SEO 修復、schema 標記、sitemap/robots 工作或關鍵字對應時使用。
origin: ECC
---

# SEO

透過技術正確性、效能和內容相關性——而非技巧——改善搜尋能見度。

## 使用時機

以下情況使用此 skill：
- 稽核爬取性、索引性、canonical 或 redirect
- 改善 title tag、meta description 和標題結構
- 新增或驗證結構化資料
- 改善 Core Web Vitals
- 進行關鍵字研究並將關鍵字對應至 URL
- 規劃內部連結或 sitemap/robots 變更

## 運作方式

### 原則

1. 在內容最佳化之前先修復技術性阻礙。
2. 一個頁面應有一個清晰的主要搜尋意圖。
3. 偏好長期品質訊號而非操縱性模式。
4. 行動優先的假設很重要，因為索引是行動優先的。
5. 建議應針對特定頁面且可實作。

### 技術 SEO 清單

#### 爬取性

- `robots.txt` 應允許重要頁面並阻止低價值頁面
- 沒有重要頁面應意外地設為 `noindex`
- 重要頁面應可在淺層點擊深度內觸達
- 避免超過兩個跳轉的 redirect 鏈
- canonical tag 應自洽且無循環

#### 索引性

- 偏好 URL 格式應一致
- 多語言頁面若有使用，需正確的 hreflang
- sitemap 應反映預期的公開頁面
- 沒有重複 URL 應在沒有 canonical 控制的情況下競爭

#### 效能

- LCP < 2.5s
- INP < 200ms
- CLS < 0.1
- 常見修復：預載入 hero 資產、減少阻擋渲染的工作、保留版面空間、削減大型 JS

#### 結構化資料

- 首頁：適當時使用 organization 或 business schema
- 編輯頁面：`Article` / `BlogPosting`
- 產品頁面：`Product` 和 `Offer`
- 內部頁面：`BreadcrumbList`
- Q&A 區塊：`FAQPage` 僅當內容真正符合時

### 頁面規則

#### Title tag

- 目標約 50-60 個字元
- 將主要關鍵字或概念放在前面
- 使 title 對人類可讀，而非為機器人堆疊關鍵字

#### Meta description

- 目標約 120-160 個字元
- 誠實描述頁面
- 自然地包含主要主題

#### 標題結構

- 一個清晰的 `H1`
- `H2` 和 `H3` 應反映實際內容層次
- 不要僅為視覺樣式而跳過結構

### 關鍵字對應

1. 定義搜尋意圖
2. 收集實際關鍵字變體
3. 依意圖匹配、潛在價值和競爭排列優先順序
4. 將一個主要關鍵字/主題對應至一個 URL
5. 偵測並避免關鍵字自相殘殺

### 內部連結

- 從強勢頁面連結到你想要排名的頁面
- 使用描述性錨點文字
- 避免在可以使用更具體文字時使用通用錨點
- 從新頁面補充連結至相關的現有頁面

## 範例

### Title 公式

```text
主要主題 - 具體修飾語 | 品牌
```

### Meta description 公式

```text
動作 + 主題 + 價值主張 + 一個支持細節
```

### JSON-LD 範例

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Page Title Here",
  "author": {
    "@type": "Person",
    "name": "Author Name"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Brand Name"
  }
}
```

### 稽核輸出格式

```text
[HIGH] 產品頁面上有重複的 title tag
位置：src/routes/products/[slug].tsx
問題：動態 title 都收斂至相同的預設字串，這削弱了相關性並產生重複訊號。
修復：使用產品名稱和主要類別為每個產品產生唯一的 title。
```

## 反模式

| 反模式 | 修復 |
| --- | --- |
| 關鍵字堆疊 | 先為使用者撰寫 |
| 薄且近乎重複的頁面 | 整合或差異化 |
| 不存在的內容使用 schema | 讓 schema 與實際內容匹配 |
| 不查看實際頁面就給內容建議 | 先讀取真實頁面 |
| 通用的「改善 SEO」輸出 | 將每個建議連結至頁面或資產 |

## 相關 Skill

- `seo-specialist`
- `frontend-patterns`
- `brand-voice`
- `market-research`
