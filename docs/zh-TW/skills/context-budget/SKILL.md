---
name: context-budget
description: 審計 Claude Code context 視窗在 agent、skill、MCP 伺服器和規則之間的消耗情況。識別膨脹、冗餘元件，並產生優先排序的 token 節省建議。
origin: ECC
---

# Context 預算

分析 Claude Code 會話中每個已載入元件的 token 開銷，並呈現可操作的最佳化方案以回收 context 空間。

## 何時使用

- 會話效能感覺遲緩或輸出品質正在下降
- 你最近新增了許多 skill、agent 或 MCP 伺服器
- 你想知道實際擁有多少 context 空間
- 計劃新增更多元件並需要了解是否有空間
- 執行 `/context-budget` 指令（此 skill 支撐該指令）

## 運作方式

### 第一階段：清點

掃描所有元件目錄並估計 token 消耗：

**Agent**（`agents/*.md`）
- 計算每個檔案的行數和 token（字數 × 1.3）
- 提取 `description` frontmatter 長度
- 標記：檔案 >200 行（沉重），description >30 字（frontmatter 膨脹）

**Skill**（`skills/*/SKILL.md`）
- 計算每個 SKILL.md 的 token
- 標記：檔案 >400 行
- 檢查 `.agents/skills/` 中是否有重複副本——跳過相同副本以避免重複計算

**規則**（`rules/**/*.md`）
- 計算每個檔案的 token
- 標記：檔案 >100 行
- 偵測同一語言模組中規則檔案之間的內容重疊

**MCP 伺服器**（`.mcp.json` 或 active MCP config）
- 計算已設定的伺服器和工具總數
- 估計每個工具約 ~500 token 的 schema 開銷
- 標記：工具 >20 的伺服器、封裝簡單 CLI 指令的伺服器（`gh`、`git`、`npm`、`supabase`、`vercel`）

**CLAUDE.md**（專案 + 使用者層級）
- 計算 CLAUDE.md 鏈中每個檔案的 token
- 標記：合計超過 300 行

### 第二階段：分類

將每個元件排入一個分類：

| 分類 | 條件 | 行動 |
|------|------|------|
| **始終需要** | 在 CLAUDE.md 中被引用、支撐 active 指令，或符合目前專案類型 | 保留 |
| **有時需要** | 領域特定（如語言模式），未在 CLAUDE.md 中引用 | 考慮按需啟用 |
| **很少需要** | 無指令引用、內容重疊，或無明顯專案匹配 | 移除或惰性載入 |

### 第三階段：偵測問題

識別以下問題模式：

- **膨脹的 agent description**——frontmatter 中 description >30 字會載入到每次 Task 工具調用
- **沉重的 agent**——檔案 >200 行會在每次派送時膨脹 Task 工具 context
- **冗餘元件**——重複 agent 邏輯的 skill、重複 CLAUDE.md 的規則
- **MCP 過度訂閱**——伺服器 >10 個，或封裝可免費使用的 CLI 工具的伺服器
- **CLAUDE.md 膨脹**——冗長說明、過時章節、應該是規則的指令

### 第四階段：報告

產生 context 預算報告：

```
Context 預算報告
═══════════════════════════════════════

估計總開銷：~XX,XXX token
Context 模型：Claude Sonnet（200K 視窗）
有效可用 context：~XXX,XXX token（XX%）

元件細分：
┌─────────────────┬────────┬───────────┐
│ 元件            │ 數量   │ Token     │
├─────────────────┼────────┼───────────┤
│ Agent           │ N      │ ~X,XXX    │
│ Skill           │ N      │ ~X,XXX    │
│ 規則            │ N      │ ~X,XXX    │
│ MCP 工具        │ N      │ ~XX,XXX   │
│ CLAUDE.md       │ N      │ ~X,XXX    │
└─────────────────┴────────┴───────────┘

警告：發現問題（N 個）：
[依 token 節省量排名]

前 3 大最佳化：
1. [行動] → 節省約 ~X,XXX token
2. [行動] → 節省約 ~X,XXX token
3. [行動] → 節省約 ~X,XXX token

潛在節省：~XX,XXX token（目前開銷的 XX%）
```

在詳細模式下，另外輸出每個檔案的 token 數、最重檔案的逐行細分、重疊元件之間的具體重複行，以及帶每個工具 schema 大小估計的 MCP 工具列表。

## 範例

**基本審計**
```
使用者：/context-budget
Skill：掃描設定 → 16 個 agent（12,400 token）、28 個 skill（6,200）、87 個 MCP 工具（43,500）、2 個 CLAUDE.md（1,200）
       標記：3 個沉重 agent，14 個 MCP 伺服器（3 個可用 CLI 替代）
       最大節省：移除 3 個 MCP 伺服器 → -27,500 token（47% 開銷減少）
```

**詳細模式**
```
使用者：/context-budget --verbose
Skill：完整報告 + 每檔案細分，顯示 planner.md（213 行，1,840 token），
       帶每個工具大小的 MCP 工具列表，重複規則行並排比較
```

**擴展前檢查**
```
使用者：我想再新增 5 個 MCP 伺服器，還有空間嗎？
Skill：目前開銷 33% → 新增 5 個伺服器（~50 個工具）將增加約 ~25,000 token → 推至 45% 開銷
       建議：先移除 2 個可 CLI 替代的伺服器，以保持在 40% 以下
```

## 最佳實踐

- **Token 估計**：散文使用 `字數 × 1.3`，程式碼密集檔案使用 `字元數 / 4`
- **MCP 是最大的槓桿**：每個工具 schema 約 ~500 token；一個 30 工具的伺服器比你所有 skill 加起來還貴
- **Agent description 始終被載入**：即使 agent 從未被調用，其 description 欄位也存在於每個 Task 工具 context 中
- **除錯時用詳細模式**：當需要精確定位驅動開銷的確切檔案時使用，而非常規審計
- **變更後審計**：新增任何 agent、skill 或 MCP 伺服器後執行，以及早發現蔓延
