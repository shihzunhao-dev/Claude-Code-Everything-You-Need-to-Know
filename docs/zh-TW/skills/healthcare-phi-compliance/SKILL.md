---
name: healthcare-phi-compliance
description: 醫療資料的 PHI/PII 合規模式。當用戶需要在醫療軟體中正確處理受保護健康資訊，確保資料分類、加密、存取控制和審計記錄時使用。
origin: ECC
---

# Healthcare PHI Compliance

## 何時使用

- 在醫療軟體中處理受保護健康資訊（PHI）
- 設計患者資料的存取控制和加密
- 實作 HIPAA 合規的審計軌跡
- 評估系統是否存在 PHI 洩露風險
- 設計匿名化或去識別化策略

## PHI 定義

HIPAA 定義了 18 種 PHI 識別符：

```python
PHI_IDENTIFIERS = [
    "name",                    # 姓名
    "geographic_subdivision",  # 小於州的地理細分（郵遞區號等）
    "dates",                   # 出生日期、入院日期、出院日期、死亡日期
    "phone_numbers",           # 電話號碼
    "fax_numbers",             # 傳真號碼
    "email_addresses",         # 電子郵件地址
    "ssn",                     # 社會安全號碼
    "mrn",                     # 病歷號碼
    "health_plan_number",      # 健康計畫受益人號碼
    "account_numbers",         # 帳號
    "certificate_numbers",     # 證書/執照號碼
    "vehicle_identifiers",     # 車輛識別碼
    "device_identifiers",      # 裝置識別碼和序號
    "web_urls",                # 網頁 URL
    "ip_addresses",            # IP 地址
    "biometric_identifiers",   # 生物識別（指紋、聲紋）
    "full_face_photos",        # 全臉照片
    "any_unique_identifier",   # 任何其他唯一識別號
]
```

## 資料分類

```python
from enum import Enum

class DataSensitivity(Enum):
    PHI = "phi"                  # 受保護健康資訊（HIPAA）
    PII = "pii"                  # 個人識別資訊
    SENSITIVE = "sensitive"       # 敏感但非 PHI（精神健康、性病等）
    CLINICAL = "clinical"         # 臨床資料（非識別性）
    AGGREGATE = "aggregate"       # 匿名聚合資料
    PUBLIC = "public"             # 公開資訊

@dataclass
class DataField:
    name: str
    sensitivity: DataSensitivity
    requires_encryption: bool
    requires_audit_log: bool
    retention_years: int
    
# 患者模型中的欄位分類
PATIENT_FIELD_CLASSIFICATIONS = {
    "id": DataField("id", DataSensitivity.PHI, True, True, 6),
    "name": DataField("name", DataSensitivity.PHI, True, True, 6),
    "birth_date": DataField("birth_date", DataSensitivity.PHI, True, True, 6),
    "ssn": DataField("ssn", DataSensitivity.PHI, True, True, 6),
    "mrn": DataField("mrn", DataSensitivity.PHI, True, True, 6),
    "diagnosis": DataField("diagnosis", DataSensitivity.CLINICAL, True, True, 6),
    "medications": DataField("medications", DataSensitivity.CLINICAL, True, True, 6),
    "lab_results": DataField("lab_results", DataSensitivity.CLINICAL, True, True, 6),
    "notes": DataField("notes", DataSensitivity.PHI, True, True, 6),
}
```

## 加密實作

```python
from cryptography.fernet import Fernet
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
import base64
import os

class PHIEncryption:
    """PHI 欄位層級加密"""
    
    def __init__(self, master_key: bytes):
        # 使用金鑰衍生函數從主金鑰衍生加密金鑰
        kdf = PBKDF2HMAC(
            algorithm=hashes.SHA256(),
            length=32,
            salt=b'phi_encryption_salt',  # 在生產環境中使用唯一的 salt
            iterations=100000
        )
        key = base64.urlsafe_b64encode(kdf.derive(master_key))
        self.fernet = Fernet(key)
    
    def encrypt_phi(self, plaintext: str) -> str:
        """加密 PHI 欄位"""
        if not plaintext:
            return plaintext
        encrypted = self.fernet.encrypt(plaintext.encode())
        return base64.urlsafe_b64encode(encrypted).decode()
    
    def decrypt_phi(self, ciphertext: str) -> str:
        """解密 PHI 欄位"""
        if not ciphertext:
            return ciphertext
        encrypted = base64.urlsafe_b64decode(ciphertext.encode())
        return self.fernet.decrypt(encrypted).decode()

# 在模型中使用（Django 範例）
from django.db import models
from encrypted_fields.fields import EncryptedCharField

class Patient(models.Model):
    # 加密的 PHI 欄位
    first_name = EncryptedCharField(max_length=100)
    last_name = EncryptedCharField(max_length=100)
    date_of_birth = models.DateField()  # 儲存日期，不加密（但在查詢時需要注意）
    ssn_encrypted = EncryptedCharField(max_length=200, blank=True)
    mrn = models.CharField(max_length=50, unique=True)  # 索引需要，但應混淆
    
    # 非 PHI 欄位（可以普通儲存）
    gender = models.CharField(max_length=20, blank=True)
    primary_language = models.CharField(max_length=50, blank=True)
```

