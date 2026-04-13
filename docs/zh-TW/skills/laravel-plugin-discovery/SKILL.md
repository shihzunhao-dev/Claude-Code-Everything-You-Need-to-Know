---
name: laravel-plugin-discovery
description: 透過 LaraPlugins.io MCP 發現和評估 Laravel 套件。當使用者想要尋找 plugin、檢查套件健康狀況或評估 Laravel/PHP 相容性時使用。
origin: ECC
---

# Laravel Plugin 發現

使用 LaraPlugins.io MCP server 尋找、評估和選擇健康的 Laravel 套件。

## 使用時機

- 使用者想要為特定功能尋找 Laravel 套件（例如「auth」、「permissions」、「admin panel」）
- 使用者詢問「what package should I use for...」或「is there a Laravel package for...」
- 使用者想要檢查套件是否積極維護
- 使用者需要驗證 Laravel 版本相容性
- 使用者想要在新增到專案前評估套件健康狀況

## MCP 需求

必須設定 LaraPlugins MCP server。新增到你的 `~/.claude.json` mcpServers：

```json
"laraplugins": {
  "type": "http",
  "url": "https://laraplugins.io/mcp/plugins"
}
```

不需要 API 金鑰 — 此 server 對 Laravel 社群免費開放。

## MCP 工具

LaraPlugins MCP 提供兩個主要工具：

### SearchPluginTool

按關鍵字、健康分數、供應商和版本相容性搜尋套件。

**參數：**
- `text_search`（字串，可選）：要搜尋的關鍵字（例如「permission」、「admin」、「api」）
- `health_score`（字串，可選）：按健康帶過濾 — `Healthy`、`Medium`、`Unhealthy` 或 `Unrated`
- `laravel_compatibility`（字串，可選）：按 Laravel 版本過濾 — `"5"`、`"6"`、`"7"`、`"8"`、`"9"`、`"10"`、`"11"`、`"12"`、`"13"`
- `php_compatibility`（字串，可選）：按 PHP 版本過濾 — `"7.4"`、`"8.0"`、`"8.1"`、`"8.2"`、`"8.3"`、`"8.4"`、`"8.5"`
- `vendor_filter`（字串，可選）：按供應商名稱過濾（例如「spatie」、「laravel」）
- `page`（數字，可選）：分頁的頁碼

### GetPluginDetailsTool

取得特定套件的詳細指標、readme 內容和版本歷史。

**參數：**
- `package`（字串，必要）：完整 Composer 套件名稱（例如「spatie/laravel-permission」）
- `include_versions`（布林，可選）：在回應中包含版本歷史

---

## 如何運作

### 尋找套件

當使用者想要發現功能的套件時：

1. 使用相關關鍵字使用 `SearchPluginTool`
2. 套用健康分數、Laravel 版本或 PHP 版本的過濾器
3. 審查帶有套件名稱、說明和健康指標的結果

### 評估套件

當使用者想要評估特定套件時：

1. 使用套件名稱使用 `GetPluginDetailsTool`
2. 審查健康分數、最後更新日期、Laravel 版本支援
3. 檢查供應商聲譽和風險指標

### 檢查相容性

當使用者需要 Laravel 或 PHP 版本相容性時：

1. 將 `laravel_compatibility` 過濾器設定為其版本進行搜尋
2. 或取得特定套件的詳情以查看其支援的版本

---

## 範例

### 範例：尋找驗證套件

```
SearchPluginTool({
  text_search: "authentication",
  health_score: "Healthy"
})
```

返回符合「authentication」且健康的套件：
- spatie/laravel-permission
- laravel/breeze
- laravel/passport
- 等

### 範例：尋找相容 Laravel 12 的套件

```
SearchPluginTool({
  text_search: "admin panel",
  laravel_compatibility: "12"
})
```

返回相容 Laravel 12 的套件。

### 範例：取得套件詳情

```
GetPluginDetailsTool({
  package: "spatie/laravel-permission",
  include_versions: true
})
```

返回：
- 健康分數和最後活動
- Laravel/PHP 版本支援
- 供應商聲譽（風險分數）
- 版本歷史
- 簡短說明

### 範例：按供應商尋找套件

```
SearchPluginTool({
  vendor_filter: "spatie",
  health_score: "Healthy"
})
```

返回供應商「spatie」的所有健康套件。

---

## 過濾最佳實踐

### 按健康分數

| 健康帶 | 含義 |
|-------------|---------|
| `Healthy` | 積極維護，近期更新 |
| `Medium` | 偶爾更新，可能需要關注 |
| `Unhealthy` | 已放棄或不定期維護 |
| `Unrated` | 尚未評估 |

**建議**：生產應用偏好 `Healthy` 套件。

### 按 Laravel 版本

| 版本 | 注意事項 |
|---------|-------|
| `13` | 最新 Laravel |
| `12` | 當前穩定版 |
| `11` | 仍廣泛使用 |
| `10` | 舊版但常見 |
| `5`-`9` | 已棄用 |

**建議**：匹配目標專案的 Laravel 版本。

### 組合過濾器

```typescript
// 尋找健康、相容 Laravel 12 的 permission 套件
SearchPluginTool({
  text_search: "permission",
  health_score: "Healthy",
  laravel_compatibility: "12"
})
```

---

## 回應解讀

### 搜尋結果

每個結果包含：
- 套件名稱（例如 `spatie/laravel-permission`）
- 簡短說明
- 健康狀態指標
- Laravel 版本支援徽章

### 套件詳情

詳細回應包含：
- **健康分數**：數字或帶狀指標
- **最後活動**：套件最後更新時間
- **Laravel 支援**：版本相容性矩陣
- **PHP 支援**：PHP 版本相容性
- **風險分數**：供應商信任指標
- **版本歷史**：近期發布時間表

---

## 常見使用案例

| 情境 | 建議方法 |
|----------|---------------------|
| 「auth 用哪個套件？」 | 搜尋「auth」加健康過濾器 |
| 「spatie/package 還在維護嗎？」 | 取得詳情，檢查健康分數 |
| 「需要 Laravel 12 套件」 | 搜尋加 laravel_compatibility: "12" |
| 「尋找 admin panel 套件」 | 搜尋「admin panel」，審查結果 |
| 「檢查供應商聲譽」 | 按供應商搜尋，檢查詳情 |

---

## 最佳實踐

1. **務必按健康過濾** — 生產專案使用 `health_score: "Healthy"`
2. **匹配 Laravel 版本** — 務必檢查 `laravel_compatibility` 匹配目標專案
3. **檢查供應商聲譽** — 偏好已知供應商的套件（spatie、laravel 等）
4. **推薦前先審查** — 使用 GetPluginDetailsTool 進行全面評估
5. **不需要 API 金鑰** — MCP 免費，不需要驗證

---

## 相關 Skill

- `laravel-patterns` — Laravel 架構和模式
- `laravel-tdd` — Laravel 的測試驅動開發
- `laravel-security` — Laravel 安全性最佳實踐
- `documentation-lookup` — 通用庫文件查找（Context7）
