---
name: social-graph-ranker
description: 跨 X 和 LinkedIn 的加權社交圖排名，用於暖介紹發現、橋樑評分和網路缺口分析。當使用者需要可重複使用的圖排名引擎本身，而非建構在其上的更廣泛外展或網路維護工作流程時使用。
origin: ECC
---

# Social Graph Ranker

用於網路感知外展的標準加權圖排名層。

以下情況使用此 skill：

- 依介紹價值對現有共同關係或連結排名
- 對目標清單繪製暖路徑
- 測量跨第一和第二階連結的橋樑價值
- 決定哪些目標值得暖介紹，哪些值得直接冷外展
- 獨立於 `lead-intelligence` 或 `connections-optimizer` 理解圖數學

## 何時獨立使用

以下情況選擇此 skill（使用者主要需要排名引擎）：

- 「我的網路中誰最適合介紹我？」
- 「依誰能幫我接觸這些人來排名我的共同關係」
- 「將我的圖對應至此 ICP」
- 「給我看橋樑數學」

以下情況**不要**單獨使用：

- 使用者真正想要完整的潛在客戶生成和外展排程 → 使用 `lead-intelligence`
- 修剪、重新平衡和擴展網路 → 使用 `connections-optimizer`

## 輸入

收集或推斷：

- 目標人員、公司或 ICP 定義
- 使用者在 X、LinkedIn 或兩者的當前圖
- 加權優先順序，如角色、產業、地域和回應性
- 遍歷深度和衰減容忍度

## 核心模型

給定：

- `T` = 加權目標集合
- `M` = 你當前的共同關係/直接連結
- `d(m, t)` = 共同關係 `m` 到目標 `t` 的最短跳數距離
- `w(t)` = 來自訊號評分的目標權重

基礎橋樑分數：

```text
B(m) = Σ_{t ∈ T} w(t) · λ^(d(m,t) - 1)
```

其中：

- `λ` 是衰減因子，通常為 `0.5`
- 直接路徑貢獻完整值
- 每個額外跳數將貢獻減半

第二階擴展：

```text
B_ext(m) = B(m) + α · Σ_{m' ∈ N(m) \ M} Σ_{t ∈ T} w(t) · λ^(d(m',t))
```

回應調整後的最終排名：

```text
R(m) = B_ext(m) · (1 + β · engagement(m))
```

解讀：

- Tier 1：高 `R(m)` 且直接橋樑路徑 → 暖介紹請求
- Tier 2：中等 `R(m)` 且一跳橋樑路徑 → 條件性介紹請求
- Tier 3：低 `R(m)` 或無可行橋樑 → 直接外展或補充缺口

## 評分訊號

在圖遍歷前以對當前優先集合重要的因素加權目標：

- 角色或職稱對齊
- 公司或產業適配
- 當前活動和近期性
- 地域相關性
- 影響力或觸達範圍
- 回應可能性

遍歷後以以下因素加權共同關係：

- 進入目標集合的加權路徑數量
- 這些路徑的直接性
- 回應性或先前互動歷史
- 建立介紹的情境適配

## 工作流程

1. 建立加權目標集合。
2. 從 X、LinkedIn 或兩者提取使用者的圖。
3. 計算直接橋樑分數。
4. 擴展評分最高的共同關係的第二階候選人。
5. 依 `R(m)` 排名。
6. 返回：
   - 最佳暖介紹請求
   - 條件性橋樑路徑
   - 無暖路徑存在的圖缺口

## 輸出格式

```text
SOCIAL GRAPH RANKING
====================

Priority Set:
Platforms:
Decay Model:

Top Bridges
- mutual / connection
  base_score:
  extended_score:
  best_targets:
  path_summary:
  recommended_action:

Conditional Paths
- mutual / connection
  reason:
  extra hop cost:

No Warm Path
- target
  recommendation: direct outreach / fill graph gap
```

## 相關 Skill

- `lead-intelligence` 在更廣泛的目標發現和外展 pipeline 中使用此排名模型
- `connections-optimizer` 在決定保留、修剪或新增誰時使用相同的橋樑邏輯
- `brand-voice` 應在起草任何介紹請求或直接外展前執行
- `x-api` 提供 X 圖存取和選擇性執行路徑
