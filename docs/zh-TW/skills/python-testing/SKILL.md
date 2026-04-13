---
name: python-testing
description: 使用 pytest、TDD 方法論、fixture、mocking、parametrization 與 coverage 要求的 Python 測試策略。
origin: ECC
---

# Python 測試模式

使用 pytest、TDD 方法論與最佳實踐的 Python 應用程式完整測試策略。

## 啟動時機

- 撰寫新的 Python 程式碼時（遵循 TDD：red、green、refactor）
- 為 Python 專案設計測試套件時
- 審查 Python 測試覆蓋率時
- 建立測試基礎架構時

## 核心測試哲學

### 測試驅動開發（TDD）

永遠遵循 TDD 週期：

1. **RED**：為期望的行為撰寫一個失敗的測試
2. **GREEN**：撰寫最少量的程式碼讓測試通過
3. **REFACTOR**：在保持測試通過的前提下改善程式碼

```python
# 步驟 1：撰寫失敗的測試（RED）
def test_add_numbers():
    result = add(2, 3)
    assert result == 5

# 步驟 2：撰寫最小實作（GREEN）
def add(a, b):
    return a + b

# 步驟 3：如需重構（REFACTOR）
```

### Coverage 要求

- **目標**：80%+ 程式碼覆蓋率
- **關鍵路徑**：需要 100% 覆蓋率
- 使用 `pytest --cov` 量測覆蓋率

```bash
pytest --cov=mypackage --cov-report=term-missing --cov-report=html
```

## pytest 基礎

### 基本測試結構

```python
import pytest

def test_addition():
    """測試基本加法。"""
    assert 2 + 2 == 4

def test_string_uppercase():
    """測試字串轉大寫。"""
    text = "hello"
    assert text.upper() == "HELLO"

def test_list_append():
    """測試 list append。"""
    items = [1, 2, 3]
    items.append(4)
    assert 4 in items
    assert len(items) == 4
```

### Assertions

```python
# 相等
assert result == expected

# 不等
assert result != unexpected

# 真假值
assert result  # Truthy
assert not result  # Falsy
assert result is True  # 恰好是 True
assert result is False  # 恰好是 False
assert result is None  # 恰好是 None

# 成員關係
assert item in collection
assert item not in collection

# 比較
assert result > 0
assert 0 <= result <= 100

# 型別檢查
assert isinstance(result, str)

# 例外測試（建議方式）
with pytest.raises(ValueError):
    raise ValueError("error message")

# 檢查例外訊息
with pytest.raises(ValueError, match="invalid input"):
    raise ValueError("invalid input provided")

# 檢查例外屬性
with pytest.raises(ValueError) as exc_info:
    raise ValueError("error message")
assert str(exc_info.value) == "error message"
```

## Fixture

### 基本 Fixture 用法

```python
import pytest

@pytest.fixture
def sample_data():
    """提供範例資料的 fixture。"""
    return {"name": "Alice", "age": 30}

def test_sample_data(sample_data):
    """使用 fixture 的測試。"""
    assert sample_data["name"] == "Alice"
    assert sample_data["age"] == 30
```

### 含 Setup/Teardown 的 Fixture

```python
@pytest.fixture
def database():
    """含 setup 和 teardown 的 fixture。"""
    # Setup
    db = Database(":memory:")
    db.create_tables()
    db.insert_test_data()

    yield db  # 提供給測試使用

    # Teardown
    db.close()

def test_database_query(database):
    """測試資料庫操作。"""
    result = database.query("SELECT * FROM users")
    assert len(result) > 0
```

### Fixture Scope

```python
# Function scope（預設）— 每個測試執行一次
@pytest.fixture
def temp_file():
    with open("temp.txt", "w") as f:
        yield f
    os.remove("temp.txt")

# Module scope — 每個模組執行一次
@pytest.fixture(scope="module")
def module_db():
    db = Database(":memory:")
    db.create_tables()
    yield db
    db.close()

# Session scope — 每個測試 session 執行一次
@pytest.fixture(scope="session")
def shared_resource():
    resource = ExpensiveResource()
    yield resource
    resource.cleanup()
```

### 含參數的 Fixture

```python
@pytest.fixture(params=[1, 2, 3])
def number(request):
    """參數化的 fixture。"""
    return request.param

def test_numbers(number):
    """測試執行 3 次，每次對應一個參數。"""
    assert number > 0
```

### 使用多個 Fixture

```python
@pytest.fixture
def user():
    return User(id=1, name="Alice")

@pytest.fixture
def admin():
    return User(id=2, name="Admin", role="admin")

def test_user_admin_interaction(user, admin):
    """使用多個 fixture 的測試。"""
    assert admin.can_manage(user)
```

### Autouse Fixture

