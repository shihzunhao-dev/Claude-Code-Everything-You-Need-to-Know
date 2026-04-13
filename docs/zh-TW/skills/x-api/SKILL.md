---
name: x-api
description: X/Twitter API 整合，用於發布推文、串接推文、讀取時間軸、搜尋和分析。涵蓋 OAuth 身份驗證模式、rate limit 和平台原生內容發布。當使用者想要以程式化方式與 X 互動時使用。
origin: ECC
---

# X API

以程式化方式與 X（Twitter）互動，用於發布、讀取、搜尋和分析。

## 啟動時機

- 使用者想要以程式化方式發布推文或串接推文
- 從 X 讀取時間軸、提及或使用者資料
- 在 X 上搜尋內容、趨勢或對話
- 建立 X 整合或 bot
- 分析和互動追蹤
- 使用者說「post to X」、「tweet」、「X API」或「Twitter API」

## 身份驗證

### OAuth 2.0 Bearer Token（僅應用程式）

最適合：讀取密集操作、搜尋、公開資料。

```bash
# 環境設定
export X_BEARER_TOKEN="your-bearer-token"
```

```python
import os
import requests

bearer = os.environ["X_BEARER_TOKEN"]
headers = {"Authorization": f"Bearer {bearer}"}

# 搜尋最近的推文
resp = requests.get(
    "https://api.x.com/2/tweets/search/recent",
    headers=headers,
    params={"query": "claude code", "max_results": 10}
)
tweets = resp.json()
```

### OAuth 1.0a（使用者 Context）

必要情況：發布推文、管理帳號、DM 和任何寫入流程。

```bash
# 環境設定——使用前 source
export X_CONSUMER_KEY="your-consumer-key"
export X_CONSUMER_SECRET="your-consumer-secret"
export X_ACCESS_TOKEN="your-access-token"
export X_ACCESS_TOKEN_SECRET="your-access-token-secret"
```

舊版別名如 `X_API_KEY`、`X_API_SECRET` 和 `X_ACCESS_SECRET` 可能存在於較舊的設定中。記錄或建立新流程時，優先使用 `X_CONSUMER_*` 和 `X_ACCESS_TOKEN_SECRET` 名稱。

```python
import os
from requests_oauthlib import OAuth1Session

oauth = OAuth1Session(
    os.environ["X_CONSUMER_KEY"],
    client_secret=os.environ["X_CONSUMER_SECRET"],
    resource_owner_key=os.environ["X_ACCESS_TOKEN"],
    resource_owner_secret=os.environ["X_ACCESS_TOKEN_SECRET"],
)
```

## 核心操作

### 發布推文

```python
resp = oauth.post(
    "https://api.x.com/2/tweets",
    json={"text": "Hello from Claude Code"}
)
resp.raise_for_status()
tweet_id = resp.json()["data"]["id"]
```

### 發布串接推文

```python
def post_thread(oauth, tweets: list[str]) -> list[str]:
    ids = []
    reply_to = None
    for text in tweets:
        payload = {"text": text}
        if reply_to:
            payload["reply"] = {"in_reply_to_tweet_id": reply_to}
        resp = oauth.post("https://api.x.com/2/tweets", json=payload)
        tweet_id = resp.json()["data"]["id"]
        ids.append(tweet_id)
        reply_to = tweet_id
    return ids
```

### 讀取使用者時間軸

```python
resp = requests.get(
    f"https://api.x.com/2/users/{user_id}/tweets",
    headers=headers,
    params={
        "max_results": 10,
        "tweet.fields": "created_at,public_metrics",
    }
)
```

### 搜尋推文

```python
resp = requests.get(
    "https://api.x.com/2/tweets/search/recent",
    headers=headers,
    params={
        "query": "from:affaanmustafa -is:retweet",
        "max_results": 10,
        "tweet.fields": "public_metrics,created_at",
    }
)
```

### 提取最近的原創貼文以進行聲音建模

```python
resp = requests.get(
    "https://api.x.com/2/tweets/search/recent",
    headers=headers,
    params={
        "query": "from:affaanmustafa -is:retweet -is:reply",
        "max_results": 25,
        "tweet.fields": "created_at,public_metrics",
    }
)
voice_samples = resp.json()
```

### 依使用者名稱取得使用者

```python
resp = requests.get(
    "https://api.x.com/2/users/by/username/affaanmustafa",
    headers=headers,
    params={"user.fields": "public_metrics,description,created_at"}
)
```

### 上傳媒體並發布

```python
# 媒體上傳使用 v1.1 endpoint

# 步驟 1：上傳媒體
media_resp = oauth.post(
    "https://upload.twitter.com/1.1/media/upload.json",
    files={"media": open("image.png", "rb")}
)
media_id = media_resp.json()["media_id_string"]

# 步驟 2：帶媒體發布
resp = oauth.post(
    "https://api.x.com/2/tweets",
    json={"text": "Check this out", "media": {"media_ids": [media_id]}}
)
```

## Rate Limit

X API rate limit 依 endpoint、身份驗證方法和帳號層級而異，且會隨時間變更。務必：
- 在硬編碼假設之前先查看目前的 X 開發者文件
- 在執行時讀取 `x-rate-limit-remaining` 和 `x-rate-limit-reset` 標頭
- 自動退避，而非依賴程式碼中的靜態表格

```python
import time

remaining = int(resp.headers.get("x-rate-limit-remaining", 0))
if remaining < 5:
    reset = int(resp.headers.get("x-rate-limit-reset", 0))
    wait = max(0, reset - int(time.time()))
    print(f"Rate limit approaching. Resets in {wait}s")
```

## 錯誤處理

```python
resp = oauth.post("https://api.x.com/2/tweets", json={"text": content})
if resp.status_code == 201:
    return resp.json()["data"]["id"]
elif resp.status_code == 429:
    reset = int(resp.headers["x-rate-limit-reset"])
    raise Exception(f"Rate limited. Resets at {reset}")
elif resp.status_code == 403:
    raise Exception(f"Forbidden: {resp.json().get('detail', 'check permissions')}")
else:
    raise Exception(f"X API error {resp.status_code}: {resp.text}")
```

## 安全性

- **絕不硬編碼 token。** 使用環境變數或 `.env` 檔案。
- **絕不提交 `.env` 檔案。** 新增至 `.gitignore`。
- **若遭洩露，輪換 token。** 在 developer.x.com 重新生成。
- **不需要寫入存取時使用唯讀 token。**
- **安全儲存 OAuth 密鑰**——不要放在原始程式碼或日誌中。

## 與 Content Engine 整合

使用 `brand-voice` 加上 `content-engine` 生成平台原生內容，然後透過 X API 發布：
1. 聲音匹配重要時提取最近的原創貼文
2. 建立或重用 `VOICE PROFILE`
3. 使用 `content-engine` 以 X 原生格式生成內容
4. 驗證長度和串接推文結構
5. 除非使用者明確要求立即發布，否則返回草稿以供核准
6. 僅在核准後透過 X API 發布
7. 透過 public_metrics 追蹤互動

## 相關 Skill

- `brand-voice` — 從真實的 X 和網站/來源素材建立可重用的聲音 profile
- `content-engine` — 為 X 生成平台原生內容
- `crosspost` — 跨 X、LinkedIn 和其他平台分發內容
- `connections-optimizer` — 在起草網絡驅動的外聯前重新組織 X 圖譜
