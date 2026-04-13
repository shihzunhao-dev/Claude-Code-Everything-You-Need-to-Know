# Claude Code 完整詳細指南

![Header: The Longform Guide to Everything Claude Code](../../assets/images/longform/01-header.png)

---

> **前置條件**：本指南以 [Claude Code 完整速查指南](./the-shortform-guide.md) 為基礎。如果你尚未設定 skill、hook、subagent、MCP 與 plugin，請先閱讀該指南。

![Reference to Shorthand Guide](../../assets/images/longform/02-shortform-reference.png)
*速查指南 - 請先閱讀*

在速查指南中，我介紹了基礎設定：skill 與 command、hook、subagent、MCP、plugin，以及構成有效 Claude Code 工作流程骨幹的設定模式。那是設定指南與基礎架構。

本詳細指南深入探討能區分高效工作階段與低效工作階段的技巧。如果你尚未閱讀速查指南，請先回去設定好你的 config。以下內容假設你已完成 skill、agent、hook 與 MCP 的設定與運作。

本指南的主題：token 經濟學、記憶體持久化、驗證模式、並行化策略，以及建立可重複使用工作流程的複利效應。這些是我在超過 10 個月的每日使用中所精煉出的模式，能讓你在不到一小時就陷入 context 衰退的困境，轉變為維持數小時高效工作階段的關鍵差異。

速查指南與詳細指南涵蓋的所有內容均可在 GitHub 上取得：`github.com/affaan-m/everything-claude-code`

---

## 技巧與訣竅

### 部分 MCP 可被替換，且能釋放你的 Context Window

對於版本控制（GitHub）、資料庫（Supabase）、部署（Vercel、Railway）等 MCP 而言——這些平台大多已有完善的 CLI，MCP 本質上只是對其進行封裝。MCP 是個便利的封裝，但有其代價。

若要讓 CLI 在不實際使用 MCP 的情況下發揮類似 MCP 的功能（並避免 context window 的縮減），可考慮將功能整合到 skill 與 command 中。去掉 MCP 提供的便利工具，將其轉換為 command。

範例：不要在所有時間都載入 GitHub MCP，而是建立一個 `/gh-pr` command，以你偏好的選項封裝 `gh pr create`。不要讓 Supabase MCP 消耗 context，而是建立直接使用 Supabase CLI 的 skill。

使用 lazy loading 後，context window 的問題大致已解決。但 token 使用量與成本並未以相同方式解決。CLI + skill 的方式仍然是 token 最佳化方法。

---

## 重要事項

### Context 與記憶體管理

若要在工作階段之間共享記憶體，最佳做法是建立一個能摘要並記錄進度的 skill 或 command，將其儲存至 `.claude` 資料夾中的 `.tmp` 檔案，並在工作階段結束前持續追加。隔天可以將該檔案作為 context 從上次中斷的地方繼續，並為每個工作階段建立新檔案，避免將舊的 context 污染到新的工作中。

![Session Storage File Tree](../../assets/images/longform/03-session-storage.png)
*工作階段儲存範例 -> <https://github.com/affaan-m/everything-claude-code/tree/main/examples/sessions>*

Claude 會建立一個摘要目前狀態的檔案。審閱它，如需修改可提出，然後重新開始。在新的對話中，只需提供檔案路徑即可。當你達到 context 限制且需要繼續複雜工作時，這特別有用。這些檔案應包含：
- 哪些方法有效（附有可驗證的證據）
- 哪些方法已嘗試但未成功
- 哪些方法尚未嘗試以及剩餘待辦事項

**策略性地清除 Context：**

一旦你制定好計畫並清除 context（Claude Code 計畫模式中的預設選項），便可依計畫執行。當你已累積大量探索性 context 且其不再與執行相關時，這非常有用。若要進行策略性壓縮，請停用自動壓縮。在邏輯節點手動壓縮，或建立一個為你執行此操作的 skill。