```python
@pytest.fixture(autouse=True)
def reset_config():
    """在每個測試前自動執行。"""
    Config.reset()
    yield
    Config.cleanup()

def test_without_fixture_call():
    # reset_config 自動執行
    assert Config.get_setting("debug") is False
```

### 用 Conftest.py 共享 Fixture

```python
# tests/conftest.py
import pytest

@pytest.fixture
def client():
    """所有測試的共用 fixture。"""
    app = create_app(testing=True)
    with app.test_client() as client:
        yield client

@pytest.fixture
def auth_headers(client):
    """為 API 測試產生 auth headers。"""
    response = client.post("/api/login", json={
        "username": "test",
        "password": "test"
    })
    token = response.json["token"]
    return {"Authorization": f"Bearer {token}"}
```

## Parametrization

### 基本 Parametrization

```python
@pytest.mark.parametrize("input,expected", [
    ("hello", "HELLO"),
    ("world", "WORLD"),
    ("PyThOn", "PYTHON"),
])
def test_uppercase(input, expected):
    """測試以 3 組不同輸入各執行一次。"""
    assert input.upper() == expected
```

### 多個參數

```python
@pytest.mark.parametrize("a,b,expected", [
    (2, 3, 5),
    (0, 0, 0),
    (-1, 1, 0),
    (100, 200, 300),
])
def test_add(a, b, expected):
    """以多組輸入測試加法。"""
    assert add(a, b) == expected
```

### 含 ID 的 Parametrize

```python
@pytest.mark.parametrize("input,expected", [
    ("valid@email.com", True),
    ("invalid", False),
    ("@no-domain.com", False),
], ids=["valid-email", "missing-at", "missing-domain"])
def test_email_validation(input, expected):
    """以易讀的測試 ID 測試 email 驗證。"""
    assert is_valid_email(input) is expected
```

### 參數化 Fixture

```python
@pytest.fixture(params=["sqlite", "postgresql", "mysql"])
def db(request):
    """對多個資料庫後端進行測試。"""
    if request.param == "sqlite":
        return Database(":memory:")
    elif request.param == "postgresql":
        return Database("postgresql://localhost/test")
    elif request.param == "mysql":
        return Database("mysql://localhost/test")

def test_database_operations(db):
    """測試執行 3 次，每次對應一個資料庫。"""
    result = db.query("SELECT 1")
    assert result is not None
```

## Marker 與測試選擇

### 自訂 Marker

```python
# 標記慢速測試
@pytest.mark.slow
def test_slow_operation():
    time.sleep(5)

# 標記整合測試
@pytest.mark.integration
def test_api_integration():
    response = requests.get("https://api.example.com")
    assert response.status_code == 200

# 標記單元測試
@pytest.mark.unit
def test_unit_logic():
    assert calculate(2, 3) == 5
```

### 執行特定測試

```bash
# 只執行快速測試
pytest -m "not slow"

# 只執行整合測試
pytest -m integration

# 執行整合或慢速測試
pytest -m "integration or slow"

# 執行標記為 unit 但非 slow 的測試
pytest -m "unit and not slow"
```

### 在 pytest.ini 中設定 Marker

```ini
[pytest]
markers =
    slow: marks tests as slow
    integration: marks tests as integration tests
    unit: marks tests as unit tests
    django: marks tests as requiring Django
```

## Mocking 與 Patching

### Mock 函式

```python
from unittest.mock import patch, Mock

@patch("mypackage.external_api_call")
def test_with_mock(api_call_mock):
    """以 mock 的外部 API 進行測試。"""
    api_call_mock.return_value = {"status": "success"}

    result = my_function()

    api_call_mock.assert_called_once()
    assert result["status"] == "success"
```

### Mock 回傳值

```python
@patch("mypackage.Database.connect")
def test_database_connection(connect_mock):
    """以 mock 的資料庫連線進行測試。"""
    connect_mock.return_value = MockConnection()

    db = Database()
    db.connect()

    connect_mock.assert_called_once_with("localhost")
```

### Mock 例外

```python
@patch("mypackage.api_call")
def test_api_error_handling(api_call_mock):
    """以 mock 的例外測試錯誤處理。"""
    api_call_mock.side_effect = ConnectionError("Network error")

    with pytest.raises(ConnectionError):
        api_call()

    api_call_mock.assert_called_once()
```

### Mock Context Manager

```python
@patch("builtins.open", new_callable=mock_open)
def test_file_reading(mock_file):
    """以 mock open 測試檔案讀取。"""
    mock_file.return_value.read.return_value = "file content"

    result = read_file("test.txt")

    mock_file.assert_called_once_with("test.txt", "r")
    assert result == "file content"
```

### 使用 Autospec

