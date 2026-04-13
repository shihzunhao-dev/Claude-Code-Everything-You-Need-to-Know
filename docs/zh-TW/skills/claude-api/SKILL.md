---
name: claude-api
description: Python 和 TypeScript 的 Anthropic Claude API 模式。涵蓋 Messages API、streaming、tool use、vision、extended thinking、batches、prompt caching 和 Claude Agent SDK。在使用 Claude API 或 Anthropic SDK 建立應用程式時使用。
origin: ECC
---

# Claude API

使用 Anthropic Claude API 和 SDK 建立應用程式。

## 何時啟用

- 建立調用 Claude API 的應用程式
- 程式碼匯入 `anthropic`（Python）或 `@anthropic-ai/sdk`（TypeScript）
- 用戶詢問 Claude API 模式、tool use、streaming 或 vision
- 使用 Claude Agent SDK 實作 agent 工作流程
- 優化 API 成本、token 用量或延遲

## 模型選擇

| 模型 | ID | 最適合 |
|-------|-----|----------|
| Opus 4.1 | `claude-opus-4-1` | 複雜推理、架構、研究 |
| Sonnet 4 | `claude-sonnet-4-0` | 平衡程式設計、大多數開發任務 |
| Haiku 3.5 | `claude-3-5-haiku-latest` | 快速回應、高量、成本敏感 |

除非任務需要深度推理（Opus）或速度/成本優化（Haiku），否則預設使用 Sonnet 4。對於生產環境，優先使用固定快照 ID 而不是別名。

## Python SDK

### 安裝

```bash
pip install anthropic
```

### 基本訊息

```python
import anthropic

client = anthropic.Anthropic()  # 從環境讀取 ANTHROPIC_API_KEY

message = client.messages.create(
    model="claude-sonnet-4-0",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "解釋 Python 中的 async/await"}
    ]
)
print(message.content[0].text)
```

### Streaming

```python
with client.messages.stream(
    model="claude-sonnet-4-0",
    max_tokens=1024,
    messages=[{"role": "user", "content": "寫一首關於程式設計的俳句"}]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

### System Prompt

```python
message = client.messages.create(
    model="claude-sonnet-4-0",
    max_tokens=1024,
    system="你是一位資深 Python 開發者。保持簡潔。",
    messages=[{"role": "user", "content": "審查這個函式"}]
)
```

## TypeScript SDK

### 安裝

```bash
npm install @anthropic-ai/sdk
```

### 基本訊息

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic(); // 從環境讀取 ANTHROPIC_API_KEY

const message = await client.messages.create({
  model: "claude-sonnet-4-0",
  max_tokens: 1024,
  messages: [
    { role: "user", content: "解釋 TypeScript 中的 async/await" }
  ],
});
console.log(message.content[0].text);
```

### Streaming

```typescript
const stream = client.messages.stream({
  model: "claude-sonnet-4-0",
  max_tokens: 1024,
  messages: [{ role: "user", content: "寫一首俳句" }],
});

for await (const event of stream) {
  if (event.type === "content_block_delta" && event.delta.type === "text_delta") {
    process.stdout.write(event.delta.text);
  }
}
```

## Tool Use

定義工具並讓 Claude 調用它們：

```python
tools = [
    {
        "name": "get_weather",
        "description": "獲取某地的當前天氣",
        "input_schema": {
            "type": "object",
            "properties": {
                "location": {"type": "string", "description": "城市名稱"},
                "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
            },
            "required": ["location"]
        }
    }
]

message = client.messages.create(
    model="claude-sonnet-4-0",
    max_tokens=1024,
    tools=tools,
    messages=[{"role": "user", "content": "舊金山的天氣怎麼樣？"}]
)

# 處理 tool use 回應
for block in message.content:
    if block.type == "tool_use":
        # 用 block.input 執行工具
        result = get_weather(**block.input)
        # 回傳結果
        follow_up = client.messages.create(
            model="claude-sonnet-4-0",
            max_tokens=1024,
            tools=tools,
            messages=[
                {"role": "user", "content": "舊金山的天氣怎麼樣？"},
                {"role": "assistant", "content": message.content},
                {"role": "user", "content": [
                    {"type": "tool_result", "tool_use_id": block.id, "content": str(result)}
                ]}
            ]
        )
```

## Vision

