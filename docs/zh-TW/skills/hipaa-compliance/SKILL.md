---
name: hipaa-compliance
description: 醫療隱私和安全工作的 HIPAA 專用入口點。當任務明確涉及 HIPAA、PHI 處理、涵蓋實體、BAA、違規態勢或美國醫療合規要求時使用。
origin: ECC direct-port adaptation
version: "1.0.0"
---

# HIPAA Compliance

當任務明確關於美國醫療合規時，使用此 skill 作為 HIPAA 專用入口點。此 skill 刻意保持精簡和規範：

- `healthcare-phi-compliance` 仍然是 PHI/PII 處理、資料分類、審計記錄、加密和洩露預防的主要實作 skill。
- `healthcare-reviewer` 仍然是當程式碼、架構或產品行為需要醫療意識二次審查時的專門審查者。
- `security-review` 仍然適用於一般認證、輸入處理、密鑰、API 和部署強化。

## 何時使用

- 請求明確提及 HIPAA、PHI、涵蓋實體、業務合夥人或 BAA
- 建立或審查儲存、處理、匯出或傳輸 PHI 的美國醫療軟體
- 評估日誌記錄、分析、LLM prompt、儲存或支援工作流程是否造成 HIPAA 風險
- 設計患者面向或臨床面向的系統，其中最小必要存取和可審計性很重要

## 運作方式

將 HIPAA 視為覆蓋在更廣泛醫療隱私 skill 之上的疊加層：

1. 從 `healthcare-phi-compliance` 開始獲取具體的實作規則。
2. 套用 HIPAA 特定的決策閘道：
   - 這個資料是 PHI 嗎？
   - 這個參與者是涵蓋實體還是業務合夥人？
   - 供應商或模型提供者在接觸資料之前是否需要 BAA？
   - 存取是否限制在最小必要範圍內？
   - 讀取/寫入/匯出事件是否可審計？
3. 如果任務影響患者安全、臨床工作流程或受監管的生產架構，升級至 `healthcare-reviewer`。

## HIPAA 特定防護措施

- 永遠不要將 PHI 放在日誌、分析事件、崩潰報告、prompt 或客戶可見的錯誤字串中。
- 永遠不要在 URL、瀏覽器儲存、截圖或複製的示例資料中暴露 PHI。
- 要求對 PHI 讀取和寫入進行認證存取、範圍授權和審計軌跡。
- 在 BAA 狀態和資料邊界明確之前，將第三方 SaaS、可觀測性、支援工具和 LLM 提供者視為預設封鎖。
- 遵循最小必要存取原則：正確的使用者應該只看到任務所需的最小 PHI 切片。
- 優先使用不透明的內部 ID，而非姓名、MRN、電話號碼、地址或其他識別符。

## 範例

### 範例 1：以 HIPAA 為框架的產品請求

用戶請求：

> 為我們的臨床醫師 dashboard 添加 AI 生成的就診摘要。我們服務美國診所，需要保持 HIPAA 合規。

回應模式：

- 啟用 `hipaa-compliance`
- 使用 `healthcare-phi-compliance` 審查 PHI 移動、記錄、儲存和 prompt 邊界
- 在發送任何 PHI 之前，驗證摘要提供者是否受 BAA 覆蓋
- 如果摘要影響臨床決策，升級至 `healthcare-reviewer`

### 範例 2：供應商/工具決策

用戶請求：

> 我們可以將支援記錄和患者訊息發送到我們的分析堆疊嗎？

回應模式：

- 假設這些訊息可能包含 PHI
- 除非分析供應商已獲批准用於 HIPAA 受限工作負載且資料路徑最小化，否則阻止此設計
- 在可能時需要去識別化或非 PHI 事件模型

## 相關 Skills

- `healthcare-phi-compliance`
- `healthcare-reviewer`
- `healthcare-emr-patterns`
- `healthcare-eval-harness`
- `security-review`