```python
@patch("mypackage.DBConnection", autospec=True)
def test_autospec(db_mock):
    """使用 autospec 捕捉 API 誤用的測試。"""
    db = db_mock.return_value
    db.query("SELECT * FROM users")

    # 若 DBConnection 沒有 query 方法則失敗
    db_mock.assert_called_once()
```

### Mock 類別實例

```python
class TestUserService:
    @patch("mypackage.UserRepository")
    def test_create_user(self, repo_mock):
        """以 mock repository 測試使用者建立。"""
        repo_mock.return_value.save.return_value = User(id=1, name="Alice")

        service = UserService(repo_mock.return_value)
        user = service.create_user(name="Alice")

        assert user.name == "Alice"
        repo_mock.return_value.save.assert_called_once()
```

### Mock 屬性

```python
@pytest.fixture
def mock_config():
    """建立含屬性的 mock。"""
    config = Mock()
    type(config).debug = PropertyMock(return_value=True)
    type(config).api_key = PropertyMock(return_value="test-key")
    return config

def test_with_mock_config(mock_config):
    """以 mock 的 config 屬性進行測試。"""
    assert mock_config.debug is True
    assert mock_config.api_key == "test-key"
```

## 測試非同步程式碼

### 使用 pytest-asyncio 進行非同步測試

```python
import pytest

@pytest.mark.asyncio
async def test_async_function():
    """測試非同步函式。"""
    result = await async_add(2, 3)
    assert result == 5

@pytest.mark.asyncio
async def test_async_with_fixture(async_client):
    """以非同步 fixture 進行測試。"""
    response = await async_client.get("/api/users")
    assert response.status_code == 200
```

### 非同步 Fixture

```python
@pytest.fixture
async def async_client():
    """提供非同步測試 client 的非同步 fixture。"""
    app = create_app()
    async with app.test_client() as client:
        yield client

@pytest.mark.asyncio
async def test_api_endpoint(async_client):
    """使用非同步 fixture 的測試。"""
    response = await async_client.get("/api/data")
    assert response.status_code == 200
```

### Mock 非同步函式

```python
@pytest.mark.asyncio
@patch("mypackage.async_api_call")
async def test_async_mock(api_call_mock):
    """以 mock 測試非同步函式。"""
    api_call_mock.return_value = {"status": "ok"}

    result = await my_async_function()

    api_call_mock.assert_awaited_once()
    assert result["status"] == "ok"
```

## 測試例外

### 測試預期例外

```python
def test_divide_by_zero():
    """測試除以零會拋出 ZeroDivisionError。"""
    with pytest.raises(ZeroDivisionError):
        divide(10, 0)

def test_custom_exception():
    """測試含訊息的自訂例外。"""
    with pytest.raises(ValueError, match="invalid input"):
        validate_input("invalid")
```

### 測試例外屬性

```python
def test_exception_with_details():
    """測試含自訂屬性的例外。"""
    with pytest.raises(CustomError) as exc_info:
        raise CustomError("error", code=400)

    assert exc_info.value.code == 400
    assert "error" in str(exc_info.value)
```

## 測試副作用

### 測試檔案操作

```python
import tempfile
import os

def test_file_processing():
    """以暫存檔案測試檔案處理。"""
    with tempfile.NamedTemporaryFile(mode='w', delete=False, suffix='.txt') as f:
        f.write("test content")
        temp_path = f.name

    try:
        result = process_file(temp_path)
        assert result == "processed: test content"
    finally:
        os.unlink(temp_path)
```

### 使用 pytest 的 tmp_path Fixture

```python
def test_with_tmp_path(tmp_path):
    """使用 pytest 內建暫存路徑 fixture 的測試。"""
    test_file = tmp_path / "test.txt"
    test_file.write_text("hello world")

    result = process_file(str(test_file))
    assert result == "hello world"
    # tmp_path 自動清理
```

### 使用 tmpdir Fixture

```python
def test_with_tmpdir(tmpdir):
    """使用 pytest 的 tmpdir fixture 的測試。"""
    test_file = tmpdir.join("test.txt")
    test_file.write("data")

    result = process_file(str(test_file))
    assert result == "data"
```

## 測試組織

### 目錄結構

```
tests/
├── conftest.py                 # 共用 fixture
├── __init__.py
├── unit/                       # 單元測試
│   ├── __init__.py
│   ├── test_models.py
│   ├── test_utils.py
│   └── test_services.py
├── integration/                # 整合測試
│   ├── __init__.py
│   ├── test_api.py
│   └── test_database.py
└── e2e/                        # 端到端測試
    ├── __init__.py
    └── test_user_flow.py
```

### 測試類別

