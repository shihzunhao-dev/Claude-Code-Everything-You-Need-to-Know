---
name: python-patterns
description: Python 慣用寫法、PEP 8 標準、type hints 以及建構健壯、高效且可維護的 Python 應用程式的最佳實踐。
origin: ECC
---

# Python 開發模式

用於建構健壯、高效且可維護應用程式的 Python 慣用模式與最佳實踐。

## 啟動時機

- 撰寫新的 Python 程式碼
- 審查 Python 程式碼
- 重構現有 Python 程式碼
- 設計 Python 套件/模組

## 核心原則

### 1. 可讀性至上

Python 優先考慮可讀性。程式碼應該清楚易懂。

```python
# Good: 清晰易讀
def get_active_users(users: list[User]) -> list[User]:
    """Return only active users from the provided list."""
    return [user for user in users if user.is_active]


# Bad: 聰明但令人困惑
def get_active_users(u):
    return [x for x in u if x.a]
```

### 2. 明確優於隱含

避免魔法；清楚說明程式碼的作用。

```python
# Good: 明確設定
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

# Bad: 隱藏的副作用
import some_module
some_module.setup()  # 這在做什麼？
```

### 3. EAFP — 請求原諒比請求許可更容易

Python 偏好例外處理而非條件檢查。

```python
# Good: EAFP 風格
def get_value(dictionary: dict, key: str) -> Any:
    try:
        return dictionary[key]
    except KeyError:
        return default_value

# Bad: LBYL（先看後跳）風格
def get_value(dictionary: dict, key: str) -> Any:
    if key in dictionary:
        return dictionary[key]
    else:
        return default_value
```

## Type Hints

### 基本型別標註

```python
from typing import Optional, List, Dict, Any

def process_user(
    user_id: str,
    data: Dict[str, Any],
    active: bool = True
) -> Optional[User]:
    """Process a user and return the updated User or None."""
    if not active:
        return None
    return User(user_id, data)
```

### 現代 Type Hints（Python 3.9+）

```python
# Python 3.9+ - 使用內建型別
def process_items(items: list[str]) -> dict[str, int]:
    return {item: len(item) for item in items}

# Python 3.8 及更早版本 - 使用 typing 模組
from typing import List, Dict

def process_items(items: List[str]) -> Dict[str, int]:
    return {item: len(item) for item in items}
```

### Type Aliases 與 TypeVar

```python
from typing import TypeVar, Union

# 複雜型別的 type alias
JSON = Union[dict[str, Any], list[Any], str, int, float, bool, None]

def parse_json(data: str) -> JSON:
    return json.loads(data)

# 泛型型別
T = TypeVar('T')

def first(items: list[T]) -> T | None:
    """Return the first item or None if list is empty."""
    return items[0] if items else None
```

### 基於 Protocol 的鴨子型別

```python
from typing import Protocol

class Renderable(Protocol):
    def render(self) -> str:
        """Render the object to a string."""

def render_all(items: list[Renderable]) -> str:
    """Render all items that implement the Renderable protocol."""
    return "\n".join(item.render() for item in items)
```

## 錯誤處理模式

### 特定例外處理

```python
# Good: 捕捉特定例外
def load_config(path: str) -> Config:
    try:
        with open(path) as f:
            return Config.from_json(f.read())
    except FileNotFoundError as e:
        raise ConfigError(f"Config file not found: {path}") from e
    except json.JSONDecodeError as e:
        raise ConfigError(f"Invalid JSON in config: {path}") from e

# Bad: 裸 except
def load_config(path: str) -> Config:
    try:
        with open(path) as f:
            return Config.from_json(f.read())
    except:
        return None  # 靜默失敗！
```

### 例外鏈結

```python
def process_data(data: str) -> Result:
    try:
        parsed = json.loads(data)
    except json.JSONDecodeError as e:
        # 鏈結例外以保留 traceback
        raise ValueError(f"Failed to parse data: {data}") from e
```

### 自訂例外階層

```python
class AppError(Exception):
    """Base exception for all application errors."""
    pass

class ValidationError(AppError):
    """Raised when input validation fails."""
    pass

class NotFoundError(AppError):
    """Raised when a requested resource is not found."""
    pass

# 使用
def get_user(user_id: str) -> User:
    user = db.find_user(user_id)
    if not user:
        raise NotFoundError(f"User not found: {user_id}")
    return user
```

## Context Managers

### 資源管理

```python
# Good: 使用 context managers
def process_file(path: str) -> str:
    with open(path, 'r') as f:
        return f.read()

# Bad: 手動資源管理
def process_file(path: str) -> str:
    f = open(path, 'r')
    try:
        return f.read()
    finally:
        f.close()
```

### 自訂 Context Managers

```python
from contextlib import contextmanager

@contextmanager
def timer(name: str):
    """Context manager to time a block of code."""
    start = time.perf_counter()
    yield
    elapsed = time.perf_counter() - start
    print(f"{name} took {elapsed:.4f} seconds")

# 使用
with timer("data processing"):
    process_large_dataset()
```

### Context Manager 類別

