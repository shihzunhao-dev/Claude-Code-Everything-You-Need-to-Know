---
name: healthcare-cdss-patterns
description: 臨床決策支援系統（CDSS）模式：藥物交互作用、NEWS2 評分。當用戶需要在醫療軟體中實作臨床決策支援邏輯，或設計用於患者安全的演算法時使用。
origin: ECC
---

# Healthcare CDSS Patterns

## 何時使用

- 實作藥物交互作用檢查邏輯
- 建立臨床評分系統（NEWS2、APACHE II 等）
- 設計基於規則的臨床警示
- 整合 CDS Hooks 標準到 EHR 系統
- 實作劑量計算和驗證邏輯

## 重要安全聲明

臨床決策支援系統直接影響患者安全。本 skill 中的程式碼模式**僅供教育和原型製作使用**。生產環境的醫療軟體必須：
- 由持有執照的醫療專業人員驗證
- 通過適當的監管批准（FDA、CE 標記等）
- 接受嚴格的臨床驗證測試

## NEWS2 評分（National Early Warning Score 2）

NEWS2 用於評估急性患者的病情惡化風險：

```python
from dataclasses import dataclass
from enum import IntEnum

class RiskLevel(IntEnum):
    LOW = 0
    LOW_MEDIUM = 1
    MEDIUM = 2
    HIGH = 3

@dataclass
class NEWS2Input:
    respiratory_rate: int      # 次/分鐘
    spo2: float               # 血氧飽和度 %
    supplemental_oxygen: bool  # 是否使用補充氧氣
    systolic_bp: int          # 收縮壓 mmHg
    heart_rate: int           # 心率 次/分鐘
    consciousness: str         # "A" | "CVPU"（Alert 或 CVPU）
    temperature: float         # 攝氏度

def calculate_news2(data: NEWS2Input) -> tuple[int, RiskLevel, str]:
    """
    計算 NEWS2 評分
    返回：(總分, 風險等級, 建議響應)
    """
    score = 0
    
    # 呼吸頻率評分
    rr = data.respiratory_rate
    if rr <= 8:       score += 3
    elif rr <= 11:    score += 1
    elif rr <= 20:    score += 0
    elif rr <= 24:    score += 2
    else:             score += 3
    
    # SpO2 評分（一般模式）
    spo2 = data.spo2
    if spo2 <= 91:    score += 3
    elif spo2 <= 93:  score += 2
    elif spo2 <= 95:  score += 1
    else:             score += 0
    
    # 補充氧氣
    if data.supplemental_oxygen:
        score += 2
    
    # 收縮壓評分
    sbp = data.systolic_bp
    if sbp <= 90:     score += 3
    elif sbp <= 100:  score += 2
    elif sbp <= 110:  score += 1
    elif sbp <= 219:  score += 0
    else:             score += 3
    
    # 心率評分
    hr = data.heart_rate
    if hr <= 40:      score += 3
    elif hr <= 50:    score += 1
    elif hr <= 90:    score += 0
    elif hr <= 110:   score += 1
    elif hr <= 130:   score += 2
    else:             score += 3
    
    # 意識評分
    if data.consciousness != "A":
        score += 3
    
    # 體溫評分
    temp = data.temperature
    if temp <= 35.0:  score += 3
    elif temp <= 36.0: score += 1
    elif temp <= 38.0: score += 0
    elif temp <= 39.0: score += 1
    else:             score += 2
    
    # 確定風險等級和響應
    if score == 0:
        risk = RiskLevel.LOW
        response = "常規監測（每 12 小時）"
    elif score <= 4:
        risk = RiskLevel.LOW
        response = "增加監測頻率（每 4-6 小時）"
    elif score == 5 or score == 6:
        risk = RiskLevel.MEDIUM
        response = "緊急評估，考慮提升護理級別"
    elif score >= 7:
        risk = RiskLevel.HIGH
        response = "緊急評估，可能需要 ICU/HDU 轉移"
    
    return score, risk, response
```

## 藥物交互作用檢查

