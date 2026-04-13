---
name: automation-audit-ops
description: ECC 的證據優先自動化清單和重疊審計工作流程。當用戶想知道哪些作業、hook、connector、MCP 伺服器或包裝器在運行、損壞、冗餘或缺失時使用，並在修復任何內容之前使用。
origin: ECC
---

# 自動化審計運營

當用戶詢問哪些自動化正在運行、哪些作業損壞、哪里存在重疊，或者哪些工具和 connector 實際上在做有用的工作時使用。

這是一個審計優先的操作者 skill。工作是在重寫任何內容之前產生有證據支撐的清單和保留/合併/刪除/下一步修復建議集。

## Skill 技術棧

在相關時將這些 ECC 原生 skill 引入工作流程：

- `workspace-surface-audit` 用於 connector、MCP、hook 和應用清單
- `knowledge-ops` 當審計需要將實時存放庫真實情況與持久 context 對比時
- `github-ops` 當答案取決於 CI、排程工作流程、問題或 PR 自動化時
- `ecc-tools-cost-audit` 當真正的問題是兄弟應用存放庫中的 webhook 扇出、排隊作業或計費消耗時
- `research-ops` 當本地清單必須與當前平台支援或公開文件比較時
- `verification-loop` 用於証明修復後的狀態，而不是依賴假設的恢復

## 何時使用

- 用戶詢問「我有哪些自動化」、「什麼在運行」、「什麼損壞了」或「什麼重疊了」
- 任務跨越 cron 作業、GitHub Actions、本地 hook、MCP 伺服器、connector、包裝器或應用整合
- 用戶想知道哪些從另一個 agent 系統移植過來，哪些仍需在 ECC 內重建
- 工作空間積累了多種做同一件事的方式，用戶想要一個規範通道

## 護欄

- 除非用戶明確要求修復，否則從只讀開始
- 分開區分：
  - 已設定
  - 已驗證
  - 最近已確認
  - 陳舊或損壞
  - 完全缺失
- 不要僅因為 skill 或 config 引用了工具就聲稱它在運行
- 在證據表存在之前不要合併或刪除重疊的介面

## 工作流程

### 1. 清點真實介面

在推測之前讀取當前的實時介面：

- 存放庫 hook 和本地 hook 腳本
- GitHub Actions 和排程工作流程
- MCP config 和啟用的伺服器
- Connector 或應用支援的整合
- 包裝腳本和存放庫特定的自動化入口點

按介面分組：

- 本地執行時
- 存放庫 CI/自動化
- 已連接的外部系統
- 訊息傳遞/通知
- 計費/客戶操作
- 研究/監控

### 2. 按實時狀態分類每個項目

對於每個已找到的自動化，標記：

- 已設定
- 已驗證
- 最近已確認
- 陳舊或損壞
- 缺失

然後分類問題類型：

- 主動損壞
- 身份驗證中斷
- 陳舊狀態
- 重疊或冗餘
- 缺失能力

### 3. 追蹤證據路徑

用具體來源支撐每個重要聲明：

- 檔案路徑
- 工作流程執行
- Hook 日誌
- Config 條目
- 最近的命令輸出
- 確切的失敗特徵

如果當前狀態模糊，直接說出來，而不是假裝審計已完成。

### 4. 以保留/合併/刪除/下一步修復結束

對每個重疊或可疑的介面，回傳一個決定：

- 保留
- 合併
- 刪除
- 下一步修復

價值在於將嘈雜的自動化折疊成一個規範的 ECC 通道，而不是保留每個歷史路徑。

## 輸出格式

```text
CURRENT SURFACE
- automation
- source
- live state
- proof

FINDINGS
- active breakage
- overlap
- stale status
- missing capability

RECOMMENDATION
- keep
- merge
- cut
- fix next

NEXT ECC MOVE
- exact skill / hook / workflow / app lane to strengthen
```

## 陷阱

- 當可以讀取實時清單時不要從記憶中回答
- 不要將「存在於 config 中」視為「正在工作」
- 在命名損壞的高信號路徑之前，不要修復低價值的冗餘
- 如果用戶先要求清單，不要把任務擴大成存放庫重寫

## 驗證

- 重要聲明引用實時證據路徑
- 每個已找到的自動化都標有清晰的實時狀態類別
- 最終建議區分保留/合併/刪除/下一步修復
