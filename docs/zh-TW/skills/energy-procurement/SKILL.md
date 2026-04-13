---
name: energy-procurement
description: 電力/天然氣採購、PPA 評估、需量電費管理。當用戶需要分析能源合約、評估可再生能源採購，或最佳化電力費用時使用。
origin: ECC
---

# Energy Procurement

## 何時使用

- 分析電力或天然氣採購選項
- 評估電力購售協議（PPA）合約
- 最佳化需量電費以降低電費
- 比較零售電力供應商的報價
- 建立能源預算和成本預測
- 評估可再生能源認證（REC）策略

## 電力市場結構

### 費率結構

```
電費組成：
├── 電能費（Energy Charge）— 按用電量（kWh）計費
├── 需量費（Demand Charge）— 按峰值需求（kW）計費
├── 基本費（Basic Service Fee）— 固定月費
├── 輸配費（Transmission & Distribution）
└── 稅費與附加費
```

### 費率類型比較

| 費率類型 | 適用情境 | 優點 | 缺點 |
|---------|---------|------|------|
| 固定費率 | 中小企業 | 可預測性高 | 無法受益於市場低點 |
| 指數費率 | 有用電彈性的企業 | 市場低時可省錢 | 價格波動風險 |
| 時間電價（TOU） | 可調整用電時間者 | 離峰用電省費 | 需要行為改變 |
| 實時定價（RTP） | 大型用電戶 | 最大靈活性 | 高風險 |

## 需量電費管理

需量費通常佔商業電費的 30-50%，是優化重點：

### 需量計算

```python
from dataclasses import dataclass
from typing import List
import statistics

@dataclass
class IntervalData:
    timestamp: str
    demand_kw: float

def calculate_billing_demand(
    interval_data: List[IntervalData],
    billing_period_minutes: int = 15
) -> dict:
    """
    計算帳單需量
    - 大多數公用事業使用 15 分鐘平均最高需量
    """
    demands = [d.demand_kw for d in interval_data]
    
    # 月峰值需量（帳單基礎）
    peak_demand = max(demands)
    
    # 平均需量
    avg_demand = statistics.mean(demands)
    
    # 需量因數（反映用電效率）
    load_factor = (avg_demand / peak_demand) * 100 if peak_demand > 0 else 0
    
    return {
        "peak_demand_kw": round(peak_demand, 1),
        "average_demand_kw": round(avg_demand, 1),
        "load_factor_percent": round(load_factor, 1),
        "billing_demand_kw": peak_demand  # 簡化，實際可能有最低需量要求
    }

def estimate_demand_charge_savings(
    current_peak_kw: float,
    target_peak_kw: float,
    demand_rate_per_kw: float,
    months: int = 12
) -> dict:
    """估算需量電費節省"""
    reduction_kw = current_peak_kw - target_peak_kw
    monthly_savings = reduction_kw * demand_rate_per_kw
    annual_savings = monthly_savings * months
    
    return {
        "reduction_kw": reduction_kw,
        "monthly_savings": monthly_savings,
        "annual_savings": annual_savings,
        "roi_simple_payback_months": None  # 需要加入投資成本
    }
```

### 需量削峰策略

```
策略 1：負載轉移
- 將高耗能設備（HVAC、壓縮機）移至離峰時段
- 預冷/預熱建築以減少峰值時段負載
- 預計節省：10-25%

策略 2：電池儲能系統（BESS）
- 離峰充電，峰值放電
- 投資金額：$300-800/kWh
- 回收期：4-8 年（視需量費率而定）

策略 3：需量響應（DR）
- 參與電網需量響應計畫
- 在高需求時段主動降低用電
- 可獲得電力公司補貼或付款

策略 4：分散式能源（DER）
- 安裝太陽能 + 儲能
- 峰值時段自發自用
- 可能的激勵措施：ITC、MACRS 折舊
```

## PPA（電力購售協議）評估

### PPA 基本結構

```
電力購售協議（PPA）
├── 固定價格 PPA — 整個合約期固定電價
├── 差價合約（CfD）— 與現貨市場掛鉤，差額結算
└── 虛擬 PPA（VPPA）— 財務合約，不涉及實體電力交付
```

### PPA 財務模型

