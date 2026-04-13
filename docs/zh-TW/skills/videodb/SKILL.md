---
name: videodb
description: 影片與音訊的感知、理解與行動。感知——從本地檔案、URL、RTSP/直播串流或即時桌面錄製進行擷取；返回即時 context 和可播放串流連結。理解——擷取影格、建立視覺/語義/時間索引，並以時間戳記和自動剪輯搜尋時刻。行動——轉碼與標準化（codec、fps、解析度、長寬比）、時間軸編輯（字幕、文字/圖片疊加、品牌、音訊疊加、配音、翻譯）、生成媒體資源（圖片、音訊、影片），以及從直播串流或桌面捕捉建立即時事件警示。
origin: ECC
allowed-tools: Read Grep Glob Bash(python:*)
argument-hint: "[task description]"
---

# VideoDB Skill

**影片、直播串流和桌面工作階段的感知 + 記憶 + 行動。**

## 使用時機

### 桌面感知
- 啟動/停止**桌面工作階段**，捕捉**螢幕、麥克風和系統音訊**
- 串流**即時 context** 並儲存**情節式工作階段記憶**
- 對螢幕上的說話內容和發生的事件執行**即時警示/觸發**
- 產生**工作階段摘要**、可搜尋的時間軸和**可播放的證據連結**

### 影片擷取 + 串流
- 擷取**檔案或 URL** 並返回**可播放的網頁串流連結**
- 轉碼/標準化：**codec、bitrate、fps、解析度、長寬比**

### 索引 + 搜尋（時間戳記 + 證據）
- 建立**視覺**、**語音**和**關鍵字**索引
- 搜尋並以**時間戳記**和**可播放證據**返回確切時刻
- 從搜尋結果自動建立**剪輯**

### 時間軸編輯 + 生成
- 字幕：**生成**、**翻譯**、**嵌入**
- 疊加：**文字/圖片/品牌**、動態字幕
- 音訊：**背景音樂**、**旁白**、**配音**
- 透過**時間軸操作**進行程式化合成和匯出

### 直播串流（RTSP）+ 監控
- 連接 **RTSP/直播串流**
- 執行**即時視覺和語音理解**，並為監控工作流程發出**事件/警示**

## 運作方式

### 常見輸入
- 本地**檔案路徑**、公開 **URL** 或 **RTSP URL**
- 桌面捕捉請求：**啟動 / 停止 / 摘要工作階段**
- 所需操作：取得理解的 context、轉碼規格、索引規格、搜尋查詢、剪輯範圍、時間軸編輯、警示規則

### 常見輸出
- **串流 URL**
- 帶有**時間戳記**和**證據連結**的搜尋結果
- 生成的資源：字幕、音訊、圖片、剪輯
- 直播串流的**事件/警示 payload**
- 桌面**工作階段摘要**和記憶條目

### 執行 Python 程式碼

執行任何 VideoDB 程式碼之前，請切換到專案目錄並載入環境變數：

```python
from dotenv import load_dotenv
load_dotenv(".env")

import videodb
conn = videodb.connect()
```

這會從以下位置讀取 `VIDEO_DB_API_KEY`：
1. 環境（若已匯出）
2. 目前目錄中的專案 `.env` 檔案

若 key 遺失，`videodb.connect()` 會自動引發 `AuthenticationError`。

短的內嵌指令可行時，不要撰寫 script 檔案。

撰寫內嵌 Python（`python -c "..."`）時，務必使用格式正確的程式碼——用分號分隔陳述式並保持可讀性。超過約 3 個陳述式時，改用 heredoc：

```bash
python << 'EOF'
from dotenv import load_dotenv
load_dotenv(".env")

import videodb
conn = videodb.connect()
coll = conn.get_collection()
print(f"Videos: {len(coll.get_videos())}")
EOF
```

### 設定

當使用者要求「setup videodb」或類似操作時：

### 1. 安裝 SDK

```bash
pip install "videodb[capture]" python-dotenv
```

若 `videodb[capture]` 在 Linux 上失敗，不帶 capture extra 安裝：

```bash
pip install videodb python-dotenv
```

### 2. 設定 API key

使用者必須使用**任一**方式設定 `VIDEO_DB_API_KEY`：

- **在終端匯出**（在啟動 Claude 之前）：`export VIDEO_DB_API_KEY=your-key`
- **專案 `.env` 檔案**：在專案的 `.env` 檔案中儲存 `VIDEO_DB_API_KEY=your-key`

