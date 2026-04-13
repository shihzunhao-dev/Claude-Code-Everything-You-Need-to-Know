---
name: video-editing
description: AI 輔助影片剪輯工作流程，用於剪切、結構化和增強真實素材。涵蓋從原始素材捕獲、FFmpeg、Remotion、ElevenLabs、fal.ai 到 Descript 或 CapCut 最終潤色的完整 pipeline。當使用者想要剪輯影片、剪切素材、製作 vlog 或建立影片內容時使用。
origin: ECC
---

# Video Editing

AI 輔助真實素材剪輯。不是從 prompt 生成。快速剪輯現有影片。

## 啟動時機

- 使用者想要剪輯、剪切或結構化影片素材
- 將長錄製轉為短形式內容
- 從原始素材建立 vlog、教學或 demo 影片
- 在現有影片上新增覆層、字幕、音樂或配音
- 為不同平台重新框架影片（YouTube、TikTok、Instagram）

## 核心論點

AI 影片剪輯在停止要求它建立整個影片、開始用它壓縮、結構化和增強真實素材時才有用。價值不在生成。價值在壓縮。

## Pipeline

```
Screen Studio / 原始素材
  → Claude / Codex
  → FFmpeg
  → Remotion
  → ElevenLabs / fal.ai
  → Descript 或 CapCut
```

每一層都有特定的工作。不要跳過層次。不要試圖讓一個工具做所有事情。

## 層次 1：捕獲（Screen Studio / 原始素材）

收集來源材料：
- **Screen Studio**：應用程式 demo、編碼工作階段、瀏覽器工作流程的精緻螢幕錄製
- **原始攝影機素材**：vlog 素材、訪談、活動錄製
- **透過 VideoDB 的桌面捕獲**：含即時 context 的工作階段錄製

## 層次 2：組織（Claude / Codex）

使用 Claude Code 或 Codex：
- **轉錄和標記**：產生文字稿，識別主題
- **規劃結構**：決定保留什麼、剪切什麼、順序
- **識別死板部分**：找暫停、離題、重複的鏡次
- **產生剪輯決策清單**：剪切的時間戳
- **建立 FFmpeg 和 Remotion 程式碼**

## 層次 3：確定性剪切（FFmpeg）

### 依時間戳萃取片段

```bash
ffmpeg -i raw.mp4 -ss 00:12:30 -to 00:15:45 -c copy segment_01.mp4
```

### 從剪輯決策清單批次剪切

```bash
while IFS=, read -r start end label; do
  ffmpeg -i raw.mp4 -ss "$start" -to "$end" -c copy "segments/${label}.mp4"
done < cuts.txt
```

### 串接片段

```bash
for f in segments/*.mp4; do echo "file '$f'"; done > concat.txt
ffmpeg -f concat -safe 0 -i concat.txt -c copy assembled.mp4
```

### 標準化音量

```bash
ffmpeg -i segment.mp4 -af loudnorm=I=-16:TP=-1.5:LRA=11 -c:v copy normalized.mp4
```

## 層次 4：可程式化組合（Remotion）

以下情況使用 Remotion：覆層（文字、圖片、品牌）、資料視覺化、動態圖形、可組合場景、產品 demo。

```tsx
import { AbsoluteFill, Sequence, Video } from "remotion";

export const VlogComposition: React.FC = () => {
  return (
    <AbsoluteFill>
      <Sequence from={0} durationInFrames={300}>
        <Video src="/segments/intro.mp4" />
      </Sequence>
    </AbsoluteFill>
  );
};
```

```bash
npx remotion render src/index.ts VlogComposition output.mp4
```

## 層次 5：生成資產（ElevenLabs / fal.ai）

只生成你需要的。不要生成整個影片。

- **ElevenLabs**：配音和旁白
- **fal.ai**：背景音樂、音效、縮略圖
- **VideoDB**：若已設定，使用 `generate_voice()`、`generate_music()`、`generate_sound_effect()`

## 層次 6：最終潤色（Descript / CapCut）

最後一層是人工的。使用傳統編輯器進行：
- **節奏**：調整感覺太快或太慢的剪輯
- **字幕**：自動生成，然後手動清理
- **色彩分級**：基本校正和氛圍
- **最終音訊混合**：平衡語音、音樂和音效
- **匯出**：平台特定格式

## 社交媒體重新框架

| 平台 | 長寬比 | 解析度 |
|------|-------|--------|
| YouTube | 16:9 | 1920x1080 |
| TikTok / Reels | 9:16 | 1080x1920 |
| Instagram Feed | 1:1 | 1080x1080 |

```bash
# 16:9 轉 9:16（中央裁切）
ffmpeg -i input.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" vertical.mp4
```

## 關鍵原則

1. **剪輯，不要生成。** 此工作流程用於剪切真實素材，而非從 prompt 建立。
2. **結構先於風格。** 在觸碰任何視覺效果之前，在層次 2 中確定故事。
3. **FFmpeg 是骨幹。** 無聊但關鍵。長素材在此變得可管理。
4. **Remotion 用於可重複性。** 若你要做多次，將其做成 Remotion 元件。
5. **選擇性生成。** 只對不存在的資產使用 AI 生成，而非所有事物。
6. **品味是最後一層。** AI 清除重複工作。你做最終的創意決策。

## 相關 Skill

- `fal-ai-media`——AI 圖片、影片和音訊生成
- `videodb`——伺服器端影片處理、索引和串流
- `content-engine`——平台原生內容分發