```python
class TestUserService:
    """將相關測試分組到類別中。"""

    @pytest.fixture(autouse=True)
    def setup(self):
        """在此類別的每個測試前執行 setup。"""
        self.service = UserService()

    def test_create_user(self):
        """測試使用者建立。"""
        user = self.service.create_user("Alice")
        assert user.name == "Alice"

    def test_delete_user(self):
        """測試使用者刪除。"""
        user = User(id=1, name="Bob")
        self.service.delete_user(user)
        assert not self.service.user_exists(1)
```

## 最佳實踐

### 應該做的

- **遵循 TDD**：先撰寫測試再寫程式碼（red-green-refactor）
- **一次測試一件事**：每個測試應驗證單一行為
- **使用描述性名稱**：`test_user_login_with_invalid_credentials_fails`
- **使用 fixture**：透過 fixture 消除重複
- **Mock 外部依賴**：不依賴外部服務
- **測試邊緣情況**：空輸入、None 值、邊界條件
- **目標 80%+ 覆蓋率**：專注於關鍵路徑
- **保持測試快速**：使用 marker 分離慢速測試

### 不應該做的

- **不要測試實作**：測試行為，不測試內部細節
- **不要在測試中使用複雜條件**：保持測試簡單
- **不要忽略測試失敗**：所有測試必須通過
- **不要測試第三方程式碼**：信任函式庫能正常運作
- **不要在測試間共享狀態**：測試應該互相獨立
- **不要在測試中捕捉例外**：使用 `pytest.raises`
- **不要使用 print 語句**：使用 assertion 和 pytest 輸出
- **不要寫過於脆弱的測試**：避免過度特定的 mock

## 常見模式

### 測試 API Endpoint（FastAPI/Flask）

```python
@pytest.fixture
def client():
    app = create_app(testing=True)
    return app.test_client()

def test_get_user(client):
    response = client.get("/api/users/1")
    assert response.status_code == 200
    assert response.json["id"] == 1

def test_create_user(client):
    response = client.post("/api/users", json={
        "name": "Alice",
        "email": "alice@example.com"
    })
    assert response.status_code == 201
    assert response.json["name"] == "Alice"
```

### 測試資料庫操作

```python
@pytest.fixture
def db_session():
    """建立測試資料庫 session。"""
    session = Session(bind=engine)
    session.begin_nested()
    yield session
    session.rollback()
    session.close()

def test_create_user(db_session):
    user = User(name="Alice", email="alice@example.com")
    db_session.add(user)
    db_session.commit()

    retrieved = db_session.query(User).filter_by(name="Alice").first()
    assert retrieved.email == "alice@example.com"
```

### 測試類別方法

```python
class TestCalculator:
    @pytest.fixture
    def calculator(self):
        return Calculator()

    def test_add(self, calculator):
        assert calculator.add(2, 3) == 5

    def test_divide_by_zero(self, calculator):
        with pytest.raises(ZeroDivisionError):
            calculator.divide(10, 0)
```

## pytest 設定

### pytest.ini

```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts =
    --strict-markers
    --disable-warnings
    --cov=mypackage
    --cov-report=term-missing
    --cov-report=html
markers =
    slow: marks tests as slow
    integration: marks tests as integration tests
    unit: marks tests as unit tests
```

### pyproject.toml

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]
addopts = [
    "--strict-markers",
    "--cov=mypackage",
    "--cov-report=term-missing",
    "--cov-report=html",
]
markers = [
    "slow: marks tests as slow",
    "integration: marks tests as integration tests",
    "unit: marks tests as unit tests",
]
```

## 執行測試

```bash
# 執行所有測試
pytest

# 執行特定檔案
pytest tests/test_utils.py

# 執行特定測試
pytest tests/test_utils.py::test_function

# 詳細輸出
pytest -v

# 含 coverage 執行
pytest --cov=mypackage --cov-report=html

# 只執行快速測試
pytest -m "not slow"

# 遇到第一個失敗停止
pytest -x

# 失敗 N 次後停止
pytest --maxfail=3

# 執行上次失敗的測試
pytest --lf

# 以 pattern 執行測試
pytest -k "test_user"

# 失敗時進入 debugger
pytest --pdb
```

## 快速參考

| 模式 | 用途 |
|---------|-------|
| `pytest.raises()` | 測試預期的例外 |
| `@pytest.fixture()` | 建立可重用的測試 fixture |
| `@pytest.mark.parametrize()` | 以多組輸入執行測試 |
| `@pytest.mark.slow` | 標記慢速測試 |
| `pytest -m "not slow"` | 跳過慢速測試 |
| `@patch()` | Mock 函式和類別 |
| `tmp_path` fixture | 自動暫存目錄 |
| `pytest --cov` | 產生 coverage 報告 |
| `assert` | 簡單易讀的 assertion |

**記住**：測試也是程式碼。保持它們乾淨、可讀、且易於維護。好的測試能捕捉 bug；優秀的測試能預防 bug。