## 審計軌跡

```python
import logging
from datetime import datetime
from dataclasses import dataclass

@dataclass
class PHIAccessEvent:
    timestamp: datetime
    user_id: str
    user_role: str
    resource_type: str  # Patient | Encounter | Observation
    resource_id: str
    action: str  # read | write | delete | export
    fields_accessed: list[str]
    purpose: str  # treatment | payment | operations | research
    client_ip: str
    request_id: str
    outcome: str  # success | denied | error

class PHIAuditLogger:
    """HIPAA 合規的 PHI 存取審計記錄"""
    
    def __init__(self):
        self.logger = logging.getLogger("phi_audit")
        # 確保日誌存儲在安全、不可篡改的位置
    
    def log_access(self, event: PHIAccessEvent):
        """記錄 PHI 存取事件"""
        self.logger.info("phi_access", extra={
            "timestamp": event.timestamp.isoformat(),
            "user_id": event.user_id,
            "user_role": event.user_role,
            "resource_type": event.resource_type,
            "resource_id": event.resource_id,
            "action": event.action,
            "fields_accessed": event.fields_accessed,
            "purpose": event.purpose,
            "client_ip": event.client_ip,
            "request_id": event.request_id,
            "outcome": event.outcome
        })
    
    def log_phi_denial(
        self, 
        user_id: str, 
        resource_id: str, 
        reason: str
    ):
        """記錄被拒絕的 PHI 存取嘗試"""
        self.logger.warning("phi_access_denied", extra={
            "timestamp": datetime.utcnow().isoformat(),
            "user_id": user_id,
            "resource_id": resource_id,
            "denial_reason": reason
        })
```

## 最小必要原則

```python
class MinimumNecessaryFilter:
    """根據使用者角色過濾返回的 PHI 欄位"""
    
    ROLE_FIELD_ACCESS = {
        "physician": [
            "name", "birth_date", "mrn", "diagnosis", 
            "medications", "lab_results", "notes", "allergies"
        ],
        "nurse": [
            "name", "birth_date", "mrn", "medications",
            "allergies", "vital_signs"
        ],
        "billing": [
            "name", "birth_date", "insurance_id", "diagnosis_codes"
        ],
        "receptionist": [
            "name", "phone", "appointment_history"
        ],
        "researcher": [
            # 研究人員只能獲得去識別化的資料
        ]
    }
    
    def filter_patient_data(
        self, 
        patient_data: dict,
        requesting_role: str
    ) -> dict:
        allowed_fields = self.ROLE_FIELD_ACCESS.get(requesting_role, [])
        return {
            field: value 
            for field, value in patient_data.items()
            if field in allowed_fields
        }
```

## 去識別化

```python
class PHIDeidentifier:
    """用於研究和分析的 PHI 去識別化"""
    
    def deidentify_patient(self, patient: dict) -> dict:
        """
        安全港去識別化（HIPAA 安全港方法）
        移除所有 18 種識別符
        """
        deidentified = patient.copy()
        
        # 移除直接識別符
        for field in ["name", "ssn", "mrn", "phone", "email", "address"]:
            deidentified.pop(field, None)
        
        # 一般化日期（只保留年份，若年齡 >= 90 則移除）
        if "birth_date" in deidentified:
            from datetime import date
            birth_date = date.fromisoformat(deidentified["birth_date"])
            age = (date.today() - birth_date).days // 365
            
            if age >= 90:
                deidentified.pop("birth_date")
            else:
                deidentified["birth_year"] = birth_date.year
                deidentified.pop("birth_date")
        
        # 一般化地理位置（只保留前 3 位郵遞區號）
        if "zip_code" in deidentified:
            zip_code = deidentified["zip_code"]
            deidentified["zip_code_prefix"] = zip_code[:3] if len(zip_code) >= 3 else "000"
            deidentified.pop("zip_code")
        
        # 新增去識別化識別符（可重現的假名）
        import hashlib
        if "id" in patient:
            deidentified["pseudo_id"] = hashlib.sha256(
                f"salt_{patient['id']}".encode()
            ).hexdigest()[:16]
            deidentified.pop("id")
        
        return deidentified
```

## 合規檢查清單

```
資料分類：
□ 所有包含 PHI 的欄位都已識別和標記
□ 資料敏感度分類已記錄在資料字典中
□ 第三方整合的資料流已繪製

存取控制：
□ 角色型存取控制已實作（最小必要原則）
□ 多因素認證用於 PHI 存取
□ 會話逾時設定為合理值（通常 ≤ 30 分鐘）
□ 特權使用者操作需要額外授權

加密：
□ 所有靜態 PHI 都已使用 AES-256 加密
□ 傳輸中的 PHI 使用 TLS 1.2+ 加密
□ 金鑰管理程序已文件化

審計：
□ 所有 PHI 存取都被記錄（誰、何時、什麼、為什麼）
□ 審計日誌存儲在防篡改位置
□ 日誌保存至少 6 年（HIPAA 要求）
□ 定期審計日誌審查流程已建立

外洩預防：
□ PHI 不出現在日誌、錯誤消息或 URL 中
□ API 回應不包含不必要的 PHI
□ LLM prompt 和回應中沒有 PHI
□ 生產資料不用於開發/測試環境
```