**進階：動態 System Prompt 注入**

我發現的一個模式：不要只將所有內容放在每次工作階段都會載入的 CLAUDE.md（user scope）或 `.claude/rules/`（project scope）中，而是使用 CLI flag 動態注入 context。

```bash
claude --system-prompt "$(cat memory.md)"
```

這讓你能更精確地控制在何時載入哪些 context。System prompt 的內容優先層級高於 user message，user message 又高於 tool result。

**實際設定：**

```bash
# 日常開發
alias claude-dev='claude --system-prompt "$(cat ~/.claude/contexts/dev.md)"'

# PR review 模式
alias claude-review='claude --system-prompt "$(cat ~/.claude/contexts/review.md)"'

# 研究／探索模式
alias claude-research='claude --system-prompt "$(cat ~/.claude/contexts/research.md)"'
```

**進階：記憶體持久化 Hook**

有些大多數人不知道的 hook 有助於記憶體管理：

- **PreCompact Hook**：在 context 壓縮發生之前，將重要狀態儲存至檔案
- **Stop Hook（工作階段結束）**：工作階段結束時，將學習成果持久化至檔案
- **SessionStart Hook**：新工作階段開始時，自動載入上一次的 context

我已建立這些 hook，存放於 `github.com/affaan-m/everything-claude-code/tree/main/hooks/memory-persistence`

---

### 持續學習／記憶體

如果你已多次重複相同的 prompt，而 Claude 遇到相同問題或給出你聽過的回應——這些模式必須追加至 skill 中。

**問題所在：** 浪費 token、浪費 context、浪費時間。

**解決方案：** 當 Claude Code 發現非顯而易見的事項——除錯技巧、解決方法、某些專案特定模式——它會將該知識儲存為新的 skill。下次出現類似問題時，該 skill 便會自動載入。

我已建立一個執行此功能的持續學習 skill：`github.com/affaan-m/everything-claude-code/tree/main/skills/continuous-learning`

**為何使用 Stop Hook（而非 UserPromptSubmit）：**

關鍵設計決策是使用 **Stop hook** 而非 UserPromptSubmit。UserPromptSubmit 在每條訊息時都會執行——為每個 prompt 增加延遲。Stop 在工作階段結束時執行一次——輕量，不會拖慢工作階段中的速度。

---

### Token 最佳化

**主要策略：Subagent 架構**

最佳化你使用的工具，以及設計用於將任務委派給足以勝任該任務的最低成本模型的 subagent 架構。

**模型選擇快速參考：**

![Model Selection Table](../../assets/images/longform/04-model-selection.png)
*各常見任務的 subagent 假設設定及選擇理由*

| 任務類型                   | 模型   | 原因                                       |
| ------------------------- | ------ | ------------------------------------------ |
| 探索／搜尋                 | Haiku  | 快速、便宜，足以應付檔案搜尋               |
| 簡單編輯                   | Haiku  | 單檔變更，指示清晰                         |
| 跨多檔案實作               | Sonnet | 程式碼編寫的最佳平衡                       |
| 複雜架構                   | Opus   | 需要深度推理                               |
| PR review                 | Sonnet | 理解 context，捕捉細微差異                 |
| 安全分析                   | Opus   | 不能錯過任何漏洞                           |
| 撰寫文件                   | Haiku  | 結構簡單                                   |
| 除錯複雜 bug               | Opus   | 需要在腦中保存整個系統                     |

90% 的程式碼任務預設使用 Sonnet。當首次嘗試失敗、任務橫跨 5 個以上檔案、涉及架構決策或安全關鍵程式碼時，升級至 Opus。

**定價參考：**

![Claude Model Pricing](../../assets/images/longform/05-pricing-table.png)
*來源：<https://platform.claude.com/docs/en/about-claude/pricing>*

**工具特定最佳化：**

