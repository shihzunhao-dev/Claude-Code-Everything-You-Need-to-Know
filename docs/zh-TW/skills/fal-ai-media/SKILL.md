---
name: fal-ai-media
description: 透過 fal.ai MCP 進行圖像、影片和音訊生成。當用戶需要使用 AI 生成或處理媒體內容時使用。
origin: ECC
---

# Fal AI Media

## 何時使用

- 使用文字描述生成圖像
- 創建或轉換影片內容
- 生成或處理音訊
- 進行圖像編輯（inpainting、outpainting、風格轉換）
- 建立媒體生成流水線

## 工具設定

需要 fal.ai MCP 伺服器已設定並含有效的 API 金鑰。

## 圖像生成

### 基本文字轉圖像

```
fal_run:
  model: "fal-ai/flux/schnell"  # 快速生成
  input:
    prompt: "a serene mountain landscape at sunset, photorealistic"
    image_size: "landscape_4_3"
    num_images: 1
```

### 高品質生成

```
fal_run:
  model: "fal-ai/flux-pro"  # 最高品質
  input:
    prompt: "detailed description..."
    image_size: "square_hd"
    num_inference_steps: 28
    guidance_scale: 3.5
```

### 常用模型

| 模型 | 用途 | 速度 |
|------|------|------|
| `fal-ai/flux/schnell` | 快速原型製作 | 極快 |
| `fal-ai/flux/dev` | 平衡品質與速度 | 快 |
| `fal-ai/flux-pro` | 最高品質 | 中等 |
| `fal-ai/stable-diffusion-v3-medium` | 通用生成 | 中等 |
| `fal-ai/aura-flow` | 藝術風格 | 中等 |

## 圖像編輯

### Inpainting（局部修改）

```
fal_run:
  model: "fal-ai/flux/dev/image-to-image"
  input:
    prompt: "replace the background with a forest"
    image_url: "https://example.com/image.jpg"
    strength: 0.85  # 0=保留原圖, 1=完全重新生成
```

### 圖像轉圖像

```
fal_run:
  model: "fal-ai/flux/dev/image-to-image"
  input:
    prompt: "same scene but in watercolor style"
    image_url: "https://example.com/source.jpg"
    strength: 0.6
```

## 影片生成

### 文字轉影片

```
fal_run:
  model: "fal-ai/kling-video/v1.5/pro/text-to-video"
  input:
    prompt: "a timelapse of flowers blooming"
    duration: "5"
    aspect_ratio: "16:9"
```

### 圖像轉影片

```
fal_run:
  model: "fal-ai/stable-video"
  input:
    image_url: "https://example.com/image.jpg"
    motion_bucket_id: 127  # 動作強度
    fps: 24
```

## 音訊生成

### 文字轉語音

```
fal_run:
  model: "fal-ai/kokoro"
  input:
    prompt: "Hello, this is a text to speech demo"
    voice: "af_sky"  # 選擇聲音
```

### 音樂生成

```
fal_run:
  model: "fal-ai/stable-audio"
  input:
    prompt: "upbeat electronic music for a product demo"
    seconds_total: 30
```

## Prompt 撰寫技巧

### 有效的圖像 Prompt 結構

```
[主題]，[風格/媒介]，[燈光]，[構圖]，[品質描述詞]

範例：
"a cozy coffee shop interior, warm afternoon lighting, 
bokeh background, shot on 35mm film, high detail, 
professional photography"
```

### 避免的常見錯誤

- 太短的描述（缺乏細節）
- 矛盾的指令（「真實的卡通風格」）
- 無意義的品質詞（「超高清 8K」沒有其他上下文）

## 非同步處理

對於長時間運行的生成任務：

```
# 提交任務
fal_submit:
  model: "fal-ai/kling-video/..."
  input: {...}
→ 返回: request_id

# 查詢狀態
fal_status:
  request_id: "xxx"

# 取得結果
fal_result:
  request_id: "xxx"
```

## 成本注意事項

- 高解析度圖像比低解析度消耗更多積分
- 影片生成成本通常高於圖像生成
- 使用 `/schnell` 模型進行原型，確認後再切換到 `/pro`