```python
class DatabaseTransaction:
    def __init__(self, connection):
        self.connection = connection

    def __enter__(self):
        self.connection.begin_transaction()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None:
            self.connection.commit()
        else:
            self.connection.rollback()
        return False  # 不抑制例外

# 使用
with DatabaseTransaction(conn):
    user = conn.create_user(user_data)
    conn.create_profile(user.id, profile_data)
```

## 推導式與生成器

### List 推導式

```python
# Good: 簡單轉換用 list 推導式
names = [user.name for user in users if user.is_active]

# Bad: 手動迴圈
names = []
for user in users:
    if user.is_active:
        names.append(user.name)

# 複雜推導式應展開
# Bad: 過於複雜
result = [x * 2 for x in items if x > 0 if x % 2 == 0]

# Good: 使用生成器函式
def filter_and_transform(items: Iterable[int]) -> list[int]:
    result = []
    for x in items:
        if x > 0 and x % 2 == 0:
            result.append(x * 2)
    return result
```

### 生成器表達式

```python
# Good: 生成器用於惰性求值
total = sum(x * x for x in range(1_000_000))

# Bad: 建立大型中間 list
total = sum([x * x for x in range(1_000_000)])
```

### 生成器函式

```python
def read_large_file(path: str) -> Iterator[str]:
    """Read a large file line by line."""
    with open(path) as f:
        for line in f:
            yield line.strip()

# 使用
for line in read_large_file("huge.txt"):
    process(line)
```

## Data Classes 與 Named Tuples

### Data Classes

```python
from dataclasses import dataclass, field
from datetime import datetime

@dataclass
class User:
    """User entity with automatic __init__, __repr__, and __eq__."""
    id: str
    name: str
    email: str
    created_at: datetime = field(default_factory=datetime.now)
    is_active: bool = True

# 使用
user = User(
    id="123",
    name="Alice",
    email="alice@example.com"
)
```

### 帶驗證的 Data Classes

```python
@dataclass
class User:
    email: str
    age: int

    def __post_init__(self):
        # 驗證 email 格式
        if "@" not in self.email:
            raise ValueError(f"Invalid email: {self.email}")
        # 驗證年齡範圍
        if self.age < 0 or self.age > 150:
            raise ValueError(f"Invalid age: {self.age}")
```

### Named Tuples

```python
from typing import NamedTuple

class Point(NamedTuple):
    """Immutable 2D point."""
    x: float
    y: float

    def distance(self, other: 'Point') -> float:
        return ((self.x - other.x) ** 2 + (self.y - other.y) ** 2) ** 0.5

# 使用
p1 = Point(0, 0)
p2 = Point(3, 4)
print(p1.distance(p2))  # 5.0
```

## 裝飾器

### 函式裝飾器

```python
import functools
import time

def timer(func: Callable) -> Callable:
    """Decorator to time function execution."""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(1)

# slow_function() 列印：slow_function took 1.0012s
```

### 參數化裝飾器

```python
def repeat(times: int):
    """Decorator to repeat a function multiple times."""
    def decorator(func: Callable) -> Callable:
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            results = []
            for _ in range(times):
                results.append(func(*args, **kwargs))
            return results
        return wrapper
    return decorator

@repeat(times=3)
def greet(name: str) -> str:
    return f"Hello, {name}!"

# greet("Alice") 回傳 ["Hello, Alice!", "Hello, Alice!", "Hello, Alice!"]
```

### 基於類別的裝飾器

```python
class CountCalls:
    """Decorator that counts how many times a function is called."""
    def __init__(self, func: Callable):
        functools.update_wrapper(self, func)
        self.func = func
        self.count = 0

    def __call__(self, *args, **kwargs):
        self.count += 1
        print(f"{self.func.__name__} has been called {self.count} times")
        return self.func(*args, **kwargs)

@CountCalls
def process():
    pass

# 每次呼叫 process() 都會列印呼叫次數
```

## 並發模式

### 執行緒用於 I/O 密集型任務

```python
import concurrent.futures
import threading

def fetch_url(url: str) -> str:
    """Fetch a URL (I/O-bound operation)."""
    import urllib.request
    with urllib.request.urlopen(url) as response:
        return response.read().decode()

def fetch_all_urls(urls: list[str]) -> dict[str, str]:
    """Fetch multiple URLs concurrently using threads."""
    with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
        future_to_url = {executor.submit(fetch_url, url): url for url in urls}
        results = {}
        for future in concurrent.futures.as_completed(future_to_url):
            url = future_to_url[future]
            try:
                results[url] = future.result()
            except Exception as e:
                results[url] = f"Error: {e}"
    return results
```

### 多進程用於 CPU 密集型任務

```python
def process_data(data: list[int]) -> int:
    """CPU-intensive computation."""
    return sum(x ** 2 for x in data)

def process_all(datasets: list[list[int]]) -> list[int]:
    """Process multiple datasets using multiple processes."""
    with concurrent.futures.ProcessPoolExecutor() as executor:
        results = list(executor.map(process_data, datasets))
    return results
```

### Async/Await 用於並發 I/O