發送圖片進行分析：

```python
import base64

with open("diagram.png", "rb") as f:
    image_data = base64.standard_b64encode(f.read()).decode("utf-8")

message = client.messages.create(
    model="claude-sonnet-4-0",
    max_tokens=1024,
    messages=[{
        "role": "user",
        "content": [
            {"type": "image", "source": {"type": "base64", "media_type": "image/png", "data": image_data}},
            {"type": "text", "text": "描述這個圖表"}
        ]
    }]
)
```

## Extended Thinking

用於複雜推理任務：

```python
message = client.messages.create(
    model="claude-sonnet-4-0",
    max_tokens=16000,
    thinking={
        "type": "enabled",
        "budget_tokens": 10000
    },
    messages=[{"role": "user", "content": "逐步解決這個數學問題..."}]
)

for block in message.content:
    if block.type == "thinking":
        print(f"思考：{block.thinking}")
    elif block.type == "text":
        print(f"答案：{block.text}")
```

## Prompt Caching

快取大型 system prompt 或 context 以降低成本：

```python
message = client.messages.create(
    model="claude-sonnet-4-0",
    max_tokens=1024,
    system=[
        {"type": "text", "text": large_system_prompt, "cache_control": {"type": "ephemeral"}}
    ],
    messages=[{"role": "user", "content": "關於快取 context 的問題"}]
)
# 檢查快取使用量
print(f"快取讀取：{message.usage.cache_read_input_tokens}")
print(f"快取建立：{message.usage.cache_creation_input_tokens}")
```

## Batches API

以 50% 的成本降低非同步處理大量請求：

```python
import time

batch = client.messages.batches.create(
    requests=[
        {
            "custom_id": f"request-{i}",
            "params": {
                "model": "claude-sonnet-4-0",
                "max_tokens": 1024,
                "messages": [{"role": "user", "content": prompt}]
            }
        }
        for i, prompt in enumerate(prompts)
    ]
)

# 輪詢完成狀態
while True:
    status = client.messages.batches.retrieve(batch.id)
    if status.processing_status == "ended":
        break
    time.sleep(30)

# 獲取結果
for result in client.messages.batches.results(batch.id):
    print(result.result.message.content[0].text)
```

## Claude Agent SDK

建立多步驟 agent：

```python
# 注意：Agent SDK API 介面可能會更改——請查閱官方文件
import anthropic

# 將工具定義為函式
tools = [{
    "name": "search_codebase",
    "description": "在程式碼庫中搜索相關程式碼",
    "input_schema": {
        "type": "object",
        "properties": {"query": {"type": "string"}},
        "required": ["query"]
    }
}]

# 用 tool use 執行 agentic loop
client = anthropic.Anthropic()
messages = [{"role": "user", "content": "審查 auth 模組的安全問題"}]

while True:
    response = client.messages.create(
        model="claude-sonnet-4-0",
        max_tokens=4096,
        tools=tools,
        messages=messages,
    )
    if response.stop_reason == "end_turn":
        break
    # 處理工具調用並繼續 loop
    messages.append({"role": "assistant", "content": response.content})
    # ... 執行工具並附加 tool_result 訊息
```

## 成本優化

| 策略 | 節省 | 何時使用 |
|----------|---------|-------------|
| Prompt caching | 快取 token 最高 90% | 重複的 system prompt 或 context |
| Batches API | 50% | 非時間敏感的批量處理 |
| 用 Haiku 取代 Sonnet | ~75% | 簡單任務、分類、提取 |
| 較短的 max_tokens | 可變 | 當你知道輸出會很短時 |
| Streaming | 無（成本相同）| 更好的 UX，相同價格 |

## 錯誤處理

```python
import time

from anthropic import APIError, RateLimitError, APIConnectionError

try:
    message = client.messages.create(...)
except RateLimitError:
    # 退避並重試
    time.sleep(60)
except APIConnectionError:
    # 網路問題，帶退避重試
    pass
except APIError as e:
    print(f"API 錯誤 {e.status_code}: {e.message}")
```

## 環境設定

```bash
# 必需
export ANTHROPIC_API_KEY="your-api-key-here"

# 可選：設定預設模型
export ANTHROPIC_MODEL="claude-sonnet-4-0"
```

永遠不要硬編碼 API 金鑰。始終使用環境變數。
