---
name: architecture-decision-records
description: 將 Claude Code 會話期間做出的架構決策捕獲為結構化的 ADR。自動偵測決策時刻，記錄背景、考慮的替代方案和理由。維護 ADR 日誌，使未來的開發者理解程式碼庫的形態原因。
origin: ECC
---

# 架構決策記錄

在編碼會話期間即時捕獲架構決策。決策不再只存在於 Slack 討論串、PR 評論或某人的記憶中，此 skill 產生結構化的 ADR 文件，與程式碼並存。

## 何時啟用

- 用戶明確說「讓我們記錄這個決策」或「ADR this」
- 用戶在重要的替代方案之間選擇（框架、程式庫、模式、資料庫、API 設計）
- 用戶說「我們決定...」或「我們做 X 而不是 Y 的原因是...」
- 用戶問「我們為什麼選擇 X？」（讀取現有 ADR）
- 在討論架構取捨的計劃階段

## ADR 格式

使用 Michael Nygard 提出的輕量 ADR 格式，適用於 AI 輔助開發：

```markdown
# ADR-NNNN: [Decision Title]

**Date**: YYYY-MM-DD
**Status**: proposed | accepted | deprecated | superseded by ADR-NNNN
**Deciders**: [who was involved]

## Context

What is the issue that we're seeing that is motivating this decision or change?

[2-5 sentences describing the situation, constraints, and forces at play]

## Decision

What is the change that we're proposing and/or doing?

[1-3 sentences stating the decision clearly]

## Alternatives Considered

### Alternative 1: [Name]
- **Pros**: [benefits]
- **Cons**: [drawbacks]
- **Why not**: [specific reason this was rejected]

### Alternative 2: [Name]
- **Pros**: [benefits]
- **Cons**: [drawbacks]
- **Why not**: [specific reason this was rejected]

## Consequences

What becomes easier or more difficult to do because of this change?

### Positive
- [benefit 1]
- [benefit 2]

### Negative
- [trade-off 1]
- [trade-off 2]

### Risks
- [risk and mitigation]
```

## 工作流程

### 捕獲新的 ADR

當偵測到決策時刻時：

1. **初始化（僅第一次）** — 如果 `docs/adr/` 不存在，在建立目錄之前向用戶徵求確認，一個種子有索引表標題的 `README.md`（見下方 ADR 索引格式），以及一個用於手動使用的空白 `template.md`。未經明確同意不要建立檔案。
2. **識別決策** — 提取正在做出的核心架構選擇
3. **收集背景** — 什麼問題引起了這個？存在什麼限制？
4. **記錄替代方案** — 考慮了哪些其他選項？為什麼被拒絕？
5. **陳述後果** — 取捨是什麼？什麼變得更容易/更困難？
6. **分配編號** — 掃描 `docs/adr/` 中的現有 ADR 並遞增
7. **確認並寫入** — 向用戶呈現 ADR 草稿供審查。只有在明確批准後才寫入 `docs/adr/NNNN-decision-title.md`。如果用戶拒絕，丟棄草稿而不寫入任何檔案。
8. **更新索引** — 追加到 `docs/adr/README.md`

### 讀取現有 ADR

當用戶問「我們為什麼選擇 X？」時：

1. 檢查 `docs/adr/` 是否存在——如果不存在，回應：「在這個專案中找不到 ADR。你想開始記錄架構決策嗎？」
2. 如果存在，掃描 `docs/adr/README.md` 索引以查找相關條目
3. 讀取匹配的 ADR 檔案並呈現背景和決策部分
4. 如果找不到匹配項，回應：「找不到該決策的 ADR。你想現在記錄一個嗎？」

### ADR 目錄結構

```
docs/
└── adr/
    ├── README.md              ← 所有 ADR 的索引
    ├── 0001-use-nextjs.md
    ├── 0002-postgres-over-mongo.md
    ├── 0003-rest-over-graphql.md
    └── template.md            ← 手動使用的空白模板
```

### ADR 索引格式

```markdown
# Architecture Decision Records

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-nextjs.md) | Use Next.js as frontend framework | accepted | 2026-01-15 |
| [0002](0002-postgres-over-mongo.md) | PostgreSQL over MongoDB for primary datastore | accepted | 2026-01-20 |
| [0003](0003-rest-over-graphql.md) | REST API over GraphQL | accepted | 2026-02-01 |
```

## 決策偵測信號

觀察對話中的這些模式，指示架構決策：

**明確信號**
- 「讓我們選 X」
- 「我們應該使用 X 而不是 Y」
- 「取捨是值得的，因為...」
- 「將此記錄為 ADR」

**隱式信號**（建議記錄 ADR——未經用戶確認不要自動建立）
- 比較兩個框架或程式庫並得出結論
- 做出資料庫 schema 設計選擇並陳述理由
- 在架構模式之間選擇（monolith vs 微服務、REST vs GraphQL）
- 決定身份驗證/授權策略
- 在評估替代方案後選擇部署基礎設施

## 良好 ADR 的特徵

### 應做
- **具體** — 「使用 Prisma ORM」而不是「使用一個 ORM」
- **記錄原因** — 理由比「是什麼」更重要
- **包含被拒絕的替代方案** — 未來的開發者需要知道考慮了什麼
- **誠實陳述後果** — 每個決策都有取捨
- **保持簡短** — ADR 應在 2 分鐘內可讀
- **使用現在時** — 「我們使用 X」而不是「我們將使用 X」

### 不應做
- 記錄瑣碎的決策——變數命名或格式選擇不需要 ADR
- 寫長篇大論——如果背景部分超過 10 行，就太長了
- 省略替代方案——「我們只是選了它」不是有效的理由
- 不標記地回填——如果記錄過去的決策，注明原始日期
- 讓 ADR 過期——被取代的決策應引用其替代品

## ADR 生命週期

```
proposed → accepted → [deprecated | superseded by ADR-NNNN]
```

- **proposed**：決策正在討論中，尚未提交
- **accepted**：決策正在生效並被遵循
- **deprecated**：決策不再相關（例如，功能被刪除）
- **superseded**：較新的 ADR 替代了這個（始終連結替代品）

## 值得記錄的決策類別

| 類別 | 範例 |
|----------|---------|
| **技術選擇** | 框架、語言、資料庫、雲提供商 |
| **架構模式** | Monolith vs 微服務、事件驅動、CQRS |
| **API 設計** | REST vs GraphQL、版本控制策略、身份驗證機制 |
| **資料建模** | Schema 設計、正規化決策、快取策略 |
| **基礎設施** | 部署模型、CI/CD pipeline、監控技術棧 |
| **安全** | 身份驗證策略、加密方法、密鑰管理 |
| **測試** | 測試框架、覆蓋目標、E2E vs 整合平衡 |
| **流程** | 分支策略、審查流程、發布節奏 |

## 與其他 Skill 的整合

- **Planner agent**：當 planner 提議架構更改時，建議建立 ADR
- **Code reviewer agent**：標記引入架構更改但沒有對應 ADR 的 PR