以 mgrep 取代 grep——與傳統 grep 或 ripgrep 相比，平均減少約 50% 的 token：

![mgrep Benchmark](../../assets/images/longform/06-mgrep-benchmark.png)
*在我們的 50 項任務基準測試中，mgrep + Claude Code 使用的 token 比基於 grep 的工作流程少約 2 倍，且品質相當或更好。來源：mgrep by @mixedbread-ai*

**模組化程式碼庫的優勢：**

擁有更模組化的程式碼庫，主要檔案在數百行而非數千行，不僅有助於 token 最佳化成本，也有助於在首次嘗試時就正確完成任務。

---

### 驗證迴圈與 Eval

**基準測試工作流程：**

比較有無 skill 的情況下要求相同事項並檢查輸出差異：

分叉對話，在其中一個中啟動新的 worktree 且不使用 skill，最後比較 diff，查看記錄了什麼。

**Eval 模式類型：**

- **基於檢查點的 Eval**：設置明確的檢查點，根據定義的標準進行驗證，修復後再繼續
- **持續 Eval**：每隔 N 分鐘或在重大變更後執行，完整測試套件 + lint

**關鍵指標：**

```
pass@k: k 次嘗試中至少有一次成功
        k=1: 70%  k=3: 91%  k=5: 97%

pass^k: k 次嘗試必須全部成功
        k=1: 70%  k=3: 34%  k=5: 17%
```

只需要能運作時使用 **pass@k**。一致性至關重要時使用 **pass^k**。

---

## 並行化

在多個 Claude 終端設定中分叉對話時，請確保分叉與原始對話中的動作範圍定義明確。在程式碼變更方面，應儘量減少重疊。

**我偏好的模式：**

主要對話用於程式碼變更，分叉用於詢問程式碼庫及其目前狀態的問題，或研究外部服務。

**關於任意終端數量：**

![Boris on Parallel Terminals](../../assets/images/longform/07-boris-parallel.png)
*Boris（Anthropic）關於執行多個 Claude instance 的建議*

Boris 提供了並行化的技巧。他建議在本機執行 5 個 Claude instance，並在上游執行 5 個。我建議不要設定任意的終端數量。新增終端應出於真正的需要。

你的目標應該是：**以最小可行的並行化量完成最多的工作。**

**使用 Git Worktree 進行並行 Instance：**

```bash
# 為並行工作建立 worktree
git worktree add ../project-feature-a feature-a
git worktree add ../project-feature-b feature-b
git worktree add ../project-refactor refactor-branch

# 每個 worktree 有其自己的 Claude instance
cd ../project-feature-a && claude
```

如果你要開始擴展 instance，且有多個 Claude instance 在相互重疊的程式碼上工作，必須使用 git worktree，並為每個 worktree 制定非常明確的計畫。使用 `/rename <名稱>` 為所有對話命名。

![Two Terminal Setup](../../assets/images/longform/08-two-terminals.png)
*起始設定：左側終端用於程式碼編寫，右側終端用於提問 - 使用 /rename 和 /fork*

**瀑布式方法：**

執行多個 Claude Code instance 時，採用「瀑布式」模式組織：

- 在右側新頁籤中開啟新任務
- 從左到右、從舊到新掃視
- 一次最多專注於 3-4 個任務

---

## 基礎建設

**雙 Instance 啟動模式：**

對於我自己的工作流程管理，我喜歡以 2 個開啟的 Claude instance 啟動一個空的 repo。

**Instance 1：Scaffolding Agent**
- 佈置腳架與基礎工程
- 建立專案結構
- 設定 config（CLAUDE.md、rules、agent）

**Instance 2：深度研究 Agent**
- 連接所有你的服務、網路搜尋
- 建立詳細的 PRD
- 建立架構 mermaid 圖表
- 彙整附有實際文件片段的參考資料

**llms.txt 模式：**

