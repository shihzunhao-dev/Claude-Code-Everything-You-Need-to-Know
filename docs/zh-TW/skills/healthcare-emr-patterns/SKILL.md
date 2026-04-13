---
name: healthcare-emr-patterns
description: EMR/EHR 開發模式與就診工作流程。當用戶需要建立或整合電子病歷系統、實作 HL7 FHIR 標準，或設計臨床工作流程時使用。
origin: ECC
---

# Healthcare EMR Patterns

## 何時使用

- 設計或實作電子病歷（EMR/EHR）系統
- 整合 HL7 FHIR R4 API
- 實作患者就診工作流程
- 設計臨床資料模型
- 建立與外部醫療系統的互操作性

## HL7 FHIR 資源模型

FHIR（Fast Healthcare Interoperability Resources）是醫療資料交換的國際標準：

### 核心資源類型

```python
from pydantic import BaseModel, Field
from datetime import datetime, date
from typing import Optional, List
from enum import Enum

class HumanName(BaseModel):
    use: Optional[str] = None  # official | usual | nickname | maiden
    family: str
    given: List[str] = []
    
    def display(self) -> str:
        return f"{' '.join(self.given)} {self.family}".strip()

class Address(BaseModel):
    use: Optional[str] = None  # home | work | temp | old
    line: List[str] = []
    city: Optional[str] = None
    state: Optional[str] = None
    postalCode: Optional[str] = None
    country: Optional[str] = None

class ContactPoint(BaseModel):
    system: str  # phone | fax | email | url
    value: str
    use: Optional[str] = None  # home | work | mobile

class Identifier(BaseModel):
    system: str   # 識別碼命名空間（如 MRN 的系統 URL）
    value: str
    use: Optional[str] = None

class Patient(BaseModel):
    """FHIR Patient 資源"""
    resourceType: str = "Patient"
    id: Optional[str] = None
    identifier: List[Identifier] = []
    name: List[HumanName] = []
    birthDate: Optional[date] = None
    gender: Optional[str] = None  # male | female | other | unknown
    address: List[Address] = []
    telecom: List[ContactPoint] = []
    active: bool = True
    
    def get_mrn(self) -> Optional[str]:
        """取得病歷號（MRN）"""
        for id in self.identifier:
            if "mrn" in id.system.lower():
                return id.value
        return None
    
    def primary_name(self) -> Optional[str]:
        for name in self.name:
            if name.use == "official":
                return name.display()
        return self.name[0].display() if self.name else None
```

### 就診（Encounter）資源

```python
class Encounter(BaseModel):
    """FHIR Encounter 資源 - 代表一次醫療接觸"""
    resourceType: str = "Encounter"
    id: Optional[str] = None
    status: str  # planned | arrived | triaged | in-progress | finished | cancelled
    class_: Optional[dict] = Field(None, alias="class")
    type: List[dict] = []
    subject: dict  # 患者參考
    participant: List[dict] = []  # 參與的醫療人員
    period: Optional[dict] = None
    diagnosis: List[dict] = []
    serviceProvider: Optional[dict] = None  # 醫療機構

class EncounterStatus(str, Enum):
    PLANNED = "planned"
    ARRIVED = "arrived"
    TRIAGED = "triaged"
    IN_PROGRESS = "in-progress"
    FINISHED = "finished"
    CANCELLED = "cancelled"
```

## FHIR API 整合

```python
import httpx
from typing import AsyncGenerator

class FHIRClient:
    def __init__(self, base_url: str, token: str):
        self.base_url = base_url.rstrip('/')
        self.headers = {
            "Authorization": f"Bearer {token}",
            "Content-Type": "application/fhir+json",
            "Accept": "application/fhir+json"
        }
        self.client = httpx.AsyncClient(headers=self.headers, timeout=30.0)
    
    async def get_patient(self, patient_id: str) -> Patient:
        response = await self.client.get(f"{self.base_url}/Patient/{patient_id}")
        response.raise_for_status()
        return Patient(**response.json())
    
    async def search_patients(
        self, 
        family: str = None, 
        given: str = None,
        birthdate: str = None,
        identifier: str = None
    ) -> list[Patient]:
        params = {}
        if family: params["family"] = family
        if given: params["given"] = given
        if birthdate: params["birthdate"] = birthdate
        if identifier: params["identifier"] = identifier
        
        response = await self.client.get(
            f"{self.base_url}/Patient",
            params=params
        )
        response.raise_for_status()
        bundle = response.json()
        
        return [
            Patient(**entry["resource"]) 
            for entry in bundle.get("entry", [])
        ]
    
    async def get_patient_encounters(
        self, 
        patient_id: str,
        status: str = None
    ) -> list[Encounter]:
        params = {"subject": f"Patient/{patient_id}"}
        if status:
            params["status"] = status
        
        response = await self.client.get(
            f"{self.base_url}/Encounter",
            params=params
        )
        response.raise_for_status()
        bundle = response.json()
        
        return [
            Encounter(**entry["resource"]) 
            for entry in bundle.get("entry", [])
        ]
    
    async def create_encounter(self, encounter: Encounter) -> Encounter:
        response = await self.client.post(
            f"{self.base_url}/Encounter",
            json=encounter.dict(exclude_none=True, by_alias=True)
        )
        response.raise_for_status()
        return Encounter(**response.json())
```

