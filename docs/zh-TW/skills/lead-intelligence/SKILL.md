---
name: lead-intelligence
description: AI 原生的潛在客戶情報和外展 pipeline。以 agent 驅動的訊號評分、互惠排名、暖路徑發現、來源衍生的聲調建模，以及跨 email、LinkedIn 和 X 的通道專屬外展，取代 Apollo、Clay 和 ZoomInfo。當使用者想要尋找、資格審核和接觸高價值聯絡人時使用。
origin: ECC
---

# 潛在客戶情報

以 agent 驅動的潛在客戶情報 pipeline，透過社群圖分析和暖路徑發現，尋找、評分並接觸高價值聯絡人。

## 啟用時機

- 使用者想要在特定產業中尋找潛在客戶
- 為合作夥伴、銷售或募資建立外展名單
- 研究應聯繫誰以及最佳的聯繫路徑
- 使用者說「find leads」、「outreach list」、「who should I reach out to」、「warm intros」
- 需要按相關性評分或排名聯絡人名單
- 想要映射共同連結以尋找暖介紹路徑

## 工具需求

### 必要
- **Exa MCP** — 對人物、公司和訊號的深度網路搜尋（`web_search_exa`）
- **X API** — 追蹤者/追蹤圖、互惠分析、近期活動（`X_BEARER_TOKEN`，加上寫入上下文憑證如 `X_CONSUMER_KEY`、`X_CONSUMER_SECRET`、`X_ACCESS_TOKEN`、`X_ACCESS_TOKEN_SECRET`）

### 可選（增強結果）
- **LinkedIn** — 若可用則使用直接 API，否則使用瀏覽器控制進行搜尋、個人資料檢查和草稿起草
- **Apollo/Clay API** — 若使用者有存取權，用於豐富交叉參考
- **GitHub MCP** — 用於以開發者為中心的潛在客戶資格審核
- **Apple Mail / Mail.app** — 無需自動發送即可起草冷郵件或暖郵件
- **瀏覽器控制** — 當 API 覆蓋率缺失或受限時用於 LinkedIn 和 X

## Pipeline 概覽

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐     ┌──────────────┐     ┌─────────────────┐
│ 1. 訊號     │────>│ 2. 互惠      │────>│ 3. 暖路徑       │────>│ 4. 豐富      │────>│ 5. 外展         │
│    評分     │     │    排名      │     │    發現         │     │              │     │    草稿         │
└─────────────┘     └──────────────┘     └─────────────────┘     └──────────────┘     └─────────────────┘
```

## 外展前的聲調

不要從通用銷售文案起草外發訊息。

每當使用者的聲調很重要時，先執行 `brand-voice`。重用其 `VOICE PROFILE` 而非在此 skill 內臨時重新衍生風格。

若可使用即時 X 存取，在起草前拉取近期原始貼文。若不行，使用提供的範例或現有最佳的 repo/網站材料。

## 第 1 階段：訊號評分

在目標垂直領域搜尋高訊號人物。根據以下內容為每個人分配權重：

| 訊號 | 權重 | 來源 |
|--------|--------|--------|
| 角色/職稱對齊 | 30% | Exa、LinkedIn |
| 產業匹配 | 25% | Exa 公司搜尋 |
| 近期主題活動 | 20% | X API 搜尋、Exa |
| 追蹤者數量 / 影響力 | 10% | X API |
| 地理位置接近 | 10% | Exa、LinkedIn |
| 與你內容的互動 | 5% | X API 互動 |

### 訊號搜尋方法

```python
# 步驟 1：定義目標參數
target_verticals = ["prediction markets", "AI tooling", "developer tools"]
target_roles = ["founder", "CEO", "CTO", "VP Engineering", "investor", "partner"]
target_locations = ["San Francisco", "New York", "London", "remote"]

# 步驟 2：Exa 深度搜尋人物
for vertical in target_verticals:
    results = web_search_exa(
        query=f"{vertical} {role} founder CEO",
        category="company",
        numResults=20
    )
    # 為每個結果評分

