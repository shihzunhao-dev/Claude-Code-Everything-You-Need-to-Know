---
description: 全面的 Python 程式碼審查，涵蓋 PEP 8 合規性、type hint、安全性和 Pythonic 慣例。調用 python-reviewer agent。
---

# Python 程式碼審查

此指令調用 **python-reviewer** agent 進行全面的 Python 特定程式碼審查。

## 此指令執行的內容

1. **識別 Python 變更**：透過 `git diff` 找出已修改的 `.py` 檔案
2. **執行靜態分析**：執行 `ruff`、`mypy`、`pylint`、`black --check`
3. **安全性掃描**：檢查 SQL injection、command injection、不安全的反序列化
4. **型別安全審查**：分析 type hint 和 mypy 錯誤
5. **Pythonic 程式碼檢查**：驗證程式碼是否遵循 PEP 8 和 Python 最佳實踐
6. **產生報告**：依嚴重性分類問題

## 使用時機

在以下情況使用 `/python-review`：
- 撰寫或修改 Python 程式碼後
- commit Python 變更前
- 審查含 Python 程式碼的 pull request
- 剛加入新的 Python 程式碼庫時
- 學習 Pythonic 模式和慣例

## 審查類別

### CRITICAL（必須修復）
- SQL/Command injection 漏洞
- 不安全的 eval/exec 使用
- Pickle 不安全反序列化
- 硬編碼憑證
- YAML unsafe load
- 隱藏錯誤的裸 except 子句

### HIGH（應該修復）
- 公開函式缺少 type hint
- 可變的預設引數
- 靜默地吞掉 exception
- 資源未使用 context manager
- C 風格迴圈而非使用 comprehension
- 使用 type() 而非 isinstance()
- 無鎖的競態條件

### MEDIUM（考慮修復）
- PEP 8 格式違規
- 公開函式缺少 docstring
- 使用 print 陳述式而非 logging
- 低效的字串操作
- 無命名常數的魔法數字
- 未使用 f-string 格式化
- 不必要的 list 建立

## 自動執行的檢查

```bash
# Type checking
mypy .

# Linting 和格式化
ruff check .
black --check .
isort --check-only .

# 安全性掃描
bandit -r .

# 依賴項稽核
pip-audit
safety check

# 測試
pytest --cov=app --cov-report=term-missing
```

## 使用範例

```text
使用者：/python-review

Agent：
# Python 程式碼審查報告

## 審查的檔案
- app/routes/user.py（已修改）
- app/services/auth.py（已修改）

## 靜態分析結果
✓ ruff：無問題
✓ mypy：無錯誤
WARNING: black：2 個檔案需要重新格式化
✓ bandit：無安全問題

## 發現的問題

[CRITICAL] SQL Injection 漏洞
檔案：app/routes/user.py:42
問題：使用者輸入直接插入 SQL 查詢
```python
query = f"SELECT * FROM users WHERE id = {user_id}"  # 錯誤
```
修復：使用參數化查詢
```python
query = "SELECT * FROM users WHERE id = %s"  # 正確
cursor.execute(query, (user_id,))
```

[HIGH] 可變的預設引數
檔案：app/services/auth.py:18
問題：可變的預設引數導致共享狀態
```python
def process_items(items=[]):  # 錯誤
    items.append("new")
    return items
```
修復：使用 None 作為預設值
```python
def process_items(items=None):  # 正確
    if items is None:
        items = []
    items.append("new")
    return items
```

[MEDIUM] 缺少 type hint
檔案：app/services/auth.py:25
問題：公開函式沒有型別註解
```python
def get_user(user_id):  # 錯誤
    return db.find(user_id)
```
修復：新增 type hint
```python
def get_user(user_id: str) -> Optional[User]:  # 正確
    return db.find(user_id)
```

[MEDIUM] 未使用 context manager
檔案：app/routes/user.py:55
問題：檔案在 exception 時未關閉
```python
f = open("config.json")  # 錯誤
data = f.read()
f.close()
```
修復：使用 context manager
```python
with open("config.json") as f:  # 正確
    data = f.read()
```

## 摘要
- CRITICAL：1
- HIGH：1
- MEDIUM：2

建議：FAIL：在修復 CRITICAL 問題前阻止合併

## 需要格式化
執行：`black app/routes/user.py app/services/auth.py`
```

## 核准標準

| 狀態 | 條件 |
|--------|-----------|
| PASS：核准 | 無 CRITICAL 或 HIGH 問題 |
| WARNING：警告 | 僅有 MEDIUM 問題（謹慎合併） |
| FAIL：阻止 | 發現 CRITICAL 或 HIGH 問題 |

## 與其他指令整合

- 先使用 `/tdd` 確保測試通過
- 使用 `/code-review` 處理非 Python 特定的問題
- commit 前使用 `/python-review`
- 若靜態分析工具失敗，使用 `/build-fix`

## 框架特定審查

### Django 專案
審查者檢查：
- N+1 查詢問題（使用 `select_related` 和 `prefetch_related`）
- 模型變更缺少 migration
- 可用 ORM 時的原始 SQL 使用
- 多步驟操作缺少 `transaction.atomic()`

### FastAPI 專案
審查者檢查：
- CORS 錯誤設定
- 使用 Pydantic 模型進行請求驗證
- Response 模型正確性
- 適當的 async/await 使用
- 依賴注入模式

### Flask 專案
審查者檢查：
- Context 管理（app context、request context）
- 適當的錯誤處理
- Blueprint 組織
- 設定管理

## 相關

- Agent：`agents/python-reviewer.md`
- Skills：`skills/python-patterns/`、`skills/python-testing/`

## 常見修復

### 新增 Type Hint
```python
# 之前
def calculate(x, y):
    return x + y

# 之後
from typing import Union

def calculate(x: Union[int, float], y: Union[int, float]) -> Union[int, float]:
    return x + y
```

### 使用 Context Manager
```python
# 之前
f = open("file.txt")
data = f.read()
f.close()

# 之後
with open("file.txt") as f:
    data = f.read()
```

### 使用 List Comprehension
```python
# 之前
result = []
for item in items:
    if item.active:
        result.append(item.name)

# 之後
result = [item.name for item in items if item.active]
```

### 修復可變的預設值
```python
# 之前
def append(value, items=[]):
    items.append(value)
    return items

# 之後
def append(value, items=None):
    if items is None:
        items = []
    items.append(value)
    return items
```

### 使用 f-string（Python 3.6+）
```python
# 之前
name = "Alice"
greeting = "Hello, " + name + "!"
greeting2 = "Hello, {}".format(name)

# 之後
greeting = f"Hello, {name}!"
```

### 修復迴圈中的字串連接
```python
# 之前
result = ""
for item in items:
    result += str(item)

# 之後
result = "".join(str(item) for item in items)
```

## Python 版本相容性

審查者會標記使用較新 Python 版本功能的程式碼：

| 功能 | 最低 Python |
|---------|----------------|
| Type hint | 3.5+ |
| f-string | 3.6+ |
| Walrus operator (`:=`) | 3.8+ |
| Position-only 參數 | 3.8+ |
| Match 陳述式 | 3.10+ |
| Type unions (&#96;x &#124; None&#96;) | 3.10+ |

確保您專案的 `pyproject.toml` 或 `setup.py` 指定了正確的最低 Python 版本。
