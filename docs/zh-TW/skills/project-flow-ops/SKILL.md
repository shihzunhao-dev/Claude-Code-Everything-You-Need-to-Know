---
name: project-flow-ops
description: 透過分類 issue 和 pull request、連結進行中的工作，並保持 GitHub 作為公開來源、Linear 作為內部執行層，來操作 GitHub 與 Linear 之間的執行流程。當使用者需要 backlog 控管、PR 分類或 GitHub 到 Linear 的協調時使用。
origin: ECC
---

# Project Flow Ops

此 skill 將零散的 GitHub issue、PR 與 Linear 任務整合成單一執行流程。

當問題是協調而非撰寫程式碼時使用。

## 使用時機

- 分類開放的 PR 或 issue backlog
- 決定哪些屬於 Linear，哪些應僅保留在 GitHub
- 將進行中的 GitHub 工作連結到內部執行 lane
- 將 PR 分類為合併、移植/重建、關閉或暫停
- 稽核 review 評論、CI 失敗或過期 issue 是否阻礙執行

## 運作模型

- **GitHub** 是公開與社群的真實來源
- **Linear** 是進行中排程工作的內部執行真實來源
- 並非每個 GitHub issue 都需要建立 Linear issue
- 僅在工作符合以下條件時，才建立或更新 Linear：
  - 進行中
  - 已委派
  - 已排程
  - 跨功能
  - 重要到值得內部追蹤

## 核心工作流程

### 1. 先讀取公開表面

收集：

- GitHub issue 或 PR 狀態
- 作者與分支狀態
- review 評論
- CI 狀態
- 連結的 issue

### 2. 分類工作

每個項目應歸入以下其中一種狀態：

| 狀態 | 意義 |
|-------|---------|
| Merge（合併） | 自成一體、符合政策、準備好 |
| Port/Rebuild（移植/重建） | 有用的想法，但應在 ECC 內手動重新落地 |
| Close（關閉） | 方向錯誤、過期、不安全或重複 |
| Park（暫停） | 潛在有用，但目前未排程 |

### 3. 決定是否需要 Linear

僅在以下情況才建立或更新 Linear：

- 執行已積極規劃
- 涉及多個 repo 或工作流
- 工作需要內部所有權或排序
- issue 是較大計畫 lane 的一部分

不要機械式地鏡射所有內容。

### 4. 保持兩個系統一致

當工作進行中時：

- GitHub issue/PR 應公開說明正在發生的事
- Linear 應在內部追蹤負責人、優先順序與執行 lane

當工作發佈或被拒絕時：

- 將公開解決方案貼回 GitHub
- 相應標記 Linear 任務

## Review 規則

- 永遠不要僅憑標題、摘要或信任來合併；使用完整 diff
- 外部來源的功能若有價值但不自成一體，應在 ECC 內重建
- CI 紅燈表示分類並修復或封鎖；不要假裝已準備好合併
- 如果真正的阻礙是產品方向，請直說，而不是藏在工具後面

## 輸出格式

回傳：

```text
PUBLIC STATUS（公開狀態）
- issue / PR 狀態
- CI / review 狀態

CLASSIFICATION（分類）
- merge / port-rebuild / close / park
- 一段理由說明

LINEAR ACTION（Linear 行動）
- create / update / no Linear item needed
- 如適用，說明 project / lane

NEXT OPERATOR ACTION（下一步操作員行動）
- 確切的下一步
```

## 良好使用案例

- "稽核開放的 PR backlog，告訴我哪些要合併、哪些要重建"
- "將 GitHub issue 對應到我們的 ECC 1.x 和 ECC 2.0 計畫 lane"
- "確認這是否需要 Linear issue 或應僅保留在 GitHub"
