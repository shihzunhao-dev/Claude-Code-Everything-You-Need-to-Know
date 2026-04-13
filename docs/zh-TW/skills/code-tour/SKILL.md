---
name: code-tour
description: 建立 CodeTour `.tour` 檔案——針對特定角色的、帶真實檔案和行錨點的逐步導覽。用於入職導覽、架構解說、PR 導覽、RCA 導覽和結構化「解釋這如何運作」的請求。
origin: ECC
---

# Code Tour

為程式碼庫導覽建立直接開啟到真實檔案和行範圍的 **CodeTour** `.tour` 檔案。導覽存放在 `.tours/` 中，適用於 CodeTour 格式，而不是臨時 Markdown 筆記。

好的導覽是為特定讀者設計的敘述：
- 他們在看什麼
- 為什麼重要
- 他們接下來應該遵循什麼路徑

只建立 `.tour` JSON 檔案。作為此 skill 的一部分，不要修改源程式碼。

## 何時使用

在以下情況使用此 skill：
- 用戶請求程式碼導覽、入職導覽、架構解說或 PR 導覽
- 用戶說「解釋 X 如何運作」並想要可重用的引導 artifact
- 用戶想要為新工程師或審查者提供升坡路徑
- 任務更適合以引導序列而不是平面摘要來服務

範例：
- 為新維護者入職
- 一個服務或套件的架構導覽
- PR 審查導覽，錨定到變更的檔案
- RCA 導覽顯示失敗路徑
- 信任邊界和關鍵檢查的安全審查導覽

## 何時不使用

| 不要用 code-tour | 使用 |
| --- | --- |
| 在聊天中的一次性解釋就夠了 | 直接回答 |
| 用戶想要散文文件，而不是 `.tour` artifact | `documentation-lookup` 或 repo 文件編輯 |
| 任務是實作或重構 | 做實作工作 |
| 任務是廣泛的程式碼庫入職，沒有導覽 artifact | `codebase-onboarding` |

## 工作流程

### 1. 探索

在寫任何內容之前探索 repo：
- README 和套件/應用入口點
- 資料夾結構
- 相關 config 檔案
- 如果是 PR 聚焦的導覽，則是變更的檔案

在理解程式碼的形狀之前不要開始寫步驟。

### 2. 推斷讀者

從請求決定角色和深度。

| 請求形狀 | 角色 | 建議深度 |
| --- | --- | --- |
| 「入職」、「新加入者」 | `new-joiner` | 9-13 步 |
| 「快速導覽」、「感受」 | `vibecoder` | 5-8 步 |
| 「架構」 | `architect` | 14-18 步 |
| 「導覽這個 PR」 | `pr-reviewer` | 7-11 步 |
| 「為什麼這會損壞」 | `rca-investigator` | 7-11 步 |
| 「安全審查」 | `security-reviewer` | 7-11 步 |
| 「解釋這個功能如何運作」 | `feature-explainer` | 7-11 步 |
| 「除錯這個路徑」 | `bug-fixer` | 7-11 步 |

### 3. 讀取並驗證錨點

每個檔案路徑和行錨點必須是真實的：
- 確認檔案存在
- 確認行號在範圍內
- 如果使用選擇，驗證確切的塊
- 如果檔案是易變的，優先使用基於模式的錨點

永遠不要猜測行號。

### 4. 寫 `.tour`

寫入：

```text
.tours/<persona>-<focus>.tour
```

保持路徑確定性且可讀。

### 5. 驗證

完成前：
- 每個引用的路徑存在
- 每個行或選擇是有效的
- 第一步錨定到真實的檔案或目錄
- 導覽講述了一個連貫的故事而不是列出檔案

## 步驟類型

### 內容

謹慎使用，通常只用於結束步驟：

```json
{ "title": "下一步", "description": "你現在可以端到端追蹤請求路徑。" }
```

不要讓第一步只有內容。

### 目錄

用於引導讀者進入模組：

```json
{ "directory": "src/services", "title": "服務層", "description": "核心協調邏輯在這裡。" }
```

### 檔案 + 行

這是預設的步驟類型：

```json
{ "file": "src/auth/middleware.ts", "line": 42, "title": "Auth Gate", "description": "每個受保護的請求首先通過這裡。" }
```

### 選擇

當一個程式碼塊比整個檔案更重要時使用：

```json
{
  "file": "src/core/pipeline.ts",
  "selection": {
    "start": { "line": 15, "character": 0 },
    "end": { "line": 34, "character": 0 }
  },
  "title": "Request Pipeline",
  "description": "這個塊連接驗證、auth 和下游執行。"
}
```

### 模式

當確切行可能漂移時使用：

```json
{ "file": "src/app.ts", "pattern": "export default class App", "title": "Application Entry" }
```

### URI

有用時用於 PR、issue 或文件：

```json
{ "uri": "https://github.com/org/repo/pull/456", "title": "The PR" }
```

## 寫作規則：SMIG

每個描述應該回答：
- **Situation**：讀者在看什麼
- **Mechanism**：它如何運作
- **Implication**：為什麼對這個角色重要
- **Gotcha**：聰明的讀者可能會錯過什麼

保持描述緊湊、具體，並紮根於實際程式碼。

## 敘事形狀

除非任務明顯需要不同的東西，否則使用此弧線：
1. 定向
2. 模組映射
3. 核心執行路徑
4. 邊界情況或陷阱
5. 結尾 / 下一步

導覽應該感覺像一條路徑，而不是清單。

## 範例

```json
{
  "$schema": "https://aka.ms/codetour-schema",
  "title": "API Service Tour",
  "description": "支付服務的請求路徑導覽。",
  "ref": "main",
  "steps": [
    {
      "directory": "src",
      "title": "Source Root",
      "description": "服務的所有執行時程式碼從這裡開始。"
    },
    {
      "file": "src/server.ts",
      "line": 12,
      "title": "Entry Point",
      "description": "伺服器在這裡啟動，並在任何路由到達之前連接 middleware。"
    },
    {
      "file": "src/routes/payments.ts",
      "line": 8,
      "title": "Payment Routes",
      "description": "每個支付請求在進入服務邏輯前通過這個 router。"
    },
    {
      "title": "下一步",
      "description": "你現在可以用主要錨點端到端追蹤任何支付請求。"
    }
  ]
}
```

## 反模式

| 反模式 | 修復 |
| --- | --- |
| 平面檔案清單 | 講述步驟間有依賴的故事 |
| 通用描述 | 命名具體的程式碼路徑或模式 |
| 猜測的錨點 | 先驗證每個檔案和行 |
| 快速導覽步驟太多 | 大幅刪減 |
| 第一步只有內容 | 將第一步錨定到真實的檔案或目錄 |
| 角色不匹配 | 為實際讀者寫，而不是通用工程師 |

## 最佳實踐

- 步驟數量與 repo 大小和角色深度成比例
- 用目錄步驟定向，用檔案步驟講實質
- 對於 PR 導覽，先涵蓋變更的檔案
- 對於 monorepo，聚焦到相關套件而不是導覽所有內容
- 以讀者現在可以做什麼結尾，而不是回顧

## 相關 Skill

- `codebase-onboarding`
- `coding-standards`
- `council`
- 官方上游格式：`microsoft/codetour`
