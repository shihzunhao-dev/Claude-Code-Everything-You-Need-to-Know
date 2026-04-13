---
name: repo-scan
description: 跨技術棧原始碼資產稽核——分類每個檔案、偵測嵌入的第三方函式庫，並以互動式 HTML 報告提供每個模組的四級可執行判斷。
origin: community
---

# repo-scan

> 每個生態系統都有自己的套件管理器，但沒有任何工具能跨越 C++、Android、iOS 和 Web 告訴你：有多少程式碼是你自己的、哪些是第三方的、哪些是死重。

## 使用時機

- 接手大型遺留程式碼庫並需要結構性概覽
- 在大型重構之前——識別哪些是核心、哪些是重複、哪些是死程式碼
- 稽核直接嵌入原始碼（未在套件管理器中宣告）的第三方依賴
- 為 monorepo 重組準備架構決策記錄

## 安裝

```bash
# 只抓取固定的 commit 以確保可重現性
mkdir -p ~/.claude/skills/repo-scan
git init repo-scan
cd repo-scan
git remote add origin https://github.com/haibindev/repo-scan.git
git fetch --depth 1 origin 2742664
git checkout --detach FETCH_HEAD
cp -r . ~/.claude/skills/repo-scan
```

> 在安裝任何 agent skill 之前請先審查原始碼。

## 核心能力

| 能力 | 說明 |
|---|---|
| **跨技術棧掃描** | 一次掃描 C/C++、Java/Android、iOS（OC/Swift）、Web（TS/JS/Vue） |
| **檔案分類** | 每個檔案標記為專案程式碼、第三方或建置產物 |
| **函式庫偵測** | 50+ 個已知函式庫（FFmpeg、Boost、OpenSSL…）含版本擷取 |
| **四級判斷** | 核心資產 / 擷取合併 / 重建 / 棄用 |
| **HTML 報告** | 含向下展開導覽的互動式深色主題頁面 |
| **Monorepo 支援** | 含摘要與子專案報告的層次掃描 |

## 分析深度層級

| 層級 | 讀取的檔案 | 使用案例 |
|---|---|---|
| `fast` | 每個模組 1-2 個 | 大型目錄的快速清單 |
| `standard` | 每個模組 2-5 個 | 帶完整依賴與架構檢查的預設稽核 |
| `deep` | 每個模組 5-10 個 | 加入執行緒安全、記憶體管理、API 一致性 |
| `full` | 所有檔案 | 合併前的完整 review |

## 運作方式

1. **分類 repo 表面**：列舉檔案，然後將每個標記為專案程式碼、嵌入式第三方程式碼或建置產物。
2. **偵測嵌入的函式庫**：檢查目錄名稱、標頭、授權檔案和版本標記以識別捆綁的依賴及可能的版本。
3. **為每個模組評分**：依模組或子系統分組檔案，然後根據所有權、重複性和維護成本分配四個判斷之一。
4. **標出結構性風險**：指出死重產物、重複的包裝器、過時的 vendor 程式碼，以及應被擷取、重建或棄用的模組。
5. **產生報告**：回傳簡潔摘要加上互動式 HTML 輸出，含每個模組的向下展開功能，讓稽核可以非同步審查。

## 範例

在一個 50,000 個檔案的 C++ monorepo 上：
- 發現仍在生產環境中的 FFmpeg 2.x（2015 年版本）
- 發現相同的 SDK 包裝器重複 3 次
- 識別了 636 MB 的已提交 Debug/ipch/obj 建置產物
- 分類：3 MB 專案程式碼 vs 596 MB 第三方

## 最佳實踐

- 首次稽核從 `standard` 深度開始
- 對有 100+ 個模組的 monorepo 使用 `fast` 以快速取得清單
- 在被標記為需要重構的模組上漸進式執行 `deep`
- 審查跨模組分析以偵測子專案間的重複

## 連結

- [GitHub Repository](https://github.com/haibindev/repo-scan)