# 步驟 3：X API 搜尋活躍聲音
x_search = search_recent_tweets(
    query="prediction markets OR AI tooling OR developer tools",
    max_results=100
)
# 提取並評分唯一作者
```

## 第 2 階段：互惠排名

對每個已評分的目標，分析使用者的社群圖以尋找最暖的路徑。

### 排名模型

1. 拉取使用者的 X 追蹤清單和 LinkedIn 連結
2. 對每個高訊號目標，檢查共同連結
3. 應用 `social-graph-ranker` 模型評分橋接價值
4. 按以下因素排名互惠聯絡人：

| 因素 | 權重 |
|--------|--------|
| 與目標的連結數量 | 40% — 最高權重，連結越多 = 排名越高 |
| 互惠聯絡人的當前角色/公司 | 20% — 決策者 vs 個人貢獻者 |
| 互惠聯絡人的位置 | 15% — 同城市 = 更容易介紹 |
| 產業對齊 | 15% — 同垂直領域 = 自然介紹 |
| 互惠聯絡人的 X handle / LinkedIn | 10% — 可識別性以便外展 |

標準規則：

```text
當使用者想要圖數學本身、作為獨立報告的橋接排名，或明確的衰減模型調整時，
使用 social-graph-ranker。
```

在此 skill 中，使用相同的加權橋接模型：

```text
B(m) = Σ_{t ∈ T} w(t) · λ^(d(m,t) - 1)
R(m) = B_ext(m) · (1 + β · engagement(m))
```

解讀：
- 第 1 層：高 `R(m)` 和直接橋接路徑 -> 暖介紹請求
- 第 2 層：中等 `R(m)` 和一跳橋接路徑 -> 條件介紹請求
- 第 3 層：沒有可行橋接 -> 使用相同潛在客戶記錄的直接冷外展

### 輸出格式

```

若使用者明確想要單獨的排名引擎、視覺化的數學，或在完整潛在客戶工作流程之外評分的網路，
先將 `social-graph-ranker` 作為獨立階段執行，然後將結果回饋到此 pipeline。
MUTUAL RANKING REPORT
=====================

#1  @mutual_handle (Score: 92)
    Name: Jane Smith
    Role: Partner @ Acme Ventures
    Location: San Francisco
    Connections to targets: 7
    Connected to: @target1, @target2, @target3, @target4, @target5, @target6, @target7
    Best intro path: Jane invested in Target1's company

#2  @mutual_handle2 (Score: 85)
    ...
