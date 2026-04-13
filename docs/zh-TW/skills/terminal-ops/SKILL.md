---
name: terminal-ops
description: ECC 的證據優先 repo 執行工作流程。當使用者想要執行指令、檢查 repo、除錯 CI 失敗，或推送含確切執行和驗證證明的小範圍修復時使用。
origin: ECC
---

# Terminal Ops

當使用者想要真實的 repo 執行時使用：執行指令、檢查 git 狀態、除錯 CI 或建置、進行小範圍修復，並精確回報變更和驗證的內容。

此 skill 刻意比一般編碼指導更窄。它是證據優先 terminal 執行的 operator 工作流程。

## Skill 技術棧

在工作流程中，適時引入這些 ECC 原生 skill：

- `verification-loop`：變更後的確切驗證步驟
- `tdd-workflow`：當正確的修復需要回歸測試覆蓋時
- `security-review`：當涉及密鑰、auth 或外部輸入時
- `github-ops`：當任務依賴 CI 執行、PR 狀態或發布狀態時
- `knowledge-ops`：當驗證的結果需要擷取至持久 context 時

## 使用時機

- 使用者說「fix」、「debug」、「run this」、「check the repo」或「push it」
- 任務依賴指令輸出、git 狀態、測試結果或已驗證的本地修復
- 答案必須區分本地已變更、本地已驗證、已 commit 和已推送

## 防護規則

- 編輯前先檢查
- 若使用者只要求稽核/審查，保持唯讀
- 偏好 repo 本地的 script 和 helper，而非即興的臨時包裝器
- 在重新執行驗證指令之前不聲稱已修復
- 除非分支實際移至上游，否則不聲稱已推送

## 工作流程

### 1. 解析工作表面

確定：

- 確切的 repo 路徑
- 分支
- 本地 diff 狀態
- 請求的模式：
  - inspect
  - fix
  - verify
  - push

### 2. 先讀取失敗的表面

在變更任何內容之前：

- 檢查錯誤
- 檢查檔案或測試
- 檢查 git 狀態
- 在盲目重新讀取之前使用任何已提供的日誌或 context

### 3. 保持修復範圍窄

一次解決一個主要失敗：

- 先使用最小的有用驗證指令
- 只有在解決本地失敗後才升級至更大的 build/test 流程
- 若指令持續以相同方式失敗，停止廣泛重試並縮小範圍

### 4. 回報確切的執行狀態

使用確切的狀態詞：

- inspected（已檢查）
- changed locally（本地已變更）
- verified locally（本地已驗證）
- committed（已 commit）
- pushed（已推送）
- blocked（已阻止）

## 輸出格式

```text
SURFACE
- repo
- branch
- requested mode

EVIDENCE
- failing command / diff / test

ACTION
- what changed

STATUS
- inspected / changed locally / verified locally / committed / pushed / blocked
```

## 陷阱

- 當可以讀取即時 repo 狀態時，不要從過時的記憶工作
- 不要將小範圍修復擴大為 repo 範圍的大改動
- 不要使用破壞性 git 指令
- 不要忽略不相關的本地工作

## 驗證

- 回應命名驗證指令或測試
- git 相關工作命名 repo 路徑和分支
- 任何推送聲明包含目標分支和確切結果