```python
import asyncio

async def fetch_async(url: str) -> str:
    """Fetch a URL asynchronously."""
    import aiohttp
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            return await response.text()

async def fetch_all(urls: list[str]) -> dict[str, str]:
    """Fetch multiple URLs concurrently."""
    tasks = [fetch_async(url) for url in urls]
    results = await asyncio.gather(*tasks, return_exceptions=True)
    return dict(zip(urls, results))
```

## 套件組織

### 標準專案結構

```
myproject/
├── src/
│   └── mypackage/
│       ├── __init__.py
│       ├── main.py
│       ├── api/
│       │   ├── __init__.py
│       │   └── routes.py
│       ├── models/
│       │   ├── __init__.py
│       │   └── user.py
│       └── utils/
│           ├── __init__.py
│           └── helpers.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_api.py
│   └── test_models.py
├── pyproject.toml
├── README.md
└── .gitignore
```

### Import 慣例

```python
# Good: Import 順序 - 標準函式庫、第三方、本地
import os
import sys
from pathlib import Path

import requests
from fastapi import FastAPI

from mypackage.models import User
from mypackage.utils import format_name

# Good: 使用 isort 自動排序 import
# pip install isort
```

### __init__.py 用於套件匯出

```python
# mypackage/__init__.py
"""mypackage - A sample Python package."""

__version__ = "1.0.0"

# 在套件層級匯出主要類別/函式
from mypackage.models import User, Post
from mypackage.utils import format_name

__all__ = ["User", "Post", "format_name"]
```

## 記憶體與效能

### 使用 __slots__ 提升記憶體效率

```python
# Bad: 一般類別使用 __dict__（更多記憶體）
class Point:
    def __init__(self, x: float, y: float):
        self.x = x
        self.y = y

# Good: __slots__ 減少記憶體使用
class Point:
    __slots__ = ['x', 'y']

    def __init__(self, x: float, y: float):
        self.x = x
        self.y = y
```

### 生成器用於大型資料

```python
# Bad: 在記憶體中回傳完整 list
def read_lines(path: str) -> list[str]:
    with open(path) as f:
        return [line.strip() for line in f]

# Good: 一次 yield 一行
def read_lines(path: str) -> Iterator[str]:
    with open(path) as f:
        for line in f:
            yield line.strip()
```

### 避免在迴圈中串接字串

```python
# Bad: 由於字串不可變性，O(n²)
result = ""
for item in items:
    result += str(item)

# Good: 使用 join，O(n)
result = "".join(str(item) for item in items)

# Good: 使用 StringIO 建構
from io import StringIO

buffer = StringIO()
for item in items:
    buffer.write(str(item))
result = buffer.getvalue()
```

## Python 工具整合

### 必要指令

```bash
# 程式碼格式化
black .
isort .

# Linting
ruff check .
pylint mypackage/

# 型別檢查
mypy .

# 測試
pytest --cov=mypackage --cov-report=html

# 安全掃描
bandit -r .

# 相依性管理
pip-audit
safety check
```

### pyproject.toml 設定

```toml
[project]
name = "mypackage"
version = "1.0.0"
requires-python = ">=3.9"
dependencies = [
    "requests>=2.31.0",
    "pydantic>=2.0.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.4.0",
    "pytest-cov>=4.1.0",
    "black>=23.0.0",
    "ruff>=0.1.0",
    "mypy>=1.5.0",
]

[tool.black]
line-length = 88
target-version = ['py39']

[tool.ruff]
line-length = 88
select = ["E", "F", "I", "N", "W"]

[tool.mypy]
python_version = "3.9"
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--cov=mypackage --cov-report=term-missing"
```

## 快速參考：Python 慣用寫法

| 慣用寫法 | 描述 |
|-------|-------------|
| EAFP | 請求原諒比請求許可更容易 |
| Context managers | 使用 `with` 進行資源管理 |
| List 推導式 | 用於簡單轉換 |
| 生成器 | 用於惰性求值和大型資料集 |
| Type hints | 標註函式簽章 |
| Dataclasses | 用於帶自動生成方法的資料容器 |
| `__slots__` | 用於記憶體優化 |
| f-strings | 用於字串格式化（Python 3.6+） |
| `pathlib.Path` | 用於路徑操作（Python 3.4+） |
| `enumerate` | 用於迴圈中的索引-元素對 |

## 應避免的反模式

```python
# Bad: 可變預設引數
def append_to(item, items=[]):
    items.append(item)
    return items

# Good: 使用 None 並建立新 list
def append_to(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items

# Bad: 用 type() 檢查型別
if type(obj) == list:
    process(obj)

# Good: 使用 isinstance
if isinstance(obj, list):
    process(obj)

# Bad: 用 == 與 None 比較
if value == None:
    process()

# Good: 使用 is
if value is None:
    process()

# Bad: from module import *
from os.path import *

# Good: 明確 import
from os.path import join, exists

# Bad: 裸 except
try:
    risky_operation()
except:
    pass

# Good: 特定例外
try:
    risky_operation()
except SpecificError as e:
    logger.error(f"Operation failed: {e}")
```

__請記住__：Python 程式碼應該可讀、明確，並遵循最小驚喜原則。有疑問時，優先考慮清晰度而非聰明。
