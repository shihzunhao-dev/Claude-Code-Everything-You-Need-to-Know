---
name: content-hash-cache-pattern
description: 使用 SHA-256 內容雜湊快取昂貴的檔案處理結果——路徑無關、自動失效，並具有服務層分離。
origin: ECC
---

# 內容雜湊檔案快取模式

使用 SHA-256 內容雜湊作為快取 key，快取昂貴的檔案處理結果（PDF 解析、文字提取、圖片分析）。與基於路徑的快取不同，此方法在檔案移動/重新命名後仍有效，並在內容變更時自動失效。

## 何時啟用

- 建構檔案處理 pipeline（PDF、圖片、文字提取）
- 處理成本高昂且相同檔案被重複處理
- 需要 `--cache/--no-cache` CLI 選項
- 想要在不修改現有純函式的情況下新增快取

## 核心模式

### 1. 基於內容雜湊的 Cache Key

使用檔案內容（而非路徑）作為 cache key：

```python
import hashlib
from pathlib import Path

_HASH_CHUNK_SIZE = 65536  # 大型檔案的 64KB 分塊

def compute_file_hash(path: Path) -> str:
    """SHA-256 的檔案內容（大型檔案分塊處理）。"""
    if not path.is_file():
        raise FileNotFoundError(f"File not found: {path}")
    sha256 = hashlib.sha256()
    with open(path, "rb") as f:
        while True:
            chunk = f.read(_HASH_CHUNK_SIZE)
            if not chunk:
                break
            sha256.update(chunk)
    return sha256.hexdigest()
```

**為何使用內容雜湊？** 檔案重新命名/移動 = 快取命中。內容變更 = 自動失效。不需要索引檔案。

### 2. 凍結的資料類別作為 Cache 項目

```python
from dataclasses import dataclass

@dataclass(frozen=True, slots=True)
class CacheEntry:
    file_hash: str
    source_path: str
    document: ExtractedDocument  # 快取的結果
```

### 3. 基於檔案的 Cache 儲存

每個 cache 項目儲存為 `{hash}.json`——依雜湊進行 O(1) 查找，不需要索引檔案。

```python
import json
from typing import Any

def write_cache(cache_dir: Path, entry: CacheEntry) -> None:
    cache_dir.mkdir(parents=True, exist_ok=True)
    cache_file = cache_dir / f"{entry.file_hash}.json"
    data = serialize_entry(entry)
    cache_file.write_text(json.dumps(data, ensure_ascii=False), encoding="utf-8")

def read_cache(cache_dir: Path, file_hash: str) -> CacheEntry | None:
    cache_file = cache_dir / f"{file_hash}.json"
    if not cache_file.is_file():
        return None
    try:
        raw = cache_file.read_text(encoding="utf-8")
        data = json.loads(raw)
        return deserialize_entry(data)
    except (json.JSONDecodeError, ValueError, KeyError):
        return None  # 將損壞視為快取未命中
```

### 4. 服務層封裝（SRP）

保持處理函式純粹。將快取作為獨立的服務層新增。

```python
def extract_with_cache(
    file_path: Path,
    *,
    cache_enabled: bool = True,
    cache_dir: Path = Path(".cache"),
) -> ExtractedDocument:
    """服務層：快取檢查 -> 提取 -> 快取寫入。"""
    if not cache_enabled:
        return extract_text(file_path)  # 純函式，不了解快取

    file_hash = compute_file_hash(file_path)

    # 檢查快取
    cached = read_cache(cache_dir, file_hash)
    if cached is not None:
        logger.info("Cache hit: %s (hash=%s)", file_path.name, file_hash[:12])
        return cached.document

    # 快取未命中 -> 提取 -> 儲存
    logger.info("Cache miss: %s (hash=%s)", file_path.name, file_hash[:12])
    doc = extract_text(file_path)
    entry = CacheEntry(file_hash=file_hash, source_path=str(file_path), document=doc)
    write_cache(cache_dir, entry)
    return doc
```

## 關鍵設計決策

| 決策 | 理由 |
|------|------|
| SHA-256 內容雜湊 | 路徑無關，內容變更時自動失效 |
| `{hash}.json` 檔案命名 | O(1) 查找，不需要索引檔案 |
| 服務層封裝 | SRP：提取保持純粹，快取是獨立的關注點 |
| 手動 JSON 序列化 | 完全控制凍結資料類別的序列化 |
| 損壞回傳 `None` | 優雅降級，下次執行時重新處理 |
| `cache_dir.mkdir(parents=True)` | 首次寫入時惰性建立目錄 |

## 最佳實踐

- **雜湊內容，而非路徑**——路徑會變，內容識別不會
- 雜湊時**分塊大型檔案**——避免將整個檔案載入記憶體
- **保持處理函式純粹**——它們不應了解快取任何事情
- **記錄快取命中/未命中**，附截斷的雜湊以便除錯
- **優雅處理損壞**——將無效的 cache 項目視為未命中，絕不崩潰

## 應避免的反模式

```python
# 糟糕：基於路徑的快取（檔案移動/重新命名時損壞）
cache = {"/path/to/file.pdf": result}

# 糟糕：在處理函式內新增快取邏輯（違反 SRP）
def extract_text(path, *, cache_enabled=False, cache_dir=None):
    if cache_enabled:  # 現在這個函式有兩個職責
        ...

# 糟糕：對巢狀凍結資料類別使用 dataclasses.asdict()
# （可能對複雜的巢狀型別造成問題）
data = dataclasses.asdict(entry)  # 改用手動序列化
```

## 何時使用

- 檔案處理 pipeline（PDF 解析、OCR、文字提取、圖片分析）
- 受益於 `--cache/--no-cache` 選項的 CLI 工具
- 跨執行中相同檔案重複出現的批次處理
- 在不修改現有純函式的情況下新增快取

## 何時不使用

- 必須始終是最新的資料（即時資訊流）
- 快取項目將非常龐大的情況（考慮改用串流）
- 結果依賴超出檔案內容的參數（例如，不同的提取設定）
