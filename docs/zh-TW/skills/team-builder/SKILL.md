---
name: team-builder
description: 用於組合和派遣並行團隊的互動式 agent 選擇器
origin: community
---

# Team Builder

用於按需瀏覽和組合 agent 團隊的互動式選單。適用於平面或依領域子目錄的 agent 集合。

## 使用時機

- 你有多個 agent persona（markdown 檔案）並想選擇哪些用於任務
- 你想從不同領域組合臨時團隊（如 Security + SEO + Architecture）
- 你想在決定之前瀏覽哪些 agent 可用

## 前置條件

Agent 檔案必須是包含 persona prompt（身分、規則、工作流程、交付物）的 markdown 檔案。第一個 `# Heading` 作為 agent 名稱，第一段作為描述。

支援平面和子目錄兩種版面：

**子目錄版面**——領域從資料夾名稱推斷：

```
agents/
├── engineering/
│   ├── security-engineer.md
│   └── software-architect.md
├── marketing/
│   └── seo-specialist.md
└── sales/
    └── discovery-coach.md
```

**平面版面**——領域從共用檔案名稱前綴推斷：

```
agents/
├── engineering-security-engineer.md
├── engineering-software-architect.md
├── marketing-seo-specialist.md
└── sales-discovery-coach.md
```

## 設定

透過兩種方法探索 Agent，合併並依 agent 名稱去重：

1. **`claude agents` 指令**（主要）——取得 CLI 已知的所有 agent，包括使用者 agent、plugin agent（如 `everything-claude-code:architect`）和內建 agent。
2. **檔案 glob**（備用，用於讀取 agent 內容）——從以下位置讀取 agent markdown 檔案：
   - `./agents/**/*.md` + `./agents/*.md`——專案本地 agent
   - `~/.claude/agents/**/*.md` + `~/.claude/agents/*.md`——全域使用者 agent

## 運作方式

### 步驟 1：探索可用 Agent

執行 `claude agents` 取得完整 agent 清單。解析每一行：
- **Plugin agent** 以 `plugin-name:` 為前綴（如 `everything-claude-code:security-reviewer`）。
- **使用者 agent** 無前綴。讀取對應的 markdown 檔案以萃取名稱和描述。
- **內建 agent**（如 `Explore`、`Plan`）除非使用者明確要求，否則跳過。

### 步驟 2：呈現領域選單

```
Available agent domains:
1. Engineering — Software Architect, Security Engineer
2. Marketing — SEO Specialist
3. Sales — Discovery Coach, Outbound Strategist

Pick domains or name specific agents (e.g., "1,3" or "security + seo"):
```

### 步驟 3：處理選擇

接受彈性輸入：
- 數字：「1,3」選擇 Engineering 和 Sales 的所有 agent
- 名稱：「security + seo」對已探索的 agent 進行模糊匹配
- 「all from engineering」選擇該領域的所有 agent

若選擇超過 5 個 agent，請求使用者縮小範圍。

確認選擇：
```
Selected: Security Engineer + SEO Specialist
What should they work on? (describe the task):
```

### 步驟 4：並行啟動 Agent

1. 讀取每個選定 agent 的 markdown 檔案
2. 若尚未提供，請求任務描述
3. 使用 Agent 工具並行啟動所有 agent
4. 若 agent 失敗，在結果中記錄失敗並繼續

### 步驟 5：合成結果

收集所有輸出並呈現統一報告：
- 依 agent 分組的結果
- 強調以下的合成區段：
  - 各 agent 之間的共識
  - 建議之間的衝突或張力
  - 建議的後續步驟

若只選擇了 1 個 agent，跳過合成並直接呈現輸出。

## 規則

- **僅動態探索。** 永不硬式編碼 agent 清單。
- **每個團隊最多 5 個 agent。** 超過 5 個收益遞減且 token 使用量過大。
- **並行派遣。** 所有 agent 同時執行——使用 Agent 工具的並行呼叫模式。
- **並行 Agent 呼叫，而非 TeamCreate。** 此 skill 使用並行 Agent 工具呼叫進行獨立工作。

## 範例

```
User: team builder

Claude:
Available agent domains:
1. Engineering (2) — Software Architect, Security Engineer
2. Marketing (1) — SEO Specialist
3. Sales (4) — Discovery Coach, Outbound Strategist, ...

Pick domains or name specific agents:

User: security + seo

Claude:
Selected: Security Engineer + SEO Specialist
What should they work on?

User: Review my Next.js e-commerce site before launch

[兩個 agent 並行啟動，各自將其專業套用至程式碼庫]

Claude:
## Security Engineer Findings
- [findings...]

## SEO Specialist Findings
- [findings...]

## Synthesis
Both agents agree on: [...]
Tension: Security 建議的 CSP 阻止了內聯樣式，SEO 需要內聯 schema 標記。
Resolution: [...]
Next steps: [...]
```