在 [console.videodb.io](https://console.videodb.io) 取得免費 API key（50 次免費上傳，無需信用卡）。

**不要**自行讀取、撰寫或處理 API key。務必讓使用者自行設定。

### 快速參考

### 上傳媒體

```python
# URL
video = coll.upload(url="https://example.com/video.mp4")

# YouTube
video = coll.upload(url="https://www.youtube.com/watch?v=VIDEO_ID")

# 本地檔案
video = coll.upload(file_path="/path/to/video.mp4")
```

### 文字稿 + 字幕

```python
# force=True 跳過影片已索引的錯誤
video.index_spoken_words(force=True)
text = video.get_transcript_text()
stream_url = video.add_subtitle()
```

### 在影片內搜尋

```python
from videodb.exceptions import InvalidRequestError

video.index_spoken_words(force=True)

# 找不到結果時 search() 會引發 InvalidRequestError。
# 務必用 try/except 包裝，並將「No results found」視為空結果。
try:
    results = video.search("product demo")
    shots = results.get_shots()
    stream_url = results.compile()
except InvalidRequestError as e:
    if "No results found" in str(e):
        shots = []
    else:
        raise
```

### 場景搜尋

```python
import re
from videodb import SearchType, IndexType, SceneExtractionType
from videodb.exceptions import InvalidRequestError

# index_scenes() 沒有 force 參數——若場景索引已存在會引發錯誤。
# 從錯誤中提取現有的索引 ID。
try:
    scene_index_id = video.index_scenes(
        extraction_type=SceneExtractionType.shot_based,
        prompt="Describe the visual content in this scene.",
    )
except Exception as e:
    match = re.search(r"id\s+([a-f0-9]+)", str(e))
    if match:
        scene_index_id = match.group(1)
    else:
        raise

# 使用 score_threshold 過濾低相關性雜訊（建議：0.3 以上）
try:
    results = video.search(
        query="person writing on a whiteboard",
        search_type=SearchType.semantic,
        index_type=IndexType.scene,
        scene_index_id=scene_index_id,
        score_threshold=0.3,
    )
    shots = results.get_shots()
    stream_url = results.compile()
except InvalidRequestError as e:
    if "No results found" in str(e):
        shots = []
    else:
        raise
```

### 時間軸編輯

**重要：** 建立時間軸前務必驗證時間戳記：
- `start` 必須 >= 0（負值會被靜默接受但產生損壞的輸出）
- `start` 必須 < `end`
- `end` 必須 <= `video.length`

```python
from videodb.timeline import Timeline
from videodb.asset import VideoAsset, TextAsset, TextStyle

timeline = Timeline(conn)
timeline.add_inline(VideoAsset(asset_id=video.id, start=10, end=30))
timeline.add_overlay(0, TextAsset(text="The End", duration=3, style=TextStyle(fontsize=36)))
stream_url = timeline.generate_stream()
```

### 轉碼影片（解析度/品質變更）

```python
from videodb import TranscodeMode, VideoConfig, AudioConfig

# 在伺服器端變更解析度、品質或長寬比
job_id = conn.transcode(
    source="https://example.com/video.mp4",
    callback_url="https://example.com/webhook",
    mode=TranscodeMode.economy,
    video_config=VideoConfig(resolution=720, quality=23, aspect_ratio="16:9"),
    audio_config=AudioConfig(mute=False),
)
```

### 重新框架長寬比（用於社群平台）

**警告：** `reframe()` 是緩慢的伺服器端操作。對於長影片，可能需要數分鐘且可能逾時。最佳實踐：
- 盡可能使用 `start`/`end` 限制在短片段
- 對完整長度影片，使用 `callback_url` 進行非同步處理
- 先在 `Timeline` 上剪輯影片，再對較短的結果重新框架

```python
from videodb import ReframeMode

# 始終優先重新框架短片段：
reframed = video.reframe(start=0, end=60, target="vertical", mode=ReframeMode.smart)

# 完整長度影片的非同步重新框架（返回 None，結果透過 webhook）：
video.reframe(target="vertical", callback_url="https://example.com/webhook")

# 預設值："vertical"（9:16）、"square"（1:1）、"landscape"（16:9）
reframed = video.reframe(start=0, end=60, target="square")

# 自訂尺寸
reframed = video.reframe(start=0, end=60, target={"width": 1280, "height": 720})
```

### 生成式媒體

```python
image = coll.generate_image(
    prompt="a sunset over mountains",
    aspect_ratio="16:9",
)
```

## 錯誤處理

```python
from videodb.exceptions import AuthenticationError, InvalidRequestError

try:
    conn = videodb.connect()
except AuthenticationError:
    print("Check your VIDEO_DB_API_KEY")

try:
    video = coll.upload(url="https://example.com/video.mp4")
except InvalidRequestError as e:
    print(f"Upload failed: {e}")
```

### 常見陷阱

| 情境 | 錯誤訊息 | 解決方案 |
|------|---------|---------|
| 索引已索引的影片 | `Spoken word index for video already exists` | 使用 `video.index_spoken_words(force=True)` 跳過已索引的情況 |
| 場景索引已存在 | `Scene index with id XXXX already exists` | 使用 `re.search(r"id\s+([a-f0-9]+)", str(e))` 從錯誤中提取現有的 `scene_index_id` |
| 搜尋找不到結果 | `InvalidRequestError: No results found` | 捕捉例外並視為空結果（`shots = []`）|
| Reframe 逾時 | 長影片無限期阻塞 | 使用 `start`/`end` 限制片段，或傳遞 `callback_url` 進行非同步 |
| Timeline 上的負時間戳記 | 靜默產生損壞的串流 | 建立 `VideoAsset` 前務必驗證 `start >= 0` |
| `generate_video()` / `create_collection()` 失敗 | `Operation not allowed` 或 `maximum limit` | 方案限制功能——告知使用者方案限制 |

## 範例

### 標準提示
- 「Start desktop capture and alert when a password field appears.」
- 「Record my session and produce an actionable summary when it ends.」
- 「Ingest this file and return a playable stream link.」
- 「Index this folder and find every scene with people, return timestamps.」
- 「Generate subtitles, burn them in, and add light background music.」
- 「Connect this RTSP URL and alert when a person enters the zone.」

### 螢幕錄製（桌面捕捉）

使用 `ws_listener.py` 在錄製工作階段中捕捉 WebSocket 事件。桌面捕捉僅支援 **macOS**。

#### 快速開始

1. **選擇狀態目錄**：`STATE_DIR="${VIDEODB_EVENTS_DIR:-$HOME/.local/state/videodb}"`
2. **啟動監聽器**：`VIDEODB_EVENTS_DIR="$STATE_DIR" python scripts/ws_listener.py --clear "$STATE_DIR" &`
3. **取得 WebSocket ID**：`cat "$STATE_DIR/videodb_ws_id"`
4. **執行捕捉程式碼**（完整工作流程請參見 reference/capture.md）
5. **事件寫入**：`$STATE_DIR/videodb_events.jsonl`

每次開始新的捕捉執行時使用 `--clear`，以免舊的文字稿和視覺事件洩漏到新工作階段。

#### 查詢事件

```python
import json
import os
import time
from pathlib import Path

events_dir = Path(os.environ.get("VIDEODB_EVENTS_DIR", Path.home() / ".local" / "state" / "videodb"))
events_file = events_dir / "videodb_events.jsonl"
events = []

if events_file.exists():
    with events_file.open(encoding="utf-8") as handle:
        for line in handle:
            try:
                events.append(json.loads(line))
            except json.JSONDecodeError:
                continue

transcripts = [e["data"]["text"] for e in events if e.get("channel") == "transcript"]
cutoff = time.time() - 300
recent_visual = [
    e for e in events
    if e.get("channel") == "visual_index" and e["unix_ts"] > cutoff
]
```

## 補充文件

參考文件位於此 SKILL.md 檔案相鄰的 `reference/` 目錄。如有需要，使用 Glob tool 定位。

- [reference/api-reference.md](reference/api-reference.md) - 完整 VideoDB Python SDK API 參考
- [reference/search.md](reference/search.md) - 影片搜尋深度指南（語音和場景搜尋）
- [reference/editor.md](reference/editor.md) - 時間軸編輯、資源和合成
- [reference/streaming.md](reference/streaming.md) - HLS 串流和即時播放
- [reference/generative.md](reference/generative.md) - AI 驅動的媒體生成（圖片、影片、音訊）
- [reference/rtstream.md](reference/rtstream.md) - 直播串流擷取工作流程（RTSP/RTMP）
- [reference/rtstream-reference.md](reference/rtstream-reference.md) - RTStream SDK 方法和 AI pipeline
- [reference/capture.md](reference/capture.md) - 桌面捕捉工作流程
- [reference/capture-reference.md](reference/capture-reference.md) - Capture SDK 和 WebSocket 事件
- [reference/use-cases.md](reference/use-cases.md) - 常見影片處理模式和範例

**當 VideoDB 支援該操作時，不要使用 ffmpeg、moviepy 或本地編碼工具**。以下操作均由 VideoDB 在伺服器端處理——剪輯、合併剪輯、疊加音訊或音樂、新增字幕、文字/圖片疊加、轉碼、解析度變更、平台需求的長寬比轉換、調整大小、轉錄和媒體生成。僅對 reference/editor.md 的限制中列出的操作回退到本地工具（轉場、速度變更、裁切/縮放、色彩分級、音量混合）。

### 何時使用什麼

| 問題 | VideoDB 解決方案 |
|------|----------------|
| 平台拒絕影片長寬比或解析度 | `video.reframe()` 或帶有 `VideoConfig` 的 `conn.transcode()` |
| 需要為 Twitter/Instagram/TikTok 調整影片大小 | `video.reframe(target="vertical")` 或 `target="square"` |
| 需要變更解析度（例如 1080p → 720p）| 帶有 `VideoConfig(resolution=720)` 的 `conn.transcode()` |
| 需要在影片上疊加音訊/音樂 | `Timeline` 上的 `AudioAsset` |
| 需要新增字幕 | `video.add_subtitle()` 或 `CaptionAsset` |
| 需要合併/剪輯片段 | `Timeline` 上的 `VideoAsset` |
| 需要生成旁白、音樂或音效 | `coll.generate_voice()`、`generate_music()`、`generate_sound_effect()` |

## 來源

此 skill 的參考資料在本地以 `skills/videodb/reference/` 方式存放。
執行時使用上方的本地副本，而非跟隨外部儲存庫連結。