```python
from typing import NamedTuple
import json

class InteractionSeverity(str):
    CONTRAINDICATED = "contraindicated"
    MAJOR = "major"
    MODERATE = "moderate"
    MINOR = "minor"

@dataclass
class DrugInteraction:
    drug1: str
    drug2: str
    severity: str
    description: str
    clinical_effect: str
    management: str

class DrugInteractionChecker:
    def __init__(self, interaction_database: dict):
        self.db = interaction_database
    
    def check_interactions(
        self, 
        medications: list[str]
    ) -> list[DrugInteraction]:
        """
        檢查藥物清單中所有可能的交互作用
        """
        interactions = []
        
        # 檢查所有藥物對
        for i in range(len(medications)):
            for j in range(i + 1, len(medications)):
                drug1 = medications[i].upper()
                drug2 = medications[j].upper()
                
                # 查詢資料庫（兩個方向）
                interaction_key = f"{drug1}:{drug2}"
                reverse_key = f"{drug2}:{drug1}"
                
                data = self.db.get(interaction_key) or self.db.get(reverse_key)
                
                if data:
                    interactions.append(DrugInteraction(
                        drug1=medications[i],
                        drug2=medications[j],
                        **data
                    ))
        
        # 按嚴重程度排序
        severity_order = {
            "contraindicated": 0,
            "major": 1,
            "moderate": 2,
            "minor": 3
        }
        
        return sorted(
            interactions,
            key=lambda x: severity_order.get(x.severity, 4)
        )
    
    def get_critical_alerts(
        self, 
        medications: list[str]
    ) -> list[DrugInteraction]:
        """只返回禁忌和重大交互作用"""
        all_interactions = self.check_interactions(medications)
        return [
            i for i in all_interactions 
            if i.severity in ("contraindicated", "major")
        ]
```

## CDS Hooks 整合

CDS Hooks 是 EHR 整合的業界標準：

```python
from fastapi import FastAPI, Request
from pydantic import BaseModel

app = FastAPI()

class CDSRequest(BaseModel):
    hookInstance: str
    hook: str
    context: dict
    prefetch: dict = {}

class CDSCard(BaseModel):
    summary: str
    detail: str
    indicator: str  # "info" | "warning" | "critical"
    source: dict
    suggestions: list[dict] = []
    links: list[dict] = []

@app.post("/cds-hooks/medication-prescribe")
async def medication_prescribe_hook(request: CDSRequest) -> dict:
    """
    在醫師開立處方時觸發
    """
    cards = []
    
    # 從上下文提取藥物
    current_medications = request.context.get("medications", [])
    new_medication = request.context.get("draftOrders", {})
    
    # 提取藥物名稱
    all_meds = [m["medicationCodeableConcept"]["text"] 
                for m in current_medications]
    
    if new_medication:
        new_med_name = new_medication.get("medicationCodeableConcept", {}).get("text")
        if new_med_name:
            all_meds.append(new_med_name)
    
    # 執行交互作用檢查
    checker = DrugInteractionChecker(interaction_db)
    critical = checker.get_critical_alerts(all_meds)
    
    for interaction in critical:
        indicator = "critical" if interaction.severity == "contraindicated" else "warning"
        
        cards.append(CDSCard(
            summary=f"藥物交互作用警示：{interaction.drug1} + {interaction.drug2}",
            detail=f"{interaction.description}\n\n臨床影響：{interaction.clinical_effect}",
            indicator=indicator,
            source={"label": "藥物交互作用資料庫", "url": "https://your-database.org"},
            suggestions=[
                {
                    "label": f"停用 {interaction.drug1}",
                    "actions": [{"type": "delete", "resource": {"type": "MedicationRequest"}}]
                }
            ] if interaction.severity == "contraindicated" else []
        ))
    
    return {"cards": [c.dict() for c in cards]}
```

## 安全設計原則

### 必須遵守的規則

```
1. 永遠不要自動執行臨床行動
   - CDSS 只建議，不執行
   - 最終決定必須由醫療專業人員做出

2. 審計所有臨床決策
   - 記錄哪些警示被觸發
   - 記錄醫師接受或覆蓋的決定

3. 透明的不確定性
   - 明確說明演算法的限制
   - 提供信賴度指標

4. 優雅降級
   - CDSS 失敗不應阻止護理
   - 系統錯誤時顯示適當警告

5. 臨床驗證
   - 每個演算法需要臨床文獻支持
   - 實作需要臨床醫師的審查
```