## 就診工作流程

### 典型的門診工作流程

```python
class EncounterWorkflow:
    def __init__(self, fhir_client: FHIRClient, audit_logger):
        self.fhir = fhir_client
        self.audit = audit_logger
    
    async def schedule_appointment(
        self,
        patient_id: str,
        provider_id: str,
        appointment_time: datetime,
        reason: str
    ) -> dict:
        """排程預約"""
        appointment = {
            "resourceType": "Appointment",
            "status": "booked",
            "participant": [
                {"actor": {"reference": f"Patient/{patient_id}"}, "status": "accepted"},
                {"actor": {"reference": f"Practitioner/{provider_id}"}, "status": "accepted"}
            ],
            "start": appointment_time.isoformat(),
            "end": (appointment_time + timedelta(hours=1)).isoformat(),
            "reasonCode": [{"text": reason}]
        }
        
        result = await self.fhir.create_resource("Appointment", appointment)
        await self.audit.log("appointment.created", {
            "patient_id": patient_id,
            "provider_id": provider_id,
            "time": appointment_time.isoformat()
        })
        return result
    
    async def start_encounter(
        self, 
        patient_id: str, 
        provider_id: str,
        encounter_type: str
    ) -> Encounter:
        """開始就診"""
        encounter = Encounter(
            status="in-progress",
            subject={"reference": f"Patient/{patient_id}"},
            participant=[{
                "individual": {"reference": f"Practitioner/{provider_id}"}
            }],
            period={"start": datetime.utcnow().isoformat()}
        )
        
        created = await self.fhir.create_encounter(encounter)
        await self.audit.log("encounter.started", {
            "encounter_id": created.id,
            "patient_id": patient_id,
            "provider_id": provider_id
        })
        return created
    
    async def record_vital_signs(
        self,
        encounter_id: str,
        patient_id: str,
        vitals: dict
    ) -> list[dict]:
        """記錄生命徵象"""
        observations = []
        
        vital_mappings = {
            "blood_pressure_systolic": {
                "code": "8480-6",
                "display": "Systolic blood pressure",
                "unit": "mmHg"
            },
            "heart_rate": {
                "code": "8867-4",
                "display": "Heart rate",
                "unit": "/min"
            },
            "temperature": {
                "code": "8310-5",
                "display": "Body temperature",
                "unit": "Cel"
            },
            "spo2": {
                "code": "59408-5",
                "display": "Oxygen saturation",
                "unit": "%"
            }
        }
        
        for vital_name, value in vitals.items():
            if vital_name not in vital_mappings:
                continue
            
            mapping = vital_mappings[vital_name]
            obs = {
                "resourceType": "Observation",
                "status": "final",
                "category": [{"coding": [{"code": "vital-signs"}]}],
                "code": {"coding": [{"system": "http://loinc.org", "code": mapping["code"]}]},
                "subject": {"reference": f"Patient/{patient_id}"},
                "encounter": {"reference": f"Encounter/{encounter_id}"},
                "effectiveDateTime": datetime.utcnow().isoformat(),
                "valueQuantity": {
                    "value": value,
                    "unit": mapping["unit"],
                    "system": "http://unitsofmeasure.org"
                }
            }
            observations.append(obs)
        
        # 批次創建
        results = []
        for obs in observations:
            result = await self.fhir.create_resource("Observation", obs)
            results.append(result)
        
        return results
```

## PHI 保護（整合 healthcare-phi-compliance）

```python
class PHIAwareEMRService:
    """所有 EMR 操作都必須通過 PHI 保護層"""
    
    def get_patient_for_display(self, patient: Patient, requesting_user: str) -> dict:
        """
        返回適合顯示的患者資訊
        確保記錄存取以用於審計
        """
        # 驗證存取權限
        self._verify_access(requesting_user, patient.id, "read")
        
        # 記錄 PHI 存取（必需！）
        self.audit.log_phi_access(
            user=requesting_user,
            resource_type="Patient",
            resource_id=patient.id,
            action="read",
            fields=["name", "birthDate", "identifier"]
        )
        
        # 只返回最小必要資訊
        return {
            "id": patient.id,
            "name": patient.primary_name(),
            "mrn": patient.get_mrn(),
            "birthDate": str(patient.birthDate) if patient.birthDate else None,
            # 不暴露完整的電話號碼、地址等（除非明確需要）
        }
```

## 互操作性最佳實踐

- 使用 FHIR R4 作為新整合的標準
- 使用 LOINC 代碼標準化觀察值
- 使用 SNOMED CT 標準化診斷
- 使用 RxNorm 標準化藥物
- 為舊系統整合保留 HL7 v2 支援
- 記錄所有 PHI 存取（患者、時間、目的、使用者）