若可使用，你可以在許多文件參考頁面上，到達其文件頁面後輸入 `/llms.txt` 來找到 `llms.txt`。這提供了一個乾淨、針對 LLM 最佳化的文件版本。

**理念：建立可重複使用的模式**

來自 @omarsar0：「早期，我花時間建立可重複使用的工作流程／模式。建立起來很繁瑣，但隨著模型和 agent 框架的改進，這產生了驚人的複利效應。」

**值得投入的項目：**

- Subagent
- Skill
- Command
- 規劃模式
- MCP 工具
- Context 工程模式

---

## Agent 與 Sub-Agent 最佳實踐

**Sub-Agent 的 Context 問題：**

Sub-agent 的存在是為了透過返回摘要而非傾倒所有內容來節省 context。但 orchestrator 擁有 sub-agent 所缺乏的語義 context。Sub-agent 只知道字面上的查詢，而不知道請求背後的**目的**。

**迭代擷取模式：**

1. Orchestrator 評估每個 sub-agent 的返回結果
2. 在接受之前提出後續問題
3. Sub-agent 回到來源，取得答案後返回
4. 重複直到充分（最多 3 個循環）

**關鍵：** 傳遞目標 context，而不只是查詢。

**具有順序階段的 Orchestrator：**

```markdown
第 1 階段：研究（使用 Explore agent）→ research-summary.md
第 2 階段：規劃（使用 planner agent）→ plan.md
第 3 階段：實作（使用 tdd-guide agent）→ 程式碼變更
第 4 階段：審查（使用 code-reviewer agent）→ review-comments.md
第 5 階段：驗證（如需要使用 build-error-resolver）→ 完成或回到上一步
```

**關鍵規則：**

1. 每個 agent 獲得一個明確的輸入並產生一個明確的輸出
2. 輸出成為下一個階段的輸入
3. 絕不跳過任何階段
4. 在 agent 之間使用 `/clear`
5. 將中間輸出儲存至檔案

---

## 趣味內容／非關鍵但有趣的技巧

### 自訂狀態列

你可以使用 `/statusline` 進行設定——Claude 會告訴你你沒有設定，但可以為你設定並詢問你想要的內容。

另請參閱：ccstatusline（社群專案，用於自訂 Claude Code 狀態列）

### 語音轉錄

用語音與 Claude Code 對話。對許多人來說比打字更快。

- Mac 上使用 superwhisper、MacWhisper
- 即使有轉錄錯誤，Claude 也能理解意圖

### 終端機 Alias

```bash
alias c='claude'
alias gb='github'
alias co='code'
alias q='cd ~/Desktop/projects'
```

---

## 里程碑

![25k+ GitHub Stars](../../assets/images/longform/09-25k-stars.png)
*不到一週內獲得 25,000+ GitHub 星標*

---

## 資源

**Agent 編排：**

- claude-flow — 社群建立的企業級編排平台，擁有 54 個以上的專業 agent

**自我改進記憶體：**

- 參見本 repo 中的 `skills/continuous-learning/`
- rlancemartin.github.io/2025/12/01/claude_diary/ - 工作階段反思模式

**System Prompt 參考：**

- system-prompts-and-models-of-ai-tools — AI system prompt 的社群收藏（110k+ 星標）

**官方資源：**

- Anthropic Academy：anthropic.skilljar.com

---

## 參考資料

- [Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [YK: 32 Claude Code Tips](https://agenticcoding.substack.com/p/32-claude-code-tips-from-basics-to)
- [RLanceMartin: Session Reflection Pattern](https://rlancemartin.github.io/2025/12/01/claude_diary/)
- @PerceptualPeak：Sub-Agent Context 協商
- @menhguin：Agent 抽象層分級清單
- @omarsar0：複利效應哲學

---

*速查指南與詳細指南涵蓋的所有內容均可在 GitHub 上取得：[everything-claude-code](https://github.com/affaan-m/everything-claude-code)*
