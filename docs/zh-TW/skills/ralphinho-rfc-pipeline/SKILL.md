---
name: ralphinho-rfc-pipeline
description: RFC 驅動的多 agent DAG 執行模式，含品質關卡、合併佇列與工作單元協調。
origin: ECC
---

# Ralphinho RFC Pipeline

靈感來自 [humanplane](https://github.com/humanplane) 風格的 RFC 分解模式與多單元協調工作流程。

當功能太大、無法由單一 agent 一次完成，必須拆分為可獨立驗證的工作單元時，使用此 skill。

## Pipeline 階段

1. RFC 接收
2. DAG 分解
3. 單元指派
4. 單元實作
5. 單元驗證
6. 合併佇列與整合
7. 最終系統驗證

## 工作單元規格範本

每個工作單元應包含：
- `id`
- `depends_on`
- `scope`
- `acceptance_tests`
- `risk_level`
- `rollback_plan`

## 複雜度層級

- Tier 1：隔離的檔案編輯、確定性測試
- Tier 2：多檔案行為變更、中度整合風險
- Tier 3：schema/auth/效能/安全性變更

## 每個單元的品質 Pipeline

1. 研究
2. 實作計畫
3. 實作
4. 測試
5. review
6. 合併準備報告

## 合併佇列規則

- 永遠不要合併有未解決依賴失敗的單元。
- 永遠在最新整合分支上 rebase 單元分支。
- 每次排隊合併後重新執行整合測試。

## 復原

若單元卡住：
- 從作業佇列移出
- 快照調查結果
- 重新產生縮小的單元範圍
- 以更新的限制條件重試

## 輸出

- RFC 執行記錄
- 單元計分卡
- 依賴關係圖快照
- 整合風險摘要
