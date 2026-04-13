---
name: unified-notifications-ops
description: 以單一 ECC 原生工作流程在 GitHub、Linear、桌面警示、hook 和已連接通訊介面上操作通知。當真正的問題是警示路由、去重複、升級或收件匣合併時使用。
origin: ECC
---

# Unified Notifications Ops

當真正的問題不是缺少 ping 時使用此 skill。真正的問題是碎片化的通知系統。

任務是將分散的事件轉變為具有以下特性的單一 operator 介面：
- 清晰的嚴重性
- 清晰的所有權
- 清晰的路由
- 清晰的後續行動

## 使用時機

- 使用者希望跨 GitHub、Linear、本地 hook、桌面警示、聊天或電子郵件建立統一通知通道
- CI 失敗、審查請求、issue 更新和 operator 事件到達不同的地方
- 當前設定產生噪音而非行動
- 使用者希望將重疊的通知分支或待辦事項合併至一個 ECC 原生通道
- 工作空間已有 hook、MCP 或已連接工具，但沒有連貫的通知政策

## 偏好的介面

從已存在的開始：
- GitHub issue、PR、審查、評論和 CI
- Linear issue/project 移動
- 本地 hook 事件和工作階段生命週期訊號
- 桌面通知原語
- 已連接的電子郵件/聊天介面（若真正存在）

偏好 ECC 原生協調，而非告訴使用者採用獨立的通知產品。

## 不可協商的規則

- 永不暴露 token、密鑰、webhook 密鑰或內部識別碼
- 分開：
  - 事件來源
  - 嚴重性
  - 路由通道
  - operator 行動
- 當中斷成本不明確時，預設為摘要優先
- 不要將每個事件廣播至每個通道
- 若真正的修復是更好的 issue 分流、hook 政策或專案流程，明確說明

## 事件 Pipeline

將通道視為：

1. **捕獲**事件
2. **分類**緊急性和所有者
3. **路由**至正確通道
4. **合併**重複和低訊號噪音
5. **附加**下一個 operator 行動

目標是更少、更好的通知。

## 預設嚴重性模型

| 等級 | 範例 | 預設處理 |
| --- | --- | --- |
| Critical | 損壞的預設分支 CI、安全 issue、阻塞的發布 | 立即中斷 |
| High | 請求審查、失敗的 PR、所有者阻塞的交接 | 當天警示 |
| Medium | issue 狀態變更、重要評論、待辦事項移動 | 摘要或佇列 |
| Low | 重複成功、例行噪音、冗餘生命週期標記 | 抑制或折疊 |

## 工作流程

### 1. 清查當前介面

列出：
- 事件來源
- 當前通道
- 現有發出警示的 hook/script
- 同一事件的重複路徑
- 重要事物未被呈現的靜默失敗情況

### 2. 決定什麼值得中斷

對每個事件族，回答：
- 誰需要知道？
- 他們多快需要知道？
- 這應該中斷、批次處理還是只記錄？

預設：
- 發布、CI、安全和所有者阻塞事件立即中斷
- 中等訊號更新使用摘要
- 遙測和低訊號生命週期標記僅記錄

### 3. 在新增通道前合併重複項

尋找：
- 同一 PR 事件出現在 GitHub、Linear 和本地日誌中
- 同一失敗的重複 hook 通知
- 應該被總結而非原始轉發的評論或狀態噪音

偏好：
- 一個規範摘要
- 一個所有者
- 一個主要通道
- 一個備用路徑

### 4. 設計 ECC 原生工作流程

對每個真實的通知需求，定義：
- **來源**
- **閘門**
- **形狀**：立即警示、摘要、佇列或僅儀表板
- **通道**
- **行動**

### 5. 返回以行動為導向的設計

結束時說明：
- 保留什麼
- 抑制什麼
- 合併什麼
- ECC 接下來應包裝什麼

## 輸出格式

```text
CURRENT SURFACE
- sources
- channels
- duplicates
- gaps

EVENT MODEL
- critical
- high
- medium
- low

ROUTING PLAN
- source -> channel
- why
- operator owner

CONSOLIDATION
- suppress
- merge
- canonical summaries

NEXT ECC MOVE
- skill / hook / agent / MCP
- exact workflow to build next
```

## 推薦規則

- 偏好一個強通道而非許多弱通道
- 偏好中低訊號更新使用摘要
- 當訊號應自動發出時偏好 hook
- 當工作是分流、路由和審查優先決策時偏好 operator skill
- 當根本原因是待辦事項/PR 協調而非警示時偏好 `project-flow-ops`

## 相關 Skill

- `workspace-surface-audit`
- `project-flow-ops`
- `github-ops`
- `knowledge-ops`