```

## 第 3 階段：暖路徑發現

對每個目標，尋找最短的介紹鏈：

```
你 ──[追蹤]──> 互惠聯絡人 A ──[投資]──> 目標公司
你 ──[追蹤]──> 互惠聯絡人 B ──[共同創辦]──> 目標人物
你 ──[在活動上遇見]──> 活動 ──[同樣出席]──> 目標人物
```

### 路徑類型（按暖度排序）
1. **直接互惠** — 你們都追蹤/認識同一個人
2. **投資組合連結** — 互惠聯絡人投資或顧問目標公司
3. **同事/校友** — 互惠聯絡人在同一家公司工作或就讀同一所學校
4. **活動重疊** — 都參加了同一個研討會/計畫
5. **內容互動** — 目標與互惠聯絡人的內容互動，反之亦然

## 第 4 階段：豐富

對每個合格的潛在客戶，拉取：

- 全名、當前職稱、公司
- 公司規模、融資階段、近期新聞
- 近期 X 貼文（最近 30 天）— 主題、語調、興趣
- 與使用者的共同興趣（共同追蹤、類似內容）
- 近期公司事件（產品發布、融資輪、招聘）

### 豐富來源
- Exa：公司資料、新聞、部落格文章
- X API：近期推文、個人簡介、追蹤者
- GitHub：開源貢獻（以開發者為中心的潛在客戶）
- LinkedIn（透過 browser-use）：完整個人資料、經歷、教育

## 第 5 階段：外展草稿

為每個潛在客戶產生個人化外展。草稿應符合來源衍生的聲調 profile 和目標通道。

### 通道規則

#### Email

- 用於最高價值的冷外展、暖介紹、投資人外展和合作夥伴請求
- 當可用本地桌面控制時，預設在 Apple Mail / Mail.app 中起草
- 先建立草稿，除非使用者明確要求，否則不自動發送
- 主旨行應明確具體，而非巧妙

#### LinkedIn

- 當目標在 LinkedIn 活躍、當 LinkedIn 上的互惠圖上下文更強，或當 email 信心低時使用
- 若可用則偏好 API 存取
- 否則使用瀏覽器控制檢查個人資料、近期活動並起草訊息
- 比 email 更短，避免假裝的職業溫度

#### X

- 用於公開發布行為很重要的高上下文 operator、建設者或投資人外展
- 偏好 API 存取進行搜尋、時間軸和互動分析
- 需要時回退到瀏覽器控制
- DM 和公開回覆應比 email 更精簡，並應引用目標時間軸上的真實內容

#### 通道選擇啟發法

按此順序選擇一個主要通道：

1. 透過 email 的暖介紹
2. 直接 email
3. LinkedIn DM
4. X DM 或回覆

只有在有充分理由且節奏不會感覺像垃圾郵件時，才使用多通道。

### 暖介紹請求（給互惠聯絡人）

目標：

- 一個清晰的請求
- 一個此介紹有意義的具體理由
- 若需要則易於轉發的摘要

避免：

- 過度解釋你的公司
- 堆疊社會證明
- 聽起來像募資範本

### 直接冷外展（給目標）

目標：

- 從具體且近期的事情開始
- 解釋為何此配對是真實的
- 提出一個低阻力的請求

避免：

- 通用讚美
- 功能傾倒
- 廣泛的請求，如「很樂意聯繫」
- 強迫性的修辭問句

### 執行模式

對每個目標，產生：

1. 建議的通道
2. 該通道最好的原因
3. 訊息草稿
4. 可選的追蹤草稿
5. 若 email 是選擇的通道且 Apple Mail 可用，建立草稿而非只回傳文字

若瀏覽器控制可用：

- LinkedIn：檢查目標個人資料、近期活動和互惠上下文，然後起草或準備訊息
- X：檢查近期貼文或回覆，然後起草 DM 或公開回覆語言

若桌面自動化可用：

- Apple Mail：建立帶有主旨、內文和收件人的電子郵件草稿

在未獲使用者明確批准的情況下，不要自動發送訊息。

### 反模式

- 沒有個人化的通用範本
- 解釋整個公司的長段落
- 一條訊息中有多個請求
- 沒有具體內容的假熟悉
- 帶有可見合併欄位的批量發送訊息
- 用於 email、LinkedIn 和 X 的相同文案
- 平台塑造的垃圾而非作者的真實聲音

## 設定

使用者應設定這些環境變數：

```bash
# 必要
export X_BEARER_TOKEN="..."
export X_ACCESS_TOKEN="..."
export X_ACCESS_TOKEN_SECRET="..."
export X_CONSUMER_KEY="..."
export X_CONSUMER_SECRET="..."
export EXA_API_KEY="..."

# 可選
export LINKEDIN_COOKIE="..." # 用於 browser-use LinkedIn 存取
export APOLLO_API_KEY="..."  # 用於 Apollo 豐富
```

## Agents

此 skill 在 `agents/` 子目錄中包含專業 agent：

- **signal-scorer** — 按相關性訊號搜尋和排名潛在客戶
- **mutual-mapper** — 映射社群圖連結並尋找暖路徑
- **enrichment-agent** — 拉取詳細的個人資料和公司資料
- **outreach-drafter** — 產生個人化訊息

## 使用範例

```
使用者：找到我在預測市場中應聯繫的前 20 名人物

Agent 工作流程：
1. signal-scorer 搜尋 Exa 和 X 以尋找預測市場領導者
2. mutual-mapper 檢查使用者的 X 圖以尋找共同連結
3. enrichment-agent 拉取公司資料和近期活動
4. outreach-drafter 為排名最高的潛在客戶產生個人化訊息

輸出：帶有暖路徑的排名清單、聲調 profile 摘要，以及通道專屬的外展草稿或應用程式內草稿
```

## 相關 Skill

- `brand-voice` 用於標準聲調捕獲
- `connections-optimizer` 在外展前先進行審查優先的網路修剪和擴展