```python
from decimal import Decimal
import numpy as np

def evaluate_ppa(
    system_capacity_mw: float,
    capacity_factor: float,        # 通常太陽能 0.15-0.25，風能 0.25-0.45
    ppa_price_per_mwh: float,      # 合約電價（$/MWh）
    market_price_per_mwh: float,   # 當前市場電價（$/MWh）
    escalation_rate: float,        # 年漲價率（%）
    term_years: int,
    discount_rate: float           # 折現率（%）
) -> dict:
    """
    評估 PPA 的財務可行性
    """
    annual_generation_mwh = system_capacity_mw * 8760 * capacity_factor
    
    npv_savings = 0
    cumulative_savings = []
    
    for year in range(1, term_years + 1):
        # 市場電價假設按 2% 年增長
        market_price_year = market_price_per_mwh * (1.02 ** year)
        # PPA 電價按合約漲幅增長
        ppa_price_year = ppa_price_per_mwh * ((1 + escalation_rate / 100) ** year)
        
        annual_saving = (market_price_year - ppa_price_year) * annual_generation_mwh
        
        # 折現到現值
        pv_saving = annual_saving / ((1 + discount_rate / 100) ** year)
        npv_savings += pv_saving
        cumulative_savings.append(npv_savings)
    
    # 找到回收期
    payback_year = None
    for i, cum_saving in enumerate(cumulative_savings):
        if cum_saving > 0:
            payback_year = i + 1
            break
    
    return {
        "annual_generation_mwh": round(annual_generation_mwh, 0),
        "npv_savings": round(npv_savings, 0),
        "payback_year": payback_year,
        "year1_savings": round(
            (market_price_per_mwh - ppa_price_per_mwh) * annual_generation_mwh, 0
        ),
        "favorable": npv_savings > 0,
        "recommendation": "PROCEED" if npv_savings > 0 and payback_year and payback_year <= 7 else "REVIEW"
    }
```

### PPA 合約關鍵條款

```
審查清單（PPA 合約談判）：

定價條款：
□ 固定電價與浮動電價的選擇
□ 年漲價率（通常 0-3%）
□ 最低購電量保證（若有）

運營條款：
□ 系統可用率保證（通常 ≥ 95%）
□ 維護責任歸屬
□ 效能差異補償機制

財務條款：
□ 合約期限（通常 10-25 年）
□ 提前終止條款和罰款
□ 反擔保（若開發商破產）

可再生能源屬性：
□ REC（可再生能源憑證）歸屬
□ 碳抵減計算方式
□ 綠色標籤與報告權

風險條款：
□ 不可抗力條款
□ 監管變化的風險分配
□ 稅務優惠歸屬（ITC/PTC）
```

## 供應商評標框架

```python
def score_energy_supplier(
    supplier_name: str,
    criteria: dict,
    weights: dict
) -> float:
    """
    多標準決策分析（MCDA）評分
    criteria: 各標準得分（0-10）
    weights: 各標準權重（加總應為 1.0）
    """
    total_score = 0
    for criterion, score in criteria.items():
        weight = weights.get(criterion, 0)
        total_score += score * weight
    return round(total_score, 2)

# 使用範例
suppliers = [
    {
        "name": "Supplier A",
        "criteria": {
            "price_competitiveness": 8,
            "price_stability": 7,
            "financial_stability": 9,
            "contract_flexibility": 6,
            "green_credentials": 9,
            "customer_service": 8
        }
    }
]

weights = {
    "price_competitiveness": 0.30,
    "price_stability": 0.20,
    "financial_stability": 0.15,
    "contract_flexibility": 0.15,
    "green_credentials": 0.10,
    "customer_service": 0.10
}
```

## 能源採購報告格式

```
ENERGY PROCUREMENT ANALYSIS

分析日期：[日期]
設施：[設施名稱/地址]
分析期間：[開始] ~ [結束]

當前狀況：
- 年用電量：X MWh
- 年電費：$X
- 平均電費：$X.XX/kWh
- 峰值需量：X kW
- 需量費佔比：X%

節省機會：

1. 需量管理（潛在節省 $X/年）：
   - 最高需量：X kW（發生於：[時間/設備]）
   - 削峰策略：[具體建議]

2. 費率最佳化（潛在節省 $X/年）：
   - 當前費率：[費率名稱]
   - 建議費率：[費率名稱]
   - 原因：[分析]

3. 替代採購（若適用）：
   - PPA 評估：[結果摘要]
   - NPV 節省：$X
   - 建議：[PROCEED/REVIEW/DECLINE]

下一步行動：
1. [優先級最高的行動]
2. [...]
```
